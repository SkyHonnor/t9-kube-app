# Guide complet des manifestes Kubernetes & Helm dans `kube/`

Ce document explique **toutes les ressources**, **tous les champs** utilisés dans le dossier `kube/`, ainsi que **toutes les possibilités / valeurs alternatives** offertes par Kubernetes et Helm.

---

## 1. Structure du Chart Helm (`Chart.yaml` & `values.yaml`)

Le dossier `kube/` est un **Chart Helm** généré par Kompose (`kompose convert -c -o ./kube`). Un Helm Chart est un package complet qui regroupe tout ce qu'il faut pour **versionner**, **paramétrer**, **déployer** (`helm install`), **mettre à jour** (`helm upgrade`) et **revenir en arrière** (`helm rollback`) sur une application Kubernetes en une seule commande.

### Arborescence standard d'un Helm Chart

```text
mon-chart/
├── Chart.yaml          # (Obligatoire) Carte d'identité : nom, version, description, dépendances
├── values.yaml         # Valeurs de configuration par défaut injectées dans les templates
├── templates/          # (Obligatoire) Tous les manifestes Kubernetes (Deployment, Service, Ingress, PVC, Secret, ConfigMap…)
│   ├── _helpers.tpl    # Fonctions/snippets réutilisables dans les templates (ex: génération de labels)
│   └── NOTES.txt       # Message affiché dans le terminal juste après `helm install`
├── charts/             # (Optionnel) Sous-charts / dépendances (ex: un chart MySQL ou Redis tout prêt)
├── Chart.lock          # (Optionnel) Fige les versions exactes des dépendances (comme package-lock.json)
├── values.schema.json  # (Optionnel) Valide le format de values.yaml (types, champs obligatoires)
└── .helmignore         # (Optionnel) Fichiers à exclure lors du packaging (comme .gitignore)
```

### Champs de `Chart.yaml`

| Champ | Rôle | Valeurs possibles / Notes |
| --- | --- | --- |
| `apiVersion` | Version du format Helm | `v2` (Helm 3, recommandé) ou `v1` (Helm 2, obsolète) |
| `name` | Nom du chart | Lettres minuscules, chiffres et tirets (ex. `sample-app`). *Attention : `./kube` généré par Kompose est invalide pour `helm install`.* |
| `description` | Courte description du chart | Texte libre |
| `type` *(optionnel)* | Type de chart | `application` (défaut, déployable) ou `library` (templates réutilisables uniquement) |
| `version` | Version du chart | Format SemVer (`MAJOR.MINOR.PATCH`, ex. `0.0.1`) |
| `appVersion` *(optionnel)* | Version de l'application déployée | Texte libre (ex. `"1.2.0"`) |
| `keywords` | Mots-clés de recherche | Liste de chaînes |
| `sources` | URLs des dépôts de code source | Liste d'URLs |
| `home` | URL du site officiel du projet | URL |
| `dependencies` *(optionnel)* | Autres charts requis (ex. Bitnami MySQL) | Liste `{ name, version, repository }` |

### À quoi sert `values.yaml` ? (vs `.env`)

Dans l'idée, `values.yaml` ressemble à un fichier `.env`, mais en plus puissant et structuré en YAML : il sert à **remplir les templates** dans `templates/` (`{{ .Values.app.replicas }}`, `{{ .Values.app.image }}`, etc.) **avant** d'envoyer les manifestes à Kubernetes.

Cela permet de déployer le même chart sur plusieurs environnements (dev, staging, prod) sans toucher aux templates :
```bash
helm upgrade --install mon-app ./kube -f values-prod.yaml
helm upgrade --install mon-app ./kube --set app.replicas=5
```

> **Attention aux secrets** : contrairement à un `.env` local ignoré par Git, `values.yaml` est généralement versionné dans le dépôt. On y met des valeurs par défaut, mais **pas de vrais mots de passe de production** (utiliser plutôt des `Secret` Kubernetes ou des fichiers séparés non commités).

---

## 2. Anatomie commune à tous les objets Kubernetes

Chaque fichier YAML dans `templates/` décrit une ressource Kubernetes avec 4 blocs racine :

- **`apiVersion`** : Groupe et version de l'API Kubernetes :
  - `v1` (groupe *core*) : `Pod`, `Service`, `PersistentVolumeClaim`, `ConfigMap`, `Secret`, `Namespace`
  - `apps/v1` : `Deployment`, `StatefulSet`, `DaemonSet`, `ReplicaSet`
  - `networking.k8s.io/v1` : `Ingress`, `NetworkPolicy`
  - `batch/v1` : `Job`, `CronJob`
  - `autoscaling/v2` : `HorizontalPodAutoscaler`
- **`kind`** : Type exact de la ressource (`Deployment`, `Service`, `PersistentVolumeClaim`, etc.).
- **`metadata`** : Identité de la ressource :
  - `name` : Nom unique dans le namespace (sert aussi de nom DNS pour les Services).
  - `namespace` *(optionnel)* : Cloisonnement logique (par défaut `default`).
  - `labels` : Paires `clé: valeur` indexées, utilisées par les `selector` pour lier les ressources entre elles (ex. Service -> Pods).
  - `annotations` : Paires `clé: valeur` **non indexées**, utilisées pour stocker des métadonnées d'outils (Kompose, Traefik, Prometheus, Cert-Manager…).
- **`spec`** : L'état désiré que Kubernetes s'efforce de maintenir en permanence.

---

## 3. `Deployment` (`app-deployment.yaml`, `db-deployment.yaml`, `traefik-deployment.yaml`)

Un **Deployment** gère des Pods sans état (*stateless*) ou simples via un `ReplicaSet`, en assurant l'auto-réparation (*self-healing*), la montée en charge (*scaling*) et les mises à jour progressives.

### 3.1. `spec.replicas`
- Nombre de copies (Pods) souhaitées (ex. `1`, `3`, `10`).
- Peut être piloté automatiquement par un `HorizontalPodAutoscaler` (HPA) selon le CPU/RAM.

### 3.2. `spec.selector`
Définit quels Pods appartiennent au Deployment :
- **`matchLabels`** : Correspondance exacte (`clé: valeur`). Doit correspondre aux `template.metadata.labels`.
- **`matchExpressions`** *(alternative avancée)* : Opérateurs `In`, `NotIn`, `Exists`, `DoesNotExist`.

### 3.3. `spec.strategy` (Stratégie de mise à jour)
| Type | Comportement | Quand l'utiliser |
| --- | --- | --- |
| **`RollingUpdate`** *(défaut)* | Remplace les Pods progressivement sans coupure de service. Configurable avec `maxUnavailable` (ex. `25%` ou `1`) et `maxSurge` (ex. `25%` ou `1`). | Applications web stateless (`app`, `traefik`). |
| **`Recreate`** | Supprime **tous** les anciens Pods avant de créer les nouveaux (courte coupure). | Obligatoire quand un Pod monte un volume `ReadWriteOnce` (`db`), car 2 Pods ne peuvent pas le monter simultanément sur deux nœuds différents. |

### 3.4. `spec.template.spec` (Configuration du Pod)

#### `containers`
Un Pod peut contenir un ou plusieurs conteneurs (ex. conteneur principal + *sidecar*).
- **`name`** : Nom du conteneur dans le Pod.
- **`image`** : Image OCI/Docker (`nom:tag`, ex. `mysql:8.0`, `ghcr.io/org/app:1.0`).
- **`imagePullPolicy`** *(optionnel)* :
  - `Always` : Télécharge systématiquement l'image (défaut si le tag est `:latest` ou absent).
  - `IfNotPresent` : Télécharge uniquement si absente du nœud (défaut si un tag précis comme `:8.0` est fourni).
  - `Never` : N'utilise que l'image déjà présente localement sur le nœud (utile avec Minikube/Kind pour une image locale `app`).
- **`command` vs `args`** :
  - `command` remplace l'`ENTRYPOINT` du Dockerfile.
  - `args` remplace le `CMD` du Dockerfile (arguments passés à l'`ENTRYPOINT`, comme `--default-authentication-plugin=mysql_native_password` ou les flags Traefik).
- **`ports`** :
  - `containerPort` : Port écouté dans le conteneur.
  - `protocol` : `TCP` *(défaut)*, `UDP`, ou `SCTP`.
  - `name` : Nom optionnel du port (permet d'y faire référence dans un `Service` via `targetPort: http`).
- **`env` & `envFrom`** (Variables d'environnement) :
  - Valeur directe : `name` + `value` *(toujours une chaîne de caractères, d'où `"true"` et `"3306"` entre guillemets)*.
  - Depuis un **ConfigMap** ou un **Secret** *(recommandé en production)* :
    ```yaml
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
    ```
  - Depuis les métadonnées du Pod (*Downward API*) : `valueFrom.fieldRef` (ex. IP du Pod, nom du nœud).
  - Injection en masse : `envFrom` avec `configMapRef` ou `secretRef`.
- **`resources`** *(fortement recommandé)* :
  - `requests` (`cpu`, `memory`) : Ressources minimales garanties pour placer le Pod sur un nœud.
  - `limits` (`cpu`, `memory`) : Plafond maximal (dépassement RAM = `OOMKilled`, dépassement CPU = throttling).

#### Sondes de santé (`livenessProbe`, `readinessProbe`, `startupProbe`)
| Type de sonde | Rôle | Effet en cas d'échec |
| --- | --- | --- |
| **`livenessProbe`** | Vérifie si le conteneur est toujours vivant (non bloqué/deadlock). | Kubernetes **redémarre** le conteneur. |
| **`readinessProbe`** | Vérifie si le conteneur est prêt à recevoir du trafic réseau. | Le Pod est **retiré** du `Service` (aucune requête envoyée) sans être redémarré. |
| **`startupProbe`** | Vérifie que le démarrage lent est terminé (désactive liveness/readiness tant qu'elle ne réussit pas). | Redémarre le conteneur après `failureThreshold * periodSeconds`. |

**4 méthodes de vérification possibles :**
1. **`exec`** : Exécute une commande dans le conteneur (succès si code de retour `0`) — *utilisé dans `db-deployment.yaml` avec `mysqladmin ping`*.
2. **`httpGet`** : Envoie une requête HTTP GET sur un `path` et un `port` (succès si code `200`–`399`).
3. **`tcpSocket`** : Tente d'ouvrir une connexion TCP sur un `port`.
4. **`grpc`** : Appelle le protocole de health-check gRPC standard.

**Paramètres temporels des sondes :**
- `initialDelaySeconds` : Attente avant le premier test (défaut `0`).
- `periodSeconds` : Fréquence des tests (défaut `10s`).
- `timeoutSeconds` : Délai d'expiration d'un test (défaut `1s`, ici `5s`).
- `successThreshold` : Nombre de succès consécutifs pour redevenir sain (défaut `1`).
- `failureThreshold` : Nombre d'échecs consécutifs avant action (défaut `3`, ici `10`).

#### `restartPolicy`
| Valeur | Comportement | Ressources compatibles |
| --- | --- | --- |
| **`Always`** | Redémarre toujours le conteneur à son arrêt. | `Deployment`, `StatefulSet`, `DaemonSet`, `Pod` |
| **`OnFailure`** | Redémarre uniquement si le code de sortie est ≠ `0`. | `Job`, `CronJob`, `Pod` |
| **`Never`** | Ne redémarre jamais. | `Job`, `CronJob`, `Pod` |

#### `volumes` et `volumeMounts`
Un volume est déclaré au niveau du Pod (`spec.volumes`) puis monté dans un conteneur (`containers[].volumeMounts`).
Types de volumes courants :
- **`persistentVolumeClaim`** : Stockage persistant survivant à la suppression du Pod *(utilisé pour MySQL)*.
- **`configMap`** : Monte des fichiers de configuration (ex. `nginx.conf`, scripts SQL d'init).
- **`secret`** : Monte des certificats TLS ou fichiers sensibles en mémoire (`tmpfs`).
- **`emptyDir`** : Dossier temporaire vide créé avec le Pod et détruit avec lui (cache, partage entre conteneurs d'un même Pod).
- **`hostPath`** : Monte un dossier direct du nœud hôte (à éviter en production sauf besoin système).

---

## 4. `Service` (`app-service.yaml`, `traefik-service.yaml`)

Les Pods sont éphémères et changent d'IP à chaque redémarrage. Un **Service** fournit une **IP stable**, un **nom DNS interne** (`<nom-service>.<namespace>.svc.cluster.local`) et du **load balancing** vers les Pods sélectionnés.

### Types de Service (`spec.type`)
| Type | Portée | Description |
| --- | --- | --- |
| **`ClusterIP`** *(défaut si omis)* | Interne au cluster uniquement | Attribue une IP virtuelle interne. C'est le type implicite dans `app-service.yaml` et `traefik-service.yaml`. |
| **`NodePort`** | Externe via l'IP des nœuds | Ouvre un port statique (`30000`–`32767`) sur chaque nœud du cluster. |
| **`LoadBalancer`** | Externe via le cloud/cluster | Provisionne un répartiteur de charge externe (AWS ELB, GCP LB, MetalLB, k3s ServiceLB…). |
| **`ExternalName`** | Redirection DNS | Renvoie un enregistrement `CNAME` vers un domaine externe (sans proxy ni sélecteur). |
| **Headless (`clusterIP: None`)** | Interne (DNS direct) | Renvoie directement les IPs de tous les Pods (utilisé avec `StatefulSet`). |

### Ports (`spec.ports`)
- **`port`** : Port exposé par le Service lui-même.
- **`targetPort`** : Port (ou nom de port) sur le conteneur du Pod cible.
- **`nodePort`** *(si `NodePort` ou `LoadBalancer`)* : Port ouvert sur le nœud hôte (`30000`–`32767`).
- **`protocol`** : `TCP` *(défaut)*, `UDP`, `SCTP`.

---

## 5. `PersistentVolumeClaim` (`db-data-persistentvolumeclaim.yaml`, `db-claim1-persistentvolumeclaim.yaml`)

Un **PVC** est une demande d'espace disque persistante. Kubernetes la lie automatiquement à un **PersistentVolume (PV)** existant ou créé dynamiquement par une `StorageClass`.

### Modes d'accès (`spec.accessModes`)
| Mode | Abréviation | Signification |
| --- | --- | --- |
| **`ReadWriteOnce`** | `RWO` | Lecture/écriture par **un seul nœud** à la fois (plusieurs Pods sur ce même nœud peuvent y accéder). Standard pour les disques cloud (EBS, PD) et bases de données. |
| **`ReadOnlyMany`** | `ROX` | Lecture seule par **plusieurs nœuds** simultanément. |
| **`ReadWriteMany`** | `RWX` | Lecture/écriture par **plusieurs nœuds** simultanément (nécessite NFS, CephFS, EFS…). |
| **`ReadWriteOncePod`** | `RWOP` | Lecture/écriture strictement limitée à **un seul Pod** dans tout le cluster. |

### Autres champs possibles dans `spec`
- **`resources.requests.storage`** : Taille demandée (`Mi` = Mébioctets, `Gi` = Gibioctets, `Ti` = Tébioctets).
- **`storageClassName`** : Choisit le type de disque (ex. `standard`, `gp3`, `local-path`, `nfs`). Si omis, utilise la `StorageClass` par défaut du cluster.
- **`volumeMode`** : `Filesystem` *(défaut, monté comme un dossier)* ou `Block` *(périphérique bloc brut)*.

---

## 6. Points d'attention sur cette conversion Kompose

Kompose traduit `docker-compose.yml` de façon littérale, ce qui laisse quelques éléments à ajuster pour un déploiement fonctionnel sur Kubernetes :

1. **Service `db` manquant** : `app-deployment.yaml` utilise `DB_HOST: db`, mais aucun `db-service.yaml` n'a été généré (probablement car le port 3306 n'était pas exposé dans `docker-compose.yml`). Il faudra créer un `Service` nommé `db` exposant le port `3306` vers les Pods `io.kompose.service: db`.
2. **Nom du Chart dans `Chart.yaml`** : `name: ./kube` contient `./`, ce que Helm refuse. Renommez-le en `sample-app` (ou `kube`).
3. **Image locale `image: app`** : Sans préfixe de registry et sans tag, Kubernetes tentera de la télécharger depuis Docker Hub (`imagePullPolicy: Always`). Poussez l'image sur un registry ou chargez-la dans votre cluster local avec `imagePullPolicy: IfNotPresent` / `Never`.
4. **Traefik en mode Docker** : `traefik-deployment.yaml` contient `--providers.docker=true`, qui cherche le socket Docker (`/var/run/docker.sock`) absent dans Kubernetes. Sur Kubernetes, on utilise plutôt un **Ingress** (avec `--providers.kubernetesingress` ou l'Ingress Controller déjà installé sur le cluster).
5. **Secrets en clair** : `APP_KEY`, `DB_PASSWORD`, `MYSQL_ROOT_PASSWORD` sont en clair dans les Deployments. Bonne pratique : les déplacer dans un objet `Secret` Kubernetes.
6. **Scripts d'initialisation (`db-claim1`)** : Monter un PVC vide sur `/docker-entrypoint-initdb.d` ne contiendra pas vos scripts `.sql` locaux. Utilisez plutôt un `ConfigMap` contenant vos scripts SQL.

---

## 7. Commandes utiles

```bash
# Vérifier le rendu YAML du chart Helm sans rien déployer
helm template mon-release ./kube

# Déployer ou mettre à jour le chart Helm
helm upgrade --install mon-release ./kube

# Appliquer directement les manifestes (sans Helm)
kubectl apply -f ./kube/templates/

# Observer l'état des ressources
kubectl get pods,svc,pvc,deploy

# Voir les logs d'un Pod ou diagnostiquer un problème
kubectl logs deploy/app
kubectl describe pod <nom-du-pod>
```
