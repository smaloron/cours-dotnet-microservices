# Architecture Orientée Événements et Messaging avec MassTransit

Imaginons que vous souhaitiez commander un meuble sur mesure chez un artisan. Dans un monde purement synchrone (comme un
appel téléphonique), vous devriez rester au bout du fil pendant que l'artisan vérifie ses stocks, cherche ses outils et
planifie sa semaine. Si l'artisan ne décroche pas, votre commande échoue immédiatement. Vous êtes bloqué, et lui aussi
est interrompu dans son travail par chaque appel.

Dans le développement d'applications modernes, l'utilisation exclusive d'appels HTTP (REST) entre les services crée ce
même type de dépendance rigide, appelée couplage temporel. Si le service de paiement est indisponible au moment où le
service de commande l'appelle, toute la transaction s'effondre.

Ce module vous introduit au Messaging (Messagerie) et à l'Architecture Orientée Événements (EDA - Event-Driven
Architecture). Au lieu de téléphoner, nous allons apprendre à utiliser une "boîte aux lettres" intelligente. Un service
y dépose un message et continue son travail. Le service destinataire récupère le message quand il est disponible.

L'intérêt de ce module est de vous apprendre à construire des systèmes :

- Résilients : une panne temporaire d'un composant n'arrête pas tout le système.
- Scalables : vous pourrez traiter des milliers de commandes en les lissant dans le temps.
- Découplés : chaque service ignore les détails techniques des autres, il ne connaît que le message.

Nous utiliserons RabbitMQ comme agent de message (Message Broker) et MassTransit, une bibliothèque incontournable en
environnement .NET, qui agit comme un traducteur universel et un cadre de travail simplifié pour gérer ces échanges
complexes.

### Objectifs du module

Au terme de ce module vous serez capable de :

- Expliquer la différence conceptuelle entre une communication synchrone et asynchrone.
- Déployer et configurer un serveur RabbitMQ à l'aide de Docker.
- Configurer le bus de messages MassTransit au sein d'une solution C# .NET.
- Concevoir des contrats de messages clairs en utilisant les types records.
- Implémenter le pattern Publish/Subscribe pour diffuser des événements à plusieurs services.
- Créer des consommateurs (Consumers) robustes capables de traiter des messages de manière autonome.
- Configurer des stratégies de résilience comme le "Retry" (re-tentative) pour gérer les erreurs passagères.
- Superviser le flux de messages via l'interface d'administration de RabbitMQ.

Voici le contenu du chapitre avec tous les niveaux de titres augmentés d'un cran :

## 1. Introduction au Messaging : sortir du tout-synchrone

Cette première partie pose les bases de la réflexion architecturale moderne. Jusqu'à présent, vous avez probablement
construit des applications où un service appelle directement un autre via une requête HTTP. Si c'est simple à concevoir,
cela devient un piège dès que votre application grandit. Nous allons voir comment le messaging permet de libérer vos
services de la dépendance aux autres.

#### L'analogie du restaurant

Imaginons deux types de service dans un restaurant :

1. **Le mode Synchrone** : Vous commandez un burger au comptoir. Le serveur part en cuisine, attend que le cuisinier
   grille la viande, prépare le pain, et assemble le tout. Pendant ce temps, vous restez planté devant la caisse,
   bloquant la file d'attente. Si le cuisinier tombe malade à ce moment-là, le serveur reste bloqué à l'attendre et
   personne d'autre ne peut commander.
2. **Le mode Asynchrone** : Vous commandez votre burger. Le serveur note la commande sur un ticket, le pose sur un rail
   en cuisine (le Broker) et vous donne un biper. Vous allez vous asseoir. Le serveur s'occupe immédiatement du client
   suivant. Le cuisinier prendra le ticket dès qu'il sera libre.

Le messaging, c'est ce rail à tickets.

### 1.1 Les limites du couplage synchrone {id="notion-1.1"}

#### Pourquoi le "tout HTTP" peut devenir un danger ?

Imaginez que vous gérez un site de e-commerce. Lorsqu'un client valide son panier, votre service `OrderService` doit
appeler le service `InventoryService` pour réserver le stock, puis le service `PaymentService` pour débiter la carte.

Si le service de paiement met 5 secondes à répondre à cause d'une surcharge, votre client attend 5 secondes avec un
écran de chargement. Pire : si le service de paiement est en maintenance, la commande échoue totalement, alors que le
client voulait juste acheter.

C'est ce qu'on appelle le **couplage temporel** : le Service A et le Service B doivent être disponibles exactement au
même moment pour que l'action réussisse.

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Order Service
    participant P as Payment Service (DOWN)
    C ->> O: POST /api/orders
    Note over O: Traitement commande
    O ->> P: POST /api/payments
    P --x O: Échec (Timeout/500)
    O --x C: Erreur 500 : Commande échouée
```

#### Le risque d'effondrement en cascade (Cascading Failures)

Lorsqu'un service lent commence à bloquer tous ceux qui l'appellent, les ressources (mémoire, processeur) de tous les
services s'épuisent. C'est l'effet domino.

<deflist>
<def title="Couplage Temporel">
État où un système dépend de la disponibilité immédiate et simultanée de tous ses composants pour fonctionner.
</def>
<def title="Cascading Failure">
Défaillance d'un composant qui entraîne la défaillance successive des autres composants par propagation de la charge ou des erreurs.
</def>
</deflist>

#### Exemple concret en C# (Problématique)

Voici ce qu'on veut éviter dans une architecture distribuée à grande échelle :

```c#
// Exemple de couplage fort à éviter
public async Task<IActionResult> Checkout(Order order)
{
    // Si PaymentService est lent ou éteint, 
    // cette méthode bloque et consomme un thread
    var response = await _httpClient.PostAsJsonAsync(
        "http://payment-service/pay", 
        order.PaymentDetails
    );

    if (!response.IsSuccessStatusCode)
    {
        return StatusCode(500, "Le paiement a échoué");
    }

    return Ok();
}
```

#### Exercice rapide 1.1

**Question :** Citez deux inconvénients majeurs d'une architecture où chaque service appelle l'autre par HTTP de manière
bloquante lors d'un pic de charge.

##### Correction exercice 1.1 {collapsible='true'}

1. **Indisponibilité propagée** : Si un service secondaire tombe, le service principal tombe aussi (effet domino).
2. **Utilisation inefficace des ressources** : Les threads du service appelant restent bloqués en attente d'une réponse,
   ce qui empêche de traiter d'autres requêtes entrantes.

---

### 1.2 La Communication Asynchrone et le Message Broker {id="notion-1.2"}

#### Comment reprendre le contrôle ?

Plutôt que d'attendre une réponse, le service va émettre un message. C'est le concept de **Fire and Forget** (Envoyer et
oublier).

Pour que cela fonctionne, nous avons besoin d'un intermédiaire de confiance : le **Message Broker**. Son rôle est de
recevoir le message, de le stocker de manière sécurisée (persistance) et de le livrer au destinataire dès que celui-ci
est prêt.

```mermaid
graph TD
    OrderService[Order Service]
    Broker[Message Broker / Queue]
    PaymentService[Payment Service]
    OrderService -->|1 . Publie 'OrderCreated'| Broker
    Broker -.->|2 . Stocke le message| Broker
    Broker -->|3 . Délivre quand dispo| PaymentService
```

#### Les avantages clés

<deflist>
<def title="Load Leveling (Lissage de charge)">
Pendant un pic de charge (ex: Black Friday), les messages s'accumulent dans la file. Le service de destination les traite à son rythme sans exploser.
</def>
<def title="Découplage Temporel">
Le service de commande peut fonctionner même si le service de paiement est arrêté pour maintenance. Les messages attendront dans la file.
</def>
<def title="Scalabilité Horizontale">
Si la file de messages s'agrandit trop vite, on peut lancer 3 instances du service de paiement pour vider la file plus rapidement.
</def>
</deflist>

#### Analogie de la boîte aux lettres

Le Message Broker est comme le centre de tri de la Poste. Vous déposez votre lettre (le message) dans la boîte. Vous ne
savez pas quand le destinataire la lira, mais vous avez la garantie que la Poste essaiera de la livrer. Vous pouvez
continuer votre journée immédiatement après avoir posté la lettre.

#### Exercice rapide 1.2

**Objectif :** Identifier le rôle du Broker.
**Question :** Dans un système de messagerie, si le consommateur (le service qui reçoit) est éteint, que devient le
message envoyé par le producteur ?

##### Correction exercice 1.2 {collapsible='true'}

Le message est conservé de manière persistante dans une "Queue" (file d'attente) sur le Message Broker. Il sera délivré
au consommateur dès que celui-ci redémarrera et se reconnectera au Broker.

---

### Exercice de synthèse de la partie 1

Vous travaillez pour une application de réservation de billets de concert. Lors de l'ouverture de la billetterie pour
une star internationale, vous recevez 10 000 requêtes par seconde.

Votre système doit :

1. Enregistrer la réservation.
2. Envoyer un mail de confirmation.
3. Générer un PDF de facture.

Le service d'envoi de mail et le générateur de PDF sont lents (environ 2 secondes par opération).

**Travail à faire :**

1. Expliquez pourquoi une approche purement synchrone (HTTP) va faire planter le serveur de réservation.
2. Proposez une organisation utilisant un Message Broker.

##### Correction exercice de synthèse {collapsible='true'}

1. **Problème du synchrone** : Avec 10 000 requêtes/seconde et des traitements de 2 secondes, le serveur de réservation
   va très vite épuiser son pool de threads. Les connexions HTTP vont s'accumuler en attente, le processeur va saturer,
   et les nouveaux clients recevront des erreurs de "Timeout" ou "Service Unavailable". Le système s'effondre car il
   tente de tout faire en même temps de manière bloquante.

2. **Solution avec Broker** :
    - Le **Service Réservation** enregistre rapidement la demande en base de données, publie un message
      `ReservationConfirmed` dans le Broker, et répond immédiatement "Merci, votre réservation est en cours" au client.
    - Le **Service Mail** s'abonne à ce message. Il récupère les messages un par un et envoie les mails à son rythme (
      ex: 50 par seconde).
    - Le **Service Facturation** s'abonne aussi au même message. Il génère les PDF en arrière-plan.
    - **Résultat** : Le client a une réponse instantanée, et même si le système met 10 minutes à écouler la file de
      mails, aucune commande n'est perdue.

---

### Conclusion de la partie 1

Nous avons compris que la communication synchrone crée une dépendance dangereuse entre les services. Le messaging
introduit un intermédiaire (le Broker) qui permet de découpler les systèmes dans le temps.

Les points clés à retenir sont :

- Le **découplage** améliore la robustesse.
- Le **lissage de charge** protège les services fragiles.
- On accepte une **consistance éventuelle** (le mail n'arrive pas à la milliseconde, mais il arrive sûrement).

Dans la partie suivante, nous allons installer et explorer techniquement notre premier Broker : **RabbitMQ**.

Voici le contenu du chapitre avec tous les titres augmentés d'un niveau :

## 2. RabbitMQ : les fondations du broker

Avant d'utiliser un outil qui simplifie tout comme MassTransit, il est indispensable de comprendre ce qui se passe "sous
le capot". RabbitMQ est l'un des agents de messages (Message Brokers) les plus populaires au monde. Il agit comme un hub
logistique qui reçoit, trie et distribue vos messages.

Imaginez un aéroport international : les bagages (messages) arrivent par différents vols (producteurs), passent par un
système de tri automatisé (exchanges), sont placés sur des tapis roulants spécifiques (queues) et sont enfin récupérés
par les passagers (consommateurs). Sans ce système de tri, l'aéroport serait un chaos total où chacun chercherait sa
valise au milieu de milliers d'autres.

### 2.1 Anatomie de RabbitMQ {id="notion-2.1"}

#### Comment circule l'information ?

Dans RabbitMQ, un message ne tombe pas directement dans une file d'attente. Il suit un parcours précis impliquant
plusieurs acteurs.

L'analogie du courrier postal est ici parfaite :

- Le **Producer** est la personne qui écrit la lettre et la dépose dans la boîte jaune.
- Le **Consumer** est le destinataire qui relève son courrier.
- La **Queue** est la boîte aux lettres physique du destinataire.
- Le **Message** est la lettre elle-même.

Cependant, il manque un élément invisible dans la vie réelle mais crucial ici : le centre de tri. Dans RabbitMQ, on
appelle cela l'**Exchange**.

```mermaid
graph TD
    P[Producer] -->|Envoie| E[Exchange]
    E -->|Route| Q[Queue]
    Q -->|Délivre| C[Consumer]
```

#### Les composants clés

<deflist>
<def title="Producer (Producteur)">
Une application (souvent un service web) qui envoie des messages vers un Exchange.
</def>
<def title="Exchange (Échangeur)">
Le cerveau du routage. Il reçoit les messages et décide dans quelle(s) file(s) les envoyer selon des règles précises.
</def>
<def title="Queue (File d'attente)">
Un tampon de stockage (buffer) qui garde les messages en mémoire ou sur disque jusqu'à ce qu'un consommateur les traite.
</def>
<def title="Consumer (Consommateur)">
Une application qui attend de recevoir des messages pour effectuer un travail.
</def>
</deflist>

#### Mise en pratique : Lancer RabbitMQ avec Docker

Pour commencer à manipuler RabbitMQ, nous allons utiliser Docker. Cela nous permet d'avoir un serveur prêt en quelques
secondes sans polluer notre système.

<procedure title="Lancement de RabbitMQ Management">
<step>
Ouvrez votre terminal (ou votre instance Multipass).
</step>
<step>
Exécutez la commande suivante pour lancer RabbitMQ avec l'interface d'administration :

```bash
docker run -d --name rabbitmq \
  -p 5672:5672 -p 15672:15672 \
  rabbitmq:3-management
```

</step>
<step>
Accédez à l'interface via votre navigateur sur `http://localhost:15672` (identifiants par défaut : guest / guest).
</step>
</procedure>

#### Exercice rapide 2.1

**Question :** Pourquoi un producteur n'envoie-t-il pas son message directement dans une Queue ?

##### Correction exercice 2.1 {collapsible='true'}

Pour maintenir un découplage maximal. En passant par un **Exchange**, le producteur n'a pas besoin de savoir combien de
queues existent ou qui va lire le message. C'est l'Exchange qui gère la logique de distribution, ce qui permet de
modifier l'architecture (ajouter des consommateurs) sans toucher au code du producteur.

---

### 2.2 La logique de routage via les Exchanges {id="notion-2.2"}

#### Comment décider du destinataire ?

Imaginez un grand centre de tri de colis. Selon le type de colis, le traitement est différent : les lettres standards
vont vers un casier, les colis fragiles vers un autre, et les courriers prioritaires sont dupliqués pour être suivis.

Dans RabbitMQ, ce comportement est défini par le type d'**Exchange**.

<tabs>
<tab title="Fanout (Diffusion)">
L'Exchange ignore totalement les règles et envoie une copie du message à **toutes** les queues qui lui sont liées.
Analogie : Un présentateur qui parle dans un mégaphone. Tout le monde aux alentours entend le message.
</tab>
<tab title="Direct (Ciblage)">
Le message est envoyé à la queue dont la **Routing Key** (clé de routage) correspond exactement à celle du message.
Analogie : Une secrétaire qui transfère un appel vers un poste interne spécifique (ex: poste 102).
</tab>
<tab title="Topic (Pattern)">
Le routage est basé sur des motifs (wildcards). On peut utiliser des points comme séparateurs (ex: `commande.europe.sport`).
Analogie : Un système d'abonnement à des mots-clés sur un réseau social.
</tab>
</tabs>

#### Schéma des types d'échanges

```mermaid
graph TD
    Msg[Message + Routing Key] --> Ex{Exchange}
    Ex -->|Fanout| Q1[Queue A]
    Ex -->|Fanout| Q2[Queue B]
    Ex -->|Direct 'orange'| Q3[Queue Orange Only]
    Ex -->|Topic 'order . *'| Q4[Queue All Orders]
```

#### Exercice rapide 2.2

**Question :** Vous créez un système où, pour chaque nouvelle inscription d'utilisateur, vous devez à la fois envoyer un
mail de bienvenue ET créer un dossier dans le service de statistiques. Quel type d'Exchange est le plus approprié ?

##### Correction exercice 2.2 {collapsible='true'}

L'Exchange de type **Fanout**. Il permet de diffuser l'événement "UtilisateurInscrit" simultanément à la queue du
service Mail et à la queue du service Stats sans que ces deux services n'aient besoin de se connaître.

---

### 2.3 Persistance et Fiabilité (Ack / Nack) {id="notion-2.3"}

#### Comment être sûr qu'un message n'est pas perdu ?

Imaginez que vous demandiez à un ami de porter un colis fragile. S'il le pose sur le pas de la porte et s'en va sans
vérifier que vous êtes là, le colis peut être volé. RabbitMQ utilise un système d'**Accusé de Réception** (
Acknowledgment) pour éviter cela.

<deflist>
<def title="ACK (Acknowledgment)">
Le consommateur dit à RabbitMQ : "C'est bon, j'ai fini de traiter le message, tu peux le supprimer de la file".
</def>
<def title="NACK (Negative Ack) / Reject">
Le consommateur dit : "Je n'ai pas pu traiter ce message (erreur, crash)". RabbitMQ peut alors remettre le message dans la file pour qu'il soit traité plus tard ou par un autre consommateur.
</def>
</deflist>

> [!WARNING]
> Si vous ne renvoyez jamais d'ACK, RabbitMQ gardera le message indéfiniment. Si cela arrive pour des milliers de
> messages, la mémoire du serveur va saturer et RabbitMQ finira par planter.

#### La persistance des données

Par défaut, si le serveur RabbitMQ redémarre, toutes les queues et les messages en mémoire sont perdus. Pour éviter
cela, il faut :

1. Déclarer la Queue comme **Durable**.
2. Marquer les messages comme **Persistants**.

#### Exercice rapide 2.3

**Question :** Que se passe-t-il si un service consommateur plante au milieu de son traitement alors qu'il n'a pas
encore envoyé son ACK à RabbitMQ ?

##### Correction exercice 2.3 {collapsible='true'}

RabbitMQ détecte la fermeture de la connexion TCP avec le consommateur. Comme le message n'a pas été acquitté (ACK),
RabbitMQ remet automatiquement le message dans la queue (Re-queue). Ainsi, un autre consommateur disponible pourra le
récupérer, garantissant qu'aucune donnée n'est perdue malgré le plantage.

---

### Exercice de synthèse de la partie 2 : Conception d'un flux logistique

Vous concevez un système pour une entreprise de logistique.

- Lorsqu'un colis est scanné, un message est produit.
- Si le colis est "Urgent", il doit aller vers une file traitée par des camions express.
- Dans tous les cas (Urgent ou Standard), une copie du message doit aller vers une file d'archivage historique.

**Travail à faire :**

1. Quel type d'Exchange utiliseriez-vous pour gérer à la fois le filtrage par priorité et la copie systématique vers l'
   archive ? Justifiez.
2. Dessinez (mentalement ou sur papier) le lien entre l'Exchange et les Queues.

#### Correction exercice de synthèse {collapsible='true' id="correction-exercice-de-synth-se_1"}

1. **Solution : L'Exchange de type TOPIC.**
    - On pourrait utiliser une Routing Key formatée comme ceci : `priorite.type` (ex: `urgent.colis` ou `normal.colis`).
    - La **Queue Express** serait liée (binding) avec la clé `urgent.#`. Elle ne recevrait que les messages urgents.
    - La **Queue Archive** serait liée avec la clé `#` (ou `*.*`). Elle recevrait TOUS les messages, quel que soit le
      niveau de priorité.

2. **Structure :**
    - Producer -> Exchange (Topic)
    - Exchange --(binding: urgent.#)--> Queue Express
    - Exchange --(binding: #)--> Queue Archive

---

### Conclusion de la partie 2

Vous maîtrisez maintenant les composants de base de RabbitMQ : les Producteurs, les Consommateurs, les Queues et surtout
les Exchanges qui pilotent l'aiguillage des données. Vous avez également compris l'importance des ACK pour la fiabilité
du système.

Cependant, configurer tout cela "à la main" en C# (créer les connexions, déclarer les exchanges, gérer les boucles de
lecture) est long et source d'erreurs. Dans la partie suivante, nous allons découvrir comment **MassTransit** va
automatiser toute cette plomberie pour nous permettre de nous concentrer sur le code métier.

Voici le contenu de la partie 3 avec tous les niveaux de titres augmentés d'un cran :

## 3. MassTransit : l'abstraction de haut niveau

Dans la partie précédente, nous avons vu que RabbitMQ est un outil puissant mais qui demande une configuration
minutieuse (créer les exchanges, lier les queues, gérer les connexions TCP). En tant que développeur, faire cette "
plomberie" pour chaque projet est fastidieux et risqué. C'est ici qu'intervient **MassTransit**.

MassTransit est un **Bus de messages** pour .NET. C'est un framework qui se place au-dessus de brokers comme RabbitMQ ou
Azure Service Bus pour simplifier radicalement leur utilisation.

### 3.1 Pourquoi utiliser MassTransit ? {id="notion-3.1"}

#### L'analogie de la télécommande universelle

Imaginez que vous ayez plusieurs appareils chez vous : une télévision Sony, un lecteur DVD Samsung et une barre de son
Bose. Chaque appareil a ses propres codes et sa propre façon de fonctionner. Si vous changez de télévision pour une LG,
vous devez réapprendre à utiliser sa télécommande.

MassTransit est comme une **télécommande universelle intelligente**. Vous apprenez à utiliser un seul outil. Si demain
vous décidez de remplacer RabbitMQ par Amazon SQS ou Azure Service Bus, vous n'avez quasiment pas besoin de modifier
votre code métier. La "télécommande" (MassTransit) s'occupe de traduire vos commandes pour le nouvel appareil.

#### Les avantages concrets

<deflist>
<def title="Abstraction du Transport">
Vous écrivez du code C# standard, et MassTransit gère les spécificités techniques du broker choisi.
</def>
<def title="Gestion de la Topologie">
MassTransit crée automatiquement les Exchanges et les Queues pour vous dans RabbitMQ en suivant les meilleures pratiques. Plus besoin de les créer à la main.
</def>
<def title="Patterns Intégrés">
Le framework inclut nativement la gestion des erreurs, les re-tentatives (retries), et des fonctionnalités avancées comme les Sagas (orchestration de processus longs).
</def>
</deflist>

```mermaid
graph LR
    App[Votre Code C#] --> MT[MassTransit]
    MT -.-> Rmq[RabbitMQ]
    MT -.-> Asb[Azure Service Bus]
    MT -.-> Mem[In-Memory]
```

#### Exercice rapide 3.1

**Question :** Quel est le principal avantage de MassTransit si votre entreprise décide de migrer ses serveurs d'un
centre de données local vers le cloud Azure ?

##### Correction exercice 3.1 {collapsible='true'}

Le principal avantage est l'**abstraction du transport**. Vous n'aurez qu'à modifier quelques lignes de configuration
dans votre `Program.cs` pour passer de RabbitMQ à Azure Service Bus. Votre logique métier (consommateurs, messages)
restera strictement la même.

---

### 3.2 Configuration et Setup {id="notion-3.2"}

#### Comment brancher MassTransit dans un projet .NET ?

L'intégration de MassTransit est pensée pour l'injection de dépendances moderne de .NET. C'est comme installer un nouvel
autoradio dans une voiture moderne : il suffit de brancher les prises standards.

<procedure title="Installation et configuration de base">
<step>
Ajoutez les packages NuGet nécessaires à votre projet :

```bash
dotnet add package MassTransit.RabbitMQ
```

</step>
<step>
Configurez le bus dans le fichier `Program.cs` de votre application Worker ou Web API.
</step>
</procedure>

#### Exemple de configuration standard

Voici comment on initialise MassTransit pour qu'il communique avec notre instance RabbitMQ Docker :

```c#
using MassTransit;

var builder = WebApplication.CreateBuilder(args);

// Configuration de MassTransit
builder.Services.AddMassTransit(x =>
{
    // On indique à MassTransit d'utiliser RabbitMQ
    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("localhost", "/", h => {
            h.Username("guest");
            h.Password("guest");
        });

        // Configuration automatique des endpoints
        cfg.ConfigureEndpoints(context);
    });
});

var app = builder.Build();
app.Run();
```

> [!NOTE]
> La méthode `ConfigureEndpoints(context)` est magique : elle détecte automatiquement tous les consommateurs (Consumers)
> déclarés dans votre projet et crée les queues correspondantes dans RabbitMQ.

#### Exercice rapide 3.2

**Question :** À quoi servent les identifiants "guest/guest" dans la configuration ci-dessus ?

##### Correction exercice 3.2 {collapsible='true'}

Ce sont les identifiants de connexion par défaut au serveur RabbitMQ. Ils permettent à MassTransit de s'authentifier
auprès du broker pour pouvoir créer des files d'attente et échanger des messages.

---

### 3.3 Le bus "In-Memory" pour le développement {id="notion-3.3"}

#### Faut-il toujours avoir RabbitMQ allumé ?

Imaginez un pilote d'avion. Avant de voler sur un véritable Boeing, il s'entraîne sur un simulateur. Le simulateur
réagit exactement comme le vrai avion, mais sans consommer de kérosène et sans risque.

MassTransit propose un mode **In-Memory**. Il simule le comportement d'un broker de messages directement dans la mémoire
vive de votre application.

<tabs>
<tab title="In-Memory">
Idéal pour les tests unitaires ou le développement rapide sans installer Docker. 
**Attention** : Si l'application s'arrête, tous les messages sont perdus.
</tab>
<tab title="RabbitMQ">
Utilisé pour le développement local avancé et la production.
Les messages sont persistants et survivent aux redémarrages.
</tab>
</tabs>

#### Exemple de switch pour les tests

```c#
builder.Services.AddMassTransit(x =>
{
    if (builder.Environment.IsDevelopment())
    {
        // Simulation en mémoire pour aller plus vite en dev
        x.UsingInMemory((context, cfg) =>
        {
            cfg.ConfigureEndpoints(context);
        });
    }
    else
    {
        // Vrai broker pour la production
        x.UsingRabbitMq((context, cfg) => { /* ... */ });
    }
});
```

#### Exercice rapide 3.3

**Question :** Pourquoi ne faut-il jamais utiliser `UsingInMemory` en production ?

##### Correction exercice 3.3 {collapsible='true'}

Parce que la mémoire vive est volatile. Si votre serveur redémarre ou si l'application plante, tous les messages qui
n'ont pas encore été traités seront définitivement supprimés, ce qui casse la promesse de fiabilité du messaging.

---

### Exercice de synthèse de la partie 3

Vous devez préparer le squelette d'un nouveau microservice `EmailService`. Ce service devra utiliser MassTransit pour se
connecter à un serveur RabbitMQ hébergé sur une machine virtuelle dont l'adresse IP est `192.168.1.50`.

**Travail à faire :**
Rédigez le bloc de configuration `AddMassTransit` à insérer dans le `Program.cs`.

##### Correction exercice de synthèse {collapsible='true' id="correction-exercice-de-synth-se_2"}

```c#
builder.Services.AddMassTransit(x =>
{
    x.UsingRabbitMq((context, cfg) =>
    {
        // On remplace localhost par l'IP de la VM
        cfg.Host("192.168.1.50", "/", h => {
            h.Username("guest");
            h.Password("guest");
        });

        cfg.ConfigureEndpoints(context);
    });
});
```

---

### Conclusion de la partie 3

MassTransit simplifie la vie du développeur .NET en offrant une couche d'abstraction élégante sur RabbitMQ. Nous avons
vu comment l'installer et le configurer en quelques lignes. Le plus gros avantage est que MassTransit prend en charge
la "tuyauterie" complexe, nous permettant de nous concentrer sur ce qui compte vraiment : le contenu des messages.

Dans la prochaine partie, nous allons passer à l'action en définissant nos premiers messages et en créant nos premiers
consommateurs.

Voici le contenu de la partie 4 avec tous les niveaux de titres augmentés d'un cran :

## 4. Implémentation des Patterns (Publish / Consume)

Maintenant que notre "télécommande universelle" MassTransit est branchée sur notre broker RabbitMQ, il est temps
d'apprendre à l'utiliser pour faire communiquer nos services. Dans cette partie, nous allons définir la forme de nos
messages et implémenter les deux rôles fondamentaux du messaging : celui qui parle (le Publisher) et celui qui écoute (
le Consumer).

### 4.1 Définition des Contrats de Message {id="notion-4.1"}

#### Qu'est-ce qu'un contrat ?

Imaginons que vous remplissiez un formulaire CERFA à l'administration. Peu importe qui traite votre dossier, le
formulaire a toujours la même structure, les mêmes cases et les mêmes noms de champs. Si vous inventiez votre propre
formulaire, l'administration ne saurait pas comment le lire.

En programmation, un **Contrat de Message** est cette structure commune. C'est une classe ou une interface que le
producteur et le consommateur partagent pour être sûrs de se comprendre.

#### Les bonnes pratiques de définition

<deflist>
<def title="Utilisation des Records">
En C#, on privilégie les `public record`. Ils sont immuables par défaut, ce qui est parfait, car un message ne doit 
pas être modifié une fois envoyé.
</def>
<def title="Nommage sémantique">
Utilisez le verbe au passé pour les événements (quelque chose qui est arrivé) : `OrderCreated`, `EmailSent`.
Utilisez l'impératif pour les commandes (une action à faire) : `RegisterUser`, `ProcessPayment`.
</def>
<def title="Partage des contrats">
On place généralement ces records dans une bibliothèque de classes (Class Library) partagée entre tous les microservices.
</def>
</deflist>

#### Exemple de contrat en C#

```c#
namespace Shared.Contracts;

// Un événement simple déclenché après une commande
public record OrderSubmitted
{
    public Guid OrderId { get; init; }
    public DateTime SubmissionDate { get; init; }
    public string CustomerEmail { get; init; }
    public decimal TotalAmount { get; init; }
}
```

#### Exercice rapide 4.1

**Question :** Pourquoi vaut-il mieux nommer un message `InvoiceGenerated` plutôt que `GenerateInvoice` s'il s'agit d'un
événement envoyé après la création d'une facture ?

##### Correction exercice 4.1 {collapsible='true'}

Le nommage au passé (`InvoiceGenerated`) indique que l'action est déjà terminée. C'est un fait historique auquel d'
autres services peuvent réagir. Le nommage à l'impératif (`GenerateInvoice`) ressemble à une commande, ce qui implique
que l'émetteur donne un ordre direct, créant ainsi un couplage plus fort.

---

### 4.2 Le Publisher (Producteur) {id="notion-4.2"}

#### Comment diffuser l'information ?

Imaginez une station de radio. L'animateur parle dans son micro sans savoir précisément qui l'écoute. Il diffuse (
Publish) son émission sur une fréquence. N'importe qui possédant un poste de radio réglé sur la bonne fréquence peut l'
entendre.

Dans MassTransit, pour envoyer un message, on utilise l'interface `IPublishEndpoint`.

```mermaid
graph LR
    API[Web API Controller] -->|Injecte| PE[IPublishEndpoint]
    PE -->|Publish| MT[MassTransit Bus]
    MT -->|Envoie| RMQ[RabbitMQ Exchange]
```

#### Mise en œuvre dans un contrôleur

<procedure title="Publier un message depuis une API">
<step>
Injectez `IPublishEndpoint` via le constructeur de votre contrôleur ou service.
</step>
<step>
Appelez la méthode `Publish` avec une instance de votre contrat.
</step>
</procedure>

```c#
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IPublishEndpoint _publishEndpoint;

    public OrdersController(IPublishEndpoint publishEndpoint)
    {
        _publishEndpoint = publishEndpoint;
    }

    [HttpPost]
    public async Task<IActionResult> CreateOrder(OrderRequest request)
    {
        // ... Logique de sauvegarde en base de données ...

        // Publication du message sur le bus
        await _publishEndpoint.Publish(new OrderSubmitted
        {
            OrderId = Guid.NewGuid(),
            SubmissionDate = DateTime.UtcNow,
            CustomerEmail = request.Email,
            TotalAmount = request.Price
        });

        return Accepted();
    }
}
```

#### Publish vs Send : Quelle différence ?

<tabs>
<tab title="Publish (Événement)">
On crie l'information à tout le monde. L'Exchange s'occupe de copier le message dans toutes les queues intéressées. C'est le mode par défaut de l'architecture orientée événements.
</tab>
<tab title="Send (Commande)">
On envoie l'information à une adresse (queue) spécifique. On sait exactement qui va traiter le message. Cela demande de connaître l'URL de destination.
</tab>
</tabs>

#### Exercice rapide 4.2

**Question :** Quelle interface MassTransit faut-il injecter pour publier un événement de manière asynchrone ?

##### Correction exercice 4.2 {collapsible='true'}

Il faut injecter l'interface `IPublishEndpoint`. Elle fournit la méthode `Publish<T>` qui permet d'envoyer le message
sur le broker de manière transparente.

---

### 4.3 Le Consumer (Consommateur) {id="notion-4.3"}

#### Comment recevoir et traiter l'information ?

Imaginez maintenant l'auditeur de la radio. Pour entendre l'émission, il doit allumer son poste et le régler sur la
fréquence 102.5 FM. S'il éteint son poste, il ne reçoit plus rien, mais l'émission continue d'être diffusée.

Dans MassTransit, un consommateur est une classe qui implémente l'interface `IConsumer<T>`, où `T` est le type de
message attendu.

#### Création d'un consommateur

```c#
using MassTransit;
using Shared.Contracts;

namespace EmailService.Consumers;

public class OrderSubmittedConsumer : IConsumer<OrderSubmitted>
{
    private readonly ILogger<OrderSubmittedConsumer> _logger;

    public OrderSubmittedConsumer(ILogger<OrderSubmittedConsumer> logger)
    {
        _logger = logger;
    }

    public async Task Consume(ConsumeContext<OrderSubmitted> context)
    {
        // Accès aux données du message via context.Message
        var message = context.Message;

        _logger.LogInformation(
            "Réception commande {Id} pour le client {Email}", 
            message.OrderId, 
            message.CustomerEmail
        );

        // Simulation d'un traitement (ex: envoi d'email)
        await Task.Delay(500); 

        _logger.LogInformation("Email de confirmation envoyé !");
    }
}
```

> [!TIP]
> Un même service peut posséder plusieurs consommateurs. MassTransit gérera alors plusieurs files d'attente ou une file
> avec plusieurs types de messages selon votre configuration.

#### Enregistrement automatique

Pour que MassTransit sache que cette classe existe, il faut l'ajouter dans le `Program.cs` :

```c#
builder.Services.AddMassTransit(x =>
{
    // Déclare le consommateur
    x.AddConsumer<OrderSubmittedConsumer>();

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.ConfigureEndpoints(context); // Crée automatiquement la queue
    });
});
```

#### Exercice rapide 4.3

**Question :** Dans la méthode `Consume`, comment accède-t-on aux propriétés de l'objet qui a été envoyé par le
producteur ?

##### Correction exercice 4.3 {collapsible='true'}

On y accède via la propriété `context.Message`. MassTransit désérialise automatiquement le contenu JSON reçu du broker
pour le transformer en objet C# fortement typé.

---

### Exercice de synthèse de la partie 4 : Système de Notification de Stock

Une application d'entrepôt doit prévenir le service achat dès qu'un produit tombe en rupture de stock.

1. Définissez un contrat de message nommé `ProductOutOfStock` contenant l'identifiant du produit (Guid) et le nom du
   produit (string).
2. Rédigez le code d'un `Consumer` qui simule l'envoi d'une alerte en affichant un log : "ALERTE : Le produit [Nom] est
   épuisé !".

##### Correction exercice de synthèse {collapsible='true' id="correction-exercice-de-synth-se_3"}

**Étape 1 : Le Contrat**

```c#
public record ProductOutOfStock
{
    public Guid ProductId { get; init; }
    public string ProductName { get; init; }
}
```

**Étape 2 : Le Consommateur**

```c#
public class StockAlertConsumer : IConsumer<ProductOutOfStock>
{
    public Task Consume(ConsumeContext<ProductOutOfStock> context)
    {
        Console.WriteLine(
            $"ALERTE : Le produit {context.Message.ProductName} est épuisé !"
        );
        return Task.CompletedTask;
    }
}
```

---

### Conclusion de la partie 4

Vous savez maintenant comment créer un canal de communication complet. Le producteur publie un message (`Record`) via
`IPublishEndpoint`, et le consommateur (`IConsumer<T>`) le réceptionne automatiquement grâce à la configuration de
MassTransit.

C'est une étape cruciale : vos services communiquent désormais sans se connaître. Cependant, que se passe-t-il si le
service mail tombe en panne au milieu du traitement ? C'est ce que nous allons voir dans la prochaine partie sur la *
*résilience**.

Voici le contenu de la partie 5 avec tous les niveaux de titres augmentés d'un cran :

## 5. Robustesse et Gestion des Erreurs : Rendre le système résilient

Dans un monde idéal, les réseaux ne sautent jamais, les bases de données sont toujours disponibles et le code n'a aucun
bug. Dans le monde réel, tout finit par échouer. La force d'une architecture orientée événements n'est pas d'empêcher
les erreurs, mais d'être capable de les gérer sans perdre de données.

Cette partie traite de la résilience : comment s'assurer qu'un message qui a échoué finit par être traité correctement.

#### L'analogie du livreur persévérant

Imaginez un livreur de colis. Il arrive devant chez vous, mais vous n'êtes pas là.

- S'il jette le colis à la poubelle, c'est un échec critique (perte de données).
- S'il attend devant votre porte indéfiniment, il bloque toutes ses autres livraisons (blocage de ressource).
- La solution intelligente : il repart, et repasse 2 heures plus tard. S'il échoue encore 3 fois, il dépose le colis au
  point relais le plus proche (file d'erreur) et vous laisse un avis de passage pour que vous puissiez régler le
  problème.

### 5.1 Cycle de vie d'un échec {id="notion-5.1"}

#### Que se passe-t-il quand le code plante ?

Lorsqu'un consommateur MassTransit traite un message, il exécute le code à l'intérieur de la méthode `Consume`. Si une
exception est levée (par exemple, la base de données est injoignable), MassTransit intercepte l'erreur.

Par défaut, sans configuration spécifique, si le traitement échoue :

1. MassTransit ne renvoie pas d'accusé de réception (ACK) au broker.
2. Le message est remis dans la file d'attente.
3. Le broker tente de le redélivrer.

Cependant, si l'erreur est permanente (un bug dans votre code), le message va boucler indéfiniment, consommant du
processeur pour rien. C'est ce qu'on appelle une "boucle infinie d'erreurs".

```mermaid
sequenceDiagram
    participant B as RabbitMQ
    participant MT as MassTransit
    participant C as Consumer
    B ->> MT: Délivre Message
    MT ->> C: Appelle Consume()
    Note over C: Crash / Exception
    C --x MT: Exception levée
    MT ->> B: NACK (Redélivrer)
    B ->> MT: Redélivre le même message
```

#### Exercice rapide 5.1

**Question :** Pourquoi est-il dangereux de laisser un message boucler indéfiniment en cas d'erreur dans un
consommateur ?

##### Correction exercice 5.1 {collapsible='true'}

Cela crée une surcharge inutile du processeur et du réseau. De plus, cela peut polluer les fichiers de logs avec des
milliers d'erreurs identiques par minute, masquant potentiellement d'autres problèmes plus graves dans l'application.

---

### 5.2 Stratégies de Retry (Re-tentative) {id="notion-5.2"}

#### Comment automatiser la persévérance ?

Le Messaging permet de gérer les erreurs transitoires (une micro-coupure réseau qui dure 2 secondes). Au lieu
d'abandonner, on configure une politique de **Retry**.

<deflist>
<def title="Immediate Retry">
On réessaie tout de suite. Utile pour les erreurs très brèves.
</def>
<def title="Interval Retry">
On attend un temps fixe (ex: 5 secondes) entre chaque tentative.
</def>
<def title="Exponential Backoff">
On attend de plus en plus longtemps (5s, puis 10s, puis 20s...). C'est la méthode recommandée pour laisser le temps aux services tiers de redémarrer.
</def>
</deflist>

#### Configuration dans le code

La configuration se fait au niveau de la définition du bus dans `Program.cs`.

```c#
x.UsingRabbitMq((context, cfg) =>
{
    cfg.Host("localhost");

    // Politique de re-tentative globale
    cfg.UseMessageRetry(r => 
    {
        // On réessaie 3 fois
        // Avec un intervalle qui augmente : 2s, 5s, 10s
        r.Intervals(
            TimeSpan.FromSeconds(2), 
            TimeSpan.FromSeconds(5), 
            TimeSpan.FromSeconds(10)
        );
    });

    cfg.ConfigureEndpoints(context);
});
```

> [!TIP]
> Vous pouvez aussi configurer le Retry spécifiquement pour un seul consommateur si certains traitements sont plus
> fragiles que d'autres.

#### Exercice rapide 5.2

**Question :** Dans quel cas la stratégie "Exponential Backoff" est-elle plus pertinente qu'un intervalle fixe ?

##### Correction exercice 5.2 {collapsible='true'}

Elle est pertinente lorsque le service distant (ex: une API de paiement ou une base de données) subit une surcharge. En
attendant de plus en plus longtemps, on laisse au service le temps de récupérer au lieu de l'assaillir de requêtes
répétées qui pourraient aggraver son état.

---

### 5.3 Gestion des messages empoisonnés (Poison Messages) {id="notion-5.3"}

#### Où vont les messages qui échouent définitivement ?

Si après toutes les tentatives de "Retry", le message échoue toujours, MassTransit ne le supprime pas. Il le déplace
dans une file spéciale appelée la **File d'erreur** (Error Queue).

<deflist>
<def title="File _error">
Une queue créée automatiquement (ex: `order-service_error`). Elle contient les messages "empoisonnés" qui ne peuvent pas être traités.
</def>
<def title="File _skipped">
Contient les messages arrivés dans une queue mais pour lesquels aucun consommateur n'a été trouvé.
</def>
</deflist>

#### Pourquoi est-ce utile ?

Le déplacement en file d'erreur permet de "nettoyer" la file principale pour que les messages suivants (ceux qui n'ont
pas de problème) puissent être traités.
Un administrateur peut ensuite :

1. Examiner le message dans la file `_error`.
2. Regarder les en-têtes (headers) du message : MassTransit y écrit l'exception complète et la pile d'appel (Stack
   Trace).
3. Corriger le bug dans le code.
4. "Redéposer" le message dans la file principale pour qu'il soit enfin traité.

#### Visualisation du flux de résilience

```mermaid
graph TD
    Q[Queue Principale] --> C{Consommateur}
    C -->|Succès| End[Supprimé]
    C -->|Échec| R{Retry Policy}
    R -->|Encore des essais| Q
    R -->|Épuisé| E[Queue _error]
```

#### Exercice rapide 5.3

**Question :** Comment un développeur peut-il savoir pourquoi un message s'est retrouvé dans la file `_error` sans avoir
accès aux logs de l'application ?

##### Correction exercice 5.3 {collapsible='true'}

Il suffit d'utiliser l'interface d'administration de RabbitMQ, d'aller dans la file `_error` et de consulter les détails
du message. MassTransit ajoute automatiquement des métadonnées dans les en-têtes (Headers) du message, incluant le
message d'erreur et le type d'exception qui a causé l'échec.

---

### Exercice de synthèse de la partie 5

Vous développez un service `InvoiceService`. Lors du traitement d'un message `CreateInvoice`, le service doit appeler
une API externe de calcul de TVA. Cette API est instable.

**Travail à faire :**

1. Configurez MassTransit pour que le service réessaie de traiter le message 5 fois, avec un délai fixe de 3 secondes
   entre chaque tentative.
2. Expliquez ce qui se passera si, après la 5ème tentative, l'API de TVA est toujours injouable.

##### Correction exercice de synthèse {collapsible='true' id="correction-exercice-de-synth-se_4"}

**1. Configuration du code :**

```c#
builder.Services.AddMassTransit(x =>
{
    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.UseMessageRetry(r => r.Interval(5, TimeSpan.FromSeconds(3)));
        cfg.ConfigureEndpoints(context);
    });
});
```

**2. Explication :**
Après la 5ème tentative infructueuse, MassTransit considérera le message comme étant en échec définitif. Il déplacera le
message de la file `invoice-service` vers une nouvelle file nommée `invoice-service_error`. Le message y restera stocké
en toute sécurité jusqu'à ce qu'une intervention manuelle soit effectuée ou que le problème soit résolu.

---

### Conclusion de la partie 5

La gestion des erreurs est ce qui différencie une application amateur d'une application professionnelle. Grâce à
MassTransit et RabbitMQ, nous avons mis en place un filet de sécurité :

- Les erreurs temporaires sont gérées par le **Retry**.
- Les erreurs persistantes sont isolées dans les files **_error** pour analyse.
- Aucune donnée n'est perdue, même en cas de crash total d'un service.

Dans la prochaine partie, nous verrons comment surveiller tout ce petit monde en temps réel.

Voici le contenu de la partie 6 avec tous les niveaux de titres augmentés d'un cran :

## 6. Supervision et Monitoring : Garder un œil sur le trafic

Envoyer des messages dans un bus, c'est un peu comme envoyer des colis par la poste : une fois le colis déposé, il
disparaît de votre vue. Dans une architecture distribuée, si vous n'avez pas d'outils pour voir ce qui circule, vous
avancez à l'aveugle. Cette partie traite de la "tour de contrôle" de votre système.

#### L'analogie du tableau de bord d'avion

Piloter un avion sans instruments de bord serait suicidaire. Le pilote a besoin de connaître sa vitesse, son altitude et
l'état de ses moteurs en temps réel. En informatique, le monitoring est votre tableau de bord. Il vous permet de savoir
si une file d'attente sature, si un service est trop lent ou si des messages s'accumulent anormalement, avant même que
les utilisateurs ne se plaignent.

### 6.1 Visualisation avec RabbitMQ Management {id="notion-6.1"}

#### Pourquoi regarder sous le capot ?

Imaginez une autoroute. S'il y a un bouchon, vous voulez savoir où il commence et quelle est sa cause (accident,
travaux, surcharge). L'interface de gestion de RabbitMQ est votre caméra de surveillance.

<procedure title="Accéder et comprendre l'interface RabbitMQ">
<step>
Ouvrez votre navigateur sur `http://localhost:15672`.
</step>
<step>
Allez dans l'onglet **Queues**. Vous y verrez la liste de toutes les files créées par MassTransit.
</step>
<step>
Regardez la colonne **Ready** : elle indique le nombre de messages qui attendent d'être traités.
</step>
<step>
Regardez la colonne **Unacked** : elle indique les messages qui sont en cours de traitement par un service mais pas encore confirmés.
</step>
</procedure>

#### Les indicateurs clés (Metrics)

<deflist>
<def title="Message Rate">
Le nombre de messages qui entrent et sortent par seconde. Un débit de sortie inférieur au débit d'entrée signifie que votre service est trop lent.
</def>
<def title="Consumer Count">
Le nombre d'instances de votre service connectées à une file. Si la file sature, c'est ici que vous verrez s'il faut lancer plus d'instances (scaling).
</def>
</deflist>

#### Exercice rapide 6.1

**Question :** Vous observez que dans l'onglet Queues, le nombre de messages "Ready" augmente sans cesse, alors que le
nombre de "Consumers" est de 1. Quelle action immédiate proposez-vous pour désengorger le système ?

##### Correction exercice 6.1 {collapsible='true'}

La solution est de faire du **Scaling Horizontal**. Il faut lancer une ou plusieurs instances supplémentaires du service
consommateur. MassTransit et RabbitMQ répartiront alors les messages entre les instances, ce qui augmentera le débit de
sortie et videra la file.

---

### 6.2 Traçabilité et Corrélation (OpenTelemetry) {id="notion-6.2"}

#### Comment suivre un message à travers 5 services ?

Imaginez que vous envoyez un colis à l'autre bout du monde. La Poste vous donne un **numéro de suivi**. Ce numéro est
scanné à chaque étape. Même si le colis passe par 10 camions et 3 avions, le numéro reste le même.

En microservices, on utilise un **Correlation ID** (Identifiant de corrélation). C'est un ID unique qui est généré au
début de l'action (par l'API) et qui est transmis dans les en-têtes (headers) de chaque message.

```mermaid
graph TD
    API[Order API] -->|Msg + CorrelationID: 123| B[Broker]
    B -->|Msg + CorrelationID: 123| K[Kitchen Worker]
    K -->|Log: Processing 123| P[(Logs/Postgres)]
```

#### MassTransit et la traçabilité automatique

L'un des grands avantages de MassTransit est qu'il gère cela pour vous. Si vous publiez un message depuis un
consommateur, MassTransit recopie automatiquement le `CorrelationId` du message entrant vers le message sortant.

Pour stocker ces traces et pouvoir faire des recherches SQL plus tard, on peut imaginer une table de logs dans Postgres.

```sql
-- Création d'une table de suivi des étapes de message
CREATE TABLE message_logs
(
    log_id           SERIAL PRIMARY KEY,
    correlation_id   UUID NOT NULL,
    service_name     VARCHAR(100),
    step_description TEXT,
    created_at       TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Exemple de requête pour suivre un processus complet
SELECT *
FROM message_logs
WHERE correlation_id = '550e8400-e29b-41d4-a716-446655440000'
ORDER BY created_at ASC;
```

#### Exercice rapide 6.2

**Question :** Pourquoi est-il crucial d'utiliser le même Correlation ID tout au long d'une chaîne d'appels
asynchrones ?

##### Correction exercice 6.2 {collapsible='true'}

Parce que dans un système asynchrone, des milliers de messages se mélangent. Sans Correlation ID, il est impossible de
savoir quel message de "FactureGénérée" correspond à quel message de "CommandePassée". L'ID permet de "recoller les
morceaux" lors du débogage ou de l'analyse métier.

---

### Exercice de synthèse de la partie 6

Votre service de livraison semble perdre des messages. Vous suspectez que certains messages arrivent mais ne sont jamais
traités.

**Travail à faire :**

1. Où iriez-vous regarder dans l'interface de RabbitMQ pour confirmer que des messages sont bien arrivés mais stagnent ?
2. Si vous trouvez des messages bloqués en mode "Unacked", qu'est-ce que cela signifie sur l'état de votre service
   consommateur ?

##### Correction exercice de synthèse {collapsible='true' id="correction-exercice-de-synth-se_5"}

1. **Localisation** : Il faut aller dans l'onglet **Queues**, sélectionner la file du service de livraison et regarder
   le graphique du nombre de messages. Si la courbe "Ready" ou "Total" grimpe sans redescendre, les messages stagnent.
2. **Signification de Unacked** : Si des messages sont "Unacked", cela signifie que le consommateur les a bien reçus
   mais qu'il n'a jamais envoyé de confirmation (ACK). Cela arrive souvent si le service a planté ou s'il est bloqué
   dans une boucle infinie (ou une attente de base de données infinie) sans lever d'exception. Le message est "réservé"
   mais pas traité.

---

### Conclusion de la partie 6

La supervision n'est pas une option, c'est une nécessité vitale en architecture distribuée.

- **RabbitMQ Management** vous donne la vue d'ensemble sur la santé de vos files d'attente.
- **La Corrélation** vous permet de suivre l'histoire d'une requête à travers tout votre écosystème.

Grâce à ces outils, vous ne subissez plus votre architecture, vous la pilotez. Vous pouvez désormais détecter les
goulots d'étranglement et résoudre les bugs complexes en suivant la trace des messages.

## TP Final : Système de Commande de Restaurant Découplé

Ce TP a pour but de mettre en pratique l'architecture orientée événements. Nous allons simuler un système de prise de
commande pour un restaurant. Plutôt que de forcer le serveur (l'API) à attendre que le cuisinier (le service de cuisine)
termine le plat, le serveur va simplement déposer un ticket sur un rail (le Message Broker).

### Problématique métier

Dans un restaurant classique, si le serveur doit rester en cuisine jusqu'à ce que le plat soit prêt, il ne peut plus
prendre de nouvelles commandes. Le restaurant devient inefficace. En informatique, c'est la même chose : si votre API
attend la fin d'un traitement long, elle ne peut plus répondre aux autres utilisateurs.

Nous allons construire deux services indépendants :

1. **Restaurant.API** : Le serveur qui prend les commandes.
2. **Kitchen.Worker** : La cuisine qui prépare les plats de manière asynchrone.

---

<procedure title="Étape 1 : Préparation de l'infrastructure avec Docker">

<step>
Nous avons besoin d'un Message Broker (le rail à tickets). Nous allons utiliser RabbitMQ.
Exécutez la commande suivante dans votre terminal pour lancer le broker :

```bash
docker run -d --name restaurant-broker \
  -p 5672:5672 -p 15672:15672 \
  rabbitmq:3-management
```

</step>
<step>
Vérifiez que l'interface d'administration est accessible sur `http://localhost:15672` (identifiants : guest / guest). C'est ici que vous verrez vos messages circuler.
</step>

</procedure>

---

<procedure title="Étape 2 : Définition du contrat de message">
<step>
Créez un projet de type **Class Library** nommé `Restaurant.Contracts`.
</step>
<step>
Créez un fichier `OrderPlaced.cs`. Ce message représente le ticket de commande.

```C#
namespace Restaurant.Contracts;

// Utilisation d'un record pour garantir l'immuabilité
public record OrderPlaced
{
public Guid OrderId { get; init; }
public string DishName { get; init; }
public int TableNumber { get; init; }
public DateTime CreatedAt { get; init; }
}
```

</step>
</procedure>

---

<procedure title="Étape 3 : Création du producteur (Le Serveur)">
<step>
Créez un projet **ASP.NET Core Web API** nommé `Restaurant.API`. Ajoutez une référence vers `Restaurant.Contracts`.
</step>
<step>
Installez le package NuGet : `MassTransit.RabbitMQ`.
</step>
<step>
Configurez MassTransit dans le fichier `Program.cs`. C'est ici que nous définissons comment le serveur se connecte au rail à tickets.

```C#
using MassTransit;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddMassTransit(x =>
{
    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("localhost", "/", h => {
            h.Username("guest");
            h.Password("guest");
        });
    });
});

builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

</step>
<step>
Créez un contrôleur `OrdersController.cs` pour publier les commandes.

```C#
using Microsoft.AspNetCore.Mvc;
using MassTransit;
using Restaurant.Contracts;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
private readonly IPublishEndpoint _publishEndpoint;

    public OrdersController(IPublishEndpoint publishEndpoint)
    {
        _publishEndpoint = publishEndpoint;
    }

    [HttpPost]
    public async Task<IActionResult> PostOrder(string dish, int table)
    {
        // On crée le message (le ticket)
        var message = new OrderPlaced
        {
            OrderId = Guid.NewGuid(),
            DishName = dish,
            TableNumber = table,
            CreatedAt = DateTime.UtcNow
        };

        // On le publie sur le bus
        await _publishEndpoint.Publish(message);

        return Accepted(new { 
            Status = "Commande transmise à la cuisine", 
            Id = message.OrderId 
        });
    }

}
```
</step>
</procedure>

---

<procedure title="Étape 4 : Création du consommateur (La Cuisine)">
<step>
Créez un projet **Worker Service** nommé `Kitchen.Worker`. Ajoutez une référence vers `Restaurant.Contracts`.
</step>
<step>
Installez le package NuGet : `MassTransit.RabbitMQ`.
</step>
<step>
Créez une classe `OrderConsumer.cs`. C'est le cuisinier qui surveille le rail.

```C#
using MassTransit;
using Restaurant.Contracts;

public class OrderConsumer : IConsumer<OrderPlaced>
{
private readonly ILogger<OrderConsumer> _logger;

    public OrderConsumer(ILogger<OrderConsumer> logger)
    {
        _logger = logger;
    }

    public async Task Consume(ConsumeContext<OrderPlaced> context)
    {
        var order = context.Message;

        _logger.LogInformation(
            "Cuisine : Nouveau plat à préparer : {Dish} pour la table {Table}",
            order.DishName,
            order.TableNumber
        );

        // Simulation du temps de préparation
        await Task.Delay(5000);

        _logger.LogInformation(
            "Cuisine : Le plat {Dish} est prêt !", 
            order.DishName
        );
    }

}
```
</step>
<step>
Configurez le Worker dans son `Program.cs` pour qu'il écoute les messages.

```C#
using MassTransit;

var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddMassTransit(x =>
{
// On déclare le consommateur
x.AddConsumer<OrderConsumer>();

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("localhost");
        
        // Configuration automatique des Queues
        cfg.ConfigureEndpoints(context);
    });

});

var host = builder.Build();
host.Run();
```

</step>
</procedure>

---

<procedure title="Étape 5 : Test de robustesse">
<step>
Lancez les deux applications en même temps.
</step>
<step>
Envoyez une commande via l'API (Swagger). Vous devriez voir le Worker réagir après quelques secondes.
</step>
<step>
**Défi de robustesse** : Arrêtez le service `Kitchen.Worker`. Envoyez 3 commandes depuis l'API. Notez que l'API répond toujours "Accepted".
</step>
<step>
Relancez le service `Kitchen.Worker`. Observez que les 3 commandes sont traitées immédiatement après le démarrage. C'est le découplage temporel.
</step>
</procedure>

---

### Correction du TP {collapsible='true'}

#### Analyse de l'architecture mise en place

Nous avons implémenté un pattern **Publish/Subscribe**.

```mermaid
sequenceDiagram
    participant Client
    participant API as Restaurant.API (Publisher)
    participant RMQ as RabbitMQ (Broker)
    participant K as Kitchen.Worker (Consumer)
    Client ->> API: POST /api/orders (Sushi)
    API ->> RMQ: Publish OrderPlaced
    API -->> Client: 202 Accepted (Immédiat)
    Note over RMQ: Le message attend dans la queue
    RMQ ->> K: Délivre OrderPlaced
    Note over K: Préparation (5 secondes)
    K -->> K: Log "Prêt !"
```

### Pourquoi cette solution est-elle supérieure ?

1. **Réactivité** : L'utilisateur n'attend pas que le plat soit cuit pour recevoir une confirmation que sa commande est
   prise en compte.
2. **Disponibilité** : Si la cuisine est fermée (service arrêté), le serveur peut continuer à prendre des commandes.
   Elles seront stockées dans RabbitMQ.
3. **Scalabilité** : Si le restaurant devient célèbre, nous pouvons lancer 4 instances de `Kitchen.Worker`. RabbitMQ
   distribuera automatiquement les messages entre les cuisiniers (Load Balancing).

### Points de vigilance (Best Practices)

<deflist>
<def title="Idempotence">
Assurez-vous que si un message est reçu deux fois par erreur, votre code de cuisine ne prépare pas deux fois le même plat (vérification de l'ID en base de données).
</def>
<def title="Naming">
Le contrat est nommé `OrderPlaced` (passé) car c'est un événement. Si c'était un ordre direct, on l'aurait nommé `CookDish`.
</def>
<def title="Retry">
Dans un environnement réel, nous ajouterions une politique de re-tentative dans le `Program.cs` du Worker :
`cfg.UseMessageRetry(r => r.Immediate(5));`
</def>
</deflist>

### Signification des acronymes utilisés

- **AMQP** (Advanced Message Queuing Protocol) : Le protocole utilisé par RabbitMQ pour discuter avec MassTransit.
- **URI** (Uniform Resource Identifier) : L'adresse technique de la file d'attente (ex:
  `rabbitmq://localhost/order-placed`).
- **FIFO** (First In, First Out) : Le principe de base des files d'attente (le premier ticket arrivé est le premier
  traité).

## Conclusion du module et Auto-évaluation

Félicitations ! Vous venez de franchir une étape majeure dans votre parcours de Concepteur Développeur d'Application.
Passer d'une architecture monolithique et synchrone à une architecture distribuée et orientée événements (EDA) demande
un changement de paradigme mental important.

Vous avez appris qu'un système robuste ne cherche pas à être parfait, mais à être résilient. En utilisant RabbitMQ comme
médiateur et MassTransit comme facilitateur, vous avez désormais les clés pour construire des applications capables de
supporter des charges massives et de survivre aux pannes inévitables du réseau ou des services tiers.

### Ce qu'il faut retenir :

- **Le découplage temporel** permet à vos services de fonctionner indépendamment du statut des autres.
- **RabbitMQ** agit comme une infrastructure logistique fiable (Exchanges et Queues).
- **MassTransit** simplifie l'implémentation en .NET en automatisant la configuration et la gestion des erreurs.
- **La résilience** s'obtient par des politiques de re-tentatives (Retries) et l'isolation des erreurs (Files `_error`).

---

### Auto-évaluation {collapsible="true"}

Ce questionnaire vous permet de vérifier votre compréhension des concepts abordés. Prenez le temps de répondre avant de
consulter la correction.

#### Questions à choix multiple (QCM)

**1. Quel type d'Exchange RabbitMQ est utilisé par défaut par MassTransit pour diffuser un événement (Publish) à tous
les abonnés ?**

- A) Direct
- B) Topic
- C) Fanout
- D) Headers

**2. Que contient la propriété `context.Message` dans la méthode `Consume` d'un consommateur ?**

- A) Les en-têtes techniques du protocole AMQP.
- B) L'objet C# désérialisé représentant le contenu du message.
- C) L'adresse URL du broker RabbitMQ.
- D) Un flux binaire non lisible.

**3. Quelle est l'utilité principale d'une politique de "Retry" avec un "Exponential Backoff" ?**

- A) Réessayer immédiatement pour gagner du temps.
- B) Laisser de plus en plus de temps entre les essais pour permettre au système cible de récupérer.
- C) Supprimer le message après le premier échec pour éviter de saturer la mémoire.
- D) Envoyer le message à un autre broker de secours.

**4. Dans une architecture orientée événements, comment appelle-t-on le principe selon lequel le producteur ne connaît
pas l'identité de ses consommateurs ?**

- A) La sérialisation
- B) L'idempotence
- C) Le découplage
- D) La persistance

**5. Quel est le rôle de la file d'attente nommée `_error` créée par MassTransit ?**

- A) Stocker les messages temporairement avant de les envoyer.
- B) Archiver tous les messages traités avec succès pour des raisons légales.
- C) Isoler les messages qui ont échoué après toutes les tentatives de re-tentative pour analyse.
- D) Accélérer le traitement des messages prioritaires.

#### Questions ouvertes

**1. Expliquez, à l'aide d'une analogie concrète, la différence entre le pattern "Request/Response" (HTTP) et le
pattern "Publish/Subscribe" (Messaging).**

**2. Pourquoi est-il fortement recommandé d'utiliser des types `record` en C# pour définir des contrats de messages ?**

**3. Un développeur constate que ses messages restent dans la file "Ready" de RabbitMQ et ne sont jamais consommés.
Quelles sont les deux premières vérifications techniques à effectuer ?**

---

### Correction de l'auto-évaluation {collapsible="true"}

#### Réponses aux QCM

##### Question 1

**Réponse C**. MassTransit privilégie le type **Fanout** pour la publication d'événements. Cela permet de copier le
message vers toutes les files d'attente liées à l'Exchange, garantissant que chaque service intéressé reçoit sa propre
copie.

##### Question 2

**Réponse B**. `context.Message` contient l'objet C# **fortement typé**. MassTransit se charge de transformer le JSON
reçu du broker en objet utilisable directement dans votre code métier.

##### Question 3

**Réponse B**. L'**Exponential Backoff** est une stratégie de courtoisie. En espaçant les tentatives (ex: 2s, puis 10s,
puis 30s), on évite d'aggraver la situation d'un service déjà surchargé.

##### Question 4

**Réponse C**. Le **découplage** (ou couplage faible). C'est l'essence même du messaging : le producteur annonce un
fait ("Une commande est passée"), et il ne se soucie pas de savoir si c'est le service de stock, de mail ou de stats qui
l'écoute.

##### Question 5

**Réponse C**. La file `_error` est une **zone de quarantaine**. Elle évite que des messages "empoisonnés" ne bloquent
la file principale tout en garantissant qu'aucune donnée n'est perdue malgré un bug applicatif.

#### Réponses aux questions ouvertes

##### 1. Analogie Request/Response vs Publish/Subscribe

Le Request/Response (HTTP) ressemble à un appel téléphonique : vous composez un numéro précis (URL) et vous attendez que
la personne réponde pour parler. Si elle ne décroche pas, la communication échoue.
Le Publish/Subscribe ressemble à un journal : le journaliste écrit un article (le message) et le publie. Il ne sait pas
qui va le lire. Les lecteurs (abonnés) reçoivent le journal dans leur boîte aux lettres et le lisent quand ils en ont le
temps. Si un lecteur est absent, le journal l'attend dans sa boîte.

##### 2. Utilisation des records pour les messages

Les `records` garantissent l'immuabilité (propriétés en `init` uniquement). Un message est un fait historique : une fois
qu'il est envoyé, son contenu ne doit plus changer. Utiliser des records empêche de modifier accidentellement les
données pendant le traitement et facilite la comparaison d'objets.

```c#
// Exemple de contrat propre
public record UserRegistered(Guid UserId, string Email);
```

##### 3. Diagnostic des messages non consommés

Les deux vérifications prioritaires sont :

1. **L'état du consommateur** : Le service (Worker) est-il démarré et correctement connecté à RabbitMQ ? Vérifiez les
   logs pour voir s'il y a une erreur de connexion (mauvais mot de passe ou hôte).
2. **Le nom de la queue et le routing** : Le consommateur écoute-t-il la bonne file ? Dans MassTransit, assurez-vous que
   `cfg.ConfigureEndpoints(context)` est présent et que le consommateur est bien enregistré avec `x.AddConsumer<T>()`.
   Si le consommateur n'est pas déclaré, MassTransit ne créera pas le lien entre l'Exchange et la Queue.

