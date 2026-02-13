# Pattern Saga : Gérer les transactions distribuées

Imaginez que vous organisiez un grand mariage. Vous devez réserver le traiteur, louer la salle et engager un DJ. Dans un
monde idéal (le monolithe), vous disposez d'un carnet unique : si le traiteur n'est pas disponible, vous n'écrivez rien
et vous annulez tout d'un coup de gomme. C'est ce qu'on appelle une transaction ACID (Atomicité, Cohérence, Isolation,
Durabilité).

Cependant, dans l'architecture microservices, chaque prestataire a son propre carnet de réservation. Si vous avez déjà
payé la salle, mais que le traiteur vous fait faux bond au dernier moment, la salle ne va pas vous rembourser
automatiquement simplement parce que votre "transaction globale" a échoué. Vous devez appeler le propriétaire de la
salle pour annuler et demander un remboursement.

C'est exactement le problème que nous rencontrons avec les données éparpillées : comment garantir que l'ensemble du
système reste cohérent alors qu'une action métier s'étale sur plusieurs services et plusieurs bases de données
PostgreSQL indépendantes ?

L'intérêt de ce module est de vous apprendre à abandonner l'illusion de la transaction instantanée pour adopter la
cohérence éventuelle. Vous allez découvrir le pattern Saga, une technique permettant de découper une transaction métier
complexe en une série de petites transactions locales, tout en prévoyant des "plans de secours" (les transactions de
compensation) en cas d'échec d'une étape.

Sans la maîtrise des Sagas, vos microservices risquent de laisser le système dans un état incohérent : des commandes
payées, mais jamais livrées, ou des stocks épuisés sans aucune trace de vente. Ce module est donc crucial pour
construire
des applications distribuées robustes et fiables.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Analyser un processus métier complexe pour identifier les points de rupture de cohérence des données.
- Concevoir une Saga par chorégraphie pour des flux simples et décentralisés.
- Développer une Saga par orchestration en utilisant la machine à états de MassTransit.
- Implémenter des transactions de compensation (Undo) pour annuler proprement des actions métier déjà validées.
- Configurer la persistance d'une Saga pour garantir qu'un flux puisse reprendre après un redémarrage de service.
- Gérer les timeouts et les pannes réseau au sein d'un workflow distribué.

## 1. La Saga par Chorégraphie (Approche décentralisée)

Cette partie traite de la manière la plus naturelle, mais aussi la plus organique, de coordonner des microservices : la
chorégraphie. Nous allons voir comment faire en sorte que nos services collaborent sans qu'aucun ne domine les autres, à
l'image d'une équipe bien rodée où chacun sait ce qu'il a à faire dès qu'il voit une situation évoluer.

Imaginez une brigade de cuisine pendant le "coup de feu". Le chef de partie "Saucier" termine sa sauce et la pose sur le
passe-plat. Dès que le "Garde-manger" voit la sauce arriver, il sait qu'il doit dresser les assiettes. Personne ne lui a
crié l'ordre directement ; c'est l'apparition de l'élément (l'événement) qui a déclenché son action. C'est le principe
même de la chorégraphie.

### 1.1 Le fonctionnement par réaction {id="notion-1.1"}

Comment coordonner des actions complexes sans donner d'ordres directs ?

Prenons l'exemple d'un achat en ligne. Dans un système classique, un service central dirait à tout le monde quoi faire.
Dans une chorégraphie, c'est une succession de dominos. Chaque service est "autonome" et "réactif".

Lorsqu'un service termine sa transaction locale, il publie un événement dans le bus de messages (comme RabbitMQ). Les
services intéressés par cet événement le captent, effectuent leur propre travail, et publient à leur tour un nouvel
événement.

Voici le flux typique d'une commande :

1. **Service Commande** : Enregistre la commande et publie `OrderCreated`.
2. **Service Paiement** : Écoute `OrderCreated`, prélève l'argent et publie `PaymentSuccessful`.
3. **Service Stock** : Écoute `PaymentSuccessful`, décrémente l'inventaire et publie `StockReserved`.

```mermaid
sequenceDiagram
    participant O as Service Commande
    participant P as Service Paiement
    participant S as Service Stock
    participant B as Message Bus
    O ->> B: Publie OrderCreated
    B -->> P: Notification OrderCreated
    Note over P: Transaction Locale (Paiement)
    P ->> B: Publie PaymentSuccessful
    B -->> S: Notification PaymentSuccessful
    Note over S: Transaction Locale (Stock)
    S ->> B: Publie StockReserved
```

<procedure title="Mise en œuvre d'un consommateur réactif">
    <step>Créez un message (interface ou classe) qui représente l'événement métier.</step>
    <step>Créez une classe Consumer qui implémente <code>IConsumer&lt;T&gt;</code> de MassTransit.</step>
    <step>Dans la méthode <code>Consume</code>, effectuez votre logique métier (PostgreSQL).</step>
    <step>Utilisez <code>context.Publish</code> pour notifier la suite de la chaîne.</step>
</procedure>

**Exemple de code C# :**

```c#
public class OrderCreatedConsumer : IConsumer<OrderCreated>
{
    public async Task Consume(ConsumeContext<OrderCreated> context)
    {
        // Logique de paiement ici
        var isSuccess = true; 

        if (isSuccess)
        {
            // On informe le reste du système
            await context.Publish<PaymentSuccessful>(new {
                OrderId = context.Message.OrderId,
                Amount = context.Message.TotalAmount
            });
        }
    }
}
```

#### Exercice rapide 1.1

Un service `Notification` doit envoyer un email dès que le `StockReserved` est publié. Quel message ce service doit-il
consommer ?

##### **Correction exercice 1.1** {collapsible='true'}

Le service `Notification` doit consommer le message (ou l'événement) `StockReserved`. C'est le principe de la
chorégraphie : il s'abonne à l'événement produit par l'étape précédente.

---

### 1.2 Avantages de la décentralisation {id="notion-1.2"}

Pourquoi choisir de ne pas avoir de chef d'orchestre ?

Imaginez une fête entre amis. Si une personne doit dire à tout le monde quand danser, quand manger et quand parler, la
fête est rigide et s'arrête si cette personne s'en va. Si chacun réagit à la musique ou à l'arrivée des pizzas, la fête
est fluide.

Dans notre architecture, les avantages sont :

- **Agilité** : Vous pouvez ajouter un nouveau service (par exemple, un service de statistiques) qui écoute
  `OrderCreated` sans modifier le code du service Commande.
- **Pas de point de défaillance unique** : Il n'y a pas de service "cerveau" qui, s'il tombe, paralyse toute la logique
  métier.
- **Couplage faible** : Les services ne connaissent pas l'existence des autres, ils ne connaissent que les messages.

<tip>
    Utilisez la chorégraphie pour des processus simples avec 2 ou 3 étapes. C'est la solution la plus rapide à mettre en place.
</tip>

#### Exercice rapide 1.2

Si nous ajoutons un service de "Fidélité" qui offre des points après un paiement réussi, faut-il modifier le service
Paiement ?

##### **Correction exercice 1.2** {collapsible='true'}

Non, il ne faut pas modifier le service Paiement. Le service Fidélité va simplement s'abonner à l'événement
`PaymentSuccessful` déjà publié. C'est l'un des grands avantages du couplage faible.

---

### 1.3 Les limites : Le "Spaghetti" d'événements {id="notion-1.3"}

Quand est-ce que cette liberté devient un problème ?

Imaginez maintenant une école primaire sans professeurs. Les enfants réagissent les uns aux autres. "S'il crie, je
pleure", "Si elle pleure, je vais chercher un mouchoir". Rapidement, il devient impossible de comprendre pourquoi un
enfant est en train de chercher un mouchoir à l'autre bout de la cour.

En informatique, cela pose trois problèmes majeurs :

1. **Visibilité** : Il est très difficile de savoir où en est une commande précise (est-elle payée ? en stock ?). Il n'y
   a pas de tableau de bord central.
2. **Dépendances cycliques** : Le service A attend le message de B, qui attend celui de C, qui attend celui de A. Le
   système se bloque.
3. **Complexité cognitive** : Pour comprendre un flux métier, un développeur doit ouvrir le code de 5 services
   différents.

<warning>
    La chorégraphie devient dangereuse quand le nombre de services dépasse 4 ou 5 pour un même processus métier. Le 
débogage devient un cauchemar, car on perd la trace du "fil d'Ariane".
</warning>

#### Exercice rapide 1.3

Citez une difficulté majeure rencontrée par une équipe de support client lors d'une erreur dans une saga chorégraphiée.

##### **Correction exercice 1.3** {collapsible='true'}

La difficulté majeure est la **traçabilité**. Le support aura du mal à identifier quel service a stoppé la chaîne ou
pourquoi une action n'a pas été déclenchée, car l'état de la transaction est éparpillé partout.

---

### Exercice de synthèse de la partie 1

**Sujet :** Vous travaillez sur un système de bibliothèque. Lorsqu'un usager emprunte un livre :

1. Le **Service Emprunt** crée un enregistrement.
2. Le **Service Catalogue** marque le livre comme "indisponible".
3. Le **Service Utilisateur** incrémente le nombre de livres empruntés par la personne.

**Travail à faire :**

1. Identifiez les 3 messages (événements) nécessaires.
2. Dessinez le diagramme de séquence (vertical) de cette chorégraphie.

#### **Correction exercice de synthèse** {collapsible='true'}

**1. Messages :**

- `BookBorrowed` (publié par Emprunt)
- `CatalogueUpdated` (publié par Catalogue)
- `UserAccountUpdated` (publié par Utilisateur - étape finale)

**2. Diagramme :**

```mermaid
sequenceDiagram
    participant E as Service Emprunt
    participant C as Service Catalogue
    participant U as Service Utilisateur
    participant B as Bus de Messages
    E ->> B: Publie BookBorrowed
    B -->> C: Reçoit BookBorrowed
    Note over C: Met à jour le statut du livre
    C ->> B: Publie CatalogueUpdated
    B -->> U: Reçoit CatalogueUpdated
    Note over U: Incrémente le compteur utilisateur
    U ->> B: Publie UserAccountUpdated
```

---

### Conclusion de la partie 1

La Saga par chorégraphie est une approche élégante et décentralisée pour gérer les transactions distribuées. Elle repose
sur la réactivité des services aux événements. Si elle brille par sa simplicité de mise en œuvre et son couplage faible,
elle montre rapidement ses limites dès que le processus métier devient complexe ou nécessite une surveillance étroite.
Pour ces cas-là, nous devrons faire appel à un "chef d'orchestre", ce que nous verrons dans la partie suivante.

## 2. La Saga par Orchestration (Approche centralisée)

Dans cette partie, nous allons découvrir comment reprendre le contrôle sur nos flux distribués. Si la chorégraphie était
une danse improvisée, l'orchestration est une symphonie dirigée par un chef d'orchestre. Nous allons apprendre à
centraliser la logique de décision pour rendre nos processus plus robustes et plus faciles à surveiller.

Imaginez une tour de contrôle dans un aéroport. Les pilotes (les services) savent faire décoller et atterrir leurs
avions, mais ils ne décident pas de l'ordre de passage. C'est l'aiguilleur du ciel qui possède la vue d'ensemble, donne
des instructions précises à chaque avion et s'assure qu'aucune collision n'ait lieu. Sans cet aiguilleur, la gestion de
50 vols simultanés serait impossible.

### 2.1 Le rôle de l'Orchestrateur {id="notion-2.1"}

Comment centraliser la logique sans créer un système rigide ?

L'orchestrateur est un composant (souvent un service dédié) qui contient la "recette" du processus métier. Contrairement
à la chorégraphie où les services se "parlent" entre eux, ici, tous les services ne parlent qu'à l'orchestrateur.

L'orchestrateur utilise deux types de messages :

- **Les Commandes** : Il dit à un service "Fais ceci" (ex: `ProcessPayment`). C'est une intention d'action.
- **Les Événements** : Il écoute les services qui répondent "J'ai fait cela" (ex: `PaymentCompleted`).

```mermaid
graph TD
    subgraph Orchestrateur
        SM[State Machine]
    end

    SM -- " Commande: Débiter " --> P[Service Paiement]
    P -- " Événement: Payé " --> SM
    SM -- " Commande: Réserver " --> S[Service Stock]
    S -- " Événement: Réservé " --> SM
    SM -- " Commande: Expédier " --> L[Service Livraison]
```

<deflist>
    <def title="Commande">
        Un message envoyé à une destination spécifique pour effectuer une action. Elle est nommée à l'impératif.
    </def>
    <def title="Événement">
        Un message diffusé pour annoncer qu'un fait s'est produit. Il est nommé au passé.
    </def>
</deflist>

#### Exercice rapide 2.1

Dans un système de livraison, "Livre le colis" est-il une commande ou un événement ? Et "Colis livré" ?

##### **Correction exercice 2.1** {collapsible='true'}

"Livre le colis" est une **Commande** (une instruction). "Colis livré" est un **Événement** (un fait accompli).

---

### 2.2 MassTransit State Machine {id="notion-2.2"}

Comment coder un flux complexe de manière lisible et maintenable ?

Imaginez un interrupteur à trois positions : "Éteint", "Veille", "Allumé". Vous ne pouvez pas passer de "Éteint" à "
Allumé" sans passer par "Veille". Une machine à états (State Machine) définit ces règles.

Avec MassTransit, on utilise une `SagaStateMachine`. C'est une classe où l'on définit de manière fluide (Fluent API) ce
qui doit se passer selon l'état actuel et l'événement qui arrive.

<procedure title="Définition d'une State Machine">
    <step>Créez une classe qui hérite de <code>MassTransitStateMachine&lt;TSagaInstance&gt;</code>.</step>
    <step>Définissez les états possibles (<code>State</code>).</step>
    <step>Définissez les événements déclencheurs (<code>Event&lt;T&gt;</code>).</step>
    <step>Configurez les transitions dans le constructeur avec <code>Initially</code>, <code>During</code> et <code>When</code>.</step>
</procedure>

**Exemple de code C# :**

```c#
public class OrderStateMachine : 
    MassTransitStateMachine<OrderStateInstance>
{
    // Déclaration des états
    public State Submitted { get; private set; }
    public State Paid { get; private set; }

    // Déclaration des événements
    public Event<IOrderSubmitted> OrderSubmitted { get; private set; }
    public Event<IPaymentApproved> PaymentApproved { get; private set; }

    public OrderStateMachine()
    {
        // On définit quel champ stocke l'état
        InstanceState(x => x.CurrentState);

        // Au début, quand on reçoit la commande
        Initially(
            When(OrderSubmitted)
                .Then(context => context.Saga.OrderId = context.Message.OrderId)
                .TransitionTo(Submitted)
                .Publish(new ProcessPayment { 
                    OrderId = context.Message.OrderId 
                })
        );

        // Quand on est en état 'Submitted' et qu'on reçoit le paiement
        During(Submitted,
            When(PaymentApproved)
                .TransitionTo(Paid)
        );
    }
}
```

#### Exercice rapide 2.2

Si la machine reçoit `PaymentApproved` alors qu'elle est encore dans l'état `Initial` (et non `Submitted`), que se
passe-t-il par défaut ?

##### **Correction exercice 2.2** {collapsible='true'}

Par défaut, l'événement est ignoré car aucune règle ne définit ce qui doit se passer pour cet événement dans l'état
`Initial`. C'est une sécurité majeure de la machine à états.

---

### 2.3 Persistance de la Saga {id="notion-2.3"}

Comment l'orchestrateur se souvient-il de l'avancement d'un dossier ?

Imaginez un notaire qui gère la vente d'une maison. Le processus dure 3 mois. Le notaire ne garde pas tout en mémoire
vive ; il a une chemise cartonnée (le dossier) rangée dans un classeur. Dès qu'un document arrive, il sort le dossier,
le met à jour, et le range.

En microservices, l'orchestrateur est "stateless" (sans mémoire). Pour qu'il se souvienne d'une commande entre deux
messages (qui peuvent arriver à plusieurs heures d'intervalle), il doit stocker l'état dans une base de données. On
appelle cela le **Saga Repository**.

On utilise généralement PostgreSQL avec Entity Framework pour stocker une ligne par instance de Saga.

**Structure de la table de persistance (PostgreSQL) :**

```sql
CREATE TABLE OrderSagas
(
    CorrelationId UUID PRIMARY KEY, -- L'identifiant unique de la transaction
    CurrentState  VARCHAR(50),      -- L'état actuel (ex: 'Submitted')
    OrderId       UUID,             -- Donnée métier conservée
    RowVersion    BYTEA             -- Pour la gestion de la concurrence
);
```

<note>
    Le <code>CorrelationId</code> est la clé de voûte. C'est grâce à lui que MassTransit retrouve la bonne ligne en base de données lorsqu'un message `PaymentApproved` arrive pour une commande spécifique.
</note>

#### Exercice rapide 2.3

Pourquoi est-il risqué de stocker l'état de la saga uniquement en mémoire RAM ?

##### **Correction exercice 2.3** {collapsible='true'}

En cas de redémarrage du service (mise à jour, panne), toutes les transactions en cours seraient perdues. Les clients
auraient payé mais la suite du processus (livraison) ne reprendrait jamais.

---

### Exercice de synthèse de la partie 2

**Sujet :** Conception d'un flux d'activation de carte bancaire.

1. L'utilisateur demande l'activation (`ActivationRequested`).
2. L'orchestrateur demande au service Sécurité de vérifier le code PIN (`CheckPin`).
3. Si le PIN est bon (`PinValidated`), l'orchestrateur demande au service Banque d'activer la carte (`ActivateCard`).

**Travail à faire :**

1. Listez les 2 états nécessaires pour l'orchestrateur (en plus de Initial et Final).
2. Écrivez le bloc `During(...)` qui gère la validation du PIN.

#### **Correction exercice de synthèse** {collapsible='true' id="correction-exercice-de-synth-se_1"}

**1. États :**

- `AwaitingPinValidation` (En attente de validation du PIN)
- `AwaitingActivation` (En attente de confirmation bancaire)

**2. Code MassTransit :**

```c#
During(AwaitingPinValidation,
    When(PinValidated)
        .Then(context => Console.WriteLine("PIN OK !"))
        .TransitionTo(AwaitingActivation)
        .Send(new ActivateCardCommand { 
            CardId = context.Saga.CardId 
        })
);
```

---

### Conclusion de la partie 2

L'orchestration nous apporte la clarté et la robustesse qui manquaient à la chorégraphie. En utilisant une machine à
états centralisée, nous pouvons visualiser le flux métier en un seul coup d'œil dans le code. Cependant, tout n'est pas
toujours rose : que faire si une étape échoue ? C'est ce que nous verrons dans la partie suivante sur les transactions
de compensation.

## 3. Les Transactions de Compensation (Le "Undo")

Dans cette partie, nous allons apprendre à gérer l'inévitable : l'échec. En informatique distribuée, nous ne pouvons pas
simplement "annuler" une transaction comme nous le ferions avec un simple `Rollback` SQL. Nous allons découvrir comment
concevoir des actions inverses pour ramener notre système dans un état cohérent, même après que des modifications
définitives ont été effectuées.

Imaginez que vous réserviez un voyage : vous achetez un billet d'avion non remboursable, puis vous tentez de réserver
l'hôtel. Malheureusement, l'hôtel est complet. Vous ne pouvez pas "effacer" magiquement le billet d'avion de la base de
données de la compagnie aérienne. Vous devez effectuer une action de compensation : appeler le service client pour
annuler et demander un avoir ou un remboursement partiel. C'est un processus métier qui "annule" les effets du
précédent.

### 3.1 Le concept de compensation {id="notion-3.1"}

Pourquoi le bouton "Annuler" est-il si complexe en microservices ?

Dans un système classique, si une erreur survient, la base de données restaure l'état précédent instantanément (
Atomicité). Mais en microservices, le Service Paiement a déjà débité l'argent et validé sa transaction. Pour le Service
Stock, ce qui est fait est fait.

La compensation consiste à exécuter une **nouvelle transaction** qui corrige les effets de la précédente.

- Action : `Débiter le compte`.
- Compensation : `Créditer le compte`.

```mermaid
sequenceDiagram
    participant O as Orchestrateur
    participant P as Paiement
    participant S as Stock
    O ->> P: Commande: Prélever 100€
    P -->> O: Événement: Paiement Réussi
    O ->> S: Commande: Réserver Produit
    S -->> O: Événement: Stock Insuffisant (ERREUR)
    Note over O: Déclenchement Compensation
    O ->> P: Commande: Rembourser 100€
    P -->> O: Événement: Remboursement Effectué
```

<deflist>
    <def title="Transaction Pivot">
        L'étape de la Saga qui, une fois validée, rend la transaction globale difficilement annulable (souvent le paiement).
    </def>
    <def title="Action Compensable">
        Une action qui peut être défaite par une autre action (ex: une réservation).
    </def>
</deflist>

#### Exercice rapide 3.1

Si un service envoie un email de bienvenue, quelle serait la transaction de compensation logique ?

##### **Correction exercice 3.1** {collapsible='true'}

Il est impossible de "désenvoyer" un email. La compensation pourrait être l'envoi d'un second email d'excuses ou d'
annulation, ou simplement ne rien faire si l'impact est jugé mineur par le métier.

---

### 3.2 Implémentation du chemin d'échec {id="notion-3.2"}

Comment l'orchestrateur gère-t-il la marche arrière ?

L'orchestrateur doit être programmé pour écouter non seulement les succès, mais aussi les échecs. Dans une machine à
états MassTransit, cela se traduit par la gestion d'événements de type "Faulted" ou des messages d'erreur spécifiques
envoyés par les services.

<procedure title="Mise en place d'un flux de compensation">
    <step>Identifiez pour chaque étape l'action inverse nécessaire.</step>
    <step>Créez des messages de commande pour ces actions (ex: <code>CancelOrder</code>).</step>
    <step>Dans la State Machine, utilisez <code>When(PaymentFailed)</code> ou <code>When(StockRejected)</code>.</step>
    <step>Déclenchez les commandes de compensation pour toutes les étapes déjà validées.</step>
</procedure>

**Exemple de code C# :**

```c#
During(Submitted,
    // Si le stock répond qu'il n'y a plus de produits
    When(StockRejected)
        .Then(context => Console.WriteLine("Échec Stock : Compensation..."))
        // On demande au paiement de rembourser
        .Publish(new RefundPayment { 
            OrderId = context.Saga.OrderId,
            Reason = "Out of stock" 
        })
        .TransitionTo(Cancelled)
);
```

<warning>
    L'ordre de compensation est généralement l'inverse de l'ordre d'exécution. Si vous avez fait A puis B, vous devez compenser B puis A.
</warning>

#### Exercice rapide 3.2

Dans une saga "Commande -> Paiement -> Livraison", si la Livraison échoue, quels services doivent recevoir une commande
de compensation ?

##### **Correction exercice 3.2** {collapsible='true'}

Le service **Paiement** (pour rembourser) et éventuellement le service **Commande** (pour marquer la commande comme "
Echouée").

---

### 3.3 Idempotence et Compensation {id="notion-3.3"}

Comment s'assurer que la compensation ne crée pas plus de problèmes qu'elle n'en résout ?

Imaginez que vous demandiez un remboursement à un magasin. À cause d'un bug du terminal, le vendeur appuie deux fois sur
le bouton. Si le système n'est pas "idempotent", vous seriez remboursé deux fois. C'est une erreur grave.

L'idempotence est la capacité d'une opération à produire le même résultat même si elle est appelée plusieurs fois. C'est
crucial pour les compensations car, en cas de micro-coupure réseau, l'orchestrateur pourrait renvoyer la commande de
remboursement plusieurs fois.

<tip>
    Pour rendre une compensation idempotente, vérifiez toujours en base de données si l'action n'a pas déjà été faite (ex: `WHERE status != 'REFUNDED'`) avant d'exécuter la logique.
</tip>

**Exemple de logique SQL robuste pour une compensation :**

```sql
-- PostgreSQL : On ne met à jour que si ce n'est pas déjà fait
UPDATE Payments
SET status      = 'REFUNDED',
    refund_date = NOW()
WHERE order_id = 'uuid-de-la-commande'
  AND status = 'PAID'; -- Condition cruciale pour l'idempotence
```

#### Exercice rapide 3.3

Pourquoi l'utilisation d'un `CorrelationId` unique aide-t-elle à l'idempotence ?

##### **Correction exercice 3.3** {collapsible='true'}

Le `CorrelationId` permet au service qui reçoit la compensation de vérifier s'il a déjà traité cette transaction
spécifique. S'il voit que le travail pour cet ID est déjà fait, il ignore simplement la requête.

---

### Exercice de synthèse de la partie 3

**Sujet :** Système de réservation de salle de sport.
Le flux est le suivant :

1. `BookSlot` : Réserver un créneau dans le planning (Service Planning).
2. `ChargeMember` : Débiter l'abonnement (Service Membre).

**Travail à faire :**

1. Quel est l'événement qui doit déclencher la compensation du `BookSlot` ?
2. Écrivez le code C# de la State Machine qui gère l'échec du débit (quand l'événement `MemberChargeFailed` arrive).

#### **Correction exercice de synthèse** {collapsible='true' id="correction-exercice-de-synth-se_2"}

**1. Événement déclencheur :**
L'événement `MemberChargeFailed` (ou toute erreur provenant du service Membre).

**2. Code MassTransit :**

```c#
During(AwaitingPayment,
    When(MemberChargeFailed)
        .Then(context => {
            // Logique de log
        })
        // Compensation : On libère le créneau
        .Publish(new ReleaseSlotCommand { 
            SlotId = context.Saga.SlotId 
        })
        .TransitionTo(Failed)
);
```

---

### Conclusion de la partie 3

La gestion des échecs via les transactions de compensation est ce qui transforme un système fragile en une application
de niveau "production". Nous avons appris qu'on ne peut pas simplement effacer le passé, mais qu'on doit construire un
futur qui le corrige. Cette approche nécessite de la rigueur, notamment sur l'idempotence, pour garantir que nos
tentatives de réparation ne dégradent pas davantage l'état du système.

## 4. Implémentation pratique avec MassTransit

Vous avez compris les concepts théoriques des Sagas, vous savez différencier
chorégraphie et orchestration, vous avez même imaginé vos premières
transactions de compensation. Mais maintenant, il est temps de passer à la
pratique ! Comment transformer ces concepts en code fonctionnel ? Comment
créer une machine à états robuste qui pilote un processus métier complexe ?

Cette partie vous guide pas à pas dans l'implémentation concrète d'une Saga
avec MassTransit. Vous allez apprendre à définir les classes nécessaires, à
configurer le workflow, et à gérer les cas limites comme les timeouts.
Préparez-vous à coder votre première Saga orchestrée !

### 4.1 Définition de la classe de Saga {id="notion-4.1"}

Imaginez que vous organisez un mariage. Vous devez coordonner le traiteur,
le photographe, la salle, le DJ... Vous ne pouvez pas tout faire en même
temps, et si le traiteur annule, vous devez prévenir tout le monde. Pour
gérer cette coordination, vous utilisez un planning détaillé où vous notez
l'état d'avancement de chaque prestataire. C'est exactement le rôle d'une
instance de Saga : garder en mémoire l'état d'un processus long.

#### Qu'est-ce qu'une instance de Saga ?

Une **instance de Saga** représente une transaction métier en cours. Chaque
commande client, chaque réservation de voyage, chaque processus d'onboarding
crée une nouvelle instance. Cette instance stocke :

- Son **état actuel** (Soumis, En cours de paiement, Validé, etc.)
- Les **données du processus** (montant, identifiant client, produits, etc.)
- Un **identifiant unique** (CorrelationId) pour retrouver l'instance

<tip>
Une Saga est comme un dossier papier dans lequel vous notez l'avancement 
d'une demande. Chaque dossier a un numéro unique et contient l'historique 
des actions effectuées.
</tip>

#### La classe d'instance de Saga

Dans MassTransit, votre classe d'instance doit implémenter
`SagaStateMachineInstance`. Voici un exemple pour une commande :

```c#
public class OrderSagaState : SagaStateMachineInstance
{
    // L'identifiant unique de cette instance de Saga
    public Guid CorrelationId { get; set; }
    
    // L'état actuel de la Saga (propriété string requise)
    public string CurrentState { get; set; }
    
    // Données métier de la commande
    public Guid OrderId { get; set; }
    public Guid CustomerId { get; set; }
    public decimal TotalAmount { get; set; }
    
    // Identifiants des ressources réservées (pour la compensation)
    public Guid? PaymentId { get; set; }
    public Guid? ReservationId { get; set; }
    
    // Timestamp pour gérer les timeouts
    public DateTime? SubmittedAt { get; set; }
    public DateTime? PaymentRequestedAt { get; set; }
}
```

<note>
Le `CorrelationId` est crucial : c'est lui qui permet à MassTransit de 
retrouver la bonne instance quand un événement arrive. C'est comme le numéro 
de dossier qui permet de ranger le bon document dans le bon classeur.
</note>

#### Les propriétés essentielles

<deflist>
<def title="CorrelationId">
L'identifiant unique de l'instance. Généralement, on utilise l'ID de 
l'entité métier principale (ex: OrderId). MassTransit l'utilise pour 
corréler les messages entrants avec la bonne instance.
</def>

<def title="CurrentState">
Une propriété string qui stocke l'état actuel. MassTransit la met à jour 
automatiquement lors des transitions. Vous pouvez la consulter pour 
comprendre où en est le processus.
</def>

<def title="Données métier">
Toutes les informations nécessaires pour piloter le workflow et effectuer 
les compensations (montants, IDs de ressources, etc.).
</def>

<def title="Timestamps">
Des dates pour suivre la progression temporelle et déclencher des timeouts 
si un service ne répond pas.
</def>
</deflist>

#### Exemple concret : Saga de réservation de voyage

```c#
public class TravelBookingSagaState : SagaStateMachineInstance
{
    public Guid CorrelationId { get; set; }
    public string CurrentState { get; set; }
    
    // Informations du voyage
    public Guid CustomerId { get; set; }
    public string Destination { get; set; }
    public DateTime DepartureDate { get; set; }
    public DateTime ReturnDate { get; set; }
    
    // Réservations effectuées (pour pouvoir annuler si besoin)
    public string FlightReservationCode { get; set; }
    public string HotelReservationCode { get; set; }
    
    // Montants pour remboursement éventuel
    public decimal FlightPrice { get; set; }
    public decimal HotelPrice { get; set; }
    
    // Suivi temporel
    public DateTime CreatedAt { get; set; }
    public DateTime? FlightBookedAt { get; set; }
    public DateTime? HotelBookedAt { get; set; }
}
```

```mermaid
classDiagram
    class SagaStateMachineInstance {
        <<interface>>
        +Guid CorrelationId
    }

    class TravelBookingSagaState {
        +Guid CorrelationId
        +string CurrentState
        +Guid CustomerId
        +string Destination
        +DateTime DepartureDate
        +DateTime ReturnDate
        +string FlightReservationCode
        +string HotelReservationCode
        +decimal FlightPrice
        +decimal HotelPrice
        +DateTime CreatedAt
        +DateTime? FlightBookedAt
        +DateTime? HotelBookedAt
    }

    SagaStateMachineInstance <|-- TravelBookingSagaState
```

#### Exercice 1 : Créer une classe d'instance de Saga

**Énoncé :** Vous développez un système de commande en ligne avec paiement
et livraison. Créez une classe `CheckoutSagaState` qui stocke :

- L'ID du panier
- L'ID du client
- Le montant total
- L'ID de la transaction de paiement (nullable)
- L'ID du colis (nullable)
- La date de création de la commande

#### Correction exercice 1 {collapsible="true"}

```c#
public class CheckoutSagaState : SagaStateMachineInstance
{
    // Propriétés obligatoires de l'interface
    public Guid CorrelationId { get; set; }
    public string CurrentState { get; set; }
    
    // Données métier
    public Guid CartId { get; set; }
    public Guid CustomerId { get; set; }
    public decimal TotalAmount { get; set; }
    
    // Identifiants des ressources créées (nullable car non remplies 
    // au début)
    public Guid? PaymentTransactionId { get; set; }
    public Guid? ParcelId { get; set; }
    
    // Horodatage
    public DateTime CreatedAt { get; set; }
}
```

**Explication :** Cette classe contient tout ce dont la Saga a besoin pour
piloter le processus de commande. Le `CorrelationId` sera probablement
l'ID du panier ou de la commande. Les propriétés nullable
(`PaymentTransactionId`, `ParcelId`) seront remplies au fur et à mesure
de l'avancement du processus. Si une compensation est nécessaire, ces IDs
permettront d'annuler le paiement ou la réservation de livraison.

---

### 4.2 Configuration du Workflow {id="notion-4.2"}

Vous avez votre classe d'instance, c'est bien. Mais maintenant, comment
décrire le **scénario** du processus ? Comment indiquer que lorsque vous
recevez l'événement "Paiement validé", vous devez passer à l'étape suivante ?

Imaginez que vous programmez un robot pour faire le café. Vous devez lui
dire : "Si tu reçois l'ordre 'Moudre le café' et que tu es dans l'état
'Prêt', alors mouds les grains, passe à l'état 'Café moulu', et envoie un
signal pour chauffer l'eau". C'est exactement ce que fait la configuration
du workflow d'une Saga : définir les règles de transition.

#### La State Machine

MassTransit utilise une **State Machine** (machine à états) pour définir le
comportement de la Saga. Cette machine est une classe qui hérite de
`MassTransitStateMachine<T>` où `T` est votre classe d'instance.

```c#
public class OrderSagaStateMachine : MassTransitStateMachine<OrderSagaState>
{
    public OrderSagaStateMachine()
    {
        // Configuration du workflow ici
    }
    
    // Déclaration des états
    public State Submitted { get; private set; }
    public State PaymentRequested { get; private set; }
    public State StockReserved { get; private set; }
    public State Completed { get; private set; }
    public State Faulted { get; private set; }
    
    // Déclaration des événements
    public Event<OrderSubmittedEvent> OrderSubmitted { get; private set; }
    public Event<PaymentApprovedEvent> PaymentApproved { get; private set; }
    public Event<PaymentDeclinedEvent> PaymentDeclined { get; private set; }
    public Event<StockReservedEvent> StockReserved { get; private set; }
    public Event<StockUnavailableEvent> StockUnavailable 
        { get; private set; }
}
```

<tip>
Les propriétés `State` et `Event` sont automatiquement initialisées par 
MassTransit grâce à la réflexion. Vous n'avez pas besoin de les instancier 
manuellement dans le constructeur.
</tip>

#### Configuration de l'état initial

La méthode `Initially()` définit ce qui se passe au tout début du processus,
quand la Saga reçoit son premier événement :

```c#
public OrderSagaStateMachine()
{
    // Définir l'instance de Saga comme corrélée par OrderId
    InstanceState(x => x.CurrentState);
    
    Initially(
        When(OrderSubmitted)
            .Then(context =>
            {
                // Initialiser les données de l'instance
                context.Saga.OrderId = context.Message.OrderId;
                context.Saga.CustomerId = context.Message.CustomerId;
                context.Saga.TotalAmount = context.Message.TotalAmount;
                context.Saga.SubmittedAt = DateTime.UtcNow;
            })
            .TransitionTo(Submitted)
            .Publish(context => new RequestPaymentCommand
            {
                OrderId = context.Saga.OrderId,
                CustomerId = context.Saga.CustomerId,
                Amount = context.Saga.TotalAmount
            })
    );
}
```

<deflist>
<def title="InstanceState">
Indique quelle propriété stocke l'état actuel. MassTransit la mettra à jour 
automatiquement.
</def>

<def title="Initially">
Définit le comportement au démarrage, quand l'instance n'existe pas encore.
</def>

<def title="When">
Spécifie l'événement qui déclenche les actions.
</def>

<def title="Then">
Exécute du code C# (initialisation, logs, calculs...).
</def>

<def title="TransitionTo">
Change l'état de la Saga vers un nouvel état.
</def>

<def title="Publish">
Publie un message (événement ou commande) sur le bus.
</def>
</deflist>

#### Configuration des transitions suivantes

Après l'état initial, vous définissez ce qui se passe dans chaque état quand
un événement arrive :

```c#
During(Submitted,
    When(PaymentApproved)
        .Then(context =>
        {
            context.Saga.PaymentId = context.Message.PaymentId;
            context.Saga.PaymentRequestedAt = DateTime.UtcNow;
        })
        .TransitionTo(PaymentRequested)
        .Publish(context => new ReserveStockCommand
        {
            OrderId = context.Saga.OrderId,
            Items = context.Message.Items
        }),
    
    When(PaymentDeclined)
        .Then(context =>
        {
            // Logger l'échec
            Console.WriteLine(
                $"Payment declined for order {context.Saga.OrderId}");
        })
        .TransitionTo(Faulted)
        .Publish(context => new OrderFailedEvent
        {
            OrderId = context.Saga.OrderId,
            Reason = "Payment declined"
        })
);
```

<note>
Vous pouvez gérer plusieurs événements dans le même état avec plusieurs 
`When()`. Cela permet de brancher plusieurs chemins : succès, échec, timeout.
</note>

#### Le chemin de compensation

Si quelque chose échoue (stock insuffisant, paiement refusé...), vous devez
annuler ce qui a été fait :

```c#
During(PaymentRequested,
    When(StockReserved)
        .TransitionTo(Completed)
        .Publish(context => new OrderCompletedEvent
        {
            OrderId = context.Saga.OrderId
        })
        .Finalize(), // Termine et archive la Saga
    
    When(StockUnavailable)
        .Then(context =>
        {
            Console.WriteLine(
                $"Stock unavailable for order {context.Saga.OrderId}");
        })
        // Publier une commande de compensation
        .Publish(context => new RefundPaymentCommand
        {
            PaymentId = context.Saga.PaymentId.Value,
            Amount = context.Saga.TotalAmount,
            Reason = "Stock unavailable"
        })
        .TransitionTo(Faulted)
);
```

<warning>
La méthode `Finalize()` marque la Saga comme terminée. MassTransit peut 
alors l'archiver ou la supprimer selon la configuration du repository. 
N'oubliez pas de l'appeler sur les états terminaux (succès ou échec) !
</warning>

#### Exemple complet : Saga de réservation de voyage

```c#
public class TravelBookingStateMachine : 
    MassTransitStateMachine<TravelBookingSagaState>
{
    public TravelBookingStateMachine()
    {
        InstanceState(x => x.CurrentState);
        
        Initially(
            When(BookingRequested)
                .Then(context =>
                {
                    context.Saga.CustomerId = 
                        context.Message.CustomerId;
                    context.Saga.Destination = 
                        context.Message.Destination;
                    context.Saga.DepartureDate = 
                        context.Message.DepartureDate;
                    context.Saga.ReturnDate = 
                        context.Message.ReturnDate;
                    context.Saga.CreatedAt = DateTime.UtcNow;
                })
                .TransitionTo(FlightBookingRequested)
                .Publish(context => new BookFlightCommand
                {
                    BookingId = context.Saga.CorrelationId,
                    Destination = context.Saga.Destination,
                    DepartureDate = context.Saga.DepartureDate,
                    ReturnDate = context.Saga.ReturnDate
                })
        );
        
        During(FlightBookingRequested,
            When(FlightBooked)
                .Then(context =>
                {
                    context.Saga.FlightReservationCode = 
                        context.Message.ReservationCode;
                    context.Saga.FlightPrice = 
                        context.Message.Price;
                    context.Saga.FlightBookedAt = DateTime.UtcNow;
                })
                .TransitionTo(HotelBookingRequested)
                .Publish(context => new BookHotelCommand
                {
                    BookingId = context.Saga.CorrelationId,
                    Destination = context.Saga.Destination,
                    CheckInDate = context.Saga.DepartureDate,
                    CheckOutDate = context.Saga.ReturnDate
                }),
            
            When(FlightBookingFailed)
                .TransitionTo(Failed)
                .Publish(context => new TravelBookingFailedEvent
                {
                    BookingId = context.Saga.CorrelationId,
                    Reason = "Flight booking failed"
                })
                .Finalize()
        );
        
        During(HotelBookingRequested,
            When(HotelBooked)
                .Then(context =>
                {
                    context.Saga.HotelReservationCode = 
                        context.Message.ReservationCode;
                    context.Saga.HotelPrice = context.Message.Price;
                    context.Saga.HotelBookedAt = DateTime.UtcNow;
                })
                .TransitionTo(Completed)
                .Publish(context => new TravelBookingCompletedEvent
                {
                    BookingId = context.Saga.CorrelationId,
                    TotalPrice = context.Saga.FlightPrice + 
                        context.Saga.HotelPrice
                })
                .Finalize(),
            
            When(HotelBookingFailed)
                // COMPENSATION : annuler le vol déjà réservé
                .Publish(context => new CancelFlightCommand
                {
                    ReservationCode = 
                        context.Saga.FlightReservationCode
                })
                .TransitionTo(Failed)
                .Publish(context => new TravelBookingFailedEvent
                {
                    BookingId = context.Saga.CorrelationId,
                    Reason = "Hotel booking failed"
                })
                .Finalize()
        );
    }
    
    public State FlightBookingRequested { get; private set; }
    public State HotelBookingRequested { get; private set; }
    public State Completed { get; private set; }
    public State Failed { get; private set; }
    
    public Event<TravelBookingRequestedEvent> BookingRequested 
        { get; private set; }
    public Event<FlightBookedEvent> FlightBooked { get; private set; }
    public Event<FlightBookingFailedEvent> FlightBookingFailed 
        { get; private set; }
    public Event<HotelBookedEvent> HotelBooked { get; private set; }
    public Event<HotelBookingFailedEvent> HotelBookingFailed 
        { get; private set; }
}
```

```mermaid
stateDiagram-v2
    [*] --> FlightBookingRequested: BookingRequested
    FlightBookingRequested --> HotelBookingRequested: FlightBooked
    FlightBookingRequested --> Failed: FlightBookingFailed
    HotelBookingRequested --> Completed: HotelBooked
    HotelBookingRequested --> Failed: HotelBookingFailed<br/>(+ CancelFlight)
    Completed --> [*]
    Failed --> [*]
```

#### Exercice 2 : Configurer une transition simple

**Énoncé :** Vous avez une Saga `CheckoutSagaStateMachine` pour gérer une
commande. Configurez l'état initial qui :

1. Reçoit un événement `CheckoutStartedEvent` contenant CartId, CustomerId
   et TotalAmount
2. Initialise l'instance de la Saga avec ces données
3. Passe à l'état `PaymentPending`
4. Publie une commande `ProcessPaymentCommand`

#### Correction exercice 2 {collapsible="true"}

```c#
public class CheckoutSagaStateMachine : 
    MassTransitStateMachine<CheckoutSagaState>
{
    public CheckoutSagaStateMachine()
    {
        InstanceState(x => x.CurrentState);
        
        Initially(
            When(CheckoutStarted)
                .Then(context =>
                {
                    // Initialiser les données de l'instance
                    context.Saga.CartId = context.Message.CartId;
                    context.Saga.CustomerId = 
                        context.Message.CustomerId;
                    context.Saga.TotalAmount = 
                        context.Message.TotalAmount;
                    context.Saga.CreatedAt = DateTime.UtcNow;
                })
                .TransitionTo(PaymentPending)
                .Publish(context => new ProcessPaymentCommand
                {
                    CartId = context.Saga.CartId,
                    CustomerId = context.Saga.CustomerId,
                    Amount = context.Saga.TotalAmount
                })
        );
    }
    
    public State PaymentPending { get; private set; }
    
    public Event<CheckoutStartedEvent> CheckoutStarted 
        { get; private set; }
}
```

**Explication :** La méthode `Initially()` configure le premier comportement
de la Saga. Le `Then()` permet d'initialiser les propriétés de l'instance
avec les données reçues dans l'événement. Le `TransitionTo()` change l'état,
et le `Publish()` envoie la commande au service de paiement. Cette approche
fluide (Fluent API) rend le workflow très lisible.

---

### 4.3 Gestion du temps (Timeouts) {id="notion-4.3"}

Que se passe-t-il si le service de paiement ne répond jamais ? Si l'hôtel
ne confirme pas la réservation après 10 minutes ? Votre Saga va rester
bloquée éternellement dans un état intermédiaire. C'est comme attendre
indéfiniment un ami qui ne vient jamais au rendez-vous : à un moment, il
faut décider de partir.

Les **timeouts** (délais d'expiration) permettent de gérer ces situations.
Si un événement n'arrive pas dans un délai raisonnable, la Saga déclenche
automatiquement une action de secours (compensation, retry, notification...).

#### Pourquoi gérer les timeouts ?

Dans un système distribué, plusieurs choses peuvent mal tourner :

- Un service est down
- Un message se perd dans le réseau
- Un traitement prend plus de temps que prévu
- Un bug empêche la réponse

Sans timeout, votre Saga reste "en attente" indéfiniment, bloquant des
ressources (réservations, paiements...) qui ne seront jamais finalisées.

<warning>
Un timeout n'est pas forcément un échec définitif ! Parfois, il vaut mieux 
réessayer (retry) avant d'annuler. D'autres fois, il faut compenser 
immédiatement. La stratégie dépend de votre métier.
</warning>

#### Configuration d'un timeout avec Schedule

MassTransit permet de planifier l'envoi d'un message futur avec la méthode
`Schedule()`. Vous créez un événement de timeout qui sera automatiquement
déclenché si la Saga n'a pas changé d'état avant l'expiration :

```c#
public class OrderSagaStateMachine : 
    MassTransitStateMachine<OrderSagaState>
{
    public OrderSagaStateMachine()
    {
        // ... configuration précédente ...
        
        During(Submitted,
            When(PaymentApproved)
                .Then(context =>
                {
                    context.Saga.PaymentId = 
                        context.Message.PaymentId;
                })
                .TransitionTo(PaymentRequested)
                // Planifier un timeout de 2 minutes
                .Schedule(
                    PaymentTimeout,
                    context => context.Init<PaymentTimeoutExpired>(
                        new
                        {
                            CorrelationId = context.Saga.CorrelationId
                        }),
                    context => TimeSpan.FromMinutes(2)
                )
                .Publish(context => new ReserveStockCommand
                {
                    OrderId = context.Saga.OrderId
                })
        );
        
        // Gérer l'expiration du timeout
        During(PaymentRequested,
            When(PaymentTimeout.Received)
                .Then(context =>
                {
                    Console.WriteLine(
                        $"Payment timeout for order " +
                        $"{context.Saga.OrderId}");
                })
                .Publish(context => new CancelPaymentCommand
                {
                    PaymentId = context.Saga.PaymentId.Value
                })
                .TransitionTo(Faulted)
                .Finalize()
        );
    }
    
    public Schedule<OrderSagaState, PaymentTimeoutExpired> PaymentTimeout 
        { get; private set; }
}

// Événement de timeout
public record PaymentTimeoutExpired
{
    public Guid CorrelationId { get; init; }
}
```

<deflist>
<def title="Schedule">
Planifie l'envoi d'un message après un délai. Le message sera corrélé avec 
la bonne instance grâce au CorrelationId.
</def>

<def title="Schedule.Received">
Événement déclenché quand le timeout expire et que la Saga est toujours dans 
l'état concerné.
</def>

<def title="Unschedule">
Permet d'annuler un timeout si l'événement attendu arrive avant l'expiration.
</def>
</deflist>

#### Annuler un timeout quand l'événement arrive

Si le paiement est validé avant le timeout, vous devez annuler le timeout
planifié pour éviter qu'il ne se déclenche inutilement :

```c#
During(PaymentRequested,
    When(StockReserved)
        // Annuler le timeout car tout va bien
        .Unschedule(PaymentTimeout)
        .TransitionTo(Completed)
        .Publish(context => new OrderCompletedEvent
        {
            OrderId = context.Saga.OrderId
        })
        .Finalize(),
    
    When(PaymentTimeout.Received)
        .Publish(context => new RefundPaymentCommand
        {
            PaymentId = context.Saga.PaymentId.Value
        })
        .TransitionTo(Faulted)
        .Finalize()
);
```

<tip>
Pensez à `Unschedule()` dans tous les chemins de succès ! Sinon, le timeout 
se déclenchera même si le processus s'est terminé correctement, ce qui peut 
causer des compensations indésirables.
</tip>

#### Exemple : Timeout sur la réservation d'hôtel

```c#
public class TravelBookingStateMachine : 
    MassTransitStateMachine<TravelBookingSagaState>
{
    public TravelBookingStateMachine()
    {
        // ... configuration précédente ...
        
        During(HotelBookingRequested,
            When(HotelBooked)
                // Annuler le timeout car l'hôtel a répondu
                .Unschedule(HotelBookingTimeout)
                .Then(context =>
                {
                    context.Saga.HotelReservationCode = 
                        context.Message.ReservationCode;
                    context.Saga.HotelPrice = context.Message.Price;
                })
                .TransitionTo(Completed)
                .Finalize(),
            
            When(HotelBookingFailed)
                .Unschedule(HotelBookingTimeout)
                .Publish(context => new CancelFlightCommand
                {
                    ReservationCode = 
                        context.Saga.FlightReservationCode
                })
                .TransitionTo(Failed)
                .Finalize(),
            
            // Gérer le timeout (10 minutes sans réponse)
            When(HotelBookingTimeout.Received)
                .Then(context =>
                {
                    Console.WriteLine(
                        "Hotel booking timeout - cancelling flight");
                })
                .Publish(context => new CancelFlightCommand
                {
                    ReservationCode = 
                        context.Saga.FlightReservationCode
                })
                .TransitionTo(Failed)
                .Publish(context => new TravelBookingFailedEvent
                {
                    BookingId = context.Saga.CorrelationId,
                    Reason = "Hotel booking timeout"
                })
                .Finalize()
        );
        
        // Planifier le timeout lors de la demande de réservation
        During(FlightBookingRequested,
            When(FlightBooked)
                .Then(context =>
                {
                    context.Saga.FlightReservationCode = 
                        context.Message.ReservationCode;
                })
                .TransitionTo(HotelBookingRequested)
                // Timeout de 10 minutes pour l'hôtel
                .Schedule(
                    HotelBookingTimeout,
                    context => context.Init<HotelBookingTimeoutExpired>(
                        new
                        {
                            CorrelationId = 
                                context.Saga.CorrelationId
                        }),
                    context => TimeSpan.FromMinutes(10)
                )
                .Publish(context => new BookHotelCommand
                {
                    BookingId = context.Saga.CorrelationId
                })
        );
    }
    
    public Schedule<TravelBookingSagaState, HotelBookingTimeoutExpired> 
        HotelBookingTimeout { get; private set; }
}

public record HotelBookingTimeoutExpired
{
    public Guid CorrelationId { get; init; }
}
```

#### Stratégies de retry avec timeout

Parfois, vous voulez réessayer avant d'abandonner. Vous pouvez combiner
timeout et compteur de tentatives :

```c#
public class OrderSagaState : SagaStateMachineInstance
{
    // ... propriétés existantes ...
    
    // Compteur pour les retries
    public int PaymentRetryCount { get; set; }
}

public class OrderSagaStateMachine : 
    MassTransitStateMachine<OrderSagaState>
{
    public OrderSagaStateMachine()
    {
        During(PaymentRequested,
            When(PaymentTimeout.Received)
                .If(context => context.Saga.PaymentRetryCount < 3,
                    then => then
                        .Then(context =>
                        {
                            context.Saga.PaymentRetryCount++;
                            Console.WriteLine(
                                $"Retrying payment, attempt " +
                                $"{context.Saga.PaymentRetryCount}");
                        })
                        // Réessayer avec un nouveau timeout
                        .Schedule(
                            PaymentTimeout,
                            context => 
                                context.Init<PaymentTimeoutExpired>(
                                    new
                                    {
                                        CorrelationId = 
                                            context.Saga.CorrelationId
                                    }),
                            context => TimeSpan.FromMinutes(2)
                        )
                        .Publish(context => new RequestPaymentCommand
                        {
                            OrderId = context.Saga.OrderId,
                            Amount = context.Saga.TotalAmount
                        })
                )
                .Else(
                    @else => @else
                        .Then(context =>
                        {
                            Console.WriteLine(
                                "Max retries reached, cancelling order");
                        })
                        .TransitionTo(Faulted)
                        .Finalize()
                )
        );
    }
}
```

<note>
La méthode `If()` permet de créer des branches conditionnelles dans le 
workflow. Vous pouvez ainsi implémenter des stratégies complexes : retry 
exponentiel, escalade vers un humain, envoi de notifications...
</note>

#### Exercice 3 : Ajouter un timeout sur le paiement

**Énoncé :** Dans votre `CheckoutSagaStateMachine`, ajoutez un timeout de
5 minutes sur le paiement. Si le timeout expire, publiez un événement
`CheckoutCancelledEvent` et passez à l'état `Cancelled`.

#### Correction exercice 3 {collapsible="true"}

```c#
public class CheckoutSagaStateMachine : 
    MassTransitStateMachine<CheckoutSagaState>
{
    public CheckoutSagaStateMachine()
    {
        InstanceState(x => x.CurrentState);
        
        Initially(
            When(CheckoutStarted)
                .Then(context =>
                {
                    context.Saga.CartId = context.Message.CartId;
                    context.Saga.CustomerId = 
                        context.Message.CustomerId;
                    context.Saga.TotalAmount = 
                        context.Message.TotalAmount;
                    context.Saga.CreatedAt = DateTime.UtcNow;
                })
                .TransitionTo(PaymentPending)
                // Planifier le timeout de 5 minutes
                .Schedule(
                    PaymentTimeout,
                    context => context.Init<PaymentTimeoutExpired>(
                        new
                        {
                            CorrelationId = 
                                context.Saga.CorrelationId
                        }),
                    context => TimeSpan.FromMinutes(5)
                )
                .Publish(context => new ProcessPaymentCommand
                {
                    CartId = context.Saga.CartId,
                    CustomerId = context.Saga.CustomerId,
                    Amount = context.Saga.TotalAmount
                })
        );
        
        During(PaymentPending,
            // Si le paiement réussit avant le timeout
            When(PaymentCompleted)
                .Unschedule(PaymentTimeout) // Annuler le timeout
                .TransitionTo(Completed)
                .Finalize(),
            
            // Si le timeout expire
            When(PaymentTimeout.Received)
                .Then(context =>
                {
                    Console.WriteLine(
                        $"Payment timeout for checkout " +
                        $"{context.Saga.CorrelationId}");
                })
                .TransitionTo(Cancelled)
                .Publish(context => new CheckoutCancelledEvent
                {
                    CartId = context.Saga.CartId,
                    Reason = "Payment timeout"
                })
                .Finalize()
        );
    }
    
    public State PaymentPending { get; private set; }
    public State Completed { get; private set; }
    public State Cancelled { get; private set; }
    
    public Event<CheckoutStartedEvent> CheckoutStarted 
        { get; private set; }
    public Event<PaymentCompletedEvent> PaymentCompleted 
        { get; private set; }
    
    public Schedule<CheckoutSagaState, PaymentTimeoutExpired> 
        PaymentTimeout { get; private set; }
}

public record PaymentTimeoutExpired
{
    public Guid CorrelationId { get; init; }
}
```

**Explication :** Le timeout est planifié lors de la transition vers
`PaymentPending`. Si `PaymentCompleted` arrive, le `Unschedule()` annule le
timeout. Si le timeout expire avant, l'événement `PaymentTimeout.Received`
est déclenché, ce qui publie `CheckoutCancelledEvent` et finalise la Saga.

---

### Exercice de synthèse : Saga complète de commande en ligne

**Énoncé :** Créez une Saga complète `ECommerceSagaStateMachine` qui gère :

1. **Initialisation** : Réception d'un `OrderPlacedEvent` avec OrderId,
   CustomerId, Items et TotalAmount
2. **Validation du paiement** : Envoi d'une commande `ValidatePaymentCommand`
    - Si `PaymentValidatedEvent` : passer à l'étape suivante
    - Si `PaymentFailedEvent` : annuler la commande
    - Timeout de 3 minutes sur le paiement
3. **Réservation du stock** : Envoi d'une commande `ReserveStockCommand`
    - Si `StockReservedEvent` : terminer avec succès
    - Si `StockInsufficientEvent` : rembourser le client (publier
      `RefundPaymentCommand`)
    - Timeout de 5 minutes sur la réservation
4. Gérer tous les chemins d'échec avec compensation

#### Correction exercice de synthèse {collapsible="true" id="correction-exercice-de-synth-se_3"}

**Classe d'instance :**

```c#
public class ECommerceSagaState : SagaStateMachineInstance
{
    public Guid CorrelationId { get; set; }
    public string CurrentState { get; set; }
    
    // Données de la commande
    public Guid OrderId { get; set; }
    public Guid CustomerId { get; set; }
    public decimal TotalAmount { get; set; }
    
    // IDs pour compensation
    public Guid? PaymentTransactionId { get; set; }
    public Guid? StockReservationId { get; set; }
    
    // Timestamps
    public DateTime CreatedAt { get; set; }
}
```

**State Machine :**

```c#
public class ECommerceSagaStateMachine : 
    MassTransitStateMachine<ECommerceSagaState>
{
    public ECommerceSagaStateMachine()
    {
        InstanceState(x => x.CurrentState);
        
        // État initial
        Initially(
            When(OrderPlaced)
                .Then(context =>
                {
                    context.Saga.OrderId = context.Message.OrderId;
                    context.Saga.CustomerId = 
                        context.Message.CustomerId;
                    context.Saga.TotalAmount = 
                        context.Message.TotalAmount;
                    context.Saga.CreatedAt = DateTime.UtcNow;
                })
                .TransitionTo(PaymentValidation)
                .Schedule(
                    PaymentTimeout,
                    context => context.Init<PaymentTimeoutExpired>(
                        new { context.Saga.CorrelationId }),
                    context => TimeSpan.FromMinutes(3)
                )
                .Publish(context => new ValidatePaymentCommand
                {
                    OrderId = context.Saga.OrderId,
                    CustomerId = context.Saga.CustomerId,
                    Amount = context.Saga.TotalAmount
                })
        );
        
        // État de validation du paiement
        During(PaymentValidation,
            When(PaymentValidated)
                .Unschedule(PaymentTimeout)
                .Then(context =>
                {
                    context.Saga.PaymentTransactionId = 
                        context.Message.TransactionId;
                })
                .TransitionTo(StockReservation)
                .Schedule(
                    StockReservationTimeout,
                    context => 
                        context.Init<StockReservationTimeoutExpired>(
                            new { context.Saga.CorrelationId }),
                    context => TimeSpan.FromMinutes(5)
                )
                .Publish(context => new ReserveStockCommand
                {
                    OrderId = context.Saga.OrderId,
                    Items = context.Message.Items
                }),
            
            When(PaymentFailed)
                .Unschedule(PaymentTimeout)
                .TransitionTo(Failed)
                .Publish(context => new OrderFailedEvent
                {
                    OrderId = context.Saga.OrderId,
                    Reason = "Payment validation failed"
                })
                .Finalize(),
            
            When(PaymentTimeout.Received)
                .TransitionTo(Failed)
                .Publish(context => new OrderFailedEvent
                {
                    OrderId = context.Saga.OrderId,
                    Reason = "Payment timeout"
                })
                .Finalize()
        );
        
        // État de réservation du stock
        During(StockReservation,
            When(StockReserved)
                .Unschedule(StockReservationTimeout)
                .Then(context =>
                {
                    context.Saga.StockReservationId = 
                        context.Message.ReservationId;
                })
                .TransitionTo(Completed)
                .Publish(context => new OrderCompletedEvent
                {
                    OrderId = context.Saga.OrderId,
                    TotalAmount = context.Saga.TotalAmount
                })
                .Finalize(),
            
            When(StockInsufficient)
                .Unschedule(StockReservationTimeout)
                // COMPENSATION : rembourser le paiement
                .Publish(context => new RefundPaymentCommand
                {
                    TransactionId = 
                        context.Saga.PaymentTransactionId.Value,
                    Amount = context.Saga.TotalAmount,
                    Reason = "Stock insufficient"
                })
                .TransitionTo(Failed)
                .Publish(context => new OrderFailedEvent
                {
                    OrderId = context.Saga.OrderId,
                    Reason = "Stock insufficient"
                })
                .Finalize(),
            
            When(StockReservationTimeout.Received)
                // COMPENSATION : rembourser le paiement
                .Publish(context => new RefundPaymentCommand
                {
                    TransactionId = 
                        context.Saga.PaymentTransactionId.Value,
                    Amount = context.Saga.TotalAmount,
                    Reason = "Stock reservation timeout"
                })
                .TransitionTo(Failed)
                .Publish(context => new OrderFailedEvent
                {
                    OrderId = context.Saga.OrderId,
                    Reason = "Stock reservation timeout"
                })
                .Finalize()
        );
    }
    
    // États
    public State PaymentValidation { get; private set; }
    public State StockReservation { get; private set; }
    public State Completed { get; private set; }
    public State Failed { get; private set; }
    
    // Événements
    public Event<OrderPlacedEvent> OrderPlaced { get; private set; }
    public Event<PaymentValidatedEvent> PaymentValidated 
        { get; private set; }
    public Event<PaymentFailedEvent> PaymentFailed 
        { get; private set; }
    public Event<StockReservedEvent> StockReserved 
        { get; private set; }
    public Event<StockInsufficientEvent> StockInsufficient 
        { get; private set; }
    
    // Timeouts
    public Schedule<ECommerceSagaState, PaymentTimeoutExpired> 
        PaymentTimeout { get; private set; }
    public Schedule<ECommerceSagaState, 
        StockReservationTimeoutExpired> 
        StockReservationTimeout { get; private set; }
}

// Événements de timeout
public record PaymentTimeoutExpired
{
    public Guid CorrelationId { get; init; }
}

public record StockReservationTimeoutExpired
{
    public Guid CorrelationId { get; init; }
}
```

**Diagramme d'états :**

```mermaid
stateDiagram-v2
    [*] --> PaymentValidation: OrderPlaced
    PaymentValidation --> StockReservation: PaymentValidated
    PaymentValidation --> Failed: PaymentFailed
    PaymentValidation --> Failed: PaymentTimeout
    StockReservation --> Completed: StockReserved
    StockReservation --> Failed: StockInsufficient<br/>(+RefundPayment)
    StockReservation --> Failed: StockTimeout<br/>(+RefundPayment)
    Completed --> [*]
    Failed --> [*]
```

**Explication détaillée :**

Cette Saga complète illustre tous les concepts abordés :

1. **Initialisation** : Le `OrderPlacedEvent` déclenche la création de
   l'instance et lance le processus de validation du paiement avec un
   timeout de 3 minutes.

2. **Gestion du paiement** : Trois chemins possibles :
    - Succès : transition vers la réservation de stock
    - Échec : fin immédiate sans compensation (pas de paiement effectué)
    - Timeout : fin immédiate

3. **Gestion du stock** : Trois chemins possibles :
    - Succès : commande terminée
    - Échec : compensation du paiement + fin
    - Timeout : compensation du paiement + fin

4. **Compensation** : À chaque fois qu'on échoue après avoir validé le
   paiement, on publie une commande `RefundPaymentCommand` pour annuler la
   transaction.

5. **Timeouts** : Chaque étape a son propre timeout, et on pense bien à
   `Unschedule()` dans tous les chemins de succès et d'échec explicites.

Cette structure garantit qu'aucune ressource ne reste bloquée indéfiniment
et que toutes les compensations sont effectuées proprement.

---

### Conclusion de la partie 4

Vous maîtrisez maintenant l'implémentation pratique des Sagas avec
MassTransit ! Vous savez créer une classe d'instance pour stocker l'état du
processus, configurer un workflow fluide avec des transitions conditionnelles,
et gérer les cas limites grâce aux timeouts.

Ces compétences vous permettent de construire des orchestrations robustes
capables de gérer des processus métier complexes qui s'étalent sur plusieurs
services. Vous avez appris à penser "compensation" plutôt que "rollback", et
à anticiper les chemins d'échec pour garantir la cohérence de vos données.

La prochaine étape sera d'appliquer tous ces concepts dans un TP complet qui
mettra en œuvre une Saga réaliste de bout en bout, avec persistance,
monitoring, et déploiement dans un environnement distribué.

**Points clés à retenir :**

- Une instance de Saga stocke l'état d'un processus long avec un
  `CorrelationId` unique
- La State Machine définit le workflow avec une Fluent API claire et
  maintenable
- Les timeouts sont essentiels pour éviter les blocages dans un système
  distribué
- Pensez toujours à `Unschedule()` les timeouts dans les chemins de succès
- La compensation est votre meilleure amie : chaque action doit avoir son
  action inverse

En tant qu'intelligence artificielle, je n'ai pas accès à votre quota de tokens personnel ou aux limites de votre
abonnement en temps réel. Je vous conseille de vérifier les paramètres de votre compte pour cette information.

Voici la dernière partie de votre module de formation.

## TP : Système de Réservation de Voyage avec Saga

Nous allons mettre en œuvre une Saga par orchestration pour gérer un système de
réservation de voyage (Vol + Hôtel). Le défi est de s'assurer que si l'un des deux échoue, l'autre est annulé, afin
d'éviter qu'un voyageur ne se retrouve avec un vol sans hôtel ou vice-versa.

### Contexte du TP

Imaginez que vous êtes une agence de voyage numérique. Réserver un voyage, c'est comme assembler un puzzle : si une
pièce manque, le puzzle n'a pas de sens.
Nous allons simuler trois entités :

1. **L'Orchestrateur (VoyageSaga)** : Le cerveau qui pilote les opérations.
2. **Le Service Vol** : Responsable de la réservation des sièges.
3. **Le Service Hôtel** : Responsable de la réservation des chambres.

### Objectifs du TP

- Mettre en place une machine à états avec MassTransit.
- Gérer les transitions entre les services via des commandes et des événements.
- Implémenter une transaction de compensation en cas d'échec de l'étape finale.

---

### Étape 1 : Préparation de l'infrastructure et des messages

Avant de coder la logique, nous devons définir notre environnement technique et les contrats (messages) qui permettront
aux services de communiquer.

<procedure title="Configuration de l'environnement">
    <step>Utilisez Docker pour lancer RabbitMQ (le bus de messages) et PostgreSQL (pour la persistance).</step>
    <step>Créez un projet Console .NET nommé <code>TravelAgency.Orchestrator</code>.</step>
    <step>Installez les packages NuGet : <code>MassTransit</code>, <code>MassTransit.RabbitMQ</code>, et <code>MassTransit.EntityFrameworkCore</code>.</step>
</procedure>

**Définition des messages (Contrats) :**

```c#
// Commandes (Instructions)
public interface IReserveFlight { Guid BookingId { get; } string Destination { get; } }
public interface IReserveHotel { Guid BookingId { get; } string HotelName { get; } }
public interface ICancelFlight { Guid BookingId { get; } }

// Événements (Faits accomplis)
public interface IBookingStarted { Guid BookingId { get; } string Destination { get; } }
public interface IFlightReserved { Guid BookingId { get; } }
public interface IHotelReserved { Guid BookingId { get; } }
public interface IHotelFailed { Guid BookingId { get; } string Reason { get; } }
```

---

### Étape 2 : Création de l'instance de Saga et de la State Machine

Nous allons maintenant définir le "cerveau" de notre opération.

<procedure title="Développement de la Saga">
    <step>Créez la classe <code>TravelBookingState</code> pour stocker l'état en base de données.</step>
    <step>Créez la classe <code>TravelBookingStateMachine</code> qui hérite de <code>MassTransitStateMachine</code>.</step>
    <step>Définissez les états : <code>FlightReserved</code>, <code>Completed</code>, <code>Failed</code>.</step>
</procedure>

```mermaid
stateDiagram-v2
    [*] --> Initial
    Initial --> FlightReserved: BookingStarted
    FlightReserved --> Completed: HotelReserved
    FlightReserved --> Failed: HotelFailed
    Failed --> [*]: Compensation(CancelFlight)
    Completed --> [*]
```

---

### Étape 3 : Implémentation de la logique de compensation

C'est l'étape la plus critique. Si le service Hôtel nous informe d'un échec (ex: plus de chambres), l'orchestrateur doit
automatiquement demander au service Vol d'annuler la place réservée à l'étape précédente.

<procedure title="Coder la marche arrière">
    <step>Dans la State Machine, interceptez l'événement <code>HotelFailed</code> lorsqu'on est dans l'état <code>FlightReserved</code>.</step>
    <step>Déclenchez une commande <code>ICancelFlight</code>.</step>
    <step>Transitionnez vers l'état <code>Failed</code>.</step>
</procedure>

---

### Correction du TP {collapsible='true'}

Voici l'implémentation complète de la machine à états de l'orchestrateur.

**1. L'Instance de Saga (Persistance) :**

```c#
public class TravelBookingState : SagaStateMachineInstance
{
    public Guid CorrelationId { get; set; }
    public string CurrentState { get; set; }
    public string Destination { get; set; }
    public DateTime BookingDate { get; set; }
}
```

**2. La State Machine (Logique) :**

```c#
public class TravelBookingStateMachine : 
    MassTransitStateMachine<TravelBookingState>
{
    // Définition des États
    public State FlightReserved { get; private set; }
    public State Completed { get; private set; }
    public State Failed { get; private set; }

    // Définition des Événements
    public Event<IBookingStarted> BookingStarted { get; private set; }
    public Event<IFlightReserved> FlightReservedEvt { get; private set; }
    public Event<IHotelReserved> HotelReservedEvt { get; private set; }
    public Event<IHotelFailed> HotelFailedEvt { get; private set; }

    public TravelBookingStateMachine()
    {
        InstanceState(x => x.CurrentState);

        // Début du voyage
        Initially(
            When(BookingStarted)
                .Then(context => {
                    context.Saga.Destination = context.Message.Destination;
                    context.Saga.BookingDate = DateTime.UtcNow;
                })
                .Publish(context => (IReserveFlight)new { 
                    BookingId = context.Saga.CorrelationId,
                    Destination = context.Saga.Destination 
                })
                .TransitionTo(FlightReserved)
        );

        // Une fois le vol réservé, on tente l'hôtel
        During(FlightReserved,
            When(FlightReservedEvt)
                .Publish(context => (IReserveHotel)new { 
                    BookingId = context.Saga.CorrelationId,
                    HotelName = "Grand Hotel " + context.Saga.Destination
                }),

            // Chemin de SUCCÈS : L'hôtel est réservé
            When(HotelReservedEvt)
                .TransitionTo(Completed),

            // Chemin d'ÉCHEC : L'hôtel échoue, on COMPENSE le vol
            When(HotelFailedEvt)
                .Then(context => Console.WriteLine("Échec Hôtel, annulation du vol..."))
                .Publish(context => (ICancelFlight)new { 
                    BookingId = context.Saga.CorrelationId 
                })
                .TransitionTo(Failed)
        );
    }
}
```

**3. Schéma PostgreSQL généré (Saga Repository) :**

```sql
-- Créé par Entity Framework Core pour MassTransit
CREATE TABLE TravelBookingStates
(
    CorrelationId UUID PRIMARY KEY,
    CurrentState  VARCHAR(64),
    Destination   TEXT,
    BookingDate   TIMESTAMP,
    xmin          UINT32 -- Pour la gestion de la concurrence (Optimistic Concurrency)
);
```

**Explication de la démarche :**

1. **Initialisation** : On reçoit une demande de réservation. On stocke les infos et on envoie une commande au service
   Vol.
2. **Attente** : La saga "s'endort" en base de données PostgreSQL.
3. **Réaction** : Quand le message de succès du vol revient, la saga se réveille et envoie la commande pour l'Hôtel.
4. **Gestion d'erreur** : Si `HotelFailedEvt` arrive, l'orchestrateur sait qu'il est dans l'état `FlightReserved`. Il
   sait donc qu'il doit annuler le vol. Il publie `ICancelFlight` et marque la saga comme `Failed`.

---

### Conseils pour aller plus loin

- **Idempotence** : Assurez-vous que votre service Vol traite la commande `ICancelFlight` de manière à ce qu'elle puisse
  être reçue deux fois sans erreur (en vérifiant si le vol n'est pas déjà annulé).
- **Observabilité** : Utilisez l'interface de RabbitMQ pour visualiser les messages circulant entre vos services durant
  le TP.
- **Multipass** : Déployez chaque service dans une instance Multipass différente pour simuler un environnement réseau
  réel et tester la résilience lors de la coupure d'un nœud.

## Conclusion et Auto-évaluation

Nous arrivons au terme de ce module consacré au pattern Saga. Vous avez maintenant les clés pour résoudre le problème le
plus complexe des microservices : la cohérence des données sans transactions distribuées classiques. Vous avez appris
que la gestion des données n'est pas qu'une question technique, mais une véritable collaboration entre le code et les
processus métier.

### Conclusion du module

Le passage d'une architecture monolithique à une architecture en microservices oblige à repenser la notion de vérité. Là
où nous utilisions autrefois des verrous de base de données (ACID), nous utilisons aujourd'hui des messages et de la
cohérence éventuelle.

Le pattern Saga est votre meilleur allié pour cette transition. Qu'il s'agisse de la chorégraphie pour sa simplicité et
son agilité, ou de l'orchestration pour sa robustesse et sa visibilité, vous disposez désormais d'un arsenal complet.
Rappelez-vous toujours qu'une Saga n'est pas complète tant qu'elle ne gère pas proprement ses échecs via des
transactions de compensation. L'idempotence et la gestion du temps (timeouts) sont les garde-fous qui garantissent que
votre système ne finira jamais dans un état incohérent "fantôme".

### Auto-évaluation

Testez vos connaissances sur la gestion des transactions distribuées.

#### Questions à choix multiple (QCM)

**1. Dans une Saga par chorégraphie, comment un service sait-il qu'il doit agir ?**

- A) Un orchestrateur lui envoie une commande directe.
- B) Il consulte une table de partage dans la base de données.
- C) Il écoute un événement publié par un autre service sur le bus de messages.
- D) Il vérifie périodiquement l'état de l'API voisine.

**2. Quel est l'inconvénient principal du "Spaghetti d'événements" en chorégraphie ?**

- A) Les performances sont moins bonnes qu'en orchestration.
- B) Il est très difficile de visualiser l'état global d'un processus métier.
- C) Le bus de messages risque de saturer plus rapidement.
- D) On ne peut pas utiliser PostgreSQL avec cette approche.

**3. Qu'est-ce qu'une transaction de compensation ?**

- A) Une transaction qui annule physiquement une ligne en base de données (Delete).
- B) Une action métier inverse qui corrige les effets d'une étape précédente en cas d'échec.
- C) Un paiement bonus envoyé au client pour s'excuser d'un bug.
- D) Une procédure de sauvegarde automatique des données.

**4. À quoi sert le `CorrelationId` dans une instance de Saga MassTransit ?**

- A) À définir l'ordre de priorité des messages dans la file.
- B) À chiffrer les données sensibles circulant sur le réseau.
- C) À l'identifier de manière unique une transaction pour lier les messages à la bonne instance en base de données.
- D) À compter le nombre de tentatives de retry avant l'abandon.

**5. Pourquoi l'idempotence est-elle cruciale lors d'une compensation ?**

- A) Pour garantir que l'application utilise moins de mémoire RAM.
- B) Pour éviter qu'un remboursement (par exemple) soit effectué deux fois si le message est reçu en double.
- C) Pour forcer le processeur à exécuter les tâches plus rapidement.
- D) Pour empêcher les utilisateurs non autorisés d'annuler une commande.

#### Questions ouvertes

**1. Comparez brièvement la chorégraphie et l'orchestration. Dans quel cas privilégier l'une par rapport à l'autre ?**

**2. Expliquez pourquoi on ne peut pas utiliser une transaction SQL standard (BEGIN/COMMIT) pour valider une commande
qui implique un service de paiement externe et un service de stock.**

**3. Quel est le rôle d'une machine à états (State Machine) dans une Saga par orchestration avec MassTransit ?**

---

### Correction de l'auto-évaluation {collapsible="true"}

#### Réponses aux QCM

**1. Réponse C** : La chorégraphie repose sur la réaction aux événements. Chaque service est autonome et décide d'agir
en fonction des faits accomplis par ses voisins.

**2. Réponse B** : La visibilité est le point faible de la chorégraphie. Puisque la logique est éparpillée, il n'existe
aucun endroit centralisé pour savoir où en est une commande.

**3. Réponse B** : En microservices, on ne peut pas "effacer" le passé. La compensation est une nouvelle action (comme
un crédit après un débit) qui rétablit l'équilibre métier.

**4. Réponse C** : Le `CorrelationId` est le fil d'Ariane. Il permet à l'orchestrateur de retrouver le "dossier"
spécifique en base de données parmi des milliers de transactions en cours.

**5. Réponse B** : Le réseau n'est pas fiable. Un message peut être délivré deux fois. Sans idempotence, une
compensation pourrait être appliquée plusieurs fois, causant des erreurs financières ou de stock.

#### Réponses aux questions ouvertes

**1. Comparaison Chorégraphie vs Orchestration**
La chorégraphie est décentralisée, fluide et offre un couplage faible, idéale pour des flux courts (2-3 étapes).
L'orchestration est centralisée, offre une visibilité totale et facilite la gestion des erreurs complexes, idéale pour
les processus métier longs ou critiques. Privilégiez l'orchestration dès que le flux devient difficile à dessiner sur un
tableau blanc ou qu'il nécessite des timeouts précis.

**2. Limites de la transaction SQL standard**
Une transaction SQL classique nécessite de maintenir une connexion ouverte et de verrouiller des lignes de données
jusqu'au Commit final. Dans un système distribué, si le service de paiement met 30 secondes à répondre, vous bloqueriez
les ressources de tous les autres services, ce qui paralyserait le système (problème de scalabilité). De plus, une
transaction SQL ne peut pas s'étendre physiquement sur deux bases de données distinctes (PostgreSQL A et PostgreSQL B)
sans protocoles lourds et fragiles comme le 2PC.

**3. Rôle de la State Machine**
La machine à états agit comme le cerveau de l'orchestrateur. Elle définit de manière stricte les transitions
autorisées (on ne peut pas livrer si on n'a pas payé). Elle permet de coder la logique métier de manière déclarative et
lisible. Elle gère également la persistance : elle sauvegarde l'état actuel en base de données et "réveille" la bonne
instance de saga dès qu'un message correspondant arrive.

```c#
// Exemple simplifié de logique de machine à états
During(Submitted,
    When(PaymentConfirmed)
        .TransitionTo(Paid)
        .Publish(new ShipOrderCommand { OrderId = context.Saga.OrderId })
);
```