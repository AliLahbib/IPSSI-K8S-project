# Soutenance : application microservices sur Kubernetes

## Présentation

### 1. Introduction
Le projet est une petite application de blog : on crée des posts et on les commente.
Chaque commentaire est modéré automatiquement. L'objectif est de la conteneuriser
avec Docker et de la déployer sur Kubernetes.

### 2. Architecture
| Service | Port | Rôle |
|---|---|---|
| client | 3000 | Interface React |
| posts | 4000 | Création des posts |
| comments | 4001 | Gestion des commentaires |
| query | 4002 | Lecture des posts avec leurs commentaires |
| moderation | 4003 | Rejette les commentaires contenant « orange » |
| event-bus | 4005 | Distribue les événements entre les services |

### 3. Parcours d'un commentaire
1. `comments` enregistre le commentaire (`pending`) et émet `CommentCreated`.
2. `moderation` décide et émet `CommentModerated` (`approved` ou `rejected`).
3. `comments` met à jour le statut et émet `CommentUpdated`.
4. `query` met à jour sa copie, que le client affiche.

Tous les événements passent par `event-bus`.

### 4. Docker
Un Dockerfile par service, basé sur `node:alpine`. `package.json` est copié avant
le code pour réutiliser le cache de `npm install`.

### 5. Kubernetes
- Un **Deployment** par service : il maintient le pod en marche.
- Un **Service** ClusterIP par service : un nom stable sur le réseau interne.
- Un **Ingress** nginx : l'unique entrée depuis `http://localhost`.

| Chemin | Service |
|---|---|
| `/posts/create` | posts-clusterip-srv |
| `/posts` | query-srv |
| `/posts/<id>/comments` | comments-srv |
| `/` | client-srv |

### 6. Démonstration
1. `kubectl get pods`, `kubectl get svc`, `kubectl get ingress`
2. Sur `http://localhost` : créer un post, puis actualiser.
3. Ajouter « salut », puis « j aime orange », puis actualiser.
4. `kubectl logs deployment/comments` pour montrer les événements.
5. `kubectl delete pod -l app=posts`, puis `kubectl get pods` : un nouveau pod apparaît.

### 7. Difficultés rencontrées
- Au démarrage, `query` a tenté de joindre `event-bus` avant qu'il soit prêt (`ECONNREFUSED`).
- La page React se rechargeait en boucle derrière l'Ingress : réglage `WDS_SOCKET_PORT=0`.
- Le `.gitignore` excluait les Dockerfiles.

### 8. Limites et améliorations
- Données en mémoire : ajouter une base de données.
- Pas de nouvelle tentative si un service est indisponible : utiliser un vrai
  gestionnaire de messages (RabbitMQ, Kafka, NATS).
- Client servi par le serveur de développement : faire un build servi par nginx.
- Ajouter des sondes (`readinessProbe`, `livenessProbe`) et des limites de ressources.
- Utiliser des versions d'images précises et un registre (Docker Hub).

---

## Questions probables

**Quelle différence entre une image et un conteneur ?**
L'image est le modèle figé ; le conteneur est une instance en cours d'exécution.

**Qu'est-ce qu'un pod ?**
La plus petite unité de Kubernetes. Ici, un pod contient un conteneur.

**Deployment, Service, Ingress : quelle différence ?**
Le Deployment fait tourner les pods, le Service leur donne une adresse stable,
l'Ingress route le trafic HTTP externe vers les Services.

**Pourquoi un Service alors que le pod a déjà une IP ?**
L'IP d'un pod change quand il est recréé ; le nom du Service ne change pas.

**Pourquoi ClusterIP ?**
Les services n'ont besoin d'être joints que depuis le cluster. L'extérieur passe par l'Ingress.

**Pourquoi `moderation` et `event-bus` ne sont pas dans l'Ingress ?**
Le navigateur ne les appelle jamais.

**Pourquoi `imagePullPolicy: Never` ?**
Les images sont construites localement et ne sont pas sur un registre.

**Pourquoi `replicas: 1` ?**
Les données sont en mémoire : deux pods auraient des données différentes.

**Pourquoi un service `query` ?**
Il garde une vue prête à lire : le client fait une seule requête au lieu
d'interroger `posts` et `comments`.

**Que se passe-t-il si le pod `posts` est supprimé ?**
Le Deployment en recrée un. La mémoire de `posts` est perdue, mais les posts restent
affichés car `query` en garde une copie.

**Et si le pod `query` redémarre ?**
Il redemande l'historique à `event-bus` et reconstruit ses données, si `event-bus` répond.

**Et si `event-bus` redémarre ?**
L'historique des événements est perdu.

**Et si `moderation` est arrêté ?**
Les commentaires restent `pending`. L'événement n'est pas renvoyé à son retour.

**Comment mettre à jour un service après un changement de code ?**
`docker build -t posts ./posts` puis `kubectl rollout restart deployment posts`.

**Comment diagnostiquer un pod en erreur ?**
`kubectl get pods`, `kubectl describe pod <nom>`, `kubectl logs <nom>`.
