# Smartovate Cloud Support Agent

## Présentation

Projet réalisé chez **Smartovate LTM** du **1er juillet au 31 août 2026** dans le cadre d'un stage à **TEK-UP University**.

L'objectif est de concevoir, développer et déployer une application web intégrant un **agent conversationnel intelligent spécialisé dans le support Cloud et les technologies AWS**.

L'utilisateur peut envoyer des questions techniques depuis une interface web. L'agent exploite l'historique de la session, génère une réponse avec **Amazon Bedrock**, puis transmet progressivement cette réponse au frontend grâce au **streaming WebSocket**.

La solution finale est déployée sur AWS et peut être utilisée sans exécution locale.

## Objectifs

- Développer une interface web de conversation avec un agent IA.
- Intégrer Amazon Bedrock pour la génération de réponses.
- Stocker l'historique dans Amazon DynamoDB.
- Gérer les conversations longues et le dépassement de contexte.
- Exposer une API REST `/chat`.
- Mettre en place WebSocket et le streaming des réponses.
- Afficher progressivement les réponses côté frontend.
- Spécialiser l'agent dans le support Cloud/AWS avec un System Prompt.
- Refuser poliment les questions hors périmètre.
- Demander une clarification lorsque la question est ambiguë.
- Déployer le frontend et le backend sur AWS.
- Permettre des tests de bout en bout sans environnement local.

## Architecture

```text
Utilisateur / Navigateur
        |
        | HTTPS
        v
Amazon CloudFront
        |
        v
Amazon S3
Frontend statique

Utilisateur
        |
        | WebSocket
        v
API Gateway WebSocket
        |
        v
AWS Lambda
   |             |
   |             +----------------> Amazon Bedrock
   |                              Claude Haiku 4.5
   |                              Nova Micro
   |
   +-----------------------------> DynamoDB
                                  ChatHistory

API REST
   |
   v
API Gateway
   |
   v
AWS Lambda
```

## Services AWS

| Service | Rôle |
|---|---|
| Amazon S3 | Hébergement du frontend statique |
| Amazon CloudFront | Distribution HTTPS du frontend |
| API Gateway REST | API `/chat` |
| API Gateway WebSocket | Communication temps réel et streaming |
| AWS Lambda | Logique backend et orchestration |
| Amazon DynamoDB | Historique des conversations |
| Amazon Bedrock | Génération IA |
| Claude Haiku 4.5 | Modèle principal |
| Amazon Nova Micro | Résumé de l'historique |
| IAM | Permissions AWS |
| CloudWatch | Logs et supervision |

## Backend Lambda

La fonction `lambda_function.py` orchestre les différents composants.

Elle prend en charge :

1. Réception des requêtes.
2. Récupération de l'historique DynamoDB.
3. Construction du contexte conversationnel.
4. Gestion de la taille du contexte.
5. Appel à Amazon Bedrock.
6. Streaming des fragments de réponse.
7. Sauvegarde des échanges.
8. API REST.
9. Routes WebSocket.
10. Gestion des erreurs.

Région AWS utilisée :

```text
us-east-1
```

## Amazon Bedrock

### Modèle principal

```text
us.anthropic.claude-haiku-4-5-20251001-v1:0
```

Il génère les réponses de l'agent.

### Modèle de résumé

```text
amazon.nova-micro-v1:0
```

Nova Micro est utilisé pour résumer l'historique ancien lorsque celui-ci devient trop volumineux.

## Gestion du contexte — US2.3

Une conversation longue peut dépasser la taille acceptable du contexte du modèle.

Le backend applique plusieurs stratégies :

### 1. Contexte récent

Les échanges récents sont privilégiés.

### 2. Troncature

Si le contexte est trop important, les anciens messages sont retirés jusqu'à respecter la limite de sécurité.

### 3. Résumé

Si la troncature ne suffit pas, l'historique ancien est résumé avec Amazon Nova Micro.

### 4. Fallback

Si nécessaire, le backend conserve au minimum le message actuel.

Cette logique limite la quantité de contexte envoyée au modèle et évite les erreurs liées au dépassement de fenêtre de contexte.

## DynamoDB

Table :

```text
ChatHistory
```

Clés :

```text
Partition Key : SessionId
Sort Key      : Timestamp
```

Attributs utilisés notamment :

```text
SessionId
Timestamp
UserMessage
BotResponse
TimeToLive
```

Le `session_id` permet d'associer les différents échanges à une même conversation.

Le TTL permet l'expiration automatique des éléments lorsque la fonctionnalité est activée et configurée sur la table.

## API REST — US3.1

Endpoint :

```http
POST /chat
```

Requête :

```json
{
  "session_id": "session_123",
  "message": "Comment fonctionne AWS Lambda ?"
}
```

Réponse :

```json
{
  "session_id": "session_123",
  "message_agent": "AWS Lambda est un service..."
}
```

L'API a également été documentée avec OpenAPI/Swagger.

## WebSocket et streaming — US3.3

Les appels successifs à DynamoDB et Bedrock peuvent prendre plusieurs secondes. Pour améliorer l'expérience utilisateur, une API Gateway WebSocket est utilisée.

Routes principales :

```text
$connect
$disconnect
sendMessage
$default
```

Flux :

```text
Frontend
   |
   | WebSocket
   v
API Gateway
   |
   v
Lambda
   |
   +--> DynamoDB : lecture
   |
   +--> Bedrock : génération streaming
   |
   +--> WebSocket : chunks
   |
   +--> DynamoDB : écriture
   |
   v
Frontend
```

Exemple de chunk :

```json
{
  "type": "chunk",
  "session_id": "session_123",
  "text": "AWS"
}
```

Message final :

```json
{
  "type": "complete",
  "session_id": "session_123",
  "message_agent": "Réponse complète..."
}
```

Le frontend peut ainsi afficher la réponse progressivement au lieu d'attendre la fin complète de la génération.

## Prompt Engineering — US4.1

Un **System Prompt** est injecté systématiquement lors de l'appel à Bedrock.

L'agent est spécialisé dans le support Cloud et AWS, notamment :

- AWS
- EC2
- S3
- Lambda
- API Gateway
- DynamoDB
- Bedrock
- IAM
- CloudWatch
- VPC
- RDS
- CloudFront
- SQS
- SNS
- EventBridge
- architectures Cloud
- sécurité Cloud
- déploiement
- APIs
- dépannage
- optimisation
- pratiques DevOps liées à AWS

### Questions hors périmètre

L'agent doit refuser poliment les demandes principalement liées à :

- politique ;
- personnalités politiques ;
- météo ;
- sport ;
- divertissement ;
- célébrités ;
- religion ;
- vie personnelle ;
- actualité générale ;
- sujets sans rapport avec le Cloud.

### Questions ambiguës

Pour une demande comme :

```text
Lambda
```

l'agent doit demander ce que l'utilisateur souhaite savoir : création, déploiement, IAM, performance, configuration ou dépannage.

## Frontend

Le frontend permet :

- d'envoyer des messages ;
- de recevoir les réponses ;
- d'afficher les réponses progressivement ;
- de gérer une session ;
- d'afficher l'historique ;
- de communiquer avec le backend via REST et WebSocket.

Le frontend est constitué de fichiers statiques et est hébergé sur Amazon S3.

## Déploiement — US4.2

### Frontend

Le frontend est stocké dans Amazon S3 puis distribué par Amazon CloudFront.

Configuration importante :

```text
Origin : Amazon S3
Protocol : Redirect HTTP to HTTPS
Cache Policy : CachingOptimized
```

### Backend

Le backend est déployé avec :

```text
AWS Lambda
API Gateway REST
API Gateway WebSocket
```

La base de données est hébergée avec Amazon DynamoDB et l'intelligence artificielle avec Amazon Bedrock.

L'ensemble peut fonctionner sans serveur local.

## Organisation par sprints

### Sprint 1 — Mise en place du backend IA

- Création de Lambda.
- Configuration DynamoDB.
- Connexion à Bedrock.
- Gestion des sessions.
- Premiers tests frontend/backend.

### Sprint 2 — Gestion du contexte

**US2.3 — Context Window Overflow**

- Estimation du contexte.
- Conservation des échanges récents.
- Troncature.
- Résumé avec Nova Micro.
- Fallback minimal.
- Tests avec limites artificiellement faibles afin de valider la logique sans consommer inutilement un grand nombre de tokens.

### Sprint 3 — API et temps réel

**US3.1 — API REST**

- Création de `POST /chat`.
- Gestion de `session_id`.
- Gestion de `message`.
- Réponse de l'agent.
- Documentation OpenAPI/Swagger.

**US3.3 — Streaming**

- Création de l'API WebSocket.
- Routes `$connect`, `$disconnect`, `sendMessage` et `$default`.
- Intégration Lambda.
- Appel `converse_stream`.
- Envoi des chunks.
- Message final `complete`.

### Sprint 4 — Qualité et déploiement

**US4.1 — Prompt Engineering**

- System Prompt.
- Périmètre Cloud/AWS.
- Refus des questions hors sujet.
- Clarification des demandes ambiguës.
- Ton professionnel.

**US4.2 — Déploiement**

- Hébergement S3.
- Distribution CloudFront.
- Backend Lambda.
- API Gateway.
- DynamoDB.
- Bedrock.
- Tests de bout en bout.

## Tests

Les tests réalisés couvrent notamment :

### Question technique

```text
Qu'est-ce qu'AWS Lambda ?
```

Le système doit fournir une réponse technique pertinente.

### Question hors périmètre

```text
Qui est le président des États-Unis ?
```

Le système doit refuser poliment et rappeler son domaine d'expertise.

### Question ambiguë

```text
Lambda
```

Le système doit demander une clarification.

### Test mémoire

Plusieurs messages sont envoyés avec le même `session_id`.

L'historique correspondant doit être récupéré.

### Test de contexte

Une limite artificiellement faible permet de déclencher la troncature et de vérifier la stratégie de gestion du contexte.

### Test WebSocket

La réponse doit être reçue sous forme de plusieurs messages `chunk`, suivis d'un message `complete`.

### Test de déploiement

L'application est utilisée depuis CloudFront sans exécution locale.

## Sécurité

Les permissions IAM utilisées pendant le développement comprennent notamment :

```text
AmazonBedrockFullAccess
AmazonDynamoDBFullAccess
AmazonS3ReadOnlyAccess
CloudWatchLogsFullAccess
```

Pour un environnement de production, il est recommandé d'appliquer le principe du moindre privilège et de remplacer les permissions trop larges par des politiques limitées aux ressources réellement nécessaires.

**Ne jamais publier de clés AWS ou de secrets dans GitHub.**

## Observabilité

CloudWatch est utilisé pour suivre les logs Lambda, notamment :

```text
[MEMORY]
[CONTEXT]
[DATABASE READ]
[LLM ERROR]
[WEBSOCKET ERROR]
```

Ces informations permettent de diagnostiquer les problèmes et de suivre le fonctionnement du pipeline.

## Difficultés et solutions

### Dépassement du contexte

**Problème :** l'historique peut devenir trop volumineux.

**Solution :** contexte récent, troncature, résumé et fallback.

### Temps de réponse

**Problème :** DynamoDB et Bedrock peuvent prendre plusieurs secondes.

**Solution :** streaming WebSocket avec `converse_stream`.

### Réponses hors domaine

**Problème :** un modèle généraliste peut répondre à des questions sans rapport avec le support Cloud.

**Solution :** System Prompt avec périmètre explicite.

### Déploiement

**Problème :** l'application doit être utilisable sans environnement local.

**Solution :** S3 + CloudFront pour le frontend et Lambda + API Gateway pour le backend.

## Bonnes pratiques et perspectives

### Sécurité

- Principe du moindre privilège IAM.
- Validation des entrées.
- Authentification utilisateur.
- CORS restrictif.
- Protection des endpoints.
- AWS WAF si nécessaire.

### IA

- Amélioration du System Prompt.
- Jeu de tests d'évaluation.
- Mesure de la pertinence.
- Base documentaire spécialisée.
- Architecture RAG future.

### Performance

- Optimisation des requêtes DynamoDB.
- Réduction du contexte.
- Cache lorsque pertinent.
- Suivi des temps de réponse et de la consommation de tokens.

## Structure recommandée du dépôt

```text
smartovate-cloud-support-agent/
│
├── README.md
├── backend/
│   └── lambda_function.py
├── frontend/
│   └── index.html
├── documentation/
│   └── openapi.yaml
├── screenshots/
└── report/
```

Adapter cette structure à l'organisation réelle du dépôt si les fichiers sont déjà organisés autrement.

## GitHub

Initialiser le dépôt :

```bash
git init
```

Ajouter les fichiers :

```bash
git add .
```

Créer le commit :

```bash
git commit -m "Initial commit - Smartovate Cloud Support Agent"
```

Associer le dépôt GitHub :

```bash
git remote add origin URL_DU_DEPOT_GITHUB
```

Puis :

```bash
git branch -M main
git push -u origin main
```

### `.gitignore`

Exemple :

```gitignore
.env
.env.*
.aws/
*.pem
*.key
__pycache__/
*.pyc
.DS_Store
.vscode/
```

Ne jamais ajouter au dépôt :

- clés AWS ;
- Access Key ID ;
- Secret Access Key ;
- mots de passe ;
- tokens ;
- credentials ;
- données personnelles ;
- secrets de configuration.

## Captures AWS recommandées

Pour documenter le projet dans le rapport, il est recommandé d'ajouter des captures de :

1. Architecture AWS.
2. Fonction Lambda.
3. Configuration Lambda.
4. Table DynamoDB `ChatHistory`.
5. Amazon Bedrock / Claude Haiku 4.5.
6. Amazon Nova Micro.
7. API REST `/chat`.
8. Documentation OpenAPI/Swagger.
9. Routes API Gateway WebSocket.
10. Test WebSocket avec `chunk` et `complete`.
11. Distribution CloudFront.
12. Bucket S3.
13. Interface finale.
14. Logs CloudWatch.

## Technologies

### Frontend

- HTML
- CSS
- JavaScript
- WebSocket

### Backend

- Python
- AWS Lambda
- API Gateway

### Intelligence artificielle

- Amazon Bedrock
- Claude Haiku 4.5
- Amazon Nova Micro

### Base de données

- Amazon DynamoDB

### Déploiement

- Amazon S3
- Amazon CloudFront

### Supervision et sécurité

- AWS IAM
- Amazon CloudWatch

## Résultat final

Le projet fournit une application de support Cloud basée sur une architecture serverless AWS.

La solution combine :

- agent conversationnel IA ;
- Amazon Bedrock ;
- mémoire conversationnelle DynamoDB ;
- gestion du contexte ;
- API REST ;
- WebSocket ;
- streaming des réponses ;
- Prompt Engineering ;
- hébergement S3 ;
- distribution CloudFront ;
- supervision CloudWatch.

L'application finale est conçue pour fournir une expérience conversationnelle technique orientée Cloud/AWS tout en restant extensible vers une solution plus avancée avec authentification, RAG, base documentaire contrôlée, évaluation automatique et supervision avancée.

## Auteur

**Stage :** Smartovate LTM  
**Période :** 1er juillet 2026 – 31 août 2026  
**Encadrant :** Abdelkhalek Bakkari  
**Université :** TEK-UP University
