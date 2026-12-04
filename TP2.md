# TP 2 – Partie 1 : Pods, Deployments, Services, Volumes et Scheduling

**Date :** 02/12/2026
**Environnement :** Fedora 45, Minikube v1.39.0, driver Podman (mode rootless), runtime containerd

**Dépôt Git (manifests YAML, captures, rapport) :** <https://github.com/rem-lit/kubernetes-tp2>

Manifests rangés dans le dossier `tp2/` (un fichier par exercice), images en version explicite (pas de tag `latest`).

---

## Partie 0 : Préparation du cluster

### Exercice 0.1 – Cluster multi-nœuds

#### Démarrage du cluster

```bash
minikube start -p tp2 --nodes=2 --driver=podman --container-runtime=containerd
```

- `-p tp2` : profil dédié `tp2`, séparé du cluster `minikube` du TP1 ;
- `--nodes=2` : un nœud control-plane (`tp2`) et un nœud worker (`tp2-m02`) ;
- `--driver=podman --container-runtime=containerd` : même environnement qu'au TP1 (Podman rootless).

![Démarrage du cluster tp2 à 2 nœuds](captures/0.1-minikube-start.png)

> **Problèmes rencontrés au premier démarrage.** Le nœud `tp2-m02` ne parvenait pas à rejoindre le cluster (`kubeadm join` bloqué). Deux causes ont été identifiées :
>
> 1. **Adresse MAC en double** : les deux conteneurs-nœuds partagent le même `/etc/machine-id` (hérité de l'image), et systemd en dérive l'adresse MAC de `eth0`. Les deux nœuds avaient donc la même MAC sur le même réseau, et `tp2-m02` ne pouvait pas joindre l'API server (ARP `INCOMPLETE`, ping en échec). Correction : réattribution à `tp2-m02` de la MAC prévue par Podman (`ip link set dev eth0 address …`).
> 2. **Limite inotify de l'hôte** : le kubelet de `tp2-m02` plantait avec `inotify_init: too many open files`. En mode rootless, les deux nœuds partagent la limite de l'utilisateur (`fs.inotify.max_user_instances = 128`). Correction : `sudo sysctl fs.inotify.max_user_instances=512`.
>
> La commande a ensuite été relancée (capture ci-dessus). Le message `You cannot change the number of nodes for an existing minikube cluster` est normal : le profil existait déjà avec 2 nœuds.

#### État des nœuds, adresses IP et podCIDR

```bash
kubectl get nodes -o wide
kubectl get nodes -o custom-columns=NOEUD:.metadata.name,PODCIDR:.spec.podCIDR
```

![Nœuds du cluster et leurs podCIDR](captures/0.1-nodes-podcidr.png)

| Nœud | Rôle | État | IP interne | podCIDR |
|---|---|---|---|---|
| `tp2` | control-plane | Ready | 192.168.58.2 | 10.244.0.0/24 |
| `tp2-m02` | worker | Ready | 192.168.58.3 | 10.244.1.0/24 |

Chaque nœud reçoit son propre sous-réseau `/24`, découpé dans le réseau des Pods `10.244.0.0/16`. Un Pod sur `tp2` aura une IP en `10.244.0.x`, un Pod sur `tp2-m02` une IP en `10.244.1.x` : l'IP d'un Pod indique sur quel nœud il tourne, et chaque nœud peut attribuer des IP sans risque de conflit avec l'autre.

#### Composants du namespace kube-system

```bash
kubectl get pods -n kube-system -o wide
```

![Pods du namespace kube-system](captures/0.1-kube-system.png)

#### Le kubelet sur un nœud

```bash
minikube ssh -p tp2 -n tp2-m02 -- systemctl status kubelet --no-pager
```

![Service kubelet sur le nœud tp2-m02](captures/0.1-kubelet.png)

#### Questions

**Associez chaque Pod de `kube-system` à un composant vu en cours.**

| Pod | Composant | Rôle | Nœud(s) |
|---|---|---|---|
| `kube-apiserver-tp2` | API server (control plane) | point d'entrée unique du cluster : toutes les requêtes (kubectl, composants) passent par lui | `tp2` |
| `etcd-tp2` | etcd (control plane) | base clé-valeur qui stocke tout l'état du cluster | `tp2` |
| `kube-scheduler-tp2` | Scheduler (control plane) | choisit le nœud sur lequel placer chaque nouveau Pod | `tp2` |
| `kube-controller-manager-tp2` | Controller Manager (control plane) | exécute les boucles de contrôle (ReplicaSet, Deployment, nœuds…) | `tp2` |
| `coredns-…` | DNS du cluster | résout les noms des Services (`<service>.<namespace>.svc.cluster.local`) | `tp2` |
| `kube-proxy-…` (×2) | kube-proxy (nœud) | programme sur chaque nœud les règles réseau qui redirigent le trafic des Services vers les Pods | un par nœud |
| `kindnet-…` (×2) | Plugin réseau (CNI) | réseau des Pods (voir question suivante) | un par nœud |
| `storage-provisioner` | Addon Minikube | crée automatiquement les volumes persistants demandés (PVC) | `tp2` |

Les 4 composants du control plane portent le suffixe `-tp2` : ce sont des **Pods statiques**, lancés directement par le kubelet du nœud `tp2` à partir des fichiers de `/etc/kubernetes/manifests/` (`etcd.yaml`, `kube-apiserver.yaml`, `kube-controller-manager.yaml`, `kube-scheduler.yaml`). Ils tournent tous sur le control plane. Ils utilisent aussi le réseau de l'hôte (`hostNetwork`), d'où leur IP `192.168.58.x` (celle du nœud) au lieu d'une IP en `10.244.x.x` comme `coredns`.

**Quel Pod de `kube-system` correspond au plugin réseau (CNI) ? Pourquoi tourne-t-il sur chaque nœud, comme `kube-proxy` ?**

Le CNI est **kindnet** (`kindnet-gsvn7` sur `tp2-m02`, `kindnet-kdvbw` sur `tp2`), le plugin réseau par défaut de Minikube en multi-nœuds.

Il tourne sur chaque nœud parce que le réseau des Pods se configure **localement sur chaque machine** : c'est lui qui, sur son nœud, branche chaque nouveau Pod au réseau (interface, IP prise dans le podCIDR du nœud) et ajoute les routes vers le podCIDR des autres nœuds (pour aller en `10.244.1.0/24`, passer par `192.168.58.3`). Sans lui, un nœud ne saurait pas joindre les Pods de l'autre. `kube-proxy` est dans le même cas : il écrit les règles des Services dans le noyau de *son* nœud.

Les deux sont déployés par un **DaemonSet**, un contrôleur qui garantit exactement un Pod par nœud. Un nouveau nœud reçoit donc automatiquement son `kindnet` et son `kube-proxy`, comme l'a montré `tp2-m02`, dont les deux Pods ont été créés à son arrivée (âge `2m47s` contre `10m`).

```
$ kubectl get daemonsets -n kube-system
NAME         DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
kindnet      2         2         2       2            2           <none>                   10m
kube-proxy   2         2         2       2            2           kubernetes.io/os=linux   10m
```

**Le kubelet apparaît-il comme un Pod ? Vérifiez-le directement sur un nœud.**

Non. Aucun Pod `kubelet` n'apparaît dans `kube-system`. Sur le nœud `tp2-m02`, le kubelet est un **service systemd** (`kubelet.service`, `active (running)`), qui exécute directement le binaire `/var/lib/minikube/binaries/v1.37.0/kubelet`.

C'est logique : le kubelet est l'agent qui **lance les Pods** sur le nœud, en dialoguant avec le runtime (containerd). Il ne peut pas être lui-même un Pod, puisqu'il faut qu'il tourne avant tout Pod. C'est même lui qui démarre les Pods statiques du control plane (API server, etcd…) : sans kubelet, il n'y aurait pas de cluster du tout.

### Exercice 0.2 – Namespace de travail

Fichier `tp2/00-namespace.yaml` :

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: tp2
```

```bash
kubectl apply -f tp2/00-namespace.yaml
kubectl config set-context --current --namespace=tp2
kubectl config get-contexts
```

![Création du namespace tp2 et changement du namespace par défaut](captures/0.2-namespace.png)

Le namespace `tp2` est créé de manière déclarative, puis défini comme namespace du contexte courant. `get-contexts` le confirme : le contexte `tp2` (marqué `*`) utilise maintenant le namespace `tp2`. Toutes les commandes `kubectl` sans `-n` s'appliqueront désormais à ce namespace.

#### Question

**Où est stockée cette information ?**

Dans le fichier **kubeconfig** de l'utilisateur, `~/.kube/config`, côté client et non dans le cluster. Ce fichier contient trois listes (`clusters`, `users`, `contexts`) et le `current-context`. Un **contexte** associe un cluster, un utilisateur et un namespace. `set-context --current --namespace=tp2` a ajouté le champ `namespace: tp2` au contexte `tp2` (extrait simplifié, sans le bloc `extensions` ajouté par Minikube) :

```yaml
contexts:
- context:
    cluster: tp2
    namespace: tp2
    user: tp2
  name: tp2
current-context: tp2
```

Conséquence : ce réglage ne concerne que ce poste et cet utilisateur. Un autre administrateur connecté au même cluster garde son propre namespace par défaut. Le namespace lui-même, en revanche, est un objet du cluster, stocké dans etcd.

---

## Partie 1 : Impératif vs Déclaratif

### Exercice 1.1 – Générer un manifest

```bash
kubectl run web --image=nginx:1.27 --dry-run=client -o yaml > tp2/01-pod-web.yaml
kubectl create deployment web-deploy --image=nginx:1.27 --replicas=3 --dry-run=client -o yaml > tp2/01-deploy-web.yaml
```

![Génération des manifests](captures/1.1-generation.png)

- `--dry-run=client` : kubectl construit l'objet **localement** sans l'envoyer au cluster, donc rien n'est créé ;
- `-o yaml` : affiche l'objet en YAML, redirigé (`>`) vers un fichier.

On obtient un squelette valide sans écrire de YAML à la main, qu'on peut ensuite compléter et versionner.

Fichier généré `tp2/01-pod-web.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: web
  name: web
spec:
  containers:
  - image: nginx:1.27
    name: web
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
```

Fichier généré `tp2/01-deploy-web.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: web-deploy
  name: web-deploy
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-deploy
  strategy: {}
  template:
    metadata:
      labels:
        app: web-deploy
    spec:
      containers:
      - image: nginx:1.27
        name: nginx
        resources: {}
status: {}
```

Remarques sur les fichiers générés :

- kubectl ajoute automatiquement un label : `run: web` pour le Pod, `app: web-deploy` pour le Deployment. Pour le Deployment, ce label sert aussi de sélecteur, et il est cohérent avec le template.
- Les champs vides (`resources: {}`, `strategy: {}`, `status: {}`) sont des valeurs par défaut sans effet. `status` est rempli par le cluster, jamais par l'utilisateur : on peut le supprimer.
- L'image est bien en version explicite (`nginx:1.27`), conformément aux règles du TP.

### Exercice 1.2 – Impératif vs déclaratif sur un même fichier

#### 1. Création impérative (`create`), deux fois

```bash
kubectl create -f tp2/01-pod-web.yaml
kubectl create -f tp2/01-pod-web.yaml
```

![create lancé deux fois](captures/1.2-create-imperatif.png)

Le premier `create` crée le Pod. Le second échoue avec `AlreadyExists` : `create` est un **ordre** (« crée cet objet »), qui n'a pas de sens si l'objet existe déjà.

Même comportement pour la suppression impérative : un second `delete` échoue avec `NotFound`. Puis `create` relancé deux fois redonne `created` puis `AlreadyExists`.

![delete puis create lancés deux fois](captures/1.2-delete-imperatif.png)

#### 2. Création déclarative (`apply`), deux fois

```bash
kubectl delete -f tp2/01-pod-web.yaml
kubectl apply -f tp2/01-pod-web.yaml
kubectl apply -f tp2/01-pod-web.yaml
```

![delete, puis apply lancé deux fois](captures/1.2-apply-declaratif.png)

Le premier `apply` crée le Pod (`created`). Le second ne renvoie **pas d'erreur** : le fichier correspond déjà à l'objet présent dans le cluster, donc `apply` ne fait rien (`unchanged`).

#### 3. Ajout du label `version: "1.27"` et réapplication

Le fichier est modifié, puis réappliqué sur le Pod existant :

```yaml
metadata:
  labels:
    run: web
    version: "1.27"   # guillemets obligatoires : une valeur de label est une chaîne
  name: web
```

Sans la ligne `version`, puis en relançant `apply` à l'identique :

![apply après retrait du label, puis apply à l'identique](captures/1.2-apply-retrait-label.png)

Avec la ligne `version: "1.27"` :

```bash
kubectl apply -f tp2/01-pod-web.yaml
kubectl get pod web --show-labels
```

![apply après ajout du label](captures/1.2-apply-ajout-label.png)

- `configured` : `apply` compare le fichier à l'objet existant et n'applique **que la différence**, ici le retrait puis l'ajout du label.
- `unchanged` : si le fichier correspond déjà à l'état du cluster, `apply` ne fait rien et ne renvoie pas d'erreur.
- Le Pod n'a jamais été recréé : `RESTARTS 0`, et son âge continue d'augmenter (`3m1s`). Un label est une métadonnée modifiable à chaud.

#### Questions

**Quelle est la différence de comportement entre les deux approches ?**

| | Impératif (`create`) | Déclaratif (`apply`) |
|---|---|---|
| Principe | on donne un **ordre** : « crée cet objet » | on décrit un **état voulu** : « cet objet doit ressembler à ce fichier » |
| Objet absent | `created` | `created` |
| Objet déjà présent, identique | erreur `AlreadyExists` | `unchanged` |
| Objet présent, fichier modifié | erreur `AlreadyExists`, il faut supprimer/recréer ou utiliser une autre commande | `configured` : seule la différence est appliquée |

`apply` est **idempotent** : on peut le relancer autant de fois que l'on veut, le résultat est toujours le même. Pour comparer, il mémorise la dernière configuration appliquée dans l'annotation `kubectl.kubernetes.io/last-applied-configuration` du Pod.

**Pourquoi l'approche déclarative est-elle recommandée en production ?**

- **Idempotence** : la même commande fonctionne pour créer et pour mettre à jour. On peut la rejouer sans risque, ce qui la rend facile à automatiser (scripts, pipelines CI/CD).
- **Source de vérité** : le fichier décrit l'état exact attendu. Ce qui tourne dans le cluster correspond à ce qui est écrit, et non à une suite de commandes tapées à la main dont personne ne garde la trace.
- **Mises à jour sans interruption** : `apply` modifie l'objet existant au lieu de le supprimer et le recréer (cf. ajout du label sans redémarrage du Pod).
- **Reproductibilité** : les mêmes fichiers permettent de reconstruire le même environnement sur un autre cluster (recette, production, plan de reprise).

**Quel est l'intérêt de versionner ces fichiers dans Git ?**

- **Historique et traçabilité** : chaque modification de l'infrastructure est un commit, avec son auteur, sa date et son message.
- **Retour arrière** : en cas de problème, on revient à une version précédente du fichier et on la réapplique.
- **Relecture** : les changements passent par une *merge request* et sont validés avant d'arriver en production.
- **Reconstruction** : après une perte de cluster, le dépôt suffit à tout redéployer.
- **GitOps** : un outil (Argo CD, Flux) peut appliquer automatiquement le contenu du dépôt au cluster. Git devient alors la seule source de vérité.

---

## Partie 2 : Pods avancés

### Exercice 2.1 – Pod multi-containers et namespace réseau partagé

Fichier `tp2/02-pod-web-sidecar.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-sidecar
  labels:
    app: web-sidecar
spec:
  volumes:
  - name: html
    emptyDir: {}
  containers:
  - name: web
    image: nginx:1.27
    ports:
    - containerPort: 80
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
  - name: writer
    image: busybox:1.36
    command: ["sh", "-c", "while true; do date | tee /data/index.html; sleep 5; done"]
    volumeMounts:
    - name: html
      mountPath: /data
```

- `volumes.emptyDir` : volume vide créé avec le Pod et supprimé avec lui. Il sert ici à **partager des fichiers** entre les deux conteneurs.
- `web` monte ce volume sur `/usr/share/nginx/html`, le dossier servi par nginx.
- `writer` monte **le même volume** sur `/data`, et y écrit la date toutes les 5 secondes. `tee` écrit la date dans `index.html` et l'affiche aussi sur la sortie standard, pour qu'elle apparaisse dans les logs.

#### Création du Pod

```bash
kubectl apply -f tp2/02-pod-web-sidecar.yaml
kubectl get pod web-sidecar -o wide
```

![Pod web-sidecar avec ses 2 conteneurs](captures/2.1-pod-web-sidecar.png)

Le Pod affiche `READY 2/2` : ses deux conteneurs tournent. Il a été placé par le scheduler sur le nœud `tp2-m02`, et son IP `10.244.1.4` appartient bien au podCIDR de ce nœud (`10.244.1.0/24`, cf. 0.1).

> Le `delete` qui précède a pris **31 secondes**. Le conteneur `writer` exécute `sh` en tant que processus principal (PID 1), qui ignore le signal d'arrêt `SIGTERM` envoyé par Kubernetes. Le kubelet attend donc la fin du délai de grâce (`terminationGracePeriodSeconds`, 30 s par défaut) avant de le tuer avec `SIGKILL`.

#### Shell dans le conteneur `writer`

```bash
kubectl exec -it web-sidecar -c writer -- sh
/ # ip addr
/ # netstat -tln
/ # wget -qO- localhost
/ # sleep 5; wget -qO- localhost
/ # exit
```

![Réseau vu depuis le conteneur writer](captures/2.1-exec-writer.png)

1. **Interfaces réseau** : `lo` (`127.0.0.1`) et `eth0` avec l'IP **`10.244.1.4/24`**, la même que celle affichée par `kubectl get pod -o wide`.
2. **Ports en écoute** : le port **80** est en écoute (`0.0.0.0:80` et `:::80`), alors que busybox n'exécute aucun serveur web.
3. **Accès à nginx via `localhost`** : `wget localhost` répond, et la page contient la date écrite par `writer`.
4. **Contenu changeant** : deux requêtes à quelques secondes d'intervalle renvoient deux dates différentes (`17:57:59` puis `17:58:09`). Ce que `writer` écrit dans `/data` est bien servi par nginx depuis `/usr/share/nginx/html`, via le volume `emptyDir` partagé.

#### Logs de chaque conteneur

```bash
kubectl logs web-sidecar -c web
kubectl logs web-sidecar -c writer
```

![Logs du conteneur web](captures/2.1-logs-web.png)

![Logs du conteneur writer](captures/2.1-logs-writer.png)

- `-c` choisit le conteneur. Chaque conteneur a ses **propres logs**, sa sortie standard, même s'ils partagent le réseau et le volume.
- `web` : démarrage de nginx **1.27.5** (la version demandée), puis les deux requêtes `GET /` de `wget`, avec l'adresse source **`127.0.0.1`** : elles viennent bien de l'intérieur du Pod.
- `writer` : une date toutes les 5 secondes, affichée par `tee`.

#### Questions

**Pourquoi voit-on le port 80 en écoute depuis `writer`, alors que nginx tourne dans un autre conteneur ?**

Parce que tous les conteneurs d'un Pod partagent **le même namespace réseau** (mêmes interfaces, même IP, même table de ports). À la création du Pod, Kubernetes démarre d'abord un conteneur « sandbox » (*pause*) qui détient ce namespace réseau. Les conteneurs `web` et `writer` y sont ensuite rattachés. Les processus restent séparés (busybox ne voit pas le processus nginx), mais `netstat` liste les sockets du namespace réseau, qui est commun : le port 80 ouvert par nginx y apparaît. C'est aussi pour ça que `writer` joint nginx par `localhost`.

**Combien d'adresses IP possède ce Pod ? Comparez avec l'IP indiquée par Kubernetes.**

**Une seule** : `10.244.1.4`, sur `eth0`, en plus de la boucle locale `127.0.0.1`. C'est exactement l'IP affichée par `kubectl get pod -o wide`. L'IP appartient **au Pod**, pas à chaque conteneur : `web` et `writer` voient la même. Elle est prise dans le podCIDR du nœud `tp2-m02` (`10.244.1.0/24`).

**Que se passe-t-il si deux conteneurs d'un même Pod veulent écouter sur le même port ?**

Comme ils partagent la même pile réseau, c'est comme deux processus sur une même machine : le premier obtient le port, le second échoue au démarrage avec une erreur `bind: Address already in use`. Son conteneur s'arrête, le kubelet le redémarre en boucle, et le Pod passe en **`CrashLoopBackOff`** (`READY 1/2`). Les conteneurs d'un même Pod doivent donc se répartir les ports.

**Que se passe-t-il si vous voulez 5 nginx mais 1 seul writer ? Qu'en déduisez-vous sur la « règle d'or » vue en cours ?**

C'est impossible avec ce Pod. Le **Pod est la plus petite unité** que Kubernetes déploie et met à l'échelle : on ne peut pas multiplier un seul de ses conteneurs. Passer à 5 réplicas (via un Deployment) donnerait 5 Pods, donc **5 nginx et 5 writers**.

La règle d'or : **on ne regroupe dans un même Pod que des conteneurs étroitement liés**, qui doivent naître, mourir, être placés sur le même nœud et être mis à l'échelle **ensemble**, comme un sidecar qui sert uniquement son conteneur principal (logs, proxy, synchronisation de fichiers). Sinon, chaque composant va dans **son propre Pod**, géré par son propre Deployment. Pour 5 nginx et 1 writer, il faudrait deux Deployments (`replicas: 5` et `replicas: 1`) qui partagent les fichiers par un volume persistant accessible par plusieurs Pods, et non plus par un `emptyDir`.

### Exercice 2.2 – Init container

Fichier `tp2/02-pod-web-init.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-init
  labels:
    app: web-init
spec:
  volumes:
  - name: html
    emptyDir: {}
  initContainers:
  - name: init-html
    image: busybox:1.36
    command:
    - sh
    - -c
    - |
      echo "Bienvenue sur l'intranet" > /data/index.html
      sleep 5
    volumeMounts:
    - name: html
      mountPath: /data
  containers:
  - name: web
    image: nginx:1.27
    ports:
    - containerPort: 80
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
```

- `initContainers` : conteneurs exécutés **avant** les conteneurs principaux, un par un et **jusqu'à leur fin**. Le conteneur principal ne démarre que si tous les init containers se sont terminés avec succès (code de sortie 0).
- L'init container écrit `index.html` dans le volume `emptyDir`, que nginx sert ensuite. Le `sleep 5` laisse le temps d'observer l'état d'initialisation.

#### Cas 1 : l'init container réussit

```bash
# Terminal A
kubectl get pod web-init -w
# Terminal B
kubectl apply -f tp2/02-pod-web-init.yaml
kubectl exec web-init -c web -- curl -s localhost
```

![États successifs du Pod web-init et contenu servi](captures/2.2-init-ok.png)

| Statut | READY | Signification |
|---|---|---|
| `Init:0/1` | 0/1 | l'init container tourne (0 init terminé sur 1) |
| `PodInitializing` | 0/1 | l'init est terminé avec succès, le conteneur `web` démarre |
| `Running` | 1/1 | nginx tourne et sert la page |

Le `curl` lancé dans le conteneur `web` renvoie **« Bienvenue sur l'intranet »** : la page générée par l'init container a bien été servie par nginx. L'init container s'est arrêté, mais le fichier qu'il a écrit reste dans le volume.

> Le premier `get pod web-init -w` a échoué (`NotFound`) car le Pod n'existait pas encore. Relancé juste après l'`apply`, il a pu suivre le Pod dès 3 secondes d'existence. L'état initial `Pending` (avant placement sur un nœud) n'a donc pas été capturé.

#### Cas 2 : l'init container échoue

Le Pod est supprimé (les commandes d'un Pod existant ne sont pas modifiables), puis la ligne `sleep 5` est remplacée par `exit 1` dans le fichier :

```yaml
    - |
      echo "Bienvenue sur l'intranet" > /data/index.html
      exit 1
```

```bash
kubectl delete -f tp2/02-pod-web-init.yaml
# Terminal A
kubectl get pods -w
# Terminal B
kubectl apply -f tp2/02-pod-web-init.yaml
kubectl describe pod web-init
```

![États du Pod web-init quand l'init container échoue](captures/2.2-init-echec.png)

Suite du `describe` (partie coupée sur la capture) :

```
Containers:
  web:
    Image:          nginx:1.27
    Port:           80/TCP
    State:          Waiting
      Reason:       PodInitializing
    Ready:          False
    Restart Count:  0
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 False
  Ready                       False
  ContainersReady             False
  PodScheduled                True
Events:
  Type     Reason     Age                From               Message
  ----     ------     ----               ----               -------
  Normal   Scheduled  30s                default-scheduler  Successfully assigned tp2/web-init to tp2-m02
  Normal   Pulled     14s (x3 over 30s)  kubelet            spec.initContainers{init-html}: Container image "busybox:1.36" already present on machine and can be accessed by the pod
  Normal   Created    13s (x3 over 30s)  kubelet            spec.initContainers{init-html}: Container created
  Normal   Started    13s (x3 over 29s)  kubelet            spec.initContainers{init-html}: Container started
  Warning  BackOff    12s (x3 over 27s)  kubelet            spec.initContainers{init-html}: Back-off restarting failed container init-html in pod web-init_tp2(f9c3ef2a-e620-4e60-9fb1-408b192e6542)
```

- L'init container `init-html` se termine en erreur (`Last State: Terminated`, `Reason: Error`, **`Exit Code: 1`**).
- Le kubelet le **relance** (`Restart Count` qui augmente, événements `x3`), en espaçant les tentatives de plus en plus (`Back-off restarting failed container`) : l'état passe en `Init:CrashLoopBackOff`.
- Le conteneur `web` reste en **`Waiting`, raison `PodInitializing`**, avec `Restart Count: 0` : il n'a **jamais démarré**.
- La condition **`Initialized: False`** bloque tout le Pod, qui reste en statut `Pending` et `0/1`.

#### Questions

**Quels statuts successifs avez-vous observés dans les deux cas ?**

| Cas 1 : l'init réussit | Cas 2 : l'init échoue |
|---|---|
| `Init:0/1` | `Pending` (le Pod est accepté, en attente de placement et de démarrage) |
| `PodInitializing` | `Init:0/1` (l'init tourne) |
| `Running` | `Init:Error` (l'init s'est terminé avec le code 1) |
| | `Init:0/1` (relancé une 1re fois, `RESTARTS 1`) |
| | `Init:Error` |
| | `Init:CrashLoopBackOff` (le kubelet attend avant de réessayer) |
| | `Init:0/1` → `Init:Error`… (en boucle, avec un délai croissant) |

Dans le cas 1, le Pod passe à `Running` en environ 7 secondes. Dans le cas 2, il ne quitte jamais la phase d'initialisation.

**Le container nginx a-t-il démarré lorsque l'init container échoue ?**

**Non.** Le `describe` montre le conteneur `web` en `State: Waiting`, `Reason: PodInitializing`, avec un `Restart Count` à **0** : il n'a jamais été lancé. Le `READY` reste à `0/1` dans tous les états observés. Un init container est un **prérequis bloquant** : tant qu'il ne s'est pas terminé avec succès (code 0), les conteneurs principaux ne démarrent pas. Avec `restartPolicy: Always`, la valeur par défaut, Kubernetes relance l'init container indéfiniment, avec un délai croissant (*back-off*), jusqu'à 5 minutes entre deux tentatives.

**Citez deux cas d'usage d'un init container en contexte infra.**

- **Attendre une dépendance** avant de démarrer l'application, par exemple boucler jusqu'à ce que la base de données ou l'API interne réponde (`until nc -z db 5432; do sleep 2; done`). On évite ainsi que l'application plante au démarrage parce qu'un service n'est pas encore prêt.
- **Préparer des fichiers ou la configuration** : générer un fichier de configuration à partir de variables, télécharger du contenu (documents, certificats) dans un volume partagé, ou faire un `git clone` du site à servir, comme dans cet exercice avec la page d'accueil.
- Autres exemples : **appliquer des migrations de schéma** de base de données avant de lancer une nouvelle version, **corriger les permissions** d'un volume (`chown`) avant qu'une application non-root l'utilise.

---

## Partie 3 : Labels, sélecteurs et ReplicaSet

### Exercice 3.1 – Jouer avec les labels

#### Création des 4 Pods (impératif)

```bash
kubectl run pod-a --image=nginx:1.27 --labels="app=portal,env=dev,tier=frontend"
kubectl run pod-b --image=nginx:1.27 --labels="app=portal,env=prod,tier=frontend"
kubectl run pod-c --image=nginx:1.27 --labels="app=portal,env=prod,tier=backend"
kubectl run pod-d --image=nginx:1.27 --labels="app=monitoring,env=qa,tier=frontend"
```

![Création des 4 Pods avec leurs labels](captures/3.1-creation-pods.png)

#### Requêtes par sélecteur de labels

```bash
kubectl get pods -l app=portal,env=prod          # 1. Pods portal en prod
kubectl get pods -l 'env in (dev,qa)'            # 2. environnement dev OU qa
kubectl get pods -l 'tier notin (frontend)'      # 3. Pods qui ne sont pas des frontends
kubectl get pods -L app,env,tier                 # 4. une colonne par label
```

![Requêtes par labels](captures/3.1-requetes.png)

1. `app=portal,env=prod` → **pod-b, pod-c**. La virgule est un **ET** logique : les deux conditions doivent être vraies.
2. `env in (dev,qa)` → **pod-a, pod-d**. `in` exprime un **OU** sur les valeurs d'un même label.
3. `tier notin (frontend)` → **pod-c**, mais aussi **web, web-init et web-sidecar**, les Pods des parties 1 et 2 encore présents. `notin` sélectionne les Pods dont le label `tier` ne vaut pas `frontend`, **y compris ceux qui n'ont pas de label `tier` du tout**. Pour ne garder que les Pods qui ont un `tier` différent de `frontend`, il faut ajouter une condition d'existence : `-l 'tier,tier notin (frontend)'`. `tier!=frontend` se comporte de la même façon que `notin`.
4. `-L app,env,tier` n'est **pas un filtre** : tous les Pods sont listés, avec une colonne par label. Les colonnes sont vides pour les labels absents, comme `tier` pour `web-sidecar`.

#### Passer `pod-a` en `env=prod` en ligne de commande

```bash
kubectl label pod pod-a env=prod
kubectl label pod pod-a env=prod --overwrite
kubectl get pods -L app,env,tier
```

![Modification d'un label existant](captures/3.1-label-overwrite.png)

Sans option, `kubectl label` refuse de modifier un label qui existe déjà : `error: 'env' already has a value (dev), and --overwrite is false`. Avec `--overwrite`, `pod-a` passe en `env=prod`, sans redémarrage (`RESTARTS 0`). Il répondrait désormais aussi à la requête n°1 (`app=portal,env=prod`).

#### Suppression des 4 Pods en une seule commande

```bash
kubectl delete pods -l 'app in (portal,monitoring)'
kubectl get pods
```

![Suppression par sélecteur](captures/3.1-delete-selecteur.png)

Le sélecteur `app in (portal,monitoring)` cible exactement les 4 Pods de l'exercice, et ils sont supprimés en une commande. Les Pods `web`, `web-init` et `web-sidecar` (labels `run=web`, `app=web-init`, `app=web-sidecar`) ne correspondent pas et sont épargnés. Ils ont été supprimés ensuite séparément, avant l'exercice 3.2.

> Un sélecteur trop large dans un `delete` peut supprimer bien plus que prévu. Il est prudent de tester d'abord le sélecteur avec `kubectl get pods -l …` avant de lancer la suppression.

#### Questions

**Lesquelles de vos requêtes sont *equality-based* et lesquelles sont *set-based* ?**

| Requête | Sélecteur | Type |
|---|---|---|
| 1. portal en prod | `app=portal,env=prod` | **equality-based** (opérateurs `=`, `==`, `!=`) |
| 2. dev ou qa | `env in (dev,qa)` | **set-based** (`in`) |
| 3. pas frontend | `tier notin (frontend)` | **set-based** (`notin`) |
| 4. colonnes par label | `-L app,env,tier` | aucun : ce n'est pas un sélecteur, juste un affichage |

Les sélecteurs *equality-based* comparent un label à **une** valeur. Les *set-based* comparent un label à un **ensemble** de valeurs (`in`, `notin`) ou testent sa simple présence (`tier`) ou absence (`!tier`). Les deux types se combinent avec la virgule, qui est un ET. Il n'existe pas de OU entre deux labels différents.

La requête 3 aurait aussi pu s'écrire en *equality-based* (`tier!=frontend`), avec le même piège : les Pods sans label `tier` sont inclus.

**Pourquoi faut-il une option particulière pour modifier un label existant ?**

C'est une **sécurité**. Les labels ne sont pas décoratifs : les Services, ReplicaSets et Deployments s'en servent pour **sélectionner leurs Pods**. Modifier un label existant peut donc faire sortir un Pod d'un Service, qui ne lui enverra plus de trafic, ou du périmètre de son ReplicaSet, qui le remplacera par un nouveau Pod (cf. exercice 3.2). En exigeant `--overwrite`, kubectl évite d'écraser un label par erreur, par exemple une faute de frappe dans un script : on ne peut **ajouter** un label librement, mais pour **modifier** une valeur existante, il faut l'avoir explicitement voulu.

### Exercice 3.2 – ReplicaSet et self-healing

Fichier `tp2/03-rs-portal.yaml` :

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: portal-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: portal-rs
  template:
    metadata:
      labels:
        app: portal-rs
    spec:
      containers:
      - name: nginx
        image: nginx:1.27
        ports:
        - containerPort: 80
```

- `replicas: 3` : l'**état désiré**, soit 3 Pods.
- `selector.matchLabels` : le ReplicaSet considère comme siens **tous** les Pods qui portent `app: portal-rs`, quelle que soit la façon dont ils ont été créés.
- `template` : le modèle des Pods qu'il crée quand il en manque.

#### Création du ReplicaSet

```bash
kubectl apply -f tp2/03-rs-portal.yaml
kubectl get rs,pods -L app
```

![Création du ReplicaSet portal-rs](captures/3.2-creation-rs.png)

Juste après la création, le ReplicaSet affiche `DESIRED 3`, `CURRENT 3`, `READY 2` : les 3 Pods existent, mais l'un est encore en `ContainerCreating`. Quelques secondes plus tard, `READY` passe à 3. Les Pods sont nommés `portal-rs-<suffixe aléatoire>`. Les Pods `web`, `web-init` et `web-sidecar`, d'autres labels, ne sont pas concernés par le ReplicaSet.

#### Expérience 1 : supprimer un Pod du ReplicaSet

```bash
kubectl delete pod portal-rs-g99jz
kubectl get rs,pods -L app
```

![Suppression d'un Pod du ReplicaSet](captures/3.2-exp1-suppression.png)

`portal-rs-g99jz` a disparu, et un **nouveau Pod `portal-rs-vhsbd`** (âge `5s`) l'a remplacé aussitôt. Le ReplicaSet est resté à `3 / 3 / 3`.

#### Expérience 2 : créer manuellement un Pod portant le label `app: portal-rs`

```bash
kubectl run intrus --image=nginx:1.27 --labels="app=portal-rs"
kubectl get rs,pods -L app
```

![Création d'un Pod intrus avec le même label](captures/3.2-exp2-intrus.png)

`pod/intrus created`, mais le Pod n'apparaît **déjà plus** dans la liste quelques secondes après : il a été supprimé. Le ReplicaSet a toujours ses 3 Pods d'origine.

#### Expérience 3 : retirer le label `app` d'un Pod du ReplicaSet

```bash
kubectl label pod portal-rs-jbczc app-
kubectl get rs,pods -L app
```

![Retrait du label d'un Pod du ReplicaSet](captures/3.2-exp3-label.png)

`portal-rs-jbczc` n'a plus de label `app` (colonne vide), mais il **tourne toujours**. Un **nouveau Pod `portal-rs-gsp67`** (âge `5s`) a été créé. On a maintenant **4 Pods `portal-rs-…`**, dont seulement 3 portent `app=portal-rs`, et le ReplicaSet affiche toujours 3.

#### Ce qu'en dit le ReplicaSet

Événements du ReplicaSet après les 3 expériences :

```bash
kubectl describe rs portal-rs
```

![Description et événements du ReplicaSet](captures/3.2-describe-rs.png)

Propriétaire des Pods :

```
$ kubectl get pod portal-rs-jz9fm -o jsonpath='{.metadata.ownerReferences[0].kind}/{.metadata.ownerReferences[0].name}'
ReplicaSet/portal-rs
$ kubectl get pod portal-rs-jbczc -o jsonpath='{.metadata.ownerReferences}'
(vide)
```

Chaque expérience laisse une trace : création de `vhsbd` (expérience 1), **suppression de `intrus` par le `replicaset-controller`** (expérience 2), création de `gsp67` (expérience 3). Le Pod dont on a retiré le label n'a plus de propriétaire (`ownerReferences` vide).

#### Nettoyage

```bash
kubectl delete -f tp2/03-rs-portal.yaml
kubectl get pods -L app
```

![Suppression du ReplicaSet](captures/3.2-delete-rs.png)

La suppression du ReplicaSet entraîne celle de ses 3 Pods, qu'il possède (suppression en cascade). Seul **`portal-rs-jbczc` survit** : depuis l'expérience 3, il n'appartient plus au ReplicaSet. Il est supprimé à la main, avec les Pods restants des exercices précédents :

```bash
kubectl delete pod portal-rs-jbczc web web-sidecar web-init
kubectl get pods
```

![Namespace tp2 vide](captures/3.2-nettoyage.png)

Le namespace `tp2` ne contient plus aucun Pod. La commande a pris 30 secondes à cause de `web-sidecar`, dont le `sh` ignore le signal d'arrêt (cf. 2.1).

#### Questions

**Expliquez chaque comportement observé en vous appuyant sur la notion de boucle de contrôle (Controller Manager).**

Le `kube-controller-manager` exécute en continu des **boucles de contrôle** : chaque contrôleur **observe** l'état réel du cluster via l'API server, le **compare** à l'état désiré, puis **agit** pour réduire l'écart, et ainsi de suite. Pour un ReplicaSet, l'état désiré est « exactement `replicas` Pods qui correspondent au sélecteur `app=portal-rs` ». Le contrôleur ne retient pas « mes 3 Pods » : à chaque passage, il **recompte** les Pods qui correspondent au sélecteur.

| Expérience | État réel observé | Écart avec l'état désiré (3) | Action du contrôleur |
|---|---|---|---|
| 1. Suppression d'un Pod | 2 Pods `app=portal-rs` | il en manque 1 | **crée** un Pod à partir du template (`vhsbd`) |
| 2. Pod `intrus` avec le même label | 4 Pods `app=portal-rs` (l'intrus est sans propriétaire, le RS l'**adopte**) | 1 en trop | **supprime** un Pod. Il choisit en priorité un Pod pas encore prêt ou le plus récent : `intrus` (`Deleted pod: intrus`) |
| 3. Retrait du label d'un Pod | 2 Pods `app=portal-rs` (`jbczc` ne correspond plus, le RS le **libère**) | il en manque 1 | **crée** un Pod (`gsp67`) |

C'est le **self-healing** : on ne dit jamais au ReplicaSet « recrée ce Pod » ou « supprime l'intrus ». Il converge seul vers l'état désiré, quelle que soit la cause de l'écart (panne, suppression manuelle, erreur humaine).

**Que devient le Pod dont vous avez retiré le label ? En quoi est-ce utile pour analyser un Pod défaillant sans impacter la production ?**

Le Pod `portal-rs-jbczc` **continue de tourner** normalement, mais il devient **orphelin** : le ReplicaSet l'a libéré (plus d'`ownerReferences`). Plus aucun contrôleur ne le gère : il ne sera ni recréé s'il tombe, ni supprimé avec le ReplicaSet. Il faudra le supprimer à la main.

C'est une technique de **quarantaine** très utile en production. Quand un Pod se comporte mal :

- on retire (ou modifie) le label qui le rattache à son ReplicaSet **et** à son Service ;
- le ReplicaSet crée aussitôt un remplaçant sain : le **nombre de réplicas en service ne baisse pas** ;
- le Service cesse de lui envoyer du trafic, puisqu'il ne correspond plus à son sélecteur : **les utilisateurs ne sont plus impactés** ;
- le Pod défaillant reste vivant, avec ses processus, sa mémoire, ses fichiers et ses logs : on peut l'analyser à loisir (`kubectl exec`, `logs`, `describe`), ce qu'un simple `delete` aurait rendu impossible.

**Pourquoi ne crée-t-on presque jamais de ReplicaSet directement ?**

Parce que le **Deployment** fait la même chose et plus encore. Un ReplicaSet sait seulement maintenir un **nombre** de Pods identiques. Si on modifie son template (nouvelle version d'image), il ne touche pas aux Pods existants : seuls les Pods recréés plus tard utiliseraient la nouvelle version. Il faudrait les supprimer à la main, avec une coupure de service.

Le Deployment **pilote des ReplicaSets** à notre place. À chaque changement de template, il crée un nouveau ReplicaSet et fait basculer progressivement les Pods de l'ancien vers le nouveau (**rolling update**, sans interruption). Il garde aussi les anciens ReplicaSets pour permettre un **rollback**, et conserve un historique des versions. On décrit donc l'application dans un Deployment, et on laisse Kubernetes gérer les ReplicaSets, comme on l'a vu au TP1 (`nginx-deployment-8648945fd5`).

---

## Partie 4 : Deployments, Rolling Update et Rollback

### Exercice 4.1 – Deployment de l'API

Fichier `tp2/04-deploy-api.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  labels:
    app: api
    tier: backend
spec:
  replicas: 4
  selector:
    matchLabels:
      app: api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: api
        tier: backend
    spec:
      containers:
      - name: whoami
        image: traefik/whoami:v1.10
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 50m
            memory: 32Mi
          limits:
            cpu: 100m
            memory: 64Mi
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 2
          periodSeconds: 5
```

- `resources.requests` : ressources **réservées** pour le conteneur. Le scheduler ne place le Pod que sur un nœud qui dispose encore de 50 millicores (0,05 CPU) et de 32 Mio de mémoire non réservés.
- `resources.limits` : **plafond** imposé par le noyau (cgroups). Au-delà de 100m, le CPU est bridé. Au-delà de 64 Mio de mémoire, le conteneur est tué (`OOMKilled`).
- `readinessProbe` : toutes les 5 secondes, le kubelet appelle `GET /` sur le port 80. Tant que le conteneur ne répond pas, le Pod n'est pas `Ready` et ne reçoit pas de trafic des Services.
- `strategy` : mise à jour progressive (`RollingUpdate`) avec `maxSurge: 1` et `maxUnavailable: 0`, voir les questions.

> **Erreurs rencontrées à la première application.** Le premier essai a été refusé (`strict decoding error: unknown field …`) à cause de trois types d'erreurs : la **casse** des champs (`matchlabels` et `rollingupdate` au lieu de `matchLabels` et `rollingUpdate` : Kubernetes est sensible à la casse et utilise le camelCase), l'**indentation** des champs du conteneur (`image`, `ports`… alignés sur le tiret de la liste `containers` au lieu de `name`, ce qui les rattachait à la spec du Pod), et l'**orthographe** (`ressources` au lieu de `resources`). Le second essai a révélé une dernière erreur sur une **valeur** : `type: rollingUpdate` au lieu de `RollingUpdate` (`supported values: "Recreate", "RollingUpdate"`).

#### Hiérarchie Deployment → ReplicaSet → Pods

```bash
kubectl apply -f tp2/04-deploy-api.yaml
kubectl get all
```

![Deployment api, son ReplicaSet et ses Pods](captures/4.1-hierarchie.png)

| Niveau | Nom | État |
|---|---|---|
| Deployment | `api` | `4/4` prêts, à jour, disponibles |
| ReplicaSet | `api-f577dbf86` | 4 désirés / 4 présents / 4 prêts |
| Pods | `api-f577dbf86-bbxjz`, `-bgkhf`, `-cx879`, `-xvct2` | `1/1 Running` |

Les noms s'emboîtent : le Deployment `api` crée un ReplicaSet `api-<hash>`, où `f577dbf86` est un hash calculé à partir du **template** des Pods. Ce ReplicaSet crée à son tour les Pods `api-<hash>-<suffixe aléatoire>`. Si le template change (nouvelle image en 4.2), le hash change aussi, et un nouveau ReplicaSet est créé.

#### Répartition sur les nœuds

```bash
kubectl get all -o wide
```

![Pods de l'API et leurs nœuds](captures/4.1-repartition.png)

Le scheduler a réparti les 4 Pods **équitablement** : 2 sur `tp2` (IP `10.244.0.x`) et 2 sur `tp2-m02` (IP `10.244.1.x`). Le sélecteur du ReplicaSet contient aussi le label `pod-template-hash=f577dbf86`, ajouté automatiquement par le Deployment pour distinguer les Pods de ce ReplicaSet de ceux des futures versions.

#### Stratégie de mise à jour

```bash
kubectl describe deployment.apps/api
```

![Description du Deployment api](captures/4.1-describe.png)

On y retrouve tous les réglages du manifest : `StrategyType: RollingUpdate`, `RollingUpdateStrategy: 0 max unavailable, 1 max surge`, les limits et requests, et la sonde `Readiness: http-get http://:80/ delay=2s timeout=1s period=5s`. Kubernetes a complété la sonde avec ses valeurs par défaut : `timeout=1s`, `successThreshold=1`, `failureThreshold=3`. L'annotation `deployment.kubernetes.io/revision: 1` indique qu'il s'agit de la **première révision**.

Pour garder un historique lisible, la révision initiale est annotée avec sa cause :

```bash
kubectl annotate deployment api kubernetes.io/change-cause="Création : whoami v1.10"
```

```
deployment.apps/api annotated
```

#### Questions

**Que signifient `maxSurge: 1` et `maxUnavailable: 0` concrètement pour 4 replicas ?**

Ces deux paramètres encadrent le nombre de Pods **pendant une mise à jour** :

- `maxSurge: 1` : au plus **1 Pod en plus** du nombre voulu, soit **5 Pods maximum** en même temps (4 + 1) ;
- `maxUnavailable: 0` : **aucun** Pod ne peut manquer, il y a toujours **au moins 4 Pods prêts**.

Concrètement, le Deployment ne peut pas commencer par supprimer un ancien Pod, puisque ce serait passer à 3. Il doit d'abord créer **un** nouveau Pod (5 au total), attendre qu'il soit **Ready** (readinessProbe OK), puis seulement supprimer **un** ancien, et recommencer 4 fois. La mise à jour est plus lente, mais la capacité de service ne baisse **jamais**. En contrepartie, le cluster doit avoir de quoi héberger un Pod supplémentaire pendant l'opération.

**Pourquoi est-il dangereux, pour les autres applications du nœud, de ne pas définir de limits ?**

Sans `limits`, un conteneur peut consommer **toutes les ressources libres du nœud**, qui sont partagées entre tous les Pods qui y tournent :

- **mémoire** : une fuite mémoire ou un pic de charge peut épuiser la RAM du nœud. Le noyau déclenche alors l'OOM killer, et le kubelet évince des Pods, y compris ceux d'**autres applications** qui n'y sont pour rien ;
- **CPU** : une boucle infinie ou un calcul lourd monopolise les cœurs, et les autres applications du nœud ralentissent (effet *noisy neighbour*) ;
- le scheduler s'appuie sur les `requests` pour placer les Pods. Un Pod sans limits peut consommer bien plus que ce qui lui a été réservé, ce qui fausse l'équilibre prévu sur le nœud.

Les limits **isolent** chaque application : en cas de problème, seul le conteneur fautif est bridé (CPU) ou redémarré (mémoire), et les voisins sont protégés. C'est le principe du *blast radius* minimal.

### Exercice 4.2 – Rolling update

L'image est modifiée dans le manifest (`traefik/whoami:v1.10` → `traefik/whoami:v1.11`), qui reste la source de vérité, puis réappliquée. Un second terminal observe les Pods en temps réel.

```bash
# Terminal 2
kubectl get pods -l app=api -w

# Terminal 1
kubectl apply -f tp2/04-deploy-api.yaml
kubectl annotate deployment api kubernetes.io/change-cause="Mise à jour : whoami v1.11" --overwrite
kubectl rollout status deployment api
kubectl get rs -l app=api -o wide
kubectl rollout history deployment api
```

> L'équivalent impératif serait `kubectl set image deployment/api whoami=traefik/whoami:v1.11`. Il n'a pas été utilisé, pour respecter l'approche déclarative : le fichier reflète toujours ce qui tourne.

**Terminal 2, pendant la mise à jour :**

![Observation en temps réel du rolling update](captures/4.2-watch-rolling-update.png)

**Terminal 1, résultat :**

![Statut, ReplicaSets et historique après la mise à jour](captures/4.2-rs-history.png)

- `rollout status` : `deployment "api" successfully rolled out`.
- Deux ReplicaSets : le nouveau, `api-5bbc8bd6c5` (image v1.11), porte les 4 Pods, et l'ancien, `api-f577dbf86` (image v1.10), est conservé avec **0 réplica**.
- L'historique compte deux révisions, chacune avec sa cause, grâce à l'annotation `kubernetes.io/change-cause`.

> Les anciens Pods passent par `Terminating` puis `Error` avant de disparaître. Ce n'est pas un incident de la mise à jour : à la réception du signal d'arrêt (`SIGTERM`), le processus `whoami` se termine avec un code de sortie non nul, que Kubernetes affiche comme `Error`. Les Pods sont bien supprimés juste après.

#### Questions

**Combien de ReplicaSets existent après la mise à jour ? Pourquoi l'ancien est-il conservé ?**

**Deux** : `api-5bbc8bd6c5` (v1.11, 4 réplicas) et `api-f577dbf86` (v1.10, 0 réplica). Changer l'image modifie le template des Pods, donc son hash (`pod-template-hash`). Le Deployment crée alors un **nouveau** ReplicaSet au lieu de modifier l'ancien.

L'ancien est conservé, mis à 0, pour permettre le **rollback** : il contient le template exact de la révision 1. Revenir en arrière consiste simplement à le remettre à l'échelle (0 → 4) et à ramener le nouveau à 0, sans rien reconstruire. Chaque ancien ReplicaSet correspond à une ligne de `rollout history`. Le nombre de révisions conservées est réglé par `spec.revisionHistoryLimit` (10 par défaut).

**Décrivez l'ordre dans lequel les Pods ont été créés et supprimés.**

La mise à jour s'est faite **Pod par Pod**, en 4 cycles identiques, conformément à `maxSurge: 1` et `maxUnavailable: 0` :

1. un **nouveau** Pod v1.11 est créé (`Pending` → `ContainerCreating` → `Running` en `0/1`), et l'on compte alors **5 Pods** ;
2. on attend qu'il soit **prêt** : il passe à `1/1` une fois la readinessProbe réussie, environ 7 à 13 secondes après sa création ;
3. seulement **ensuite**, **un** ancien Pod v1.10 passe en `Terminating`, et l'on revient à 4 Pods ;
4. le cycle recommence avec le Pod suivant.

| Cycle | Nouveau Pod (v1.11) créé et prêt | Puis ancien Pod (v1.10) supprimé |
|---|---|---|
| 1 | `rz67m` | `bbxjz` |
| 2 | `2dsw2` | `bgkhf` |
| 3 | `j6k5h` | `cx879` |
| 4 | `5w76p` | `xvct2` |

À aucun moment il n'y a eu moins de 4 Pods prêts : la capacité de service est restée intacte pendant toute la mise à jour.

### Exercice 4.3 – Mise à jour ratée et rollback

L'image est passée à `traefik/whoami:v9.99`, une version qui n'existe pas, dans le manifest, puis le fichier est réappliqué :

```bash
# Terminal 2
kubectl get pods -l app=api -w

# Terminal 1
kubectl apply -f tp2/04-deploy-api.yaml
kubectl annotate deployment api kubernetes.io/change-cause="Mise à jour : whoami v9.99 (image inexistante)" --overwrite
kubectl rollout status deployment api        # bloqué → Ctrl+C
kubectl get deploy,rs,pods -l app=api
```

#### 1. État des Pods et identification de l'erreur

![Terminal 2 : le nouveau Pod ne démarre jamais](captures/4.3-watch-echec.png)

![Terminal 1 : rollout bloqué, état du Deployment et des ReplicaSets](captures/4.3-echec.png)

Le nouveau Pod `api-6d97ddb659-52stm` passe par `Pending` puis `ContainerCreating`, et **alterne ensuite indéfiniment** entre `ErrImagePull` et `ImagePullBackOff`, avec des tentatives de plus en plus espacées (2 s, 27 s, 50 s, 103 s, 3 min, 5 min 46 s…). `rollout status` reste bloqué sur `1 out of 4 new replicas have been updated...`.

Événements du Pod en erreur :

```bash
kubectl get events --field-selector involvedObject.name=api-6d97ddb659-52stm
```

```
TYPE      REASON      COUNT   MESSAGE
Normal    Scheduled   1       Successfully assigned tp2/api-6d97ddb659-52stm to tp2-m02
Normal    Pulling     5       Pulling image "traefik/whoami:v9.99"
Warning   Failed      5       Failed to pull image "traefik/whoami:v9.99": rpc error: code = NotFound desc = failed to pull and unpack image "docker.io/traefik/whoami:v9.99": failed to resolve reference "docker.io/traefik/whoami:v9.99": docker.io/traefik/whoami:v9.99: not found
Warning   Failed      5       Error: ErrImagePull
Normal    BackOff     21      Back-off pulling image "traefik/whoami:v9.99"
Warning   Failed      20      Error: ImagePullBackOff
```

L'erreur est explicite : **`docker.io/traefik/whoami:v9.99: not found`**. Le tag n'existe pas sur le registre Docker Hub. Le kubelet réessaie régulièrement (`ErrImagePull`) en espaçant les tentatives (`ImagePullBackOff`).

#### 2. L'application est-elle toujours disponible ?

**Oui**, l'application est restée disponible pendant toute la durée de l'incident :

- le Deployment affiche **`READY 4/4`** et `AVAILABLE 4` ;
- l'ancien ReplicaSet `api-5bbc8bd6c5` (v1.11) a **toujours ses 4 Pods `Running`** ;
- le nouveau ReplicaSet `api-6d97ddb659` (v9.99) n'a qu'**un seul** Pod, à `READY 0`.

C'est la stratégie qui protège la production. Avec `maxSurge: 1`, le Deployment a créé **un** Pod en plus (le 5e). Avec `maxUnavailable: 0`, il n'a le droit de supprimer un ancien Pod que lorsque ce nouveau Pod est **Ready**. Comme il ne l'est jamais, le rolling update est **bloqué à la première étape**, sans qu'aucun Pod sain n'ait été supprimé.

#### 3. Historique et 4. Retour à la révision précédente

```bash
kubectl rollout history deployment api
kubectl rollout undo deployment api
kubectl rollout status deployment api
kubectl get deploy,rs,pods -l app=api -o wide
kubectl rollout history deployment api
```

![Historique, rollback et état après le retour arrière](captures/4.3-rollback.png)

- **Avant le rollback** : 3 révisions, 1 (v1.10), 2 (v1.11) et 3 (v9.99).
- `rollout undo` revient à la révision précédente, la 2 (v1.11). Le rollout se termine aussitôt (`successfully rolled out`), et le Pod en erreur est supprimé (terminal de droite : `Terminating`).
- **Après le rollback** : le Deployment tourne en `traefik/whoami:v1.11`, avec les **mêmes 4 Pods** qu'avant l'incident (`2dsw2`, `5w76p`, `j6k5h`, `rz67m`). Aucun n'avait été touché, donc aucun n'a été recréé. Le ReplicaSet v9.99 est ramené à 0.
- Dans l'historique, la **révision 2 a disparu** et réapparaît sous le numéro **4**. Un rollback ne « remonte » pas dans le temps : il crée une **nouvelle révision** à partir du template de l'ancienne. Le ReplicaSet `api-5bbc8bd6c5` est réutilisé, puisque le template est identique.

> **Attention à la source de vérité.** `rollout undo` affiche un avertissement : il ne met pas à jour l'annotation `last-applied-configuration`, et **le fichier YAML contient toujours `v9.99`**. Si quelqu'un réappliquait le fichier tel quel, la mise à jour ratée repartirait. Il faut donc remettre le manifest en cohérence (`v1.11`) après un rollback, ou mieux, faire le retour arrière en corrigeant le fichier (via Git) puis en l'appliquant.

#### Remise en cohérence du manifest

L'image est remise à `traefik/whoami:v1.11` dans `tp2/04-deploy-api.yaml`, puis le fichier est réappliqué :

```bash
kubectl apply -f tp2/04-deploy-api.yaml
kubectl rollout history deployment api
```

![Réapplication du manifest corrigé](captures/4.3-coherence.png)

`apply` répond `configured` et non `unchanged`. C'est l'effet de l'avertissement de `rollout undo` : l'annotation `last-applied-configuration` mémorisait encore `v9.99`, et `apply` l'a mise à jour. En revanche, **aucune nouvelle révision** n'apparaît dans l'historique (1, 3, 4) : le template des Pods n'a pas changé, donc aucun Pod n'a été recréé. Le fichier, l'annotation et le cluster sont de nouveau alignés.

#### Questions

**Pourquoi `maxUnavailable: 0` a-t-il protégé la production ici ?**

Parce qu'il **interdit de supprimer un Pod sain** tant que son remplaçant n'est pas prêt. Le Deployment a commencé par ajouter un Pod v9.99 (`maxSurge: 1`). Ce Pod n'est jamais devenu Ready : l'image est introuvable et la readinessProbe ne peut pas réussir. Le contrôleur n'a donc jamais eu le droit de passer à l'étape suivante, à savoir supprimer un Pod v1.11. Les 4 Pods en service sont restés intacts, et l'incident s'est limité à un Pod en erreur **à côté** de la production, sans impact pour les utilisateurs. On a ensuite pu faire le rollback tranquillement.

Avec `maxUnavailable: 1`, au contraire, le Deployment aurait pu supprimer un ancien Pod dès le début, et la capacité serait tombée à 3 Pods pendant toute la durée de l'incident.

**Quelle aurait été la conséquence avec la stratégie `Recreate` ? Dans quel cas réel `Recreate` reste-t-elle pertinente ?**

Avec `Recreate`, Kubernetes **supprime d'abord tous les anciens Pods**, puis crée les nouveaux. Ici, les 4 Pods v1.11 auraient été arrêtés, et les 4 nouveaux Pods v9.99 seraient restés bloqués en `ImagePullBackOff`. Résultat : **0 Pod disponible, panne totale de l'API** jusqu'à ce que quelqu'un s'en aperçoive et fasse le rollback. Le rollback lui-même aurait repris par une coupure, puisque `Recreate` supprime tout avant de recréer.

`Recreate` reste pertinente quand **deux versions ne peuvent pas tourner en même temps** :

- une application qui modifie le **schéma de sa base de données** au démarrage, de façon incompatible avec l'ancienne version ;
- une application qui monte un **volume en `ReadWriteOnce`**, utilisable par un seul Pod à la fois : le nouveau Pod ne pourrait pas démarrer tant que l'ancien tient le volume ;
- un logiciel qui ne supporte qu'**une seule instance** (licence, verrou, *leader* unique) ;
- un environnement de dev ou de test où une courte coupure ne gêne personne et où l'on veut éviter de mélanger les versions.

### Exercice 4.4 – Recreate vs RollingUpdate

Le manifest de l'API est dupliqué dans `tp2/04-deploy-api-recreate.yaml`, avec ces modifications : le nom devient `api-recreate`, le sélecteur et les labels des Pods deviennent `app: api-recreate` (pour ne pas partager les Pods de `api`), la stratégie passe à `Recreate`, sans le bloc `rollingUpdate` qui n'a pas de sens avec elle, et l'image redescend à v1.10 pour pouvoir faire ensuite une mise à jour.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-recreate
  labels:
    app: api
    tier: backend
spec:
  replicas: 4
  selector:
    matchLabels:
      app: api-recreate
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: api-recreate
        tier: backend
    spec:
      containers:
      - name: whoami
        image: traefik/whoami:v1.10   # puis v1.11 pour la mise à jour
        # ports, resources et readinessProbe identiques à l'exercice 4.1
```

> Le label `app: api` du Deployment lui-même (`metadata.labels`) n'a pas été modifié. C'est sans conséquence sur le fonctionnement, puisque ce sont les labels des **Pods** qui comptent pour les sélecteurs, mais `kubectl get deploy -l app=api` listerait aussi `api-recreate`. Il aurait été plus propre de le renommer également.

#### Création

```bash
cp tp2/04-deploy-api.yaml tp2/04-deploy-api-recreate.yaml
kubectl apply -f tp2/04-deploy-api-recreate.yaml
kubectl rollout status deployment api-recreate
kubectl get pods -l app=api-recreate
```

![Création du Deployment api-recreate](captures/4.4-creation.png)

#### Mise à jour v1.10 → v1.11 avec la stratégie Recreate

```bash
# Terminal 2
kubectl get pods -l app=api-recreate -w
# Terminal 1 (après modification de l'image dans le fichier)
kubectl apply -f tp2/04-deploy-api-recreate.yaml
kubectl rollout status deployment api-recreate
```

![Mise à jour avec Recreate : terminal 1 à gauche, terminal 2 à droite](captures/4.4-recreate-watch.png)

Le comportement est très différent de l'exercice 4.2 :

1. **Les 4 anciens Pods** (`64d65688cb-…`) passent **tous en même temps** en `Terminating`, puis en `Error` (arrêt de `whoami`, comme en 4.2).
2. Pendant ce temps, **aucun nouveau Pod** n'est créé. Le Deployment attend que les anciens aient complètement disparu.
3. Ensuite seulement, **les 4 nouveaux Pods** (`6465678b7c-…`) sont créés **ensemble** (`Pending` → `ContainerCreating` → `Running`).
4. `rollout status` remonte de `0 of 4` à `4 of 4` : pendant un court instant, **aucun Pod n'était disponible**.

#### Comparaison avec l'exercice 4.2

| | RollingUpdate (4.2) | Recreate (4.4) |
|---|---|---|
| Ordre | 1 nouveau créé → prêt → 1 ancien supprimé, × 4 | tous les anciens supprimés → tous les nouveaux créés |
| Pods prêts pendant la mise à jour | toujours ≥ 4 (`maxUnavailable: 0`) | **0** entre la fin des anciens et le démarrage des nouveaux |
| Pods au maximum | 5 (`maxSurge: 1`) | 4 |
| Deux versions en même temps | oui, brièvement (v1.10 et v1.11 servent ensemble) | **jamais** |
| Interruption de service | aucune | **oui**, courte ici (quelques secondes), mais totale |
| En cas d'image cassée (4.3) | incident contenu, la production continue | **panne totale** |
| Durée | plus longue (4 cycles successifs) | plus courte (une seule vague) |

`RollingUpdate` est donc le bon choix par défaut pour un service qui doit rester disponible. `Recreate` est réservé aux cas où deux versions ne doivent jamais coexister (voir la question de l'exercice 4.3).

Nettoyage :

```bash
kubectl delete -f tp2/04-deploy-api-recreate.yaml
```

---

## Partie 5 : Services et réseau

### Exercice 5.1 – Service ClusterIP et load balancing

Fichier `tp2/05-svc-api.yaml` :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api
  labels:
    app: api
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

- `type: ClusterIP` : IP virtuelle joignable **uniquement depuis l'intérieur du cluster**, ce qui convient pour une API interne.
- `selector: app: api` : le Service envoie le trafic aux Pods du Deployment `api`.
- `port` : port du Service. `targetPort` : port du conteneur `whoami`.

#### 1. Endpoints du Service et IP des Pods

```bash
kubectl apply -f tp2/05-svc-api.yaml
kubectl get svc api
kubectl get endpointslices -l kubernetes.io/service-name=api
kubectl get pods -l app=api -o wide
```

![Service api, ses endpoints et les Pods](captures/5.1-svc-endpoints.png)

Le Service a reçu l'IP virtuelle **`10.104.190.217`**, prise dans la plage des Services (`10.96.0.0/12`), distincte de celle des Pods (`10.244.0.0/16`). Son EndpointSlice `api-q748c` contient **exactement les IP des 4 Pods** : `10.244.0.5`, `10.244.0.6`, `10.244.1.5` et `10.244.1.4` (le `+ 1 more`). Kubernetes tient cette liste à jour automatiquement à partir du sélecteur.

> Depuis Kubernetes 1.33, l'ancienne ressource `Endpoints` est dépréciée au profit des **EndpointSlices**, qui découpent la liste en tranches pour mieux tenir la charge sur les gros Services. `kubectl get endpoints api` fonctionne encore, avec un avertissement.

#### 2. Appels depuis un Pod de test

Un Pod `busybox` est lancé en impératif, comme le demande le sujet. Il est conservé pour les exercices 5.2 et 5.3, d'où le `sleep` au lieu de `--rm` :

```bash
kubectl run test --image=busybox:1.36 --restart=Never -- sleep 3600
kubectl exec -it test -- sh
/ # for i in 1 2 3 4 5 6 7 8 9 10; do wget -qO- http://api | grep -E "Hostname|IP: 10"; echo "---"; done
```

![10 appels au Service api depuis le Pod de test](captures/5.1-load-balancing.png)

`whoami` renvoie le nom (`Hostname`) et l'IP du Pod qui a traité la requête. Sur 10 appels au **même nom** `api`, 6 réplicas étant actifs à ce moment :

| Pod | IP | Nœud | Réponses |
|---|---|---|---|
| `rz67m` | 10.244.1.4 | tp2-m02 | 3 |
| `xc8j7` | 10.244.1.11 | tp2-m02 | 3 |
| `gfbcg` | 10.244.0.11 | tp2 | 2 |
| `j6k5h` | 10.244.1.5 | tp2-m02 | 1 |
| `2dsw2` | 10.244.0.5 | tp2 | 1 |
| `5w76p` | 10.244.0.6 | tp2 | 0 |

Les requêtes sont réparties entre **5 Pods différents, sur les deux nœuds**. La répartition est **aléatoire**, pas en tourniquet : le même Pod peut répondre deux fois de suite (`xc8j7`), et un autre ne pas répondre du tout sur un échantillon aussi petit (`5w76p`). Sur un grand nombre de requêtes, chaque Pod en reçoit en moyenne 1/6.

#### 3. Passage à 6 réplicas et évolution des endpoints

`replicas` passe de 4 à 6 dans `tp2/04-deploy-api.yaml`, qui est réappliqué pendant qu'un second terminal surveille l'EndpointSlice :

```bash
# Terminal 2
kubectl get endpointslices -l kubernetes.io/service-name=api -w
# Terminal 1
kubectl apply -f tp2/04-deploy-api.yaml
kubectl get pods -l app=api -o wide
```

![Passage à 6 réplicas : Pods à gauche, EndpointSlice à droite](captures/5.1-scale-6.png)

- Deux nouveaux Pods sont créés : `gfbcg` (`10.244.0.11`, sur `tp2`) et `xc8j7` (`10.244.1.11`, sur `tp2-m02`). Juste après leur création, ils sont `Running` mais encore **`0/1`** : la readinessProbe n'a pas encore réussi.
- L'EndpointSlice passe de **4** adresses (`+ 1 more`) à **5** (`+ 2 more`), puis à **6** (`+ 3 more`), **au fur et à mesure que chaque nouveau Pod devient Ready**.

Un Pod n'est ajouté aux endpoints que lorsqu'il est prêt à répondre : c'est le rôle de la **readinessProbe**. Le Service n'envoie jamais de requêtes à un Pod qui démarre encore.

#### Questions

**Le load balancing est-il effectif ? Quel composant le met en place sur chaque nœud ?**

**Oui** : 10 appels au même nom `api` ont été traités par 5 Pods différents, répartis sur les deux nœuds.

C'est **kube-proxy**, présent sur chaque nœud grâce à un DaemonSet (cf. 0.1), qui le met en place. Il surveille les Services et leurs EndpointSlices via l'API server et traduit chaque Service en **règles noyau** sur son nœud. Ici, le mode est `iptables` (vérifié dans la configuration de kube-proxy, `mode: iptables`). Quand un paquet part vers `10.104.190.217:80`, ces règles choisissent **aléatoirement** un des Pods et réécrivent la destination vers son IP. Il n'y a pas de « répartiteur » central par lequel passerait le trafic : la répartition se fait localement, dans le noyau du nœud d'où part la requête (ici celui du Pod `test`). Le détail des règles est étudié à l'exercice 5.3.

**Pourquoi l'IP du Service ne change-t-elle pas alors que celles des Pods changent ?**

Parce que ce sont deux objets de nature différente :

- l'IP d'un **Pod** est attribuée à sa création, dans le podCIDR de son nœud, et disparaît avec lui. Un Pod recréé (rolling update, rollback, panne, scaling) a une **nouvelle** IP, comme on l'a vu en 4.2 et 4.3 ;
- l'IP d'un **Service** (ClusterIP) est attribuée **une seule fois**, à la création du Service, et reste la même **pendant toute sa vie**. C'est une IP **virtuelle**, portée par aucun Pod ni aucune interface : elle n'existe que dans les règles de kube-proxy (voir 5.3).

Le Service découple ainsi l'**adresse stable** (ClusterIP et nom DNS `api`) de la **liste changeante** des Pods derrière lui (les EndpointSlices, mises à jour automatiquement). Les clients s'adressent toujours au Service et n'ont jamais à connaître ni à suivre les IP des Pods.

### Exercice 5.2 – Résolution DNS dans le cluster

Depuis le Pod de test :

```bash
kubectl exec -it test -- sh
/ # cat /etc/resolv.conf
/ # nslookup api
/ # nslookup api.tp2.svc.cluster.local
```

![Configuration DNS du Pod et résolutions](captures/5.2-resolv-nslookup.png)

#### 1. Configuration du résolveur

```
search tp2.svc.cluster.local svc.cluster.local cluster.local dns.podman
nameserver 10.96.0.10
options ndots:5
```

- `nameserver 10.96.0.10` : toutes les requêtes DNS du Pod partent vers cette adresse ;
- `search` : la liste des **domaines de recherche**, ajoutés automatiquement aux noms courts. Le premier, `tp2.svc.cluster.local`, contient le **namespace du Pod** (`tp2`). Le dernier, `dns.podman`, est hérité de la configuration DNS du nœud, qui est un conteneur Podman ;
- `ndots:5` : un nom qui contient **moins de 5 points** est d'abord essayé avec chaque domaine de recherche, avant d'être essayé tel quel.

#### 2. Résolution du nom court et du FQDN

- `nslookup api` : busybox essaie les domaines de recherche, d'où des `NXDOMAIN` pour `api.svc.cluster.local`, `api.cluster.local` et `api.dns.podman`, qui n'existent pas. La bonne réponse est **`api.tp2.svc.cluster.local` → `10.104.190.217`**.
- `nslookup api.tp2.svc.cluster.local` : le FQDN est résolu directement vers la même adresse, **la ClusterIP du Service `api`** (cf. 5.1).

#### 3. Le serveur DNS du cluster

```bash
kubectl get svc -n kube-system -o wide
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
```

![Service kube-dns et Pod CoreDNS](captures/5.2-kube-dns.png)

L'IP `10.96.0.10` du `nameserver` est la **ClusterIP du Service `kube-dns`** du namespace `kube-system` (ports 53/UDP et 53/TCP pour le DNS, 9153/TCP pour les métriques). Son sélecteur `k8s-app=kube-dns` désigne **le Pod `coredns-559f6c778d-wf79j`** (`10.244.0.2`, sur `tp2`). Le DNS du cluster est donc lui-même une application Kubernetes, exposée par un Service comme notre API.

> Le message `command terminated with exit code 130` à la sortie du shell est sans conséquence : il reprend le code de la dernière commande du shell, interrompue par `Ctrl+C` (130 = 128 + signal 2).

#### Questions

**Quel est le FQDN complet du Service `api` ?**

**`api.tp2.svc.cluster.local`**, de la forme `<service>.<namespace>.svc.<domaine du cluster>` :

| Partie | Signification |
|---|---|
| `api` | nom du Service |
| `tp2` | namespace du Service |
| `svc` | type d'enregistrement : un Service |
| `cluster.local` | domaine du cluster (valeur par défaut) |

**À quoi servent les domaines de recherche configurés dans le Pod ? Expliquez pourquoi le nom court `api` suffit.**

Ils permettent d'utiliser des **noms courts**. Quand on demande `api`, qui a moins de 5 points (`ndots:5`), le résolveur ajoute successivement chaque domaine de la liste `search` et interroge CoreDNS :

1. `api.tp2.svc.cluster.local` → **trouvé** (c'est ce que montre le `Name:` de la réponse) ;
2. les suivants (`api.svc.cluster.local`, `api.cluster.local`, `api.dns.podman`) n'existent pas (`NXDOMAIN`). busybox les interroge aussi, ce qui explique les messages d'erreur, mais un résolveur classique s'arrête à la première réponse.

Le nom court `api` suffit parce que **le premier domaine de recherche est celui du namespace du Pod** (`tp2.svc.cluster.local`) : depuis un Pod, tout Service **du même namespace** est joignable par son seul nom. Pour un Service d'un **autre** namespace, il faut au minimum `<service>.<namespace>`, qui sera complété par `svc.cluster.local` (voir partie 6).

**Que se passe-t-il pour la résolution si le Pod DNS du cluster tombe ?**

Ici, CoreDNS ne tourne qu'en **un seul exemplaire** : c'est un point de défaillance unique. S'il tombe :

- **plus aucune résolution de nom** n'est possible dans le cluster. Les requêtes vers `10.96.0.10` n'ont plus de destination, puisque le Service `kube-dns` n'a plus d'endpoint. `wget http://api` échouerait avec une erreur de résolution, alors que l'API fonctionne parfaitement ;
- les communications **par IP** continuent de fonctionner (`wget http://10.104.190.217` passerait), ainsi que les connexions déjà établies ;
- les Pods qui démarrent ou qui ouvrent de nouvelles connexions par nom échouent. Concrètement, la plupart des applications tombent en panne, puisqu'elles s'appellent toutes par leur nom ;
- CoreDNS étant géré par un Deployment, son Pod serait **recréé automatiquement** par la boucle de contrôle. La coupure durerait le temps de son redémarrage.

C'est pourquoi, en production, CoreDNS tourne avec **au moins 2 réplicas répartis sur des nœuds différents**, et on y ajoute souvent un cache DNS local sur chaque nœud (*NodeLocal DNSCache*).

### Exercice 5.3 – Sous le capot : kube-proxy et iptables

#### 1. Ping vers l'IP du Service et vers l'IP d'un Pod

```bash
kubectl exec -it test -- sh
/ # ping -c 3 10.104.190.217
/ # ping -c 3 10.244.0.5
/ # wget -qO- http://10.104.190.217 | head -3
```

![Ping vers le Service et vers un Pod](captures/5.3-ping.png)

- `ping` vers l'IP du **Service** (`10.104.190.217`) : **100 % de perte**.
- `ping` vers l'IP d'un **Pod** (`10.244.0.5`) : réponses normales. Le `ttl=62` (64 − 2) montre que le paquet a traversé deux sauts : le Pod `test` tourne sur `tp2-m02` (`10.244.1.12`) et le Pod cible sur `tp2`.
- `wget` vers la **même IP de Service** fonctionne : le Pod `rz67m` répond.

#### 2. Règles NAT créées pour le Service `api`

Sur ces nœuds, la commande `iptables` utilise par défaut l'ancien backend (*legacy*), qui est vide. kube-proxy écrit ses règles via **nftables**, d'où l'usage de `iptables-nft`.

```bash
minikube ssh -p tp2 -- "sudo iptables-nft -t nat -L KUBE-SERVICES -n | grep tp2/api"
minikube ssh -p tp2 -- "sudo iptables-nft -t nat -L KUBE-SVC-D5QV63ZAFKLNXJIC -n"
```

![Chaîne KUBE-SVC du Service api, avec 6 réplicas](captures/5.3-kube-svc.png)

```bash
minikube ssh -p tp2 -- "sudo iptables-nft -t nat -L KUBE-SEP-I3Y7IFPNWBLXPBNP -n"
```

![Chaîne KUBE-SEP d'un Pod](captures/5.3-kube-sep.png)

#### 3. Les chaînes créées par kube-proxy

Le trafic vers `10.104.190.217:80` traverse trois niveaux de chaînes dans la table `nat` :

```
KUBE-SERVICES                       (toutes les ClusterIP du cluster)
  └─ dst 10.104.190.217, tcp dpt:80 → KUBE-SVC-D5QV63ZAFKLNXJIC     (le Service tp2/api)
        ├─ KUBE-MARK-MASQ si la source est hors 10.244.0.0/16
        ├─ proba 1/6   → KUBE-SEP-VG2EAD4ANXTFEKAC → DNAT 10.244.0.11:80
        ├─ proba 1/5   → KUBE-SEP-FOWPTDIQSDHSFLAQ → DNAT 10.244.0.5:80
        ├─ proba 1/4   → KUBE-SEP-AKXUIOKSUG6VLUI5 → DNAT 10.244.0.6:80
        ├─ proba 1/3   → KUBE-SEP-GUHNLN7QEWBMULGR → DNAT 10.244.1.11:80
        ├─ proba 1/2   → KUBE-SEP-I3Y7IFPNWBLXPBNP → DNAT 10.244.1.4:80
        └─ (le reste)  → KUBE-SEP-AJY5RB24ASDHECDP → DNAT 10.244.1.5:80
```

| Chaîne | Rôle |
|---|---|
| `KUBE-SERVICES` | point d'entrée : une règle par couple ClusterIP/port, qui renvoie vers la chaîne du Service |
| `KUBE-SVC-<hash>` | une par Service : choisit **aléatoirement** un Pod avec le module `statistic mode random` |
| `KUBE-SEP-<hash>` | une par endpoint (*Service EndPoint*) : réécrit la destination vers l'IP et le port du Pod (`DNAT … to:10.244.1.4:80`) |
| `KUBE-MARK-MASQ` | marque les paquets qui devront aussi être masqués à la sortie (voir dernière question) |

Les probabilités affichées sont **conditionnelles** : les règles sont évaluées dans l'ordre, et chacune ne s'applique qu'aux paquets qui n'ont pas été pris par les précédentes. Le 1er Pod est choisi avec une probabilité 1/6. Sinon, il reste 5/6 des paquets, dont le 2e prend 1/5, soit 5/6 × 1/5 = 1/6, et ainsi de suite, jusqu'au dernier qui prend tout ce qui reste. **Chaque Pod reçoit au final exactement 1/6 du trafic.**

#### 4. Passage à 2 réplicas

`replicas` passe à 2 dans `tp2/04-deploy-api.yaml` :

```bash
kubectl apply -f tp2/04-deploy-api.yaml
kubectl get pods -l app=api
minikube ssh -p tp2 -- "sudo iptables-nft -t nat -L KUBE-SVC-D5QV63ZAFKLNXJIC -n"
```

![Chaîne KUBE-SVC après passage à 2 réplicas](captures/5.3-scale-2.png)

kube-proxy a **réécrit la chaîne** : il ne reste que les 2 Pods restants (`10.244.0.5` et `10.244.1.5`), le premier avec `probability 0.5` et le second qui prend le reste. Chacun reçoit donc 50 % du trafic. Le nom de la chaîne `KUBE-SVC-…` n'a pas changé, puisque c'est le même Service. Les `KUBE-SEP` des 4 Pods supprimés ont disparu.

#### Questions

**Pourquoi le ping vers l'IP du Service échoue-t-il alors que l'appel HTTP fonctionne ? L'IP du Service est-elle portée par une interface ?**

L'IP du Service **n'est portée par aucune interface**, sur aucun nœud ni dans aucun Pod. C'est une IP **virtuelle**, qui n'existe que dans les règles NAT de kube-proxy. Or ces règles ne captent que ce qui est déclaré dans le Service : `tcp dpt:80` (règle de `KUBE-SERVICES`).

- Une requête **HTTP** (TCP vers le port 80) correspond à la règle : sa destination est réécrite (DNAT) vers un vrai Pod, qui répond.
- Un **ping** est de l'**ICMP**, sans port. Il ne correspond à aucune règle, n'est donc pas traduit, et part vers `10.104.190.217`, une adresse à laquelle **aucune machine ne répond**. Les paquets se perdent.

Le ping vers un **Pod** fonctionne parce que l'IP du Pod est, elle, une vraie adresse, portée par l'interface `eth0` du Pod (cf. 2.1).

**Comment iptables répartit-il le trafic entre les Pods ? Que deviennent ces règles si vous scalez à 2 replicas ?**

Avec une suite de règles `statistic mode random probability p` dans la chaîne `KUBE-SVC-…` du Service. Pour N Pods, la règle n°i a une probabilité de 1/(N − i + 1) : 1/N, 1/(N−1)… jusqu'à 1/2, et la dernière n'a pas de condition. Comme ces probabilités s'appliquent en cascade, **chaque Pod reçoit 1/N des nouvelles connexions**. La répartition est **aléatoire**, sans tenir compte de la charge réelle des Pods, et décidée une fois par connexion (le suivi de connexion du noyau, *conntrack*, garde ensuite le même Pod pour toute la connexion).

À 2 réplicas, kube-proxy, qui surveille les EndpointSlices, **régénère la chaîne** avec seulement 2 règles : `probability 0.5`, puis le reste. Les chaînes `KUBE-SEP` des Pods disparus sont supprimées. C'est automatique et quasi instantané, sans aucune intervention.

**Quel type de NAT est appliqué pour atteindre un Pod ?**

Du **DNAT** (*Destination NAT*) : la règle `DNAT … tcp to:10.244.1.4:80` de la chaîne `KUBE-SEP` remplace l'**adresse de destination** du paquet (la ClusterIP, `10.104.190.217:80`) par celle du Pod choisi. La réponse du Pod est automatiquement « dé-traduite » au retour grâce au suivi de connexion. Le client croit donc toujours parler à la ClusterIP.

En complément, kube-proxy peut appliquer du **SNAT / masquerade** : les paquets marqués par `KUBE-MARK-MASQ` voient leur **adresse source** remplacée par celle du nœud. Cela se produit quand la source n'est pas un Pod (`!10.244.0.0/16`, par exemple un accès depuis un nœud ou un NodePort), ou quand un Pod s'appelle lui-même via le Service (règle `KUBE-MARK-MASQ` de la chaîne `KUBE-SEP` pour la source `10.244.1.4`). Sans ce SNAT, la réponse ne repasserait pas par le même chemin et la connexion échouerait.

### Exercice 5.4 – Casser le sélecteur

Dans `tp2/05-svc-api.yaml`, le sélecteur du Service est volontairement faussé (`app: apiiiiiii` au lieu de `app: api`), puis réappliqué.

#### Endpoints et appel depuis le Pod de test

```bash
kubectl apply -f tp2/05-svc-api.yaml
kubectl get endpointslices -l kubernetes.io/service-name=api
kubectl describe svc api | grep -E "Selector|Endpoints"
kubectl exec test -- wget -qO- -T 3 http://api
```

![Service avec un sélecteur cassé](captures/5.4-selecteur-casse.png)

- `apply` répond `configured`, **sans aucune erreur** : Kubernetes n'a aucun moyen de savoir que ce label ne correspond à rien. Un sélecteur qui ne sélectionne aucun Pod est parfaitement valide.
- L'EndpointSlice est **vide** (`ENDPOINTS <unset>`), et `describe` affiche `Selector: app=apiiiiiii` avec une ligne `Endpoints:` vide.
- L'appel échoue avec **`Connection refused`**. Le Service existe toujours, son nom se résout (`10.104.190.217`), mais il n'a plus aucun Pod derrière lui.
- Les Pods `api` tournent toujours normalement : l'application elle-même n'a aucun problème.

#### Règles iptables avec le sélecteur cassé

```bash
minikube ssh -p tp2 -- "sudo iptables-nft -t nat -L KUBE-SERVICES -n | grep tp2/api"
minikube ssh -p tp2 -- "sudo iptables-nft -t filter -L KUBE-SERVICES -n | grep tp2/api"
```

![Règles iptables d'un Service sans endpoint](captures/5.4-iptables-reject.png)

- **Table `nat`** : plus aucune règle pour `tp2/api`. Le `grep` ne trouve rien (`exit status 1`) : la chaîne `KUBE-SVC-…` et ses `KUBE-SEP` ont été supprimées, puisqu'il n'y a plus aucun Pod vers lequel faire du DNAT.
- **Table `filter`** : kube-proxy a ajouté une règle **`REJECT … /* tp2/api has no endpoints */ tcp dpt:80 reject-with icmp-port-unreachable`**.

C'est cette règle qui explique le `Connection refused` immédiat : au lieu de laisser la connexion partir dans le vide et attendre un *timeout*, kube-proxy la **rejette tout de suite**. Le client sait ainsi immédiatement que le Service n'a aucun backend.

#### Correction

Le sélecteur est remis à `app: api` :

```bash
kubectl apply -f tp2/05-svc-api.yaml
kubectl get endpointslices -l kubernetes.io/service-name=api
kubectl exec test -- wget -qO- -T 3 http://api | head -1
```

![Sélecteur corrigé : endpoints et réponse revenus](captures/5.4-correction.png)

Les 2 endpoints réapparaissent aussitôt (`10.244.0.5`, `10.244.1.5`), kube-proxy recrée ses règles de DNAT, et l'appel répond de nouveau (`Hostname: api-5bbc8bd6c5-2dsw2`). Aucun Pod n'a été redémarré : seul le lien entre le Service et ses Pods était rompu.

#### Question

**Quelle est la première chose à vérifier quand un Service « ne répond pas » ?**

**Ses endpoints** : `kubectl get endpointslices -l kubernetes.io/service-name=<service>`, ou la ligne `Endpoints` de `kubectl describe svc <service>`.

- **Liste vide** : le Service ne trouve aucun Pod. Il faut comparer le **sélecteur** du Service (`kubectl describe svc`) avec les **labels réels** des Pods (`kubectl get pods --show-labels`). C'est exactement la panne de cet exercice, et celle rencontrée au TP1 (exercice 5).
- **Liste vide alors que le sélecteur est bon** : les Pods existent mais ne sont **pas Ready** (readinessProbe en échec, Pods en `CrashLoopBackOff`…). Il faut alors regarder `kubectl get pods` et les `describe` des Pods.
- **Liste correcte** : le problème est ailleurs, par exemple un mauvais `targetPort` (TP1), une application qui n'écoute pas sur le bon port, une erreur DNS (5.2) ou une NetworkPolicy.

Cette vérification départage en une commande les deux grandes familles de pannes : « le Service ne trouve pas ses Pods » et « les Pods ne répondent pas correctement ». Le symptôme `Connection refused` immédiat sur une ClusterIP est d'ailleurs typique d'un Service sans endpoint, à cause de la règle `REJECT`.

### Exercice 5.5 – Portail exposé en NodePort

Fichier `tp2/05-portal.yaml`, qui contient deux objets séparés par `---` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: portal
  labels:
    app: portal
spec:
  replicas: 2
  selector:
    matchLabels:
      app: portal
  template:
    metadata:
      labels:
        app: portal
    spec:
      containers:
      - name: nginx
        image: nginx:1.27
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: portal
  labels:
    app: portal
spec:
  type: NodePort
  selector:
    app: portal
  ports:
  - protocol: TCP
    port: 80          # port de la ClusterIP (accès interne)
    targetPort: 80    # port du conteneur nginx
    nodePort: 30080   # port ouvert sur chaque nœud (accès externe)
```

```bash
kubectl apply -f tp2/05-portal.yaml
kubectl get deploy,svc,pods -l app=portal -o wide
kubectl get nodes -o wide
```

![Deployment et Service NodePort portal](captures/5.5-portal.png)

Le Service `portal` est de type `NodePort` : `80:30080/TCP` signifie qu'il est joignable sur le port 80 de sa ClusterIP (`10.96.221.255`) **et** sur le port **30080 de chaque nœud**. Un NodePort inclut donc toujours une ClusterIP. Les 2 Pods sont répartis sur `tp2-m02` (`10.244.1.13`) et `tp2` (`10.244.0.12`).

#### Accès via l'IP de chaque nœud

En mode Podman rootless, les IP des nœuds (`192.168.58.x`) ne sont **pas joignables depuis la machine hôte** : un `curl` vers `192.168.58.2` depuis l'hôte expire. Le test est donc fait depuis un nœud, c'est-à-dire depuis le réseau des nœuds, comme le serait un poste du réseau de l'entreprise :

```bash
minikube ssh -p tp2 -- "curl -s http://192.168.58.2:30080 | grep '<title>'"
minikube ssh -p tp2 -- "curl -s http://192.168.58.3:30080 | grep '<title>'"
```

![Accès au portail via les deux nœuds](captures/5.5-acces-noeuds.png)

Le portail répond **via l'IP du premier nœud** (`192.168.58.2:30080`) **et via celle du second** (`192.168.58.3:30080`).

#### Règles NAT du NodePort

```bash
minikube ssh -p tp2 -n tp2-m02 -- "sudo iptables-nft -t nat -L KUBE-NODEPORTS -n | grep tp2/portal"
minikube ssh -p tp2 -n tp2-m02 -- "sudo iptables-nft -t nat -L KUBE-EXT-T7FMLWUSPRWSUXC6 -n"
```

![Règles NAT du NodePort 30080](captures/5.5-nat-nodeport.png)

Le chemin d'un paquet qui arrive sur `<IP d'un nœud>:30080` :

```
KUBE-NODEPORTS                      (tous les NodePorts du nœud)
  └─ tcp dpt:30080 → KUBE-EXT-T7FMLWUSPRWSUXC6        (accès externe au Service tp2/portal)
        ├─ KUBE-MARK-MASQ   "masquerade traffic for tp2/portal external destinations"
        └─ KUBE-SVC-T7FMLWUSPRWSUXC6                  (même chaîne que pour la ClusterIP)
              └─ KUBE-SEP-… → DNAT vers 10.244.x.x:80 (choix aléatoire, comme en 5.3)
```

- La chaîne `KUBE-NODEPORTS` capte tout paquet TCP vers le port **30080**, quelle que soit l'adresse de destination (`0.0.0.0/0`), y compris `127.0.0.0/8`, ce qui permet d'accéder au NodePort par `localhost` depuis le nœud lui-même.
- La chaîne `KUBE-EXT-…` **marque le paquet pour masquerade** (SNAT), puis le renvoie vers la chaîne `KUBE-SVC-…` du Service. À partir de là, le traitement est **identique à celui de la ClusterIP** : choix aléatoire d'un Pod et DNAT.

#### Valeur `nodePort: 25000`

```bash
kubectl apply -f tp2/05-portal.yaml
```

![Refus du nodePort 25000](captures/5.5-nodeport-25000.png)

```
The Service "portal" is invalid: spec.ports[0].nodePort: Invalid value: 25000: provided port is not in the valid range. The range of valid ports is 30000-32767
```

Le Service est **refusé** par l'API server, et l'ancienne version (30080) reste en place. La valeur est ensuite remise à `30080` dans le fichier.

#### Questions

**Pourquoi le NodePort est-il accessible depuis les deux nœuds même si un Pod n'y tourne pas ?**

Parce que **kube-proxy tourne sur chaque nœud** (DaemonSet) et installe les **mêmes règles** `KUBE-NODEPORTS` → `KUBE-EXT` → `KUBE-SVC` → `KUBE-SEP` sur **tous** les nœuds, que ceux-ci hébergent un Pod du Service ou non. La chaîne `KUBE-SVC` contient les IP de **tous** les Pods du Service, quel que soit leur nœud. Un paquet qui arrive sur un nœud sans Pod local est simplement traduit (DNAT) vers l'IP d'un Pod d'un **autre** nœud, puis routé vers lui par le réseau des Pods (CNI kindnet, cf. 0.1).

C'est aussi pour ça que la chaîne `KUBE-EXT` marque le paquet pour **masquerade** : sa source est remplacée par l'IP du nœud d'entrée, pour que la réponse du Pod repasse par ce nœud, qui fait la traduction inverse. Sinon, le client recevrait une réponse d'une IP inconnue et la rejetterait.

Ce comportement correspond au réglage par défaut `externalTrafficPolicy: Cluster`. Avec `Local`, seuls les nœuds qui hébergent un Pod répondraient, ce qui préserve l'IP source du client mais oblige à ne cibler que ces nœuds.

**Pourquoi le NodePort est-il déconseillé en production ? Quelle alternative le cours propose-t-il ?**

- **Ports imposés et peu pratiques** : plage 30000-32767 uniquement, alors que les utilisateurs attendent 80/443. Il faudrait communiquer des URL du type `http://10.0.0.12:30080`.
- **Exposition de l'IP des nœuds** : les clients doivent connaître les IP des nœuds. Si un nœud tombe, est remplacé ou change d'IP, les clients qui l'utilisaient perdent l'accès, puisqu'il n'y a pas de bascule automatique.
- **Surface d'attaque** : le port est ouvert sur **tous** les nœuds, y compris ceux qui ne servent pas l'application.
- **Pas de fonctions HTTP** : pas de TLS centralisé, pas de routage par nom de domaine ou par chemin, un port par Service.

Les alternatives :

- un Service **`LoadBalancer`**, qui fait provisionner par le fournisseur cloud (ou par MetalLB sur site) une IP externe stable sur un port standard, répartie sur les nœuds ;
- surtout, un **Ingress** (ou la **Gateway API**) : un unique point d'entrée HTTP/HTTPS (contrôleur nginx, Traefik…), lui-même exposé par un seul `LoadBalancer`, qui route vers les Services `ClusterIP` selon le nom de domaine ou le chemin, et gère les certificats TLS.

**Que se passe-t-il si vous essayez le `nodePort: 25000` ?**

L'API server **refuse le Service** (`Invalid value: 25000: provided port is not in the valid range. The range of valid ports is 30000-32767`). La plage des NodePorts est fixée par l'option `--service-node-port-range` de l'API server, 30000-32767 par défaut. Elle est volontairement éloignée des ports « système » et des ports courants des applications, pour éviter qu'un NodePort entre en conflit avec un service qui tourne déjà sur les nœuds (SSH 22, kubelet 10250, etcd 2379…). Rien n'est modifié dans le cluster : l'ancien Service sur 30080 continue de fonctionner.

### Exercice 5.6 – Port-forward

Contrairement aux IP des nœuds, le port-forward fonctionne **directement depuis la machine hôte** : il passe par l'API server, que kubectl joint déjà.

#### Via le Service

```bash
# Terminal 2 (reste actif tant que le tunnel est ouvert)
kubectl port-forward svc/api 8080:80
# Terminal 1
for i in 1 2 3 4 5; do curl -s localhost:8080 | grep Hostname; done
```

![Port-forward vers le Service api](captures/5.6-pf-service.png)

L'API répond bien sur `localhost:8080`, mais **les 5 requêtes arrivent toutes sur le même Pod** (`2dsw2`), alors que le Service en a 2. Contrairement à l'exercice 5.1, **il n'y a pas de load balancing**. `kubectl port-forward svc/api` ne passe pas par la ClusterIP ni par kube-proxy : au démarrage, il **choisit un seul Pod** parmi ceux du Service, puis ouvre un tunnel vers lui (`Handling connection for 8080` à chaque requête).

#### Vers un Pod précis

```bash
kubectl get pods -l app=api
# Terminal 2
kubectl port-forward pod/api-5bbc8bd6c5-2dsw2 8080:80
# Terminal 1
for i in 1 2 3; do curl -s localhost:8080 | grep Hostname; done
```

![Port-forward vers un Pod précis](captures/5.6-pf-pod.png)

Les requêtes arrivent exactement sur le Pod demandé (`api-5bbc8bd6c5-2dsw2`). On peut ainsi viser **une instance donnée**, par exemple celle qui pose problème.

#### Le chemin d'une requête

```
curl localhost:8080 ──► kubectl (machine hôte) ──HTTPS──► API server ──► kubelet du nœud ──► Pod:80
```

Le flux est encapsulé dans la connexion de kubectl vers l'API server. Il ne traverse ni Service, ni iptables, ni NodePort.

#### Dans quels cas le port-forward est-il utile, et pourquoi ne pas l'utiliser pour exposer une application ?

**Utile pour** :
- **déboguer** : interroger directement un Pod précis, par exemple un Pod mis en quarantaine en retirant son label (cf. 3.2), sans passer par le Service ;
- **accéder ponctuellement à un service interne** non exposé : une base de données, une console d'administration, un endpoint de métriques ou le tableau de bord d'un outil, depuis son poste, le temps d'une intervention ;
- **tester** une application en développement sans créer de Service NodePort ou d'Ingress.

**Pas pour exposer une application**, car :
- le tunnel **dépend du processus `kubectl`** d'un poste : il s'arrête dès qu'on ferme le terminal, que la session expire ou que le poste s'éteint ;
- il n'écoute que sur `127.0.0.1` du poste qui l'a lancé : **personne d'autre** ne peut l'utiliser ;
- il vise **un seul Pod** : aucune répartition de charge et aucune bascule. Si ce Pod est supprimé (rolling update, panne), le tunnel est coupé ;
- tout le trafic passe par l'**API server**, qui n'est pas fait pour ça : ce serait un goulot d'étranglement, et un risque pour le plan de contrôle ;
- il exige des **droits Kubernetes** (`pods/portforward`) : impossible à donner aux utilisateurs finaux.

Pour exposer une application, on utilise un Service (`NodePort`, `LoadBalancer`) ou un Ingress (cf. 5.5).

---

## Partie 6 : Namespaces

### Exercice 6.1 – Environnements dev et prod

Fichier `tp2/06-namespaces.yaml` :

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
---
apiVersion: v1
kind: Namespace
metadata:
  name: prod
```

Le manifest `tp2/06-api.yaml` regroupe le Deployment `api` (exercice 4) et le Service `api` (exercice 5.1), séparés par `---`. Il ne contient **aucun champ `namespace`** (le `grep namespace` ne renvoie rien) :

```bash
cat tp2/04-deploy-api.yaml > tp2/06-api.yaml
printf '\n---\n' >> tp2/06-api.yaml
cat tp2/05-svc-api.yaml >> tp2/06-api.yaml
```

Le **même fichier, sans modification**, est appliqué dans les deux namespaces avec l'option `-n` :

```bash
kubectl apply -f tp2/06-namespaces.yaml
kubectl apply -f tp2/06-api.yaml -n dev
kubectl apply -f tp2/06-api.yaml -n prod
kubectl get deploy,svc -A -l app=api
kubectl get pods -n dev -o wide
kubectl get pods -n prod -o wide
```

![Même manifest déployé dans dev et prod](captures/6.1-dev-prod.png)

Il existe maintenant **trois Deployments `api` et trois Services `api`**, dans `tp2`, `dev` et `prod`. Chaque Service a **sa propre ClusterIP** (`10.104.190.217`, `10.109.212.147`, `10.100.213.242`) et chaque environnement a ses propres Pods, avec des IP différentes. Les ReplicaSets portent le même hash `5bbc8bd6c5` dans les trois namespaces, puisque le template est identique. Au moment du `get`, le Deployment de `prod`, créé 6 secondes plus tôt, était encore en `0/2`. Ses Pods sont `Running` juste après.

#### Questions

**Pourquoi peut-on avoir deux objets portant le même nom ?**

Parce qu'un nom n'est unique **qu'à l'intérieur d'un namespace**. L'identifiant complet d'un objet est le triplet **type + namespace + nom** : `deployment/dev/api` et `deployment/prod/api` sont deux objets distincts pour l'API server et pour etcd. Le namespace sert précisément à créer des **espaces de noms séparés** dans un même cluster, pour des environnements, des équipes ou des projets différents, sans conflit de nommage. Les objets **non namespacés** (nœuds, namespaces, PersistentVolumes, StorageClasses…) doivent en revanche avoir un nom unique dans tout le cluster.

**Quel champ du manifest aurait empêché ce déploiement multi-namespaces ?**

Le champ **`metadata.namespace`**. Si le manifest contenait `namespace: dev`, il serait lié à ce namespace : `kubectl apply -f … -n prod` échouerait avec une erreur indiquant que le namespace du fichier (`dev`) ne correspond pas à celui demandé (`prod`). Il faudrait alors dupliquer et modifier le fichier pour chaque environnement. En laissant le namespace **hors du manifest** et en le donnant au moment du déploiement (`-n`, contexte kubectl, ou outils comme Kustomize ou Helm), un même manifest sert pour tous les environnements.

### Exercice 6.2 – Communication inter-namespaces

```bash
kubectl run test -n dev --image=busybox:1.36 --restart=Never -- sleep 3600
kubectl wait -n dev --for=condition=Ready pod/test
kubectl exec -n dev test -- sh -c 'for i in 1 2 3; do wget -qO- http://api | grep -E "Hostname|IP: 10"; done'
kubectl exec -n dev test -- sh -c 'for i in 1 2 3; do wget -qO- http://api.prod | grep -E "Hostname|IP: 10"; done'
kubectl exec -n dev test -- wget -qO- http://api.prod.svc.cluster.local | grep Hostname
```

![Appels de l'API de dev et de prod depuis un Pod de dev](captures/6.2-inter-ns.png)

1. **`http://api`** depuis `dev` : les réponses viennent de `dps68` (`10.244.1.14`) et `l6xdk` (`10.244.0.13`), **les Pods de `dev`**. Le nom court est résolu dans le namespace du Pod appelant (`api.dev.svc.cluster.local`), grâce au premier domaine de recherche (cf. 5.2).
2. **`http://api.prod`** et **`http://api.prod.svc.cluster.local`** depuis `dev` : les réponses viennent de `cvdx5` (`10.244.0.14`) et `xpl5n` (`10.244.1.15`), **les Pods de `prod`**. Un Pod de `dev` a donc joint sans aucune difficulté l'API de `prod`.

#### Questions

**Quelle forme de nom DNS faut-il utiliser pour joindre un Service d'un autre namespace ?**

Il faut **préciser le namespace** dans le nom :

- **`<service>.<namespace>`**, ici `api.prod` : le résolveur le complète avec le domaine de recherche `svc.cluster.local` ;
- ou le **FQDN** complet **`<service>.<namespace>.svc.cluster.local`**, ici `api.prod.svc.cluster.local`, la forme la plus explicite, sans ambiguïté, à privilégier dans les configurations.

Le nom court `api` seul désigne toujours le Service **du namespace de l'appelant**.

**Les namespaces isolent-ils le réseau par défaut ? Un Pod de `dev` peut-il joindre les services de `prod` ? Quel objet permettra de filtrer ce trafic ?**

**Non**, les namespaces **n'isolent pas le réseau** : ils séparent les **noms**, les **droits** (RBAC) et les **quotas**, mais par défaut, le réseau des Pods est **plat**. Tout Pod peut joindre n'importe quel autre Pod ou Service, quel que soit son namespace. On vient de le vérifier : un Pod de `dev` appelle sans restriction l'API de `prod`. C'est un risque réel : un environnement de développement, moins surveillé, pourrait atteindre ou perturber la production.

Pour filtrer ce trafic, il faut des **`NetworkPolicy`** : par exemple, une politique dans `prod` qui n'autorise en entrée que le trafic venant de Pods du namespace `prod` (sélecteur `namespaceSelector`). Elles ne sont appliquées que si le **plugin réseau (CNI) les prend en charge** (Calico, Cilium, et les versions récentes de kindnet). Avec un CNI qui ne les gère pas, les objets `NetworkPolicy` sont acceptés par l'API mais restent **sans effet**. Pour une isolation forte, on sépare aussi souvent la production dans un cluster distinct.

### Exercice 6.3 – Suppression en cascade

#### Avant la suppression

```bash
kubectl get all -n dev
```

![Ressources du namespace dev](captures/6.3-avant-suppression.png)

Le namespace `dev` contient le Deployment `api`, son ReplicaSet et ses 2 Pods, le Service `api` et le Pod `test`.

#### Suppression du namespace

```bash
kubectl delete namespace dev
```

Pendant la suppression, le namespace passe en état `Terminating` et Kubernetes supprime son contenu :

![Namespace dev en cours de suppression](captures/6.3-pendant-suppression.png)

On y voit les Pods `api` déjà supprimés, le Pod `test` en `Terminating` (le `sleep` ignore le signal d'arrêt, d'où l'attente du délai de grâce de 30 s), et le Deployment à `0/2`, avec son ReplicaSet à 0 Pod. Le Service est encore présent, il sera supprimé lui aussi.

#### Après la suppression

```bash
kubectl get namespaces
kubectl get all -n dev
kubectl get deploy,svc -A -l app=api
```

![État après la suppression du namespace dev](captures/6.3-apres-suppression.png)

Le namespace `dev` a disparu, et **tout son contenu avec lui** : `No resources found in dev namespace.` Les objets `api` de `prod` et `tp2` n'ont pas été touchés.

#### Question

**Qu'est-il advenu des Deployments, Pods et Services ? Quel risque opérationnel cela représente-t-il ?**

**Tous ont été supprimés**, en une seule commande : Deployment, ReplicaSet, Pods, Service, et le Pod `test` lancé à la main. La suppression d'un namespace est une **suppression en cascade** de tout ce qu'il contient, y compris les ConfigMaps, les Secrets, les PersistentVolumeClaims (et donc potentiellement les **données** des volumes associés), les rôles et droits RBAC, les quotas…

Le **risque opérationnel** est majeur :

- **une seule commande**, sans demande de confirmation, peut effacer **un environnement entier**. Une faute de frappe ou une erreur de contexte, comme `kubectl delete ns prod` au lieu de `dev`, ou la bonne commande lancée sur le mauvais cluster, provoque une panne totale ;
- l'opération est **irréversible** : il n'y a pas de corbeille. Il faut tout redéployer, ce qui suppose d'avoir les manifests (d'où l'intérêt de Git, cf. 1.2), et les **données** des volumes peuvent être perdues selon la politique de rétention des PV ;
- les objets créés à la main, comme le Pod `test`, et qui ne figurent dans aucun manifest, sont perdus définitivement.

Pour s'en protéger : **restreindre le droit de supprimer des namespaces** avec le RBAC (personne ne devrait pouvoir supprimer `prod` à la légère), toujours **vérifier le contexte** et le cluster courants avant une commande destructive, **tout décrire en manifests versionnés** dans Git pour pouvoir reconstruire, **sauvegarder** les données et l'état du cluster (Velero, sauvegardes d'etcd), et séparer la production dans un cluster dédié.

---

## Partie 7 : Volumes et persistance

### Exercice 7.1 – emptyDir : éphémère

Le Pod `web-sidecar` de l'exercice 2.1 est recréé. Ses deux conteneurs partagent le volume `emptyDir` `html`, monté sur `/data` dans `writer` et sur `/usr/share/nginx/html` dans `web`.

```bash
kubectl apply -f tp2/02-pod-web-sidecar.yaml
kubectl wait --for=condition=Ready pod/web-sidecar
kubectl exec web-sidecar -c writer -- sh -c 'echo "Document important" > /data/test.txt; ls -l /data'
kubectl exec web-sidecar -c web -- cat /usr/share/nginx/html/test.txt
```

![Écriture d'un fichier dans le volume emptyDir](captures/7.1-ecriture.png)

Le fichier `test.txt`, écrit depuis `writer`, est bien lu depuis `web` : les deux conteneurs partagent le même volume.

Le Pod est ensuite supprimé puis recréé à partir du même manifest :

```bash
kubectl delete -f tp2/02-pod-web-sidecar.yaml
kubectl apply -f tp2/02-pod-web-sidecar.yaml
kubectl wait --for=condition=Ready pod/web-sidecar
kubectl exec web-sidecar -c writer -- ls -l /data
kubectl exec web-sidecar -c writer -- cat /data/test.txt
```

![Le volume après recréation du Pod](captures/7.1-apres-recreation.png)

Le volume ne contient plus que l'`index.html`, **réécrit** par le conteneur `writer` au démarrage du nouveau Pod (11:51, contre 11:49 auparavant). `test.txt` a disparu : `No such file or directory`.

#### Question

**Le fichier a-t-il survécu ? Quelle est la durée de vie d'un emptyDir ?**

**Non.** Un `emptyDir` a **exactement la durée de vie du Pod** :

- il est créé **vide** lorsque le Pod est placé sur un nœud ;
- il **survit au redémarrage d'un conteneur** du Pod (crash, `CrashLoopBackOff`…), puisque le Pod existe toujours ;
- il est **définitivement supprimé** avec le Pod (suppression, éviction, remplacement par un ReplicaSet…).

Le Pod recréé a le même nom, mais c'est **un nouveau Pod**, avec un nouvel `emptyDir` vide. L'`emptyDir` sert donc à **partager des fichiers entre les conteneurs d'un même Pod** (cf. 2.1 et 2.2) ou à servir d'**espace temporaire** (cache, fichiers de travail), jamais à conserver des données.

### Exercice 7.2 – hostPath : lié au nœud

Fichier `tp2/07-pod-writer-host.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: writer-host
  labels:
    app: writer-host
spec:
  containers:
  - name: writer
    image: busybox:1.36
    command: ["sh", "-c", "while true; do date >> /data/log.txt; sleep 5; done"]
    volumeMounts:
    - name: host-data
      mountPath: /data
  volumes:
  - name: host-data
    hostPath:
      path: /tmp/tp2-data
      type: DirectoryOrCreate
```

`hostPath` monte dans le conteneur un **dossier du système de fichiers du nœud** (`/tmp/tp2-data`). `DirectoryOrCreate` le crée s'il n'existe pas.

```bash
kubectl apply -f tp2/07-pod-writer-host.yaml
kubectl get pod writer-host -o wide
```

Le Pod `writer-host` tourne sur le nœud **`tp2-m02`** (IP `10.244.1.19`).

```bash
minikube ssh -p tp2 -n tp2-m02 -- "ls -ld /tmp/tp2-data; ls -l /tmp/tp2-data; tail -3 /tmp/tp2-data/log.txt"
minikube ssh -p tp2 -n tp2 -- "ls -l /tmp/tp2-data"
```

![Le fichier sur le nœud du Pod, et son absence sur l'autre nœud](captures/7.2-hostpath-noeuds.png)

1. **Nœud du Pod** : `tp2-m02`.
2. **Sur `tp2-m02`** : le dossier `/tmp/tp2-data` a été créé, et `log.txt` reçoit une ligne toutes les 5 secondes. Dossier et fichier appartiennent à **`root:root`** : le conteneur busybox tourne en `root`, et ce qu'il écrit dans un hostPath arrive tel quel sur le nœud, avec ces droits.
3. **Sur l'autre nœud, `tp2`** : `No such file or directory`. Le dossier n'existe **que sur le nœud où le Pod a tourné**.

#### Questions

**Pourquoi le cours qualifie-t-il hostPath de « pas fiable » ? Que se passerait-il si le Pod était replanifié sur l'autre nœud ?**

Parce que les données sont **liées à un nœud précis**, alors que Kubernetes considère les nœuds comme interchangeables et peut déplacer les Pods à tout moment (suppression, mise à jour, panne ou maintenance d'un nœud, éviction…).

Si `writer-host` était replanifié sur `tp2`, `DirectoryOrCreate` créerait un **nouveau** `/tmp/tp2-data` **vide** sur ce nœud. Le Pod ne retrouverait pas son ancien `log.txt`, resté sur `tp2-m02`, et repartirait de zéro, **sans aucune erreur**. Les données ne sont pas perdues, mais **inaccessibles**, et elles pourraient être retrouvées plus tard si le Pod retourne sur `tp2-m02`. Il y aurait alors deux versions incohérentes sur deux nœuds. Si le nœud `tp2-m02` tombe définitivement ou est remplacé, les données sont **perdues**.

S'ajoutent à cela : aucune réplication ni sauvegarde, aucune gestion de capacité (le volume peut remplir le disque du nœud), et des droits de fichiers qui dépendent de l'utilisateur du conteneur (ici `root`).

**Quel risque de sécurité présente un Pod qui monterait `/` ou `/var/run` du nœud en hostPath ?**

Un tel Pod obtient l'**accès au système du nœud lui-même**, ce qui revient à **en sortir** (*container escape*) :

- **`/` du nœud** : lecture et écriture de tout le système de fichiers de l'hôte. On peut lire les secrets (clés SSH, certificats du kubelet, `/etc/shadow`, configurations), modifier des binaires ou des services systemd, ou ajouter une clé SSH ou un utilisateur. Avec un conteneur qui tourne en `root`, comme ici, c'est un **contrôle total du nœud**, et donc des Pods des autres applications qui y tournent ;
- **`/var/run`** (ou `/run`) : il contient les **sockets des runtimes de conteneurs** (`containerd.sock`, `docker.sock`). Accéder à ce socket permet de piloter le runtime, donc de lancer un conteneur **privilégié** sur le nœud, de lire les données de tous les autres conteneurs, et de devenir `root` sur l'hôte.

Un seul Pod compromis ou malveillant pourrait ainsi prendre le contrôle d'un nœud, puis s'étendre au cluster à partir des identifiants qu'il y trouve. C'est pourquoi hostPath est **interdit par défaut** dans les profils de sécurité (*Pod Security Standards* `baseline` et `restricted`), et n'est réservé qu'à des composants système de confiance, comme les DaemonSets de kube-proxy et du CNI vus en 0.1.

### Exercice 7.3 – PersistentVolume et PersistentVolumeClaim : le serveur de fichiers

Fichier `tp2/07-files.yaml` (PV + PVC + Deployment) :

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-files
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /tmp/pv-files
    type: DirectoryOrCreate
  nodeAffinity:                      # le PV n'existe que sur tp2-m02
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - tp2-m02
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-files
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 500Mi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: files
  labels:
    app: files
spec:
  replicas: 1
  selector:
    matchLabels:
      app: files
  template:
    metadata:
      labels:
        app: files
    spec:
      containers:
      - name: nginx
        image: nginx:1.27
        ports:
        - containerPort: 80
        volumeMounts:
        - name: docs
          mountPath: /usr/share/nginx/html
      volumes:
      - name: docs
        persistentVolumeClaim:
          claimName: pvc-files
```

Le workflow est celui du cours : l'**administrateur** crée le PV, qui représente le stockage réel. L'**application** exprime son besoin avec une PVC (taille, mode d'accès, classe). Kubernetes **lie** la PVC à un PV compatible, puis le Pod monte la **PVC** par son nom, sans rien savoir du stockage sous-jacent.

Le sujet ne le demande pas, mais j'ai ajouté une **`nodeAffinity` sur le PV**. Un PV hostPath n'existe physiquement que sur un nœud, or le cluster en a deux. Sans cette affinité, le Pod recréé à l'étape 7 aurait pu être planifié sur `tp2` et y monter un `/tmp/pv-files` vide. Avec elle, le scheduler place toujours le Pod qui utilise ce PV sur `tp2-m02`.

#### Étapes 1 à 4 : création et liaison

```bash
kubectl apply -f tp2/07-files.yaml
kubectl get pv pv-files
kubectl get pvc pvc-files
kubectl rollout status deployment files
kubectl get pods -l app=files -o wide
```

![PV, PVC Bound et Pod files](captures/7.3-pv-pvc-bound.png)

- Juste après l'`apply`, le PV est encore `Available` : la capture a été prise avant que le contrôleur de PV ait fait la liaison. Quelques secondes plus tard, la PVC `pvc-files` est **`Bound`** au volume `pv-files`, et le PV passe à son tour en `Bound` avec `CLAIM tp2/pvc-files`. La liaison est bidirectionnelle (`spec.claimRef` côté PV, `spec.volumeName` côté PVC).
- La PVC affiche une capacité de **`1Gi`**, et non `500Mi` (voir question 1).
- Le Pod `files-86c468697c-pxtvz` tourne sur **`tp2-m02`**, le nœud imposé par l'affinité du PV.

#### Étapes 5 et 6 : dépôt de `pra.txt` et vérification

```bash
kubectl exec deploy/files -- sh -c 'echo "Procedure PRA v1" > /usr/share/nginx/html/pra.txt'
kubectl exec deploy/files -- curl -s http://localhost/pra.txt
minikube ssh -p tp2 -n tp2-m02 -- "ls -l /tmp/pv-files"
```

![Dépôt du document et vérification](captures/7.3-pra-ecriture.png)

nginx sert bien le document : `Procedure PRA v1`. Sur le nœud `tp2-m02`, le fichier `pra.txt` (17 octets, `root:root`) se trouve dans `/tmp/pv-files`, le chemin du PV. Le volume monté dans le conteneur **est** ce dossier du nœud.

#### Étape 7 : suppression du Pod

```bash
kubectl delete pod -l app=files
kubectl rollout status deployment files
kubectl get pods -l app=files -o wide
kubectl exec deploy/files -- curl -s http://localhost/pra.txt
```

![Nouveau Pod, document toujours servi](captures/7.3-persistance.png)

Le ReplicaSet recrée un Pod, **`files-86c468697c-g8m25`** (nouvelle IP `10.244.1.21`), à nouveau sur `tp2-m02`, et le document **est toujours servi**.

#### Questions

**La PVC demande 500Mi et le PV offre 1Gi : quelle capacité est réellement attribuée ?**

**1Gi**, c'est-à-dire **tout le PV**, comme le montre la colonne `CAPACITY` de la PVC. La liaison PV ↔ PVC est **1 pour 1 et exclusive** : un PV n'est jamais découpé entre plusieurs PVC. Kubernetes choisit un PV dont la capacité est **au moins** égale à la demande, idéalement le plus petit qui convienne, puis l'attribue **entièrement** à la PVC. Les 500Mi restants sont « perdus » pour les autres demandes. C'est l'un des inconvénients du provisionnement statique, que le provisionnement dynamique par StorageClass évite (vu en partie 2).

À noter : avec hostPath, cette capacité est **déclarative**. Rien n'empêche réellement le Pod d'écrire plus d'1Gi : aucun quota n'est appliqué, et c'est le disque du nœud qui est utilisé.

**Le document a-t-il survécu ? Pourquoi, contrairement à l'exercice 7.1 ?**

**Oui.** En 7.1, l'`emptyDir` faisait **partie du Pod** : il était créé et détruit avec lui. Ici, le stockage est un **objet indépendant** du Pod, avec son propre cycle de vie :

- le **PV** et la **PVC** sont des ressources du cluster qui ne dépendent ni du Pod ni du Deployment. Supprimer le Pod ne touche ni l'une ni l'autre ;
- le nouveau Pod, créé à partir du même template, **remonte la même PVC** (`claimName: pvc-files`), donc le même PV, donc le même dossier `/tmp/pv-files` ;
- grâce à la `nodeAffinity` du PV, il est replanifié sur le **même nœud** `tp2-m02`, là où sont les données.

Les données ne disparaissent que si on supprime la PVC. Et même dans ce cas, avec `persistentVolumeReclaimPolicy: Retain`, le PV passe en `Released` et les fichiers restent sur le nœud jusqu'à ce qu'un administrateur les nettoie.

**Pourquoi un PV de type hostPath reste-t-il inadapté à un vrai cluster multi-nœuds ? Quels backends de stockage le cours cite-t-il ?**

Parce que les données restent **physiquement sur le disque d'un seul nœud** :

- le PV n'est utilisable que depuis ce nœud. Sans `nodeAffinity`, un Pod replanifié ailleurs monte un dossier vide, et c'est exactement ce que j'ai dû empêcher ici. Avec l'affinité, le Pod est **bloqué sur ce nœud** : si `tp2-m02` tombe en panne ou est drainé, le Pod reste `Pending` et l'application est indisponible ;
- **aucune réplication ni haute disponibilité** : la perte du nœud entraîne la perte des données ;
- **aucune limite de capacité réelle** ni isolation : on consomme le disque système du nœud ;
- le **partage** entre plusieurs Pods sur plusieurs nœuds (`ReadWriteMany`) est impossible ;
- c'est un **risque de sécurité** (voir 7.2), et la documentation Kubernetes réserve hostPath aux tests sur un seul nœud.

Un vrai cluster utilise un **stockage réseau ou distribué**, accessible depuis n'importe quel nœud, qui suit donc le Pod où qu'il soit planifié. Les backends cités dans le cours sont **NFS**, **iSCSI**, **Ceph/Rook** (CephFS, RBD), et les disques des **clouds** (AWS EBS, Azure Disk, GCE Persistent Disk). Ils sont branchés aujourd'hui via des **drivers CSI**, et le plus souvent provisionnés dynamiquement par une **StorageClass**.

#### Bonus : une seconde PVC alors que le PV est déjà lié

Fichier `tp2/07-pvc-bonus.yaml` :

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-bonus
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 100Mi
```

```bash
kubectl apply -f tp2/07-pvc-bonus.yaml
kubectl get pvc
kubectl describe pvc pvc-bonus | tail -5
kubectl delete -f tp2/07-pvc-bonus.yaml
```

![La seconde PVC reste Pending](captures/7.3-bonus-pvc-pending.png)

La seconde PVC reste **`Pending`**, sans volume. Elle ne demande pourtant que 100Mi, et le PV d'1Gi n'en utilise « que » 17 octets. Mais un PV **lié** n'est plus disponible : la relation PV ↔ PVC est **exclusive**, et `pv-files` appartient déjà entièrement à `pvc-files`.

Comme aucun PV `manual` n'est libre, le contrôleur tente un **provisionnement dynamique** via une StorageClass nommée `manual`. Elle n'existe pas, d'où l'événement :

```
Warning  ProvisioningFailed  persistentvolume-controller  storageclass.storage.k8s.io "manual" not found
```

La PVC restera `Pending` indéfiniment, et elle sera **liée automatiquement** dès qu'un PV compatible (classe `manual`, `RWO`, au moins 100Mi) apparaîtra. Un Pod qui l'utiliserait resterait lui aussi `Pending`. J'ai ensuite supprimé cette PVC.

---

## Partie 8 : Scheduling

### Exercice 8.1 – nodeName

Fichier `tp2/08-pod-pinned.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pinned
spec:
  nodeName: tp2-m02
  containers:
  - name: nginx
    image: nginx:1.27
---
apiVersion: v1
kind: Pod
metadata:
  name: pinned-ghost
spec:
  nodeName: noeud-inexistant
  containers:
  - name: nginx
    image: nginx:1.27
```

```bash
kubectl apply -f tp2/08-pod-pinned.yaml
kubectl get pods pinned pinned-ghost -o wide
kubectl get events --field-selector involvedObject.name=pinned
kubectl get events --field-selector involvedObject.name=pinned-ghost
```

![Pod pinned sur tp2-m02, pinned-ghost Pending](captures/8.1-pods.png)

- **`pinned`** est `Running` sur **`tp2-m02`**, le nœud écrit dans `spec.nodeName`. Ses événements commencent directement par `Pulled`, `Created` et `Started`. Il n'y a **aucun événement `Scheduled`** émis par `default-scheduler`, contrairement à tous les Pods des exercices précédents : le kubelet de `tp2-m02` a vu un Pod qui lui était déjà attribué, et l'a démarré.
- **`pinned-ghost`** est **`Pending`** pour toujours, avec `NODE noeud-inexistant` et aucune IP. Il n'a **aucun événement** (`No resources found`) : ni le scheduler, qui ne s'occupe pas d'un Pod dont `nodeName` est déjà rempli, ni un kubelet, puisque ce nœud n'existe pas, ne s'en occupe.

```bash
kubectl delete -f tp2/08-pod-pinned.yaml
```

![Suppression des deux Pods](captures/8.1-nettoyage.png)

La suppression a pris **19 s**. Normalement, c'est le kubelet du nœud qui confirme l'arrêt d'un Pod avant que l'API ne supprime l'objet. Pour `pinned-ghost`, aucun kubelet ne peut le faire : l'objet n'a vraisemblablement été retiré que par le *garbage collector* de Pods du control plane, qui nettoie les Pods rattachés à un nœud inexistant. Le second `delete` confirme que les deux Pods ont bien disparu (`NotFound`).

#### Questions

**Quel est l'état du second Pod ? Le Scheduler est-il intervenu ?**

Le Pod `pinned-ghost` est **`Pending`** indéfiniment, avec le conteneur à `0/1`, et **sans aucun événement ni message d'erreur**. **Le Scheduler n'est pas intervenu**, ni pour ce Pod ni pour `pinned`.

Le rôle du scheduler est justement de **remplir `spec.nodeName`** pour les Pods qui n'en ont pas, en *bindant* le Pod à un nœud. Un Pod créé avec `nodeName` déjà renseigné est considéré comme planifié. Le scheduler l'ignore, et c'est directement le kubelet du nœud nommé qui le prend en charge. Comme le nœud `noeud-inexistant` n'a pas de kubelet, personne ne démarre le Pod, et personne ne signale l'erreur.

**Pourquoi le cours déconseille-t-il `nodeName` ?**

Parce qu'il **court-circuite le scheduler**, et donc toutes ses vérifications et garanties :

- **pas de validation** : un nom de nœud faux ou un nœud supprimé donne un Pod `Pending` pour toujours, sans message d'erreur, ce qui le rend difficile à diagnostiquer ;
- **pas de vérification des ressources** : le Pod est envoyé au nœud même s'il n'a pas assez de CPU ou de mémoire. Le kubelet le refuse alors (`OutOfcpu` ou `OutOfmemory`) au lieu que le scheduler choisisse un autre nœud ;
- les **taints/tolerations, affinités, `nodeSelector` et règles de répartition** sont ignorés ;
- **pas de haute disponibilité** : si le nœud tombe ou est remplacé, le Pod ne peut pas être replanifié ailleurs. Avec un Deployment, tous les replicas s'empilent sur le même nœud ;
- c'est du **couplage en dur** avec le nom d'une machine, alors que les nœuds doivent rester interchangeables : un nœud renommé ou recréé casse le manifest.

Pour orienter le placement, on utilise plutôt **`nodeSelector`** ou **`nodeAffinity`** (8.2 et 8.3), qui passent par le scheduler et ciblent des **labels**, donc des caractéristiques, et non un nom de machine. `nodeName` reste réservé à des cas très particuliers (débogage, scheduler personnalisé).

### Exercice 8.2 – nodeSelector

#### 1-2. Label `disk=ssd` et Deployment `fast-app`

```bash
kubectl label node tp2-m02 disk=ssd
kubectl get nodes -L disk
```

Fichier `tp2/08-fast-app.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fast-app
  labels:
    app: fast-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: fast-app
  template:
    metadata:
      labels:
        app: fast-app
    spec:
      nodeSelector:
        disk: ssd
      containers:
      - name: nginx
        image: nginx:1.27
        resources:
          requests: {cpu: 50m, memory: 32Mi}
```

```bash
kubectl apply -f tp2/08-fast-app.yaml
kubectl rollout status deployment fast-app
kubectl get pods -l app=fast-app -o wide
```

![Les 3 replicas de fast-app sur tp2-m02](captures/8.2-ssd.png)

Les **3 replicas** sont tous sur **`tp2-m02`**, le seul nœud qui porte `disk=ssd`, alors que le scheduler répartit d'habitude les Pods sur les deux nœuds (voir 4.1). Le `nodeSelector` est un **filtre** : un nœud qui n'a pas **tous** les labels demandés est éliminé d'office. Le scheduler ne choisit ensuite qu'entre les nœuds restants, ici un seul.

#### 3. Pod qui cible `disk=nvme`

Fichier `tp2/08-pod-nvme.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nvme
spec:
  nodeSelector:
    disk: nvme
  containers:
  - name: nginx
    image: nginx:1.27
```

```bash
kubectl apply -f tp2/08-pod-nvme.yaml
kubectl get pod nvme -o wide
kubectl get events --field-selector involvedObject.name=nvme
```

![Le Pod nvme reste Pending](captures/8.2-nvme-pending.png)

Puis on ajoute le label à un nœud :

```bash
kubectl label node tp2 disk=nvme
kubectl get events --field-selector involvedObject.name=nvme
```

![Le Pod nvme est planifié dès que le label apparaît](captures/8.2-nvme-planifie.png)

#### Nettoyage

```bash
kubectl delete -f tp2/08-pod-nvme.yaml -f tp2/08-fast-app.yaml
kubectl label node tp2 disk-
kubectl label node tp2-m02 disk-
kubectl get nodes -L disk
```

![Suppression des ressources et des labels disk](captures/8.2-nettoyage.png)

La syntaxe `clé-` retire un label. La colonne `DISK` est désormais vide sur les deux nœuds.

#### Questions

**Dans quel état est le Pod `nvme` ? Quel message trouvez-vous dans ses events ?**

Il est **`Pending`**, avec le conteneur à `0/1`, ni IP ni nœud. Le scheduler n'a trouvé **aucun nœud compatible** et le signale par un événement :

```
Warning  FailedScheduling  0/2 nodes are available: 2 node(s) didn't match Pod's node affinity/selector.
preemption: 0/2 nodes are available: 2 Preemption is not helpful for scheduling.
```

- `0/2 nodes are available` : aucun des 2 nœuds n'a passé les filtres ;
- `2 node(s) didn't match Pod's node affinity/selector` : la raison, aucun nœud ne porte `disk=nvme` ;
- `Preemption is not helpful` : le scheduler a aussi vérifié s'il pouvait **évincer des Pods moins prioritaires** pour faire de la place. Cela ne servirait à rien, car il ne s'agit pas d'un manque de ressources mais d'un label absent.

Contrairement à `nodeName` (8.1), on a ici un **message explicite**, parce que le scheduler a bien traité le Pod.

**Que se passe-t-il si vous ajoutez ensuite le label `disk=nvme` à un nœud ?**

Le Pod est **planifié automatiquement**, sans rien recréer. Quelques secondes après `kubectl label node tp2 disk=nvme`, les événements montrent `Scheduled` (`Successfully assigned tp2/nvme to tp2`), puis `Pulled`, `Created` et `Started`, et le Pod est `Running` sur `tp2`.

C'est la **boucle de contrôle** du scheduler : un Pod `Pending` reste dans sa file d'attente, et le scheduler le réessaie quand l'état du cluster change (nouveau nœud, label modifié, ressources libérées…). Dès qu'un nœud correspond, le Pod est *bindé*. On n'a jamais à « relancer » un Pod non planifiable : il suffit de corriger le cluster.

### Exercice 8.3 – Node Affinity

Fichier `tp2/08-affinity-app.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: affinity-app
  labels:
    app: affinity-app
spec:
  replicas: 4
  selector:
    matchLabels:
      app: affinity-app
  template:
    metadata:
      labels:
        app: affinity-app
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:     # obligatoire
            nodeSelectorTerms:
            - matchExpressions:
              - key: environment
                operator: In
                values: [prod, staging]
          preferredDuringSchedulingIgnoredDuringExecution:    # préférence
          - weight: 100
            preference:
              matchExpressions:
              - key: environment
                operator: In
                values: [prod]
      containers:
      - name: nginx
        image: nginx:1.27
        resources:
          requests: {cpu: 50m, memory: 32Mi}
```

- `required...` : **filtre**. Seuls les nœuds dont `environment` vaut `prod` **ou** `staging` (opérateur `In`) sont candidats.
- `preferred...` : **score**. Parmi les candidats, un nœud `environment=prod` reçoit un bonus de poids `100` (de 1 à 100) dans le classement du scheduler.

#### Déploiement avant de labelliser les nœuds

J'ai appliqué le Deployment **avant** de poser les labels. C'est une démonstration involontaire mais parlante de la règle obligatoire :

```bash
kubectl apply -f tp2/08-affinity-app.yaml
kubectl rollout status deployment affinity-app      # bloqué, interrompu par Ctrl+C
```

![Rollout bloqué](captures/8.3-rollout-bloque.png)

```bash
kubectl get nodes -L environment
kubectl get pods -l app=affinity-app -o wide
kubectl get events --field-selector involvedObject.kind=Pod,reason=FailedScheduling | tail -3
```

![Sans labels, les 4 Pods sont Pending](captures/8.3-sans-labels.png)

Aucun nœud n'a de label `environment`. Les 4 Pods restent donc **`Pending`**, avec le même message qu'en 8.2 : `0/2 nodes are available: 2 node(s) didn't match Pod's node affinity/selector`. Le rollout reste bloqué à `0 of 4 updated replicas are available`.

Dans la même liste, on voit aussi un ancien `FailedScheduling` du Pod `files` (exercice 7.3) : `pod has unbound immediate PersistentVolumeClaims`. Juste après l'`apply`, la PVC n'était pas encore liée au PV, et le scheduler a attendu la liaison avant de placer le Pod.

#### Labels et répartition

```bash
kubectl label node tp2 environment=prod
kubectl label node tp2-m02 environment=staging
kubectl rollout status deployment affinity-app
kubectl get nodes -L environment
kubectl get pods -l app=affinity-app -o wide
```

![Les 4 Pods sur le nœud prod](captures/8.3-repartition.png)

Dès que les labels sont posés, les 4 Pods en attente sont planifiés **sans être recréés** : ce sont les mêmes noms, avec un `AGE` de 4m18s. Les **4 sont sur `tp2` (`environment=prod`)** :

- les deux nœuds satisfont la règle obligatoire (`prod` et `staging` sont dans la liste), ils sont donc tous deux candidats ;
- au moment du score, `tp2` reçoit le bonus de la préférence (poids 100). Ce bonus l'emporte sur les autres critères de score, comme la répartition équilibrée des ressources, qui auraient sinon étalé les Pods sur les deux nœuds (voir 4.1).

Une préférence **n'est pas une garantie** : si `tp2` avait manqué de CPU ou de mémoire, les Pods seraient partis sur `tp2-m02` au lieu de rester `Pending`.

#### Bonus : IgnoredDuringExecution

On retire le label du nœud `tp2`, qui héberge les 4 Pods :

```bash
kubectl label node tp2 environment-
kubectl get nodes -L environment
kubectl get pods -l app=affinity-app -o wide
```

![Les Pods restent sur tp2 malgré le retrait du label](captures/8.3-ignored.png)

`tp2` ne respecte plus la règle **obligatoire** (il n'a plus de label `environment`), et pourtant les 4 Pods restent **`Running`** sur `tp2`, sans redémarrage ni éviction.

On force ensuite une replanification :

```bash
kubectl rollout restart deployment affinity-app
kubectl rollout status deployment affinity-app
kubectl get pods -l app=affinity-app -o wide
```

![Après replanification, tous les Pods sur tp2-m02](captures/8.3-replanification.png)

Les nouveaux Pods (ReplicaSet `7c9859cd8d`, IP en `10.244.1.x`) sont **tous sur `tp2-m02`**, devenu le seul nœud candidat. Même avec la préférence, `tp2` est désormais **exclu**.

**Ce que signifie `IgnoredDuringExecution`** : le nom se lit en deux parties.

- `RequiredDuringScheduling` / `PreferredDuringScheduling` : la règle est appliquée **au moment de la planification**, quand le scheduler choisit le nœud ;
- `IgnoredDuringExecution` : une fois le Pod en cours d'exécution, la règle **n'est plus vérifiée**. Si les labels du nœud changent ensuite, les Pods déjà placés **ne sont pas expulsés**.

La règle ne s'applique donc qu'aux **nouveaux** Pods (recréation, scale, mise à jour). Ce comportement évite qu'une simple modification de label ne provoque l'arrêt brutal de Pods en production. Pour vider réellement un nœud, on utilise `kubectl drain`, ou un **taint `NoExecute`**, qui, lui, évince les Pods en cours.

#### Nettoyage

```bash
kubectl delete -f tp2/08-affinity-app.yaml
kubectl label node tp2-m02 environment-
kubectl get nodes -L environment,disk
```

![Labels de nœuds nettoyés](captures/8.3-nettoyage.png)

Plus aucun label `environment` ni `disk` sur les nœuds.

#### Questions

**Quelle est la différence entre une règle d'affinité obligatoire et une règle préférentielle ?**

| | Obligatoire (`requiredDuringScheduling...`) | Préférentielle (`preferredDuringScheduling...`) |
|---|---|---|
| Rôle dans le scheduler | **Filtre** : élimine les nœuds non conformes | **Score** : bonus (`weight` 1 à 100) aux nœuds conformes |
| Aucun nœud conforme | Le Pod reste **`Pending`** (`FailedScheduling`), comme au début de cet exercice | Le Pod est **quand même placé** sur un autre nœud |
| Nature | Contrainte stricte | Souhait, une simple pondération |
| Exemple ici | `environment` ∈ {prod, staging} | Préférer `environment=prod` |

Ce n'est qu'au moment du scheduling que les deux règles s'appliquent (voir *IgnoredDuringExecution*).

**Quel avantage apporte `nodeAffinity` par rapport à `nodeSelector` ?**

`nodeSelector` ne sait exprimer qu'une **égalité stricte et obligatoire** (`clé=valeur`, tous les labels avec un ET). `nodeAffinity` est beaucoup plus expressif :

- **des opérateurs** : `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`. On peut donc écrire « prod **ou** staging », « tout sauf les nœuds GPU », « tout nœud qui a un label `zone` » ;
- **le OU** entre plusieurs `nodeSelectorTerms`, et le ET entre les `matchExpressions` d'un même terme ;
- **les règles préférentielles avec poids** : on peut exprimer une préférence sans bloquer le Pod si elle est impossible à satisfaire, alors que `nodeSelector` est toujours bloquant ;
- on peut combiner obligatoire et préférentiel dans le même Pod, comme ici.

`nodeSelector` reste suffisant pour les cas simples, et plus lisible.

**Donnez un cas concret d'utilisation en infrastructure.**

- **Nœuds GPU** : les Pods de calcul ou d'IA **doivent** aller sur un nœud `gpu In [nvidia-a100, nvidia-h100]`, et les autres applications sont tenues à l'écart avec `NotIn` ou un taint, pour ne pas gaspiller ces machines coûteuses.
- **Haute disponibilité multi-zones** : une base de données **doit** être dans la région `topology.kubernetes.io/region=eu-west`, pour des raisons de conformité ou de RGPD, et **préfère** la zone `eu-west-1a`, proche de l'application, tout en acceptant `1b` si `1a` est saturée ou en panne.
- **Matériel hétérogène** : une application d'entrées-sorties intensives **préfère** les nœuds `disk=nvme`, mais peut démarrer sur `ssd` s'ils sont pleins.
- **Séparation des environnements**, comme dans cet exercice : un même cluster avec des nœuds `prod` et `staging`, où les applications critiques préfèrent les nœuds prod, plus puissants, mais peuvent basculer sur staging en cas de maintenance.

---

## Partie 9 : Défi intégration – Le portail intranet

Toute l'architecture est décrite dans des manifests YAML, rangés dans le dossier `tp2/09-intranet/` et appliqués en une seule commande. Les fichiers sont numérotés pour qu'un `kubectl apply -f` du dossier crée d'abord le namespace.

### Architecture et choix de conception

| Composant | Objets | Choix |
|---|---|---|
| **portal** | Deployment (2 replicas) + Service **NodePort 30080** | Un **init container** busybox génère `index.html` dans un `emptyDir` partagé avec nginx (Downward API : nom du Pod et du nœud) |
| **api** | Deployment (3 replicas) + Service ClusterIP | `requests`/`limits`, `readinessProbe`, RollingUpdate `maxSurge: 1` / `maxUnavailable: 0`, `minReadySeconds: 5`, hook `preStop: sleep 5` |
| **files** | Deployment (1 replica) + Service ClusterIP + PV + PVC | PV hostPath avec `nodeAffinity role=storage`, `nodeSelector role=storage`, stratégie `Recreate`, sonde `tcpSocket` |

- **Labels** : tous les objets portent `app=intranet` (validation 1) et un label `component=portal|api|files`. Les Services et les Deployments sélectionnent sur **les deux labels**. Avec `app=intranet` seul, le Service `api` enverrait aussi du trafic vers les Pods portal et files.
- **Zéro downtime pour api** : la combinaison de quatre réglages est nécessaire.
  - `maxUnavailable: 0` : on ne supprime jamais un ancien Pod avant qu'un nouveau soit disponible.
  - `readinessProbe` : un nouveau Pod ne reçoit du trafic qu'une fois qu'il répond réellement.
  - `minReadySeconds: 5` : il doit rester Ready 5 s avant d'être compté comme disponible.
  - `preStop: sleep 5` : quand un ancien Pod est arrêté, il est retiré des EndpointSlices, mais kube-proxy met quelques instants à mettre à jour les règles iptables de chaque nœud. Le `sleep` garde le conteneur actif pendant ce délai, pour que les requêtes encore routées vers lui aboutissent. L'image `whoami` ne contient pas de shell, c'est pourquoi on utilise l'action native `sleep` du hook (activée par défaut depuis Kubernetes 1.30), et non `exec: sleep`.
- **files** : le PV est épinglé au nœud `role=storage` par sa `nodeAffinity`, la leçon de l'exercice 7.3. Le `nodeSelector` du Deployment le dit aussi explicitement. La PVC référence le PV par `volumeName` pour une liaison sans ambiguïté avec le PV `pv-files` de l'exercice 7.3. La stratégie `Recreate` garantit qu'un seul Pod utilise le volume RWO à la fois. La sonde est en `tcpSocket`, car un `GET /` sur un volume vide renverrait 403.

#### Manifests

`tp2/09-intranet/00-namespace.yaml` :

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: intranet
  labels:
    app: intranet
```

`tp2/09-intranet/01-portal.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: portal
  namespace: intranet
  labels:
    app: intranet
    component: portal
spec:
  replicas: 2
  selector:
    matchLabels:
      app: intranet
      component: portal
  template:
    metadata:
      labels:
        app: intranet
        component: portal
    spec:
      initContainers:
      - name: generate-index           # génère la page d'accueil puis se termine
        image: busybox:1.36
        env:
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        command:
        - sh
        - -c
        - |
          cat > /html/index.html <<HTML
          <!DOCTYPE html>
          <html><head><meta charset="utf-8"><title>Portail intranet</title></head>
          <body>
            <h1>Portail intranet</h1>
            <p>Page générée par l'init container le $(date '+%d/%m/%Y à %H:%M:%S')</p>
            <p>Servie par le Pod <b>$POD_NAME</b> sur le nœud <b>$NODE_NAME</b></p>
            <ul><li>API : http://api</li><li>Documents : http://files/pra.txt</li></ul>
          </body></html>
          HTML
        volumeMounts:
        - name: html
          mountPath: /html
      containers:
      - name: nginx
        image: nginx:1.27
        ports:
        - containerPort: 80
        resources:
          requests: {cpu: 50m, memory: 32Mi}
          limits: {cpu: 200m, memory: 128Mi}
        readinessProbe:
          httpGet: {path: /, port: 80}
          periodSeconds: 5
        volumeMounts:
        - name: html
          mountPath: /usr/share/nginx/html
      volumes:
      - name: html
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: portal
  namespace: intranet
  labels:
    app: intranet
    component: portal
spec:
  type: NodePort
  selector:
    app: intranet
    component: portal
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

`tp2/09-intranet/02-api.yaml` (version finale, image `v1.11`) :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: intranet
  labels:
    app: intranet
    component: api
spec:
  replicas: 3
  minReadySeconds: 5                   # un Pod doit rester Ready 5 s avant d'être compté disponible
  progressDeadlineSeconds: 120
  selector:
    matchLabels:
      app: intranet
      component: api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1                      # au plus 1 Pod en plus pendant la mise à jour
      maxUnavailable: 0                # jamais moins de 3 Pods disponibles
  template:
    metadata:
      labels:
        app: intranet
        component: api
    spec:
      containers:
      - name: whoami
        image: traefik/whoami:v1.11
        ports:
        - containerPort: 80
        resources:
          requests: {cpu: 50m, memory: 32Mi}
          limits: {cpu: 100m, memory: 64Mi}
        readinessProbe:
          httpGet: {path: /, port: 80}
          initialDelaySeconds: 2
          periodSeconds: 2
        lifecycle:
          preStop:
            sleep:
              seconds: 5               # laisse kube-proxy retirer le Pod des endpoints avant l'arrêt
---
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: intranet
  labels:
    app: intranet
    component: api
spec:
  type: ClusterIP
  selector:
    app: intranet
    component: api
  ports:
  - port: 80
    targetPort: 80
```

`tp2/09-intranet/03-files.yaml` :

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-intranet-files              # objet du cluster, pas de namespace
  labels:
    app: intranet
    component: files
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /tmp/intranet-files
    type: DirectoryOrCreate
  nodeAffinity:                        # les données n'existent que sur le nœud role=storage
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: role
          operator: In
          values:
          - storage
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-files
  namespace: intranet
  labels:
    app: intranet
    component: files
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  volumeName: pv-intranet-files        # liaison explicite à ce PV
  resources:
    requests:
      storage: 500Mi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: files
  namespace: intranet
  labels:
    app: intranet
    component: files
spec:
  replicas: 1
  strategy:
    type: Recreate                     # volume RWO : on arrête l'ancien Pod avant de lancer le nouveau
  selector:
    matchLabels:
      app: intranet
      component: files
  template:
    metadata:
      labels:
        app: intranet
        component: files
    spec:
      nodeSelector:
        role: storage
      containers:
      - name: nginx
        image: nginx:1.27
        ports:
        - containerPort: 80
        resources:
          requests: {cpu: 50m, memory: 32Mi}
          limits: {cpu: 200m, memory: 128Mi}
        readinessProbe:                # tcpSocket : le volume peut être vide (GET / renverrait 403)
          tcpSocket: {port: 80}
          periodSeconds: 5
        volumeMounts:
        - name: docs
          mountPath: /usr/share/nginx/html
      volumes:
      - name: docs
        persistentVolumeClaim:
          claimName: pvc-files
---
apiVersion: v1
kind: Service
metadata:
  name: files
  namespace: intranet
  labels:
    app: intranet
    component: files
spec:
  type: ClusterIP
  selector:
    app: intranet
    component: files
  ports:
  - port: 80
    targetPort: 80
```

### Préparation

```bash
kubectl delete -f tp2/05-portal.yaml -n tp2     # libère le NodePort 30080
kubectl label node tp2-m02 role=storage
kubectl get nodes -L role
```

Un **NodePort est réservé pour tout le cluster**, et non par namespace : le Service `portal` de l'exercice 5.5 (namespace `tp2`) occupait déjà le port 30080. Sans le supprimer, la création du Service `intranet/portal` aurait été refusée (`provided port is already allocated`).

Le label `role=storage` est posé de manière impérative. Les labels de nœuds décrivent l'infrastructure, et non l'application, et le sujet de la partie 8 procède de la même façon.

### Déploiement

```bash
kubectl apply -f tp2/09-intranet/
kubectl get pods,svc,pv,pvc -n intranet -l app=intranet -o wide
```

![Déploiement de l'intranet](captures/9-deploiement.png)

Capture prise 3 s après l'`apply` : les Pods démarrent (`0/1`, l'un des portal est encore en `Init:0/1`, son init container génère la page), et la PVC est déjà **`Bound`** au PV `pv-intranet-files`. Les Pods `api` sont répartis sur les deux nœuds, et `files` est sur `tp2-m02`.

### Validation 1 : tous les composants `app=intranet` sont Running/Ready

État final, après toutes les manipulations (sortie texte) :

```
$ kubectl get deploy,pods,svc,pvc -n intranet -l app=intranet -o wide
NAME                     READY   UP-TO-DATE   AVAILABLE   AGE   CONTAINERS   IMAGES                 SELECTOR
deployment.apps/api      3/3     3            3           10m   whoami       traefik/whoami:v1.11   app=intranet,component=api
deployment.apps/files    1/1     1            1           10m   nginx        nginx:1.27             app=intranet,component=files
deployment.apps/portal   2/2     2            2           10m   nginx        nginx:1.27             app=intranet,component=portal

NAME                          READY   STATUS    RESTARTS   AGE     IP            NODE
pod/api-c48d967c7-g4tn9       1/1     Running   0          7m45s   10.244.1.34   tp2-m02
pod/api-c48d967c7-lph6f       1/1     Running   0          7m54s   10.244.0.22   tp2
pod/api-c48d967c7-x725h       1/1     Running   0          7m37s   10.244.0.23   tp2
pod/files-6bcb489949-9jld6    1/1     Running   0          3m33s   10.244.1.37   tp2-m02
pod/portal-645bf7d965-65c9r   1/1     Running   0          10m     10.244.0.20   tp2
pod/portal-645bf7d965-67srm   1/1     Running   0          10m     10.244.1.30   tp2-m02

NAME             TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE   SELECTOR
service/api      ClusterIP   10.105.142.224   <none>        80/TCP         10m   app=intranet,component=api
service/files    ClusterIP   10.107.77.107    <none>        80/TCP         10m   app=intranet,component=files
service/portal   NodePort    10.103.47.88     <none>        80:30080/TCP   10m   app=intranet,component=portal

NAME                              STATUS   VOLUME              CAPACITY   ACCESS MODES   STORAGECLASS
persistentvolumeclaim/pvc-files   Bound    pv-intranet-files   1Gi        RWO            manual
```

Les 3 Deployments sont à leur nombre de replicas voulu (`3/3`, `1/1`, `2/2`), et les **6 Pods sont `Running` et `1/1` Ready**.

### Validation 2 : portail accessible depuis le navigateur via le NodePort

Avec le driver podman en mode rootless, les IP des nœuds (`192.168.58.x`) **ne sont pas joignables depuis le poste hôte** (voir 5.5). Pour passer réellement par le NodePort, j'ai ouvert un **tunnel SSH vers le nœud `tp2`**, en utilisant la clé et le port SSH que Minikube publie sur `127.0.0.1` :

```bash
ssh -i ~/.minikube/machines/tp2/id_rsa -p $(podman port tp2 22 | cut -d: -f2) \
    -o StrictHostKeyChecking=no -N -L 30080:192.168.58.2:30080 docker@127.0.0.1
```

Le navigateur ouvre `http://localhost:30080`. Le tunnel transmet la connexion à `192.168.58.2:30080`, le NodePort du nœud `tp2`, où kube-proxy la redirige vers un Pod portal. Contrairement à un `kubectl port-forward`, qui viserait directement un Pod, la requête traverse bien le **NodePort** et le Service.

![Portail intranet dans Firefox](captures/9-navigateur.png)

La page a été **générée par l'init container** (`le 04/12/2026 à 16:53:35`), et elle est servie ici par `portal-645bf7d965-67srm` sur **`tp2-m02`**. La requête est entrée par le nœud `tp2`, et kube-proxy l'a envoyée vers un Pod de l'**autre** nœud : un NodePort ouvre le port sur tous les nœuds et peut router vers n'importe quel Pod du Service, quel que soit le nœud.

### Validation 3 : DNS depuis un Pod portal

```bash
kubectl exec -n intranet deploy/files -- sh -c 'echo "Procedure PRA v1" > /usr/share/nginx/html/pra.txt'
kubectl exec -n intranet deploy/portal -c nginx -- curl -s http://api
kubectl exec -n intranet deploy/portal -c nginx -- curl -s http://files/pra.txt
```

![api joignable par son nom](captures/9-dns-api.png)

- `http://api` répond : `Hostname: api-55cb8fb67b-mvqp5`, et le `RemoteAddr: 10.244.1.30` est l'IP du Pod portal appelant. Le nom court `api` est résolu par CoreDNS grâce au domaine de recherche `intranet.svc.cluster.local` (voir 5.2), puisque le Pod portal est dans le même namespace.
- Le premier essai sur `files/pra.txt` a renvoyé un **404**. Le nom `files` était bien résolu, et c'est nginx du Pod `files` qui répondait, mais la commande `echo` avait été collée deux fois sur la même ligne. Le shell avait donc créé un fichier nommé **`pra.txtkubectl`** :

  ```
  $ kubectl exec -n intranet deploy/files -- ls -la /usr/share/nginx/html/
  -rw-r--r--. 1 root root 17 Dec  4 16:54 pra.txtkubectl
  ```

  Corrigé en renommant le fichier :

  ```bash
  kubectl exec -n intranet deploy/files -- mv /usr/share/nginx/html/pra.txtkubectl /usr/share/nginx/html/pra.txt
  ```

  Ce fichier, créé à 16:54, était toujours présent après une suppression du Pod `files` : c'est une première preuve de persistance.

Après correction, `curl -s http://files/pra.txt` depuis le Pod portal renvoie bien **`Procedure PRA v1`** (voir la capture de la validation 5).

### Validation 4 : zéro downtime pendant une mise à jour de l'API

Trois terminaux :

```bash
# A : boucle d'appels depuis un Pod portal (2 appels par seconde, ERREUR si échec ou timeout de 2 s)
kubectl exec -n intranet deploy/portal -c nginx -- sh -c 'while true; do echo "$(date +%T) $(curl -s -m 2 http://api | grep Hostname || echo ERREUR)"; sleep 0.5; done'

# B : observation des Pods
kubectl get pods -n intranet -l component=api -w

# C : mise à jour déclarative v1.10 -> v1.11
sed -i 's|traefik/whoami:v1.10|traefik/whoami:v1.11|' tp2/09-intranet/02-api.yaml
kubectl apply -f tp2/09-intranet/02-api.yaml
kubectl rollout status deployment api -n intranet
```

![Mise à jour sans interruption](captures/9-zero-downtime.png)

- **Terminal B** : le rolling update se fait **un Pod à la fois** (`maxSurge: 1`). Un nouveau Pod `c48d967c7` est créé (`Pending`, `ContainerCreating`, `Running 0/1`, puis `1/1`), et c'est seulement **ensuite** qu'un ancien Pod `55cb8fb67b` passe en `Terminating` (`maxUnavailable: 0`). Il y a donc toujours au moins 3 Pods prêts. Les anciens Pods affichent `Error` en fin de vie : `whoami` sort avec un code non nul quand il reçoit SIGTERM. Cela n'a aucune incidence, ils étaient déjà retirés du Service.
- **Terminal A** : pendant toute la mise à jour (16:56:24 → 16:56:47), **aucune ligne `ERREUR`**. On voit les réponses passer progressivement des anciens Pods (`55cb8fb67b-…`) aux nouveaux (`c48d967c7-lph6f`, `-g4tn9`, `-x725h`), avec une période où les deux versions répondent en même temps.
- **Terminal C** : `rollout status` suit la progression (`1 out of 3`, `2 out of 3`, `1 old replicas are pending termination`) jusqu'à `successfully rolled out`, en environ 20 s.

### Validation 8 : mise à jour volontairement ratée, puis retour en arrière

```bash
sed -i 's|traefik/whoami:v1.11|traefik/whoami:v9.99|' tp2/09-intranet/02-api.yaml
kubectl apply -f tp2/09-intranet/02-api.yaml
kubectl get pods -n intranet -l component=api
kubectl rollout status deployment api -n intranet --timeout=30s
```

![La mise à jour v9.99 échoue](captures/9-maj-ratee.png)

Le tag `v9.99` n'existe pas : le nouveau Pod `api-584c795785-jhn8v` est en **`ErrImagePull`**, puis en `ImagePullBackOff`. Le rollout reste bloqué à `1 out of 3 new replicas have been updated` (`timed out waiting for the condition`). Les **3 Pods v1.11 restent `Running`**, car avec `maxUnavailable: 0` le Deployment ne supprime aucun ancien Pod tant que le nouveau n'est pas disponible.

Boucle relancée pendant que la mise à jour est en échec :

```bash
kubectl get pods -n intranet -l component=api
kubectl rollout history deployment api -n intranet
```

![La boucle ne voit aucune erreur pendant l'échec](captures/9-maj-ratee-boucle.png)

La boucle (à droite) ne reçoit des réponses que des 3 Pods sains `c48d967c7-…`, **sans aucune erreur**. Le Pod en échec n'a jamais été Ready, donc il n'a jamais été ajouté aux endpoints du Service. L'historique montre 3 révisions : v1.10, v1.11, v9.99.

**Retour en arrière.** J'ai fait le retour en arrière de façon **déclarative** : on remet la bonne image dans le manifest, qui reste ainsi la source de vérité, et on réapplique.

```bash
sed -i 's|traefik/whoami:v9.99|traefik/whoami:v1.11|' tp2/09-intranet/02-api.yaml
kubectl apply -f tp2/09-intranet/02-api.yaml
kubectl rollout status deployment api -n intranet
kubectl get pods -n intranet -l component=api
```

![Retour à v1.11](captures/9-rollback.png)

Le Pod en échec a disparu. Il reste les 3 Pods `c48d967c7` **d'origine**, qui n'ont pas été recréés (`AGE` 5m45s à 6m2s), et `rollout status` répond immédiatement `successfully rolled out`. Le Deployment a reconnu que le template v1.11 correspondait à un **ReplicaSet existant** (`c48d967c7`). Il l'a simplement gardé à 3 replicas et a ramené le ReplicaSet v9.99 à 0, exactement comme le ferait `kubectl rollout undo`.

```
$ kubectl rollout history deployment api -n intranet
REVISION  CHANGE-CAUSE
1         <none>
3         <none>
4         <none>
$ kubectl get rs -n intranet -l component=api
NAME             DESIRED   CURRENT   READY   AGE
api-55cb8fb67b   0         0         0       8m56s     # v1.10
api-584c795785   0         0         0       5m7s      # v9.99
api-c48d967c7    3         3         3       6m17s     # v1.11
```

La révision 2 (v1.11) est devenue la **révision 4** : comme en 4.3, un retour en arrière renumérote la révision réutilisée. Les anciens ReplicaSets sont conservés à 0 pour permettre de futurs retours en arrière.

### Validation 5 : persistance des documents

```bash
kubectl delete pod -n intranet -l component=files
kubectl rollout status deployment files -n intranet
kubectl get pod -n intranet -l component=files -o wide
kubectl exec -n intranet deploy/portal -c nginx -- curl -s http://files/pra.txt
```

![Le document survit à la suppression du Pod](captures/9-persistance.png)

Le nouveau Pod `files-6bcb489949-9jld6` (nouvelle IP `10.244.1.37`) sert toujours **`Procedure PRA v1`**, et la requête passe par le Service `files`, depuis un Pod portal. Le document est stocké dans le PV, et non dans le Pod. C'est la troisième recréation du Pod `files` pendant ce défi, et le fichier a survécu à chacune.

### Validation 6 : placement sur le nœud `role=storage`

```
$ kubectl get nodes -L role
NAME      STATUS   ROLES           AGE   VERSION   ROLE
tp2       Ready    control-plane   47h   v1.37.0
tp2-m02   Ready    <none>          47h   v1.37.0   storage
```

Le Pod `files` est **toujours** sur `tp2-m02`, le seul nœud `role=storage` : à la création (`files-…-98rdx`), puis après chaque recréation (`-gz4sg`, `-9jld6`). Deux mécanismes le garantissent : le `nodeSelector` du Pod, et la `nodeAffinity` du PV. Sur un PV, le scheduler n'a le droit de placer le Pod que sur un nœud où le volume est accessible.

### Validation 7 : schéma réseau

Informations relevées :

```bash
kubectl get nodes -o wide
kubectl get pods -n intranet -o wide
kubectl get svc,endpointslices -n intranet
```

![Informations pour le schéma](captures/9-schema-infos.png)

Cette capture a été prise pendant la mise à jour ratée : le Pod `api-584c795785-jhn8v` (`ImagePullBackOff`, IP `10.244.1.35`) **n'apparaît pas** dans l'EndpointSlice `api`, qui ne contient que les 3 Pods Ready. Le schéma ci-dessous représente l'état final.

![Schéma réseau du portail intranet](captures/9-schema-reseau.png)

*(Source vectorielle : `captures/9-schema-reseau.svg`.)*

**Chemin d'une requête navigateur → NodePort → Pod portal :**

1. Firefox ouvre `http://localhost:30080`. Le tunnel SSH, ouvert sur le port SSH du nœud que podman publie sur `127.0.0.1`, transmet la connexion au nœud `tp2`.
2. Le paquet arrive sur `192.168.58.2:30080`, le NodePort du nœud `tp2`. Aucun processus n'écoute sur ce port, ce sont les règles iptables de kube-proxy qui l'interceptent (`PREROUTING` → `KUBE-SERVICES` → `KUBE-NODEPORTS`).
3. La chaîne `KUBE-EXT`/`KUBE-SVC` du Service `portal` choisit **au hasard** l'un des 2 endpoints (règle `statistic` avec une probabilité de 0.5), puis la chaîne `KUBE-SEP` correspondante applique un **DNAT** vers `IP_du_Pod:80`. Le paquet est aussi marqué pour **masquerade** (`KUBE-MARK-MASQ`), car il vient de l'extérieur.
4. Deux cas :
   - (a) le Pod `10.244.0.20` est sur le même nœud : le paquet est livré localement via le bridge et la paire veth du Pod ;
   - (b) le Pod `10.244.1.30` est sur `tp2-m02` : le nœud `tp2` route le paquet vers `192.168.58.3`, grâce à la route posée par **kindnet** pour `10.244.1.0/24`. Le SNAT garantit que la réponse repasse par `tp2`.
5. nginx répond. La réponse suit le chemin inverse, et **conntrack** annule le DNAT et le SNAT, si bien que le navigateur voit la réponse venir de `localhost:30080`.

Les appels internes, en bleu sur le schéma (portal → `http://api`, `http://files`), suivent le même principe sans NodePort : résolution DNS par CoreDNS (`10.96.0.10`) vers la **ClusterIP**, puis DNAT par kube-proxy vers l'un des endpoints.

---

## Questions de révision

### 1. Pod vs Deployment : pourquoi ne jamais déployer de Pod « nu » en production ?

Un Pod nu n'a **aucun contrôleur** qui veille sur lui :

- **pas d'auto-réparation** : si le Pod est supprimé, évincé (manque de ressources, drain) ou si son nœud tombe, **personne ne le recrée**. Un conteneur qui plante est bien redémarré par le kubelet sur le même nœud, mais le Pod lui-même n'est jamais replanifié ailleurs. En 3.1, à l'inverse, le ReplicaSet recrée immédiatement un Pod supprimé ;
- **pas de mise à l'échelle** : un seul exemplaire, donc aucune haute disponibilité ni répartition de charge ;
- **pas de mise à jour progressive** : la plupart des champs du `spec` d'un Pod sont **immuables**. Pour changer l'image, il faut supprimer puis recréer le Pod, ce qui entraîne une coupure, et il n'y a ni historique ni retour en arrière.

Le **Deployment** apporte tout cela en gérant des ReplicaSets : nombre de replicas garanti, rolling update sans interruption (validation 4), et rollback (4.3 et validation 8). Les Pods sont **jetables** : on décrit un état voulu, et c'est le contrôleur qui crée et remplace les Pods.

### 2. ReplicaSet vs Deployment : quelle fonctionnalité le Deployment ajoute-t-il ?

Le **ReplicaSet** garantit seulement qu'**un nombre donné de Pods identiques** existent (boucle de contrôle, voir 3.1). Si on modifie son template, **les Pods existants ne sont pas mis à jour** : seuls les Pods créés ensuite utilisent le nouveau template.

Le **Deployment** ajoute la **gestion des versions** au-dessus des ReplicaSets :

- **mise à jour déclarative** : un nouveau template produit un **nouveau ReplicaSet**, et le Deployment fait passer progressivement les replicas de l'ancien au nouveau ;
- **stratégies** : `RollingUpdate`, réglable avec `maxSurge`/`maxUnavailable` (4.2, défi), ou `Recreate` (4.4) ;
- **historique des révisions** et **retour en arrière** (`rollout history`/`undo`), grâce aux anciens ReplicaSets conservés à 0 replica ;
- **suivi et blocage** des mises à jour : `rollout status`, `pause`/`resume`, `progressDeadlineSeconds`, et l'arrêt automatique d'une mise à jour ratée sans casser l'existant (4.3, validation 8).

### 3. Labels : comment un Service et un ReplicaSet retrouvent-ils « leurs » Pods ?

Il n'y a **aucun lien direct** (ni nom ni ID) entre ces objets : tout passe par des **labels** posés sur les Pods et des **sélecteurs**, qui sont des requêtes sur ces labels, évaluées en continu.

- **ReplicaSet** : `spec.selector` (`matchLabels`/`matchExpressions`) doit correspondre aux labels du `template`. Le contrôleur **compte** les Pods qui correspondent au sélecteur et en crée ou supprime pour atteindre `replicas`. Il pose aussi un `ownerReference` sur les Pods qu'il possède. Un Pod dont on retire le label sort du ReplicaSet, qui le remplace (3.2). Un Pod nu portant les bons labels peut à l'inverse être « adopté ». Le Deployment ajoute le label `pod-template-hash` pour que chaque ReplicaSet ne sélectionne que les Pods de sa version.
- **Service** : `spec.selector` (égalité uniquement). Le contrôleur d'EndpointSlices liste les Pods qui correspondent **et qui sont Ready**, et inscrit leurs IP:port dans les EndpointSlices du Service. kube-proxy transforme ensuite ces endpoints en règles iptables. Avec un mauvais sélecteur, le Service n'a **aucun endpoint**, et les connexions sont rejetées (5.4).

Les deux sont **indépendants** : un même Pod peut être sélectionné par plusieurs Services. Dans le défi, le sélecteur double `app=intranet` + `component=api` évite que le Service `api` ne capte aussi les Pods portal et files.

### 4. Services : tableau comparatif ClusterIP / NodePort / LoadBalancer

| | **ClusterIP** (par défaut) | **NodePort** | **LoadBalancer** |
|---|---|---|---|
| Accessible depuis | L'intérieur du cluster uniquement | L'extérieur : `IP_d'un_nœud:nodePort` | L'extérieur : une IP publique ou externe dédiée |
| Adresse | IP virtuelle stable (ici `10.96.0.0/12`) + nom DNS | ClusterIP + un port **30000 à 32767** ouvert sur **tous** les nœuds | ClusterIP + NodePort + équilibreur externe |
| Fonctionnement | Règles kube-proxy (DNAT) vers les endpoints | En plus : chaîne `KUBE-NODEPORTS` sur chaque nœud | Le cloud provider (ou MetalLB, `minikube tunnel`) crée un LB qui envoie vers les NodePorts ou les Pods |
| Inclut | — | Un ClusterIP | Un NodePort et un ClusterIP |
| Usage type | Communication interne (api, files, bases de données) | Tests, labs, exposition simple sans LB (portal du défi) | Exposition en production dans un cloud |
| Limites | Pas d'accès externe | Ports hauts non standards, il faut connaître l'IP d'un nœud, pas de HA du point d'entrée, plage limitée et réservée pour tout le cluster | Nécessite une infrastructure compatible, un coût par Service, en `<pending>` sur un cluster nu |

On utilise souvent un **Ingress** ou une **Gateway API** devant des ClusterIP, pour mutualiser un seul LoadBalancer entre plusieurs applications HTTP.

### 5. Réseau : trajet d'un paquet entre un Pod client et un Pod derrière un Service ClusterIP

Exemple : un Pod portal (`10.244.1.30`) fait `curl http://api`.

1. **Résolution DNS** : le Pod interroge CoreDNS (`nameserver 10.96.0.10` de son `/etc/resolv.conf`). Grâce aux domaines de recherche (`intranet.svc.cluster.local`…), `api` devient `api.intranet.svc.cluster.local`, et la réponse est la **ClusterIP** `10.105.142.224`.
2. **Émission** : le paquet `10.244.1.30 → 10.105.142.224:80` sort du conteneur par l'interface `eth0` du Pod, une paire **veth**, et arrive dans le namespace réseau du **nœud**.
3. **Interception par kube-proxy (iptables)** : dans `PREROUTING`, la chaîne `KUBE-SERVICES` reconnaît la ClusterIP et saute vers `KUBE-SVC-…`. Celle-ci choisit un endpoint **au hasard** (règles `statistic` 1/3, 1/2, 1 pour 3 Pods), puis `KUBE-SEP-…` applique un **DNAT** : la destination devient par exemple `10.244.0.22:80`. La ClusterIP n'existe sur aucune interface, elle n'est qu'une règle de traduction.
4. **Routage** :
   - si le Pod cible est **sur le même nœud**, le paquet est livré directement par la veth du Pod cible ;
   - s'il est **sur un autre nœud** (ici `10.244.0.0/24` sur `tp2`), la table de routage, remplie par le **CNI kindnet**, envoie le paquet vers l'IP de ce nœud (`192.168.58.2`). Le CNI garantit que **tous les Pods se joignent sans NAT**, avec leurs vraies IP.
5. **Livraison** : le nœud cible transmet le paquet au Pod `10.244.0.22`, qui voit comme source l'IP réelle du client, `10.244.1.30` (le `RemoteAddr` affiché par whoami).
6. **Retour** : la réponse `10.244.0.22 → 10.244.1.30` revient par le routage inverse. Sur le nœud client, **conntrack** applique le DNAT inverse : le client voit la réponse venir de `10.105.142.224:80`, l'adresse qu'il avait contactée.

### 6. Volumes : emptyDir, hostPath et PV/PVC selon leur durée de vie

| Type | Durée de vie | Lié à | Survit à… | Usage |
|---|---|---|---|---|
| **emptyDir** | **Celle du Pod** : créé vide à son démarrage, détruit à sa suppression | Au Pod, stocké sur le nœud | Au redémarrage d'un **conteneur**, mais **pas** à la suppression ou au remplacement du Pod (7.1) | Partage entre conteneurs d'un Pod (sidecar 2.1, init container du portal), cache, fichiers temporaires |
| **hostPath** | **Celle du nœud** (du dossier sur son disque) | Au **nœud** | À la suppression du Pod, mais **pas** à un déplacement sur un autre nœud ni à la perte du nœud (7.2) | Composants système (DaemonSets kube-proxy, CNI, logs). À éviter pour les applications |
| **PV/PVC** | **Indépendante** des Pods : celle de la PVC, voire au-delà selon la `reclaimPolicy` (`Retain`) | Au **cluster** (stockage géré à part) | À la suppression, au remplacement et au déplacement du Pod. Avec un backend réseau, même à la perte d'un nœud (7.3, validation 5) | Données applicatives persistantes (bases de données, documents) |

Ordre croissant de durée de vie : **emptyDir < hostPath < PV/PVC**.

### 7. Scheduling : nodeName, nodeSelector, nodeAffinity

| | **nodeName** | **nodeSelector** | **nodeAffinity** |
|---|---|---|---|
| Principe | Désigne **un nœud par son nom** | Le nœud doit porter **tous** les labels `clé=valeur` | Expressions sur les labels, obligatoires et/ou préférentielles |
| Scheduler | **Contourné** : le kubelet du nœud prend le Pod directement | Utilisé (filtre) | Utilisé (filtre et score) |
| Avantages | Simple, déterministe, fonctionne sans scheduler (débogage, scheduler personnalisé) | Simple et lisible. Cible une **caractéristique** du nœud, pas une machine | Très expressif : `In`, `NotIn`, `Exists`, `Gt`/`Lt`, OU entre termes, **préférences pondérées** |
| Limites | Aucune vérification : nœud inexistant ⇒ `Pending` à vie **sans message** (8.1), pas de contrôle des ressources ni des taints, pas de replanification, couplage en dur à un nom | Égalité stricte et ET uniquement, **toujours bloquant** : `Pending` si aucun nœud ne correspond (8.2) | Plus verbeux. La partie `required` peut aussi bloquer. `IgnoredDuringExecution` : un changement de label n'évince pas les Pods déjà placés (8.3) |

Dans tous les cas, ces règles **attirent** un Pod vers des nœuds. Pour **repousser** les Pods d'un nœud, on utilise les **taints et tolerations**. Pour placer des Pods les uns par rapport aux autres, on utilise `podAffinity`/`podAntiAffinity` et `topologySpreadConstraints`.

### 8. Architecture : du manifest de Deployment jusqu'au démarrage du conteneur

1. **`kubectl apply -f deploy.yaml`** : kubectl lit le kubeconfig, convertit le YAML en JSON et envoie une requête HTTPS (`POST` ou `PATCH`, *server-side apply*) à l'**API server**.
2. **API server** : **authentification** (certificat client), **autorisation** (RBAC), **contrôleurs d'admission** (valeurs par défaut, quotas, Pod Security…), **validation** du schéma, puis **écriture dans etcd**. C'est le seul composant qui parle à etcd.
3. **Controller manager, contrôleur Deployment** : il surveille (*watch*) les Deployments, voit le nouvel objet et crée un **ReplicaSet** (avec le label `pod-template-hash`).
4. **Controller manager, contrôleur ReplicaSet** : il voit le ReplicaSet, compte 0 Pod pour N voulus, et crée **N objets Pod** via l'API server. Ces Pods n'ont pas encore de `nodeName`, ils sont `Pending`.
5. **kube-scheduler** : il surveille les Pods sans nœud. Il **filtre** les nœuds (ressources demandées, nodeSelector/affinity, taints, volumes…), **note** ceux qui restent (préférences, équilibrage) et écrit le choix via un *binding* : `spec.nodeName` est rempli (événement `Scheduled`).
6. **kubelet du nœud choisi** : il surveille les Pods qui lui sont attribués, et pour chacun :
   - prépare les **volumes** (emptyDir, montage du PV…) ;
   - demande au **runtime** (containerd, via la CRI) de créer la **sandbox** du Pod (conteneur `pause`, namespaces réseau et IPC) ;
   - appelle le **plugin CNI** (kindnet), qui crée la paire veth et attribue l'**IP du Pod** dans le podCIDR du nœud ;
   - fait **tirer l'image** si nécessaire (`Pulled`) ;
   - lance les **init containers** un par un, chacun devant se terminer avec succès ;
   - lance enfin les **conteneurs** principaux (`Created`, `Started`).
7. **Suivi** : le kubelet exécute les **sondes** et remonte le statut (`Running`, `Ready`) à l'API server. Quand le Pod est Ready, le contrôleur d'EndpointSlices l'ajoute aux Services qui le sélectionnent, et **kube-proxy** met à jour les règles iptables sur tous les nœuds. Le Pod reçoit alors du trafic.

Chaque composant ne fait que **surveiller l'API server et réconcilier** son morceau d'état : c'est le modèle déclaratif et les boucles de contrôle de Kubernetes.

---

## Nettoyage

### 1. Suppression des namespaces

```bash
kubectl delete namespace tp2 prod intranet
kubectl get ns
```

![Suppression des namespaces](captures/nettoyage-namespaces.png)

La suppression prend environ 49 s : comme en 6.3, le namespace passe en `Terminating` pendant que tout son contenu est supprimé en cascade (Deployments, ReplicaSets, Pods, Services, PVC…). Il ne reste que les namespaces système.

### 2. Suppression des PersistentVolumes

```bash
kubectl get pv
```

![Les PV survivent à leurs namespaces](captures/nettoyage-pv-released.png)

Les 2 PV **existent toujours** : un PV est un objet **du cluster**, et non d'un namespace. La suppression des PVC, avec leurs namespaces, les a fait passer en **`Released`**. Ils gardent la trace de leur ancienne PVC (`CLAIM tp2/pvc-files`, `intranet/pvc-files`), mais ne sont plus liés. À cause de la `reclaimPolicy: Retain`, Kubernetes ne les supprime pas et ne les rend pas réutilisables (ils ne repassent pas en `Available`), car ils peuvent encore contenir des données. C'est à l'administrateur de décider.

```bash
kubectl delete pv pv-files pv-intranet-files
kubectl get pv
```

![Suppression des PV](captures/nettoyage-pv.png)

Supprimer l'objet PV ne supprime pas les fichiers sur le nœud (`/tmp/pv-files`, `/tmp/intranet-files`). Ici, ils disparaissent avec les conteneurs des nœuds à l'étape suivante.

### 3. Arrêt et suppression du profil `tp2`

```bash
minikube stop -p tp2
minikube delete -p tp2
minikube profile list
```

![Suppression du profil tp2](captures/nettoyage-profil.png)

Les 2 nœuds sont arrêtés, puis leurs conteneurs podman (`tp2`, `tp2-m02`) et leurs dossiers dans `~/.minikube/machines/` sont supprimés (`Removed all traces of the "tp2" cluster`). Il ne reste que le profil `minikube` du TP1, arrêté.
