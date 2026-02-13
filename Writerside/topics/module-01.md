# Théorie des systèmes distribués

## Comprendre la complexité du monde connecté

Imaginez que vous deviez organiser un banquet pour mille personnes.

Dans une approche classique, vous travaillez seul dans une cuisine géante. Vous avez tout sous la main, vous contrôlez
la température de chaque four et vous savez exactement où se trouve chaque ingrédient. C'est le **monolithe**. C'est
simple à gérer tant que vous pouvez courir assez vite.

Maintenant, imaginez que vous répartissiez cette tâche entre dix cuisines situées dans dix quartiers différents de la
ville. C'est le **système distribué**. C'est potentiellement beaucoup plus puissant : si une cuisine tombe en panne, les
neuf autres continuent. Vous pouvez servir dix fois plus de clients. Mais un nouveau problème surgit : comment s'assurer
que les entrées arrivent en même temps que les plats ? Comment faire si le livreur de sauce reste coincé dans les
bouchons ? Comment savoir si le chef de la cuisine B a bien reçu votre message demandant moins de sel ?

Le passage d'une application tournant sur une seule machine à un système réparti sur plusieurs serveurs change
radicalement la façon dont nous devons concevoir nos logiciels. Ce module vous apprendra à naviguer dans ces eaux
complexes sans faire couler votre navire.

## Objectifs du module

Ce module vise à vous donner les clés de compréhension nécessaires avant de manipuler des architectures microservices.

Au terme de ce module vous serez capable de :

- Identifier et débusquer les huit contre-vérités (fallacies) du réseau dans une architecture.
- Appliquer les principes du "Design for Failure" pour rendre votre code C# résilient.
- Arbitrer les choix de persistance de données en utilisant les théorèmes CAP et PACELC.
- Évaluer la pertinence du passage d'un monolithe vers des microservices selon la Loi de Conway.
- Calculer la "taxe opérationnelle" d'un système distribué pour justifier vos choix technologiques.
- Concevoir un "Monolithe Modulaire" comme première étape vers une architecture évolutive.

## 1. La réalité du réseau : Les 8 Fallacies

Cette première partie est cruciale car elle s'attaque à nos instincts de développeur. Lorsque nous codons sur notre
machine locale, tout est instantané, sécurisé et toujours disponible. Mais dès que deux machines commencent à discuter à
travers un câble ou des ondes, tout ce que nous tenions pour acquis s'effondre.

### L'utilité de cette partie

Comprendre les "Fallacies" (contre-vérités), c'est arrêter de coder pour le "meilleur des mondes" et commencer à coder
pour le "monde réel". Si vous ignorez ces principes, votre application fonctionnera parfaitement en démonstration sur
votre ordinateur, mais s'écroulera lamentablement dès qu'elle sera déployée en production.

### L'analogie de l'appel téléphonique en montagne

Imaginez que vous essayez de donner les instructions d'une recette complexe à un ami par téléphone alors que vous êtes
tous les deux en train de randonner dans les Alpes.
Vous pourriez penser que :

1. La connexion ne coupera jamais.
2. Votre ami entend vos mots au moment exact où vous les prononcez.
3. La batterie de vos téléphones est infinie.
4. Personne d'autre ne peut intercepter votre conversation.

Dans la réalité, vous allez crier "Allô ?", répéter trois fois la quantité de farine, et peut-être même perdre votre ami
parce qu'il est passé derrière un rocher. Développer un système distribué, c'est exactement comme cette conversation en
montagne.

---

### Notion 1.1 : Fiabilité et Latence {id="notion-1.1"}

#### Le mensonge de la ligne directe

Jean-Baptiste est un développeur talentueux. Il vient de terminer une fonctionnalité où le service `Commande` appelle le
service `Stock` pour vérifier la disponibilité d'un produit. Sur son PC, l'appel prend 2 millisecondes. Pour lui, le
réseau est un tube parfait et instantané.

Mais un mardi à 14h, le switch du centre de données surchauffe. Les paquets réseau sont perdus. Le service `Commande`
attend une réponse qui ne viendra jamais. Comme Jean-Baptiste n'a pas prévu ce cas, toute son application se fige (
freeze).

#### Présentation de la notion

Les deux premières contre-vérités sont : **Le réseau est fiable** et **La latence est nulle**.
En distribué, nous devons passer d'un mode de pensée "Appel de fonction" à "Envoi de message avec accusé de réception".

```mermaid
sequenceDiagram
    participant C as Service Commande
    participant S as Service Stock
    
    Note over C,S: Monde Idéal (Monolithe)
    C->>S: GetStock(id)
    S-->>C: 10 units
    
    Note over C,S: Monde Réel (Distribué)
    C->>S: Requête réseau...
    Note right of S: Le serveur crash ou le câble est débranché
    C->>C: Timeout (Attente trop longue)
    Note left of C: Gestion de l'échec nécessaire
```

#### Documentation des points essentiels

- **Timeout** : Temps maximum qu'un service accepte d'attendre avant de considérer que l'appel a échoué.
- **Retry Policy** : Stratégie de réessai (ex: attendre 2 secondes et réessayer).
- **Idempotence** : Capacité d'une opération à être exécutée plusieurs fois sans changer le résultat (essentiel si on
  réessaie une commande déjà payée !).

#### Exemple : Implémenter un Timeout et un Retry en C#

Nous utilisons souvent la bibliothèque **Polly** en C# pour gérer cela de manière élégante.

```c#
// Configuration d'une stratégie de réessai avec Polly
var retryPolicy = Policy
    .Handle<HttpRequestException>() // En cas d'erreur réseau
    .WaitAndRetryAsync(3, retryAttempt => 
        TimeSpan.FromSeconds(Math.Pow(2, retryAttempt))); // Attente exponentielle

// Utilisation de la politique
await retryPolicy.ExecuteAsync(async () => 
{
    // Appel au service externe
    var response = await httpClient.GetAsync("http://inventory-service/api/stock/1");
    response.EnsureSuccessStatusCode();
});
```

#### Exercice rapide 1

**Énoncé** : Un service A appelle un service B. Le réseau est instable et 10% des paquets sont perdus. Si l'appel
échoue, l'utilisateur voit une page d'erreur 500. Proposez une solution textuelle pour améliorer l'expérience
utilisateur.

#### Correction exercice 1 {collapsible='true'}

La solution consiste à implémenter une **Retry Policy** (politique de réessai). Au lieu d'afficher immédiatement une
erreur, le service A doit tenter de renouveler l'appel 2 ou 3 fois avec un court délai. Si l'échec persiste, il faut
alors proposer un mode dégradé (ex: "Information temporairement indisponible") plutôt qu'une erreur brutale.

---

### Notion 1.2 : Topologie et Bande passante {id="notion-1.2"}

#### L'histoire de la route qui change de nom

Sarah a configuré son application pour contacter le service de paiement à l'adresse IP `192.168.1.50`. Tout fonctionne
bien pendant un mois. Un soir, l'équipe infrastructure déplace le service de paiement sur un nouveau serveur pour faire
face à la charge. L'adresse IP devient `192.168.1.62`.
L'application de Sarah est en panne : elle cherche une maison qui a été démolie.

#### Présentation de la notion {id="pr-sentation-de-la-notion_12"}

Les fallacies suivantes sont : **La topologie ne change pas** et **La bande passante est infinie**.
Dans un système distribué :

1. Les services bougent, les conteneurs Docker redémarrent avec de nouvelles adresses.
2. Transférer 100 Mo de données entre deux services n'est pas "gratuit" comme en mémoire vive.

#### Architecture de Service Discovery (Découverte de services)

```mermaid
graph TD
    S1[🔵 Service Paiement<br/>Instance 1<br/>10.0.0.5]
    S2[🔵 Service Paiement<br/>Instance 2<br/>10.0.0.8]
    Registry[📋 Registre de Services<br/>Consul / Kubernetes]
    Gateway[🌐 API Gateway]
    
    S1 -->|1. Enregistrement| Registry
    S2 -->|2. Enregistrement| Registry
    Gateway -->|3. Découverte<br/>Où est Paiement?| Registry
    Registry -->|4. Liste des instances<br/>10.0.0.5, 10.0.0.8| Gateway
    Gateway -->|5. Appel HTTP| S1
    
    style Registry fill:#e1f5ff,stroke:#0066cc,stroke-width:3px
    style Gateway fill:#fff3cd,stroke:#856404,stroke-width:2px
    style S1 fill:#d4edda,stroke:#28a745,stroke-width:2px
    style S2 fill:#d4edda,stroke:#28a745,stroke-width:2px
```

#### Documentation des points essentiels

- **Service Discovery** : Un annuaire où les services s'enregistrent pour être trouvés par leur nom plutôt que par leur
  IP.
- **Serialization** : Processus de transformation d'un objet C# en flux de données (JSON, Protobuf). Le choix du format
  impacte la bande passante.

#### Exemple : L'impact de la sérialisation

```c#
// JSON : Facile à lire, mais lourd en bande passante
// {"id":1, "name":"Produit", "description":"Une description très longue..."}

// Protobuf : Binaire, illisible par l'humain, mais ultra léger
// [01 08 41 42 43 ...]
```

#### Exercice rapide 2

**Énoncé** : Pourquoi est-il dangereux de faire une requête SQL qui ramène 50 000 lignes pour les envoyer ensuite en
JSON à un autre microservice ?

#### Correction exercice 2 {collapsible='true'}

C'est dangereux pour deux raisons liées aux Fallacies :

1. **Bande passante** : Envoyer 50 000 objets JSON va saturer le lien réseau et ralentir les autres services.
2. **Latence** : Le temps de sérialiser (côté émetteur) et désérialiser (côté récepteur) autant de données va créer une
   latence importante, même si le réseau est rapide. Il faut privilégier la pagination.

---

### Notion 1.3 : Sécurité et Coût {id="notion-1.3"}

#### Le mythe du château fort

Historiquement, on pensait que le réseau interne de l'entreprise était une zone sûre (le château). Une fois à
l'intérieur, tout le monde pouvait parler à tout le monde. Mais que se passe-t-il si un attaquant pirate le service "
Machine à café" connecté au réseau ? Il a désormais accès au service "Comptabilité".

#### Présentation de la notion {id="pr-sentation-de-la-notion_11"}

Les fallacies traitées ici sont : **Le réseau est sécurisé** et **Le coût de transport est nul**.

- **Zero Trust** : On ne fait confiance à personne, même en interne. Chaque appel doit être authentifié.
- **Egress Cost** : Dans le cloud (Azure/AWS), vous payez pour chaque Go qui sort d'une zone. Le distribué a un coût
  financier direct.

#### Exercice rapide 3

**Énoncé** : Citez une méthode pour sécuriser la communication entre deux microservices internes.

#### Correction exercice 3 {collapsible='true'}

On peut utiliser **mTLS (Mutual TLS)** où chaque service possède un certificat pour prouver son identité à l'autre, ou
l'échange de jetons **JWT (JSON Web Tokens)** entre services.

---

### Notion 1.4 : Design for Failure {id="notion-1.4"}

#### Apprendre à tomber avec grâce

Si vous savez que le réseau va échouer (Fallacy #1), vous ne devez plus écrire de code qui "espère" que ça marche. Vous
devez écrire du code qui "prévoit" que ça rate.

#### Présentation de la notion {id="pr-sentation-de-la-notion_10"}

Le **Design for Failure** est une philosophie. Au lieu d'essayer de construire un système qui ne tombe jamais (
impossible), on construit un système qui reste debout même quand une partie s'écroule.

<deflist>
<def title="Circuit Breaker (Disjoncteur)">
Si un service distant répond trop d'erreurs, on "coupe" le circuit. On arrête d'appeler ce service pendant un temps pour le laisser récupérer, et on renvoie une réponse par défaut.
</def>
<def title="Bulkhead (Cloisonnement)">
Comme sur un bateau, on sépare les ressources. Si le service "Images" sature, il ne doit pas consommer toute la mémoire du service "Commandes".
</def>
</deflist>

#### Exemple de Circuit Breaker avec Polly

```c#
var circuitBreakerPolicy = Policy
    .Handle<HttpRequestException>()
    .CircuitBreakerAsync(
        exceptionsAllowedBeforeBreaking: 5,
        durationOfBreak: TimeSpan.FromSeconds(30)
    );

// Si 5 erreurs surviennent, le circuit s'ouvre. 
// Pendant 30s, tous les appels échoueront immédiatement sans même tenter le réseau.
```

---

### Exercice ambitieux : La plateforme de réservation de taxis {id="exercice-1.5"}

**Contexte** : Vous concevez un système où le service `MobileApp` appelle le service `Dispatcher` pour trouver un
chauffeur. Le service `Dispatcher` appelle ensuite le service `Geoloc`.

**Problèmes constatés** :

1. Parfois, `Geoloc` met 10 secondes à répondre car le réseau mobile des chauffeurs est instable.
2. Quand `Geoloc` est lent, `Dispatcher` sature et plante, ce qui empêche les clients d'ouvrir l'application.

**Travail à faire** :
En utilisant les notions de cette partie, proposez une architecture résiliente. Détaillez l'usage des Timeouts, du
Circuit Breaker et expliquez quelle "Fallacy" est en jeu.

#### Correction exercice ambitieux {collapsible='true'}

**Analyse du problème** :
Nous sommes face aux fallacies **"Le réseau est fiable"** et **"La latence est nulle"**. La lenteur de `Geoloc` se
propage à `Dispatcher` (effet cascade).

**Solution proposée** :

1. **Timeout** : `Dispatcher` ne doit pas attendre `Geoloc` plus de 2 secondes. S'il n'y a pas de réponse, on considère
   la position comme inconnue.
2. **Circuit Breaker** : Si `Geoloc` échoue trop souvent, `Dispatcher` ouvre le circuit. Il renvoie immédiatement une
   erreur "Service de localisation temporairement indisponible" au client au lieu de faire attendre tout le système.
3. **Bulkhead** : On alloue un pool de connexions limité pour les appels vers `Geoloc`. Ainsi, même si ce pool est
   plein, il reste des ressources dans `Dispatcher` pour que les clients puissent au moins consulter leur historique de
   courses.
4. **Fallback** : Si `Geoloc` est indisponible, on peut utiliser la dernière position connue en cache (
   Idempotence/Cache).

---

### Conclusion

Le réseau est un environnement hostile. En tant que concepteur, votre rôle n'est plus seulement de coder la logique
métier, mais de devenir un expert en gestion d'incidents. En acceptant que le réseau est lent, peu fiable et changeant,
vous construisez des systèmes qui inspirent confiance.

Dans la partie suivante, nous verrons comment ces contraintes physiques nous obligent à faire des choix déchirants sur
la cohérence de nos données avec le théorème CAP.

## 2. Théorèmes Fondamentaux : CAP & PACELC

Dans cette deuxième partie, nous allons explorer les limites physiques de l'informatique distribuée. Si le réseau est un
environnement hostile, les théorèmes CAP et PACELC sont les lois de la gravité de cet univers : vous ne pouvez pas les
ignorer, et toute tentative de les contourner se soldera par un échec.

### L'utilité de cette partie

En tant que concepteur, vous devrez souvent choisir entre une application qui est "toujours rapide" et une application
qui est "toujours exacte". Comprendre ces théorèmes vous permettra de justifier vos choix technologiques auprès de vos
clients et de vos équipes : pourquoi choisir PostgreSQL plutôt que MongoDB ? Pourquoi mon virement bancaire prend-il du
temps alors que mon "Like" sur Instagram est instantané ?

### L'analogie du cahier de réservation partagé

Imaginez deux restaurants, "Chez Luigi" et "Le Petit Bistro", situés aux deux extrémités d'une ville. Ils partagent le
même stock de bouteilles d'un vin très rare. Pour gérer les réservations, ils ont chacun un cahier.
Lorsqu'un client réserve une bouteille chez Luigi, Luigi doit appeler le Petit Bistro pour lui dire de rayer une
bouteille sur son cahier.

Tout se passe bien jusqu'au jour où les lignes téléphoniques tombent en panne (Partition réseau).
Un client entre chez Luigi. Que doit faire Luigi ?

1. Refuser la réservation car il ne peut pas prévenir le Petit Bistro (Privilégier la Cohérence).
2. Accepter la réservation en espérant que le Petit Bistro n'a pas vendu la dernière bouteille au même moment (
   Privilégier la Disponibilité).

C'est l'essence même du dilemme que nous allons étudier.

---

### Notion 2.1 : Le Théorème CAP {id="notion-2.1"}

#### L'histoire de la base de données scindée en deux

Imaginez une base de données répartie sur deux serveurs à Paris et New York. Un câble sous-marin est sectionné. Les deux
serveurs sont vivants mais ne peuvent plus communiquer. C'est ce qu'on appelle un **Partitionnement**.

Si un utilisateur à Paris modifie son profil, et qu'un utilisateur à New York consulte ce même profil :

- Soit le serveur de New York refuse de répondre tant qu'il n'a pas pu se synchroniser avec Paris (On sacrifie la *
  *Disponibilité**).
- Soit le serveur de New York répond avec l'ancienne donnée (On sacrifie la **Cohérence**).

#### Présentation de la notion {id="pr-sentation-de-la-notion_9"}

Le théorème CAP (énoncé par Eric Brewer) stipule que dans un système distribué, il est impossible de garantir
simultanément plus de deux des trois propriétés suivantes :

<deflist>
<def title="Cohérence (Consistency)">
Chaque lecture reçoit la mise à jour la plus récente ou une erreur. Tout le monde voit la même chose au même moment.
</def>
<def title="Disponibilité (Availability)">
Chaque requête reçoit une réponse (qui n'est pas une erreur), sans garantie qu'elle contienne la version la plus récente.
</def>
<def title="Tolérance au partitionnement (Partition Tolerance)">
Le système continue de fonctionner malgré un nombre arbitraire de messages perdus ou retardés par le réseau entre les nœuds.
</def>
</deflist>

#### Le choix obligatoire : CP ou AP

Puisque le réseau peut toujours tomber en panne (nous devons donc garder **P**), nous n'avons que deux choix réels en
cas de problème :

```mermaid
graph TD
    P[Partition Réseau] -->|On veut de l'exactitude| CP[CP : Consistency / Partition]
    P -->|On veut de la vitesse/réponse| AP[AP : Availability / Partition]
    
    subgraph "Systèmes CP"
    CP --- Banking[Banques / Stocks]
    end
    
    subgraph "Systèmes AP"
    AP --- Social[Réseaux Sociaux / Cache]
    end
```

#### Exercice rapide 4

**Énoncé** : Pour une application de gestion de stock de billets de concert (dernières places), quel modèle (CP ou AP)
devriez-vous choisir ? Pourquoi ?

#### Correction exercice 4 {collapsible='true'}

Vous devez choisir le modèle **CP (Cohérence)**. Si le réseau est coupé, il vaut mieux refuser une vente plutôt que de
vendre deux fois le même siège à deux personnes différentes (overbooking), ce qui créerait une situation de conflit
majeure.

---

### Notion 2.2 : Le Théorème PACELC {id="notion-2.2"}

#### Quand tout va bien...

Le théorème CAP est utile, mais il ne dit rien sur ce qui se passe quand le réseau fonctionne parfaitement (ce qui
arrive 99% du temps). C'est là qu'intervient le PACELC.

#### Présentation de la notion {id="pr-sentation-de-la-notion_8"}

Le PACELC est une extension du CAP. Il se lit ainsi :
**P** (S'il y a un Partitionnement), choisissez entre **A** (Availability) et **C** (Consistency), **E** (Else - Sinon,
en fonctionnement normal), choisissez entre **L** (Latency) et **C** (Consistency).

<note>
Même quand le réseau fonctionne, synchroniser deux serveurs prend du temps. Si vous voulez une cohérence parfaite (C), vous devez attendre que les données voyagent. Cela augmente la latence (L).
</note>

#### Tableau de comparaison PACELC

| Type      | En panne (P) | En normal (E) | Exemple                |
|:----------|:-------------|:--------------|:-----------------------|
| **PC/EC** | Consistency  | Consistency   | PostgreSQL (Synchrone) |
| **PA/EL** | Availability | Latency       | MongoDB (par défaut)   |
| **PA/EC** | Availability | Consistency   | Cassandra (configuré)  |

#### Exercice rapide 5

**Énoncé** : Votre client veut une application "ultra-rapide" en temps normal, mais accepte que les données soient
légèrement décalées de quelques secondes. Quel arbitrage PACELC proposez-vous ?

#### Correction exercice 5 {collapsible='true'}

On propose un arbitrage **EL (Latency over Consistency)**. En fonctionnement normal, on privilégie la réponse
immédiate (L) au client, et on synchronise les serveurs en arrière-plan (Cohérence éventuelle).

---

### Notion 2.3 : Modèles de Cohérence {id="notion-2.3"}

#### L'histoire du "Like" fantôme

Vous postez une photo. Votre ami "Like" la photo. Vous rafraîchissez la page : le "Like" disparaît. Vous rafraîchissez
encore : il réapparaît. Ce n'est pas un bug, c'est la **Cohérence éventuelle**.

#### Présentation de la notion {id="pr-sentation-de-la-notion_7"}

<tabs>
<tab title="Cohérence Forte (Strong)">
C'est le monde du SQL classique et des transactions ACID. Dès que la donnée est écrite, elle est visible partout. C'est sécurisant mais lent et peu scalable.
</tab>
<tab title="Cohérence Éventuelle (Eventual)">
Le système garantit que, si aucune nouvelle mise à jour n'est faite, toutes les lectures finiront par renvoyer la même valeur. C'est ultra-rapide mais demande de gérer les conflits dans le code C#.
</tab>
</tabs>

#### Exemple de flux : Cohérence éventuelle

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant S1 as Serveur Paris
    participant S2 as Serveur Tokyo
    
    U->>S1: Ecrire "Prix = 10€"
    S1-->>U: OK (Enregistré !)
    Note over S1, S2: Synchro asynchrone en cours...
    U->>S2: Lire Prix
    S2-->>U: "Prix = 9€" (Ancienne valeur)
    Note over S1, S2: Synchro terminée
    U->>S2: Lire Prix
    S2-->>U: "Prix = 10€" (Enfin cohérent)
```

---

### Exercice ambitieux : Conception du système de vote "The Voice" {id="exercice-2.4"}

**Contexte** : Vous devez concevoir le système de comptage des votes par SMS pour une émission en direct. Il y a 5
millions de votes en 2 minutes.

**Contraintes** :

1. Le système ne doit jamais s'arrêter (Haute Disponibilité).
2. Si un serveur de comptage tombe, les votes ne doivent pas être perdus.
3. Le présentateur veut un score approximatif toutes les 10 secondes.

**Travail à faire** :

1. Choisissez entre CP et AP. Justifiez.
2. Quel modèle de cohérence (Strong ou Eventual) est le plus adapté pour le décompte affiché à l'écran ?
3. Expliquez comment vous gérez l'idempotence si un SMS est envoyé deux fois par le réseau mobile.

#### Correction exercice ambitieux {collapsible='true'}

**1. Choix CAP** :
On choisit **AP (Disponibilité / Partition)**. Il est plus important de recevoir tous les votes (Disponibilité) même si
les compteurs ne sont pas parfaitement synchronisés entre eux à la milliseconde près. On ne veut pas bloquer le vote si
une partie du réseau sature.

**2. Modèle de Cohérence** :
On choisit la **Cohérence Éventuelle**. Pour l'affichage à l'écran, un score approximatif suffit. Il est physiquement
impossible de garantir un score "Strongly Consistent" à l'unité près avec un tel débit sur plusieurs serveurs sans tout
ralentir.

**3. Idempotence** :
Chaque vote doit être associé à un identifiant unique (ex: ID du SMS ou couple Tel/Heure). Côté C#, avant d'incrémenter
le compteur, on vérifie si cet ID n'a pas déjà été traité.

---

### Conclusion

Le théorème CAP nous apprend l'humilité : on ne peut pas tout avoir. Concevoir un système distribué, c'est avant tout *
*choisir ce que l'on accepte de perdre**.

Maintenant que nous connaissons les contraintes du réseau (Partie 1) et de la donnée (Partie 2), nous sommes prêts à
attaquer le grand débat architectural de notre époque : le Monolithe contre les Microservices.

## 3. Monolithe vs Microservices : Le Duel

Dans cette troisième partie, nous allons entrer dans le débat qui anime la communauté des développeurs depuis une
décennie. Maintenant que vous savez que le réseau est instable et que la cohérence des données est un défi, vous
pourriez vous demander : "Pourquoi s'infliger cette complexité ? Pourquoi ne pas tout garder dans un seul gros
programme ?" C'est une excellente question, et la réponse n'est pas aussi simple que "les microservices sont meilleurs".

### L'utilité de cette partie {id="l-utilit-de-cette-partie_2"}

L'objectif n'est pas de vous transformer en fanatiques d'une architecture, mais en architectes pragmatiques. Vous devez
être capable de regarder un projet et de dire : "Ici, un monolithe sera plus productif" ou "Là, les microservices sont
indispensables pour survivre à la charge". Comprendre ce duel, c'est éviter de succomber à la mode technologique au
détriment de l'intérêt de votre client.

### L'analogie du Supermarché vs Les Boutiques de Quartier

Imaginez deux façons de faire vos courses :

1. **Le Monolithe (L'Hypermarché)** : Tout est sous le même toit. Si vous avez besoin de pain, de pneus et d'un
   aspirateur, vous ne franchissez qu'une seule porte. C'est pratique, le chauffage est mutualisé, et le directeur peut
   surveiller tout le monde d'un coup d'œil. Mais si le système électrique de l'aspirateur prend feu, c'est tout l'
   hypermarché qu'on évacue.
2. **Les Microservices (Les Boutiques de Quartier)** : La boulangerie est ici, le garage est là-bas, et le magasin
   d'électroménager est à l'autre bout de la rue. Si le garage est en travaux, vous pouvez toujours acheter votre pain.
   Chaque commerçant gère son propre stock. Mais pour faire vos courses complètes, vous devez marcher (le réseau), et
   vous devez payer trois fois avec trois cartes différentes (la complexité).

---

### Notion 3.1 : Le Monolithe : La force de l'unité {id="notion-3.1"}

#### L'histoire de l'application "Couteau Suisse"

Marc lance sa startup de livraison de fleurs. Au début, il crée une seule application C# (`FlowerPower.Web`) qui
contient tout : la gestion des clients, le catalogue des roses, la prise de commande et la facturation. Tout est dans
une seule solution Visual Studio. C'est simple, rapide à coder, et il déploie tout en un clic sur un serveur unique.
C'est un **Monolithe**.

#### Présentation de la notion {id="pr-sentation-de-la-notion_6"}

Une architecture monolithique signifie que tous les composants fonctionnels d'une application sont packagés et déployés
ensemble comme une seule unité.

<deflist>
<def title="Avantages">
Simplicité de développement (un seul projet), tests facilités (pas de dépendances réseau), performance (appels mémoire très rapides entre les modules) et transactions ACID faciles (une seule base de données).
</def>
<def title="Inconvénients">
"Boule de boue" (le code finit par s'entremêler), scalabilité tout-ou-rien (on ne peut pas scaler uniquement la facturation), et risque de point de défaillance unique (un crash mémoire tue tout).
</def>
</deflist>

#### Structure d'un Monolithe

```mermaid
graph TD
    subgraph "Processus Unique (Serveur)"
        UI[Interface Utilisateur]
        BL[Logique Métier]
        DA[Accès aux Données]
    end
    DB[(Base de Données Unique)]
    
    UI --> BL
    BL --> DA
    DA --> DB
```

#### Exercice rapide 6

**Énoncé** : Votre client a une petite application interne utilisée par 10 employés. Est-il pertinent de lui proposer
une architecture microservices ? Pourquoi ?

#### Correction exercice 6 {collapsible='true'}

Non, ce n'est pas pertinent. Le coût opérationnel et la complexité des microservices ne sont pas justifiés pour 10
utilisateurs. Un **Monolithe propre** (modulaire) sera bien plus efficace, moins cher à héberger et beaucoup plus simple
à maintenir.

---

### Notion 3.2 : Les Microservices : L'agilité par la division {id="notion-3.2"}

#### L'histoire de la montée en charge

La startup de Marc a explosé. Il a maintenant 50 développeurs. Ils se marchent sur les pieds dans le même code. Quand
l'équipe "Facturation" change une virgule, l'équipe "Catalogue" ne peut plus déployer son code car les tests échouent.
Marc décide de casser le monolithe en plusieurs petits services indépendants.

#### Présentation de la notion {id="pr-sentation-de-la-notion_5"}

Les microservices sont une approche où une application est composée de petits services autonomes, communiquant par des
protocoles légers (souvent HTTP/JSON ou gRPC) et possédant chacun leur propre base de données.

#### Architecture Microservices

```mermaid
graph TD
    Gateway[API Gateway]
    S1[Service Catalogue]
    S2[Service Commande]
    S3[Service Facturation]
    
    DB1[(DB Catalogue)]
    DB2[(DB Commande)]
    DB3[(DB Facturation)]

    Gateway --> S1
    Gateway --> S2
    Gateway --> S3
    S1 --> DB1
    S2 --> DB2
    S3 --> DB3
    S2 -.->|Appel réseau| S1
```

<procedure title="Déploiement en Microservices avec Docker">
<step>Créer un Dockerfile pour chaque microservice.</step>
<step>Utiliser Docker Compose pour orchestrer le démarrage des services et de leurs bases de données respectives.</step>
<step>S'assurer que chaque service est configurable via des variables d'environnement (Fallacy #4 : la topologie change).</step>
</procedure>

#### Exercice rapide 7

**Énoncé** : Dans une architecture microservices, pourquoi chaque service doit-il avoir sa propre base de données ?

#### Correction exercice 7 {collapsible='true'}

Pour garantir l'**autonomie** et l'**isolation**. Si deux services partagent la même table, un changement de schéma fait
par l'équipe A peut casser le service de l'équipe B. L'indépendance de la donnée est la clé pour permettre des
déploiements indépendants.

---

### Notion 3.3 : La Loi de Conway {id="notion-3.3"}

#### L'histoire des trois équipes

Une entreprise décide de créer un nouveau logiciel de comptabilité. Elle embauche trois équipes de développeurs : une à
Paris, une à Lyon et une à distance. Au bout de six mois, l'architecte remarque que le logiciel est composé de... trois
modules principaux qui communiquent entre eux. Ce n'est pas un hasard.

#### Présentation de la notion {id="pr-sentation-de-la-notion_4"}

La Loi de Conway stipule que : *"Les organisations qui conçoivent des systèmes sont contraintes de produire des designs
qui sont des copies de la structure de communication de ces organisations."*

En clair : si vos équipes ne se parlent pas, vos services ne se parleront pas. Si vous avez une équipe "Base de données"
et une équipe "Interface", vous aurez toujours un mur entre la donnée et l'UI.

<tip>
Si vous voulez passer aux microservices, commencez par réorganiser vos équipes humaines en "équipes pizzas" (7-8 personnes) responsables d'un métier de A à Z (ex: l'équipe "Paiement").
</tip>

#### Exercice rapide 8

**Énoncé** : Une entreprise a une seule équipe de 4 développeurs très soudés qui mangent ensemble tous les midis. Quel
type d'architecture la loi de Conway va-t-elle naturellement favoriser ?

#### Correction exercice 8 {collapsible='true'}

La loi de Conway va favoriser un **Monolithe**. Comme la communication est fluide et constante au sein du groupe, le
code va naturellement devenir hautement intégré et centralisé. Forcer des microservices dans ce contexte serait
contre-productif car cela créerait des barrières artificielles là où il n'y en a pas besoin.

---

### Exercice ambitieux : Analyse de la plateforme "MediCheck" {id="exercice-3.4"}

**Contexte** : "MediCheck" est un monolithe C# qui gère les rendez-vous médicaux.
L'entreprise fait face à deux problèmes :

1. Le module de "Traitement d'images radio" consomme énormément de processeur et fait ramer toute l'application.
2. L'équipe "Légale" doit mettre à jour les règles de confidentialité tous les 15 jours, mais cela oblige à redémarrer
   tout le système de prise de rendez-vous, ce qui est inacceptable.

**Travail à faire** :

1. Identifiez quelle partie de l'application gagnerait à être extraite en microservice. Pourquoi ?
2. Expliquez comment la scalabilité granulaire pourrait résoudre le problème du traitement d'images.
3. Proposez une étape intermédiaire pour ne pas tout casser d'un coup.

#### Correction exercice ambitieux {collapsible='true'}

**1. Extraction** :
On doit extraire le "Traitement d'images radio" et le module "Légal/Confidentialité".

- Les images radio car elles ont des besoins en ressources (CPU) très différents du reste.
- Le module légal car il a un cycle de mise à jour beaucoup plus rapide que le reste.

**2. Scalabilité granulaire** :
En extrayant le traitement d'images en microservice, on peut déployer 10 instances de ce service sur des serveurs
puissants (avec GPU/CPU), tout en gardant une seule instance légère pour la prise de rendez-vous. On ne gaspille plus de
ressources.

**3. Étape intermédiaire** :
On peut passer par un **Monolithe Modulaire**. On commence par bien séparer le code en projets C# distincts au sein de
la même solution, avec des interfaces strictes. Une fois la séparation logique réussie, l'extraction physique en
microservices devient un jeu d'enfant.

---

### Conclusion

Le choix entre monolithe et microservices n'est pas un choix de "meilleur outil", mais un choix de **contraintes**. Le
monolithe est votre meilleur ami pour démarrer vite et simplement. Les microservices sont votre bouée de sauvetage quand
la complexité humaine et technique devient trop lourde pour un seul navire.

Dans la dernière partie, nous verrons comment calculer le prix réel de ce passage au distribué : la fameuse "Taxe
Microservices".

## 4. Analyse d'impact et Arbitrage : La Stratégie

Dans cette dernière partie, nous allons mettre de côté la théorie pure pour endosser notre costume de consultant ou de
lead developer. Vous savez désormais *comment* fonctionnent les systèmes distribués, mais la question la plus difficile
reste : *faut-il* le faire ? Le passage au distribué n'est pas un cadeau gratuit, c'est un investissement coûteux qui
doit être rentabilisé.

### L'utilité de cette partie {id="l-utilit-de-cette-partie_1"}

L'objectif est de vous donner les outils pour décider du destin technique d'un projet. Trop de projets échouent parce
qu'ils ont adopté les microservices par mode, sans avoir les reins assez solides pour payer la "taxe" opérationnelle. À
la fin de cette section, vous saurez identifier les signaux qui indiquent qu'il est temps de migrer, ou au contraire,
qu'il est urgent de rester sur un monolithe.

### L'analogie du Restaurant Gastronomique

Imaginez que vous ouvriez un petit restaurant.

1. **Le Monolithe** : Vous faites tout tout seul. Vous prenez la commande, vous cuisinez, vous servez. Si vous avez 4
   tables, c'est parfait. Vous ne perdez pas de temps à parler à un collègue.
2. **La "Taxe" Distribuée** : Votre restaurant devient célèbre. Vous embauchez un chef, un serveur et un plongeur.

- Vous devez maintenant écrire des bons de commande (Sérialisation des données).
- Vous devez vous assurer que le serveur a bien compris le chef (Accusés de réception).
- Vous devez payer des salaires plus élevés et gérer les plannings (Coût opérationnel).
- Si le serveur est lent, le client attend, même si le chef a fini de cuisiner (Latence réseau).

Si vous embauchez 3 personnes pour gérer seulement 2 tables, vous allez faire faillite à cause de la "taxe" de
coordination.

---

### Notion 4.1 : La "Taxe" Microservices {id="notion-4.1"}

#### L'histoire du projet qui coûtait trop cher

Thomas a convaincu son patron de passer aux microservices pour une simple application de gestion de congés. Résultat :
au lieu d'un seul serveur à 20€/mois, ils ont maintenant 12 conteneurs Docker, un orchestrateur, un système de logs
centralisé et une usine de déploiement (CI/CD) ultra-complexe. Les développeurs passent 40% de leur temps à gérer
l'infrastructure au lieu de coder des fonctionnalités. thomas vient de payer la "Taxe Microservices".

#### Présentation de la notion {id="pr-sentation-de-la-notion_3"}

La "Taxe Microservices" représente le surcoût opérationnel et cognitif nécessaire pour faire fonctionner un système
distribué.

<deflist>
<def title="Observabilité">
Dans un monolithe, un `try/catch` suffit. En distribué, il faut corréler les logs de 10 serveurs différents pour comprendre pourquoi une commande a échoué.
</def>
<def title="CI/CD et Automatisation">
Vous ne déployez plus un projet, mais une flotte de services. L'automatisation (Docker, Kubernetes) devient obligatoire, pas optionnelle.
</def>
<def title="Complexité Cognitive">
Un développeur ne peut plus avoir tout le schéma du système dans sa tête. La documentation et les contrats d'interface deviennent vitaux.
</def>
</deflist>

#### Exemple de coût d'infrastructure avec Multipass et Docker

Pour simuler un environnement distribué sur votre machine, vous allez utiliser **Multipass** (pour créer des VM légères)
et **Docker**.

```bash
# Créer deux instances simulant deux nœuds réseau
multipass launch --name node-api
multipass launch --name node-db

# Installer Docker sur node-api pour lancer un microservice
multipass exec node-api -- sudo snap install docker
```

*Note : Multiplier les nœuds augmente la consommation de RAM et de CPU de votre machine de développement.*

#### Exercice rapide 9

**Énoncé** : Citez deux éléments techniques qu'il faut obligatoirement mettre en place lors du passage aux microservices
et qui n'étaient pas nécessaires pour un petit monolithe.

#### Correction exercice 9 {collapsible='true'}

1. **La centralisation des logs** (ex: ELK ou Seq) pour voir ce qui se passe dans tous les services en même temps.
2. **Le Distributed Tracing** (ex: Jaeger ou Zipkin) pour suivre le chemin d'une requête de service en service.

---

### Notion 4.2 : Le Monolithe Modulaire {id="notion-4.2"}

#### L'histoire de la maison aux cloisons amovibles

Plutôt que de construire 5 petites cabanes de jardin (microservices), l'architecte décide de construire une grande
maison, mais avec des cloisons très solides et des entrées indépendantes. Si demain on veut transformer la cuisine en
studio indépendant, il suffira de murer une porte et d'en ouvrir une autre. C'est le **Monolithe Modulaire**.

#### Présentation de la notion {id="pr-sentation-de-la-notion_2"}

Le Monolithe Modulaire est une application déployée comme une seule unité (un seul processus C#), mais dont le code est
rigoureusement séparé en modules étanches qui ne communiquent que via des interfaces.

```mermaid
graph TD
    subgraph "Processus Unique .NET"
        ModuleA[Module Catalogue]
        ModuleB[Module Commande]
        ModuleC[Module Paiement]
    end
    
    ModuleA -- "Interface C#" --> ModuleB
    ModuleB -- "Interface C#" --> ModuleC
    
    DB[(Base de Données Unique avec Schémas séparés)]
    ModuleA --> DB
    ModuleB --> DB
```

#### Pourquoi choisir cela ?

- **Performance** : Les appels entre modules sont des appels mémoire (nanosecondes), pas des appels réseau (
  millisecondes).
- **Simplicité** : Une seule base de données à sauvegarder.
- **Évolutivité** : Si le Module A devient trop gros, son code est déjà prêt à être extrait dans un microservice car il
  est déjà isolé.

#### Exercice rapide 10

**Énoncé** : Dans un monolithe modulaire en C#, comment empêcher techniquement le développeur du Module A d'utiliser
directement les classes privées du Module B ?

#### Correction exercice 10 {collapsible='true'}

On utilise des **projets distincts** (.csproj) dans la solution Visual Studio. Le Module A ne doit avoir une référence
que vers le projet "Abstractions" (interfaces) du Module B, et non vers son implémentation. On peut aussi utiliser le
mot-clé `internal` pour cacher les classes de chaque module.

---

### Notion 4.3 : Architecture Évolutive et DDD {id="notion-4.3"}

#### L'histoire du découpage intelligent

Le Domain-Driven Design (DDD) nous apprend à ne pas découper notre logiciel en fonction de la technique (ex: "le service
qui envoie des mails"), mais en fonction du métier (ex: "le domaine de la logistique").

#### Présentation de la notion {id="pr-sentation-de-la-notion_1"}

L'architecture évolutive consiste à ne pas deviner l'avenir. On commence par un monolithe modulaire. On utilise le **DDD
** pour identifier les **Bounded Contexts** (Contextes Bornés).

<procedure title="Démarche d'extraction d'un service">
<step>Identifier un module qui a des besoins de scalabilité différents (ex: pic de charge).</step>
<step>Vérifier que ce module ne partage aucune table de base de données avec les autres.</step>
<step>Remplacer les appels d'interface C# par des appels HTTP ou des messages.</step>
<step>Déployer ce module dans son propre conteneur Docker.</step>
</procedure>

#### Architecture cible après évolution

```mermaid
graph TD
    Monolith[Monolithe Modulaire]
    ServiceA[Microservice Extraction]
    
    User --> Monolith
    Monolith -- "Appel HTTP / Message" --> ServiceA
```

---

### Exercice ambitieux : Le cas "QuickCommerce" {id="exercice-4.4"}

**Contexte** : "QuickCommerce" est un site de vente en ligne. Ils utilisent un monolithe C# PostgreSQL. Lors des soldes,
le site plante car 90% des utilisateurs consultent le catalogue, ce qui sature la base de données et empêche les 10%
restants de payer.

**Travail à faire** :

1. Proposez une stratégie d'arbitrage : faut-il passer au microservices complet ?
2. Comment le concept de "Lecture seule" (CQRS) pourrait aider sans tout casser ?
3. Rédigez un court argumentaire pour le CTO expliquant pourquoi vous préférez commencer par un Monolithe Modulaire
   plutôt que 15 microservices.

#### Correction exercice ambitieux {collapsible='true'}

**1. Stratégie** :
Non, le passage au microservices complet serait trop risqué et lent. La priorité est de désolidariser la consultation (
catalogue) de l'écriture (commande/paiement).

**2. Utilisation du CQRS** :
On peut créer une réplique de la base de données en "lecture seule" pour le catalogue. Le monolithe reste unique, mais
le code de consultation tape sur la réplique, libérant la base principale pour les paiements. C'est une évolution
architecturale sans changement de topologie majeur.

**3. Argumentaire CTO** :
"Monsieur le CTO, passer à 15 microservices aujourd'hui va multiplier nos coûts d'infrastructure par 3 et ralentir la
livraison des fonctionnalités de 50% à cause de la complexité réseau. Je préconise un **Monolithe Modulaire**. Cela nous
permettra d'isoler proprement le code du Catalogue. Si demain la réplication de base de données ne suffit plus, nous
pourrons extraire ce module en microservice en quelques jours, car les frontières seront déjà propres dans notre code
C#. C'est une stratégie de croissance organique, pas une révolution risquée."

---

### Conclusion {id="conclusion_1"}

La théorie des systèmes distribués n'est pas une invitation à tout distribuer. C'est une mise en garde. En comprenant la
taxe microservices et en privilégiant une approche évolutive (Monolithe -> Modules -> Microservices), vous devenez un
concepteur responsable. Vous ne construisez pas des monuments à la gloire de la technologie, mais des outils adaptés aux
besoins et aux moyens de vos utilisateurs.

Félicitations, vous avez terminé la base théorique ! Vous êtes maintenant prêt à passer à la pratique technique dans les
modules suivants.

## TP : Migration raisonnée de E-Shop Express

Bienvenue dans ce travail pratique de synthèse. Vous allez endosser le rôle d'architecte pour la société "E-Shop
Express". Leur application actuelle est un gros bloc de code qui commence à montrer des signes de fatigue. Votre mission
est de préparer le terrain pour une architecture distribuée, tout en protégeant le système contre les dangers du réseau.

### Objectif du TP

L'objectif est de passer d'un code fortement couplé à un **Monolithe Modulaire**, puis d'extraire un service critique en
**Microservice** tout en implémentant des mécanismes de résilience.

```mermaid
graph TD
    subgraph "Étape 1 : Monolithe"
    M[Monolithe Global]
    end

    subgraph "Étape 2 : Modulaire"
    MA[Module Commande]
    MB[Module Stock]
    M --> MA
    M --> MB
    end

    subgraph "Étape 3 : Distribué"
    SA[Service Commande]
    SB[Service Stock - Docker]
    SA -- HTTP / Polly --> SB
    end
```

---

### Étape 1 : Modularisation et contrat d'interface

Actuellement, le service de commande appelle directement la base de données du stock. C'est une violation de l'
isolation.

<procedure title="Mission 1 : Isoler le Stock">
<step>Créez une interface <code>IInventoryService</code> qui définit une méthode <code>CheckStock(int productId)</code>.</step>
<step>Créez une implémentation <code>LocalInventoryService</code> qui simule une lecture en base de données (avec un <code>Thread.Sleep</code> de 50ms).</step>
<step>Modifiez votre classe <code>OrderProcessor</code> pour qu'elle utilise l'interface via injection de dépendances.</step>
</procedure>

### Étape 2 : Simulation de la réalité du réseau (Fallacies)

Nous allons simuler le fait que le réseau est instable (Fallacy #1 et #2).

<procedure title="Mission 2 : Introduire l'instabilité">
<step>Créez un décorateur ou modifiez votre service de stock pour qu'une fois sur cinq, il mette 3 secondes à répondre ou lance une exception.</step>
<step>Observez l'impact sur le <code>OrderProcessor</code> : tout le système de commande est maintenant ralenti par le stock.</step>
</procedure>

### Étape 3 : Extraction en Microservice avec Docker

Il est temps d'extraire le stock. Il doit devenir un processus indépendant.

<procedure title="Mission 3 : Conteneurisation">
<step>Créez un petit projet API Web C# qui expose l'endpoint <code>/inventory/{id}</code>.</step>
<step>Créez un fichier <code>docker-compose.yml</code> pour lancer ce service.</step>
<step>Dans le projet principal, créez une nouvelle implémentation <code>RemoteInventoryService</code> qui utilise <code>HttpClient</code> pour appeler le service Docker.</step>
</procedure>

### Étape 4 : Mise en œuvre de la résilience (CAP et Polly)

Le système est maintenant distribué, il est donc vulnérable. Nous devons appliquer un arbitrage de type **AP** (
Disponibilité) : si le stock est injoignable, on préfère donner une réponse estimée plutôt que de bloquer la vente.

<procedure title="Mission 4 : Sécuriser les appels">
<step>Installez le package NuGet <code>Polly</code>.</step>
<step>Implémentez un <b>Timeout</b> de 1 seconde sur l'appel au stock.</step>
<step>Ajoutez une <b>Fallback Policy</b> (Politique de secours) : si le service de stock est en panne ou trop lent, le système de commande doit répondre "Stock inconnu (vérification manuelle requise)" au lieu de planter.</step>
</procedure>

---

### Correction du TP {collapsible='true'}

#### 1. Le contrat d'interface et le processeur

```c#
// Le contrat qui permet l'isolation
public interface IInventoryService
{
    Task<bool> IsInStockAsync(int productId);
}

// Le processeur de commande qui ne dépend plus de l'implémentation
public class OrderProcessor
{
    private readonly IInventoryService _inventoryService;

    public OrderProcessor(IInventoryService inventoryService)
    {
        _inventoryService = inventoryService;
    }

    public async Task ProcessOrder(int productId)
    {
        Console.WriteLine($"Analyse de la commande pour le produit {productId}...");
        
        // Appel au service (on ne sait pas s'il est local ou distant)
        var available = await _inventoryService.IsInStockAsync(productId);

        if (available)
            Console.WriteLine("Commande validée !");
        else
            Console.WriteLine("Commande refusée : Rupture de stock.");
    }
}
```

#### 2. Le service distant avec résilience (Polly)

Voici comment transformer l'échec potentiel en succès dégradé.

```c#
using Polly;
using Polly.Timeout;

public class RemoteInventoryService : IInventoryService
{
    private readonly HttpClient _httpClient;

    public RemoteInventoryService(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }

    public async Task<bool> IsInStockAsync(int productId)
    {
        // 1. Définir une politique de secours (Fallback)
        var fallbackPolicy = Policy<bool>
            .Handle<Exception>()
            .FallbackAsync(true); // Par défaut, on accepte la commande (Arbitrage AP)

        // 2. Définir un Timeout (Fallacy : La latence n'est pas nulle)
        var timeoutPolicy = Policy.TimeoutAsync(1, TimeoutStrategy.Pessimistic);

        // 3. Combiner et exécuter
        return await fallbackPolicy.ExecuteAsync(async () => 
        {
            return await timeoutPolicy.ExecuteAsync(async () => 
            {
                var response = await _httpClient
                    .GetAsync($"http://localhost:5001/inventory/{productId}");
                
                response.EnsureSuccessStatusCode();
                var content = await response.Content.ReadAsStringAsync();
                return bool.Parse(content);
            });
        });
    }
}
```

#### 3. Orchestration Docker

Fichier `docker-compose.yml` pour simuler les deux nœuds.

```yaml
version: '3.8'
services:
  inventory-api:
    build: ./InventoryService
    ports:
      - "5001:80"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development

  order-app:
    build: ./OrderApp
    depends_on:
      - inventory-api
    environment:
      - InventoryServiceUrl=http://inventory-api/inventory/
```

#### Analyse de la solution

Dans cette correction, nous avons appliqué les 4 piliers du module :

1. **Fallacies** : Nous avons géré la latence avec un `TimeoutPolicy`.
2. **CAP/PACELC** : En utilisant une `FallbackPolicy` qui renvoie `true`, nous avons choisi la **Disponibilité (A)** sur
   la **Cohérence (C)**. Nous acceptons le risque d'une erreur de stock pour ne pas perdre la vente.
3. **Monolithe vs Microservice** : Nous avons utilisé une interface pour que le `OrderProcessor` n'ait pas besoin d'être
   modifié lors de l'extraction du service.
4. **Taxe Opérationnelle** : Nous avons introduit Docker et Polly, ce qui ajoute de la complexité mais permet la
   scalabilité.

## Conclusion et Auto-évaluation du module

Nous voici au terme de ce premier module théorique. Vous avez exploré les fondations invisibles mais indispensables sur
lesquelles reposent toutes les architectures modernes. Vous avez appris que le réseau est un acteur capricieux, que la
donnée ne peut pas être partout parfaite en même temps, et que le choix d'une architecture est avant tout une affaire de
compromis stratégiques et humains.

Gardez en tête que l'architecture logicielle n'est pas une science exacte, mais l'art de choisir les contraintes que l'
on est prêt à assumer. Que vous restiez sur un monolithe modulaire ou que vous basculiez vers les microservices, votre
boussole sera désormais la résilience et la valeur métier.

---

### Auto-évaluation

Ce questionnaire vous permet de valider vos acquis sur les concepts de base des systèmes distribués. Prenez le temps de
réfléchir à chaque situation avant de consulter la correction.

#### Questions à choix multiple (QCM)

**1. Parmi les propositions suivantes, laquelle est une "Fallacy" (contre-vérité) du réseau ?**

- A. La topologie du réseau est dynamique et changeante.
- B. Le coût de transport des données est nul.
- C. La bande passante est limitée.
- D. Le réseau n'est pas sécurisé par défaut.

**2. Selon le théorème CAP, que se passe-t-il obligatoirement en cas de coupure réseau (Partition) ?**

- A. On doit sacrifier la tolérance au partitionnement.
- B. Le système s'arrête automatiquement.
- C. On doit choisir entre la Cohérence (C) et la Disponibilité (A).
- D. La cohérence forte est maintenue sans perte de performance.

**3. Qu'est-ce que la Loi de Conway nous apprend sur l'architecture ?**

- A. Le code le plus rapide est celui qui ne traverse pas le réseau.
- B. La performance d'un système dépend du nombre de serveurs.
- C. L'architecture d'un logiciel reflète la structure de communication de l'équipe.
- D. Un système distribué doit toujours être écrit en C#.

**4. Dans le théorème PACELC, que signifie le "E" de l'acronyme ?**

- A. Error : la gestion des erreurs lors d'un partitionnement.
- B. Eventual : la cohérence éventuelle obligatoire.
- C. Encryption : la sécurité nécessaire au transport.
- D. Else : le comportement du système en fonctionnement normal (hors panne).

**5. Quel est l'atout majeur d'un Monolithe Modulaire par rapport aux Microservices ?**

- A. Il permet des appels en mémoire ultra-rapides entre les modules.
- B. Il nécessite obligatoirement l'usage de Kubernetes.
- C. Il permet de supprimer totalement le besoin de base de données.
- D. Il garantit que le réseau est toujours fiable.

#### Questions ouvertes

1. **Le Design for Failure** : Pourquoi est-il plus efficace de concevoir un système qui accepte l'échec plutôt que d'
   essayer de construire un système infaillible ?
2. **La Cohérence Éventuelle** : Expliquez ce concept avec l'exemple d'un réseau social (mur d'actualités).
3. **L'arbitrage architectural** : Quels sont les deux indicateurs principaux qui devraient vous pousser à extraire un
   module d'un monolithe pour en faire un microservice indépendant ?

---

### Correction de l'auto-évaluation {collapsible="true"}

#### Réponses au QCM

1. **Réponse B** : C'est une erreur classique de croire que transporter des données ne coûte rien. Dans le cloud, chaque
   Go transféré est facturé.
2. **Réponse C** : En cas de partition (P), le choix est binaire : soit on refuse de répondre pour rester cohérent (CP),
   soit on répond une donnée potentiellement périmée pour rester disponible (AP).
3. **Réponse C** : C'est un principe organisationnel. Si vos équipes sont silotées, votre logiciel sera découpé de la
   même manière.
4. **Réponse D** : PACELC étend CAP en demandant : "S'il n'y a pas de panne (Else), préférez-vous la Latence (L) ou la
   Cohérence (C) ?".
5. **Réponse A** : Comme tout tourne dans le même processus, on évite la "taxe réseau" et la complexité de la
   sérialisation pour les communications internes.

#### Réponses aux questions ouvertes

**1. Le Design for Failure**
Concevoir un système infaillible est une illusion car le réseau, le matériel et les services tiers sont hors de votre
contrôle. Le "Design for Failure" accepte cette réalité. En utilisant des mécanismes comme les Timeouts ou les Circuit
Breakers, on empêche qu'une petite panne locale ne se propage et ne fasse s'écrouler tout le système (effet cascade).
Cela permet de maintenir un service dégradé mais fonctionnel, ce qui est préférable à un arrêt total.

**2. La Cohérence Éventuelle**
Sur un mur d'actualités, si vous postez un message, il n'est pas vital que vos 5000 amis le voient à la microseconde
exacte. Le système privilégie la rapidité d'affichage. Les données sont répliquées sur différents serveurs de manière
asynchrone. À un instant T, deux amis peuvent voir un nombre de "likes" différent, mais le système garantit qu'après
quelques secondes (éventuellement), tout le monde verra la même information.

**3. L'arbitrage architectural**
Les deux indicateurs majeurs sont :

1. **La scalabilité différenciée** : un module spécifique a besoin de beaucoup plus de ressources (ex: CPU pour du
   traitement d'image) que le reste de l'application.
2. **L'autonomie de déploiement** : une équipe métier doit pouvoir mettre à jour son module très fréquemment sans
   risquer de casser les autres parties du système ou sans attendre le cycle de déploiement global du monolithe.

#### Exemple de code pour l'idempotence (Question ouverte subsidiaire)

Pour garantir qu'un réessai (Retry) ne crée pas de doublon, on utilise souvent une clé d'idempotence.

```c#
public async Task ProcessPaymentAsync(Guid idempotencyKey, decimal amount)
{
    // On vérifie si cette transaction unique a déjà été traitée
    if (await _database.ExistsAsync(idempotencyKey))
    {
        return; // On ignore la demande, c'est un doublon réseau
    }

    // Sinon, on traite et on enregistre la clé
    await _database.SaveTransactionAsync(idempotencyKey, amount);
}
```