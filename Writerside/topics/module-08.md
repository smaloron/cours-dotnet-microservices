# Patterns de Fiabilité et Consistance : Garantir la robustesse des échanges

Imaginez que vous envoyiez un chèque par la poste pour payer votre loyer. Vous glissez l'enveloppe dans la boîte aux
lettres, mais le facteur a un accident et le courrier est détruit. De votre côté, l'argent a été "virtuellement" déduit
de votre budget, mais votre propriétaire ne recevra jamais rien. Dans le monde du développement, c'est ce qu'on appelle
une perte de consistance.

Le problème majeur des architectures distribuées est que nous ne pouvons plus compter sur une seule "vérité" absolue
comme dans une application monolithique avec une base de données unique. Lorsqu'un service A doit modifier une donnée en
base ET envoyer un message à un service B via un broker (comme RabbitMQ), que se passe-t-il si la base de données valide
l'écriture mais que le réseau tombe juste avant l'envoi du message ?

C'est le problème du **Dual Write** (la double écriture). Sans mécanismes de fiabilité, votre système finira
inévitablement par avoir des données désynchronisées, provoquant des erreurs métier critiques (commandes payées mais
jamais expédiées, stocks négatifs, etc.).

L'intérêt de ce module est de vous donner les clés pour construire des systèmes dits "industriels". Nous allons
apprendre à passer d'une application qui "marche quand tout va bien" à un système capable de s'auto-guérir et de
garantir que chaque message est traité une fois, et une seule, même en cas de crash serveur ou de coupure réseau.

Au terme de ce module, vous serez capable de :

- Expliquer et résoudre le problème de la double écriture (Dual Write) dans une architecture microservices.
- Configurer et implémenter le pattern **Transactional Outbox** avec Entity Framework Core et MassTransit pour garantir
  le zéro perte de message.
- Concevoir des consommateurs **Idempotents** pour éviter la corruption de données en cas de réception de messages en
  doublon.
- Mettre en place une stratégie de gestion des erreurs robuste utilisant les **Dead Letter Queues** (DLQ) pour isoler
  les messages défectueux.
- Implémenter la traçabilité distribuée via l'utilisation de **Correlation IDs** pour suivre un flux métier à travers
  plusieurs services.

<deflist>
<def title="Dual Write">
Action de tenter de modifier deux systèmes de stockage distincts (ex: une base SQL et un broker de messages) sans garantie de transactionnalité globale.
</def>
<def title="Consistance Éventuelle">
Modèle de consistance où l'on accepte que les données soient temporairement différentes entre les services, avec la garantie qu'elles finiront par être identiques à terme.
</def>
<def title="Résilience">
Capacité d'un système à continuer de fonctionner, éventuellement en mode dégradé, malgré la panne de certains de ses composants.
</def>
</deflist>

## 1. Le Transactional Outbox Pattern

Cette partie est consacrée à la résolution du problème le plus critique des systèmes distribués : la perte de messages
lors d'une écriture simultanée. Nous allons apprendre comment garantir qu'un message soit toujours envoyé, même si le
réseau ou le broker de messages subit une défaillance au moment précis de l'action.

Imaginez que vous passiez une commande dans un restaurant. Le serveur note votre commande sur son carnet (la base de
données). S'il doit ensuite courir en cuisine pour crier la commande (le message), mais qu'il glisse en chemin et perd
connaissance, la cuisine ne saura jamais qu'elle doit préparer votre plat, alors que vous, vous êtes enregistré comme
ayant commandé. Le pattern Outbox est le carnet de commande qui reste sur le comptoir : même si le serveur tombe, un
autre serveur peut lire le carnet et porter l'information en cuisine.

### 1.1 Le concept de la Boîte d'envoi {id="notion-1.1"}

Comment s'assurer qu'une action en base de données et l'envoi d'un message associé soient indissociables ?

Imaginez que vous rédigiez une lettre importante. Au lieu d'essayer de courir après le facteur dans la rue au moment où
vous finissez d'écrire, vous déposez la lettre dans une bannette "Courrier à envoyer" sur votre bureau. Si vous n'avez
plus de timbres ou s'il pleut, la lettre reste dans la bannette. Elle ne bougera que quand toutes les conditions seront
réunies.

En informatique, la "bannette" est une table spécifique dans votre base de données PostgreSQL, nommée souvent `Outbox`.
L'astuce consiste à utiliser une **transaction SQL**. Dans une seule et même transaction, vous insérez votre donnée
métier (ex: une Commande) et vous insérez le message à envoyer dans la table `Outbox`.

<note>
Une transaction SQL est atomique : soit tout est sauvegardé, soit rien ne l'est. Si l'insertion de la commande échoue, le message n'est pas créé. Si le message ne peut pas être créé, la commande est annulée.
</note>

```mermaid
graph TD
    A[Client] -->|Crée Commande| B[Service Commande]
    subgraph "Transaction SQL"
        B -->|1 . Insert| C[(Table Orders)]
        B -->|2 . Insert| D[(Table Outbox)]
    end
    D -->|3 . Lecture| E[Relais Outbox]
    E -->|4 . Publication| F[RabbitMQ]
```

#### Exemple de structure de table Outbox

Voici à quoi ressemble techniquement cette table dans PostgreSQL :

```sql
CREATE TABLE outbox_messages
(
    id           UUID PRIMARY KEY,
    occurred_on  TIMESTAMP    NOT NULL,
    type         VARCHAR(255) NOT NULL,
    payload      JSONB        NOT NULL,
    processed_on TIMESTAMP NULL
);
```

#### Exercice rapide 1.1

Pourquoi est-il risqué d'envoyer le message au broker *avant* de faire le commit en base de données ?

##### **Correction exercice 1.1** {collapsible='true'}

Si vous envoyez le message en premier et que le commit de la base de données échoue juste après (par exemple à cause
d'une contrainte d'unicité violée), le reste du système va traiter un message pour une donnée qui n'existe pas
officiellement. C'est une corruption de l'état global du système.

### 1.2 Le Relay : le facteur du système {id="notion-1.2"}

Une fois le message stocké en base, comment arrive-t-il jusqu'à RabbitMQ ?

C'est ici qu'intervient le "Relay" (ou Forwarder). Imaginez un employé dont le seul travail est de passer devant la
bannette "Courrier à envoyer" toutes les 5 minutes. S'il trouve une lettre, il la prend et l'apporte à la poste. Une
fois postée, il revient et coche la lettre comme "Envoyée" dans son registre.

Il existe deux manières principales pour le Relay de surveiller la table :

1. **Le Polling :** Le Relay interroge la table `Outbox` à intervalles réguliers (ex: toutes les secondes) pour trouver
   les messages non traités.
2. **Le Change Data Capture (CDC) :** Le Relay écoute directement les logs de la base de données (comme le WAL de
   Postgres) pour être averti instantanément d'une nouvelle insertion.

<tip>
Le Polling est plus simple à mettre en œuvre au début, tandis que le CDC est plus performant pour les très gros volumes de messages.
</tip>

#### Exercice rapide 1.2

Si le Relay récupère un message, l'envoie à RabbitMQ, mais crash juste avant de marquer le message comme "traité" dans
la table, que va-t-il se passer au redémarrage ?

##### **Correction exercice 1.2** {collapsible='true'}

Au redémarrage, le Relay verra que le message n'est toujours pas marqué comme "traité". Il va donc le renvoyer une
seconde fois. C'est pour cela qu'il est crucial que le service qui reçoit le message soit capable de gérer les
doublons (nous verrons cela dans la Partie 2 sur l'Idempotence).

### 1.3 Implémentation avec MassTransit et EF Core {id="notion-1.3"}

Comment mettre cela en place concrètement en C# sans tout réinventer ?

MassTransit propose une intégration native avec Entity Framework Core (EF Core) pour gérer l'Outbox. Il s'occupe de
créer les tables nécessaires et de gérer le processus de relay en arrière-plan.

<procedure>
<step>

Ajouter le package NuGet `MassTransit.EntityFrameworkCore`.

</step>
<step>

Configurer le DbContext pour inclure les entités de MassTransit.

</step>
<step>

Activer l'Outbox dans la configuration de MassTransit.

</step>
</procedure>

Voici comment configurer votre `DbContext` :

```c#
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) 
        : base(options) { }

    // Vos tables métier
    public DbSet<Order> Orders { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Cette méthode ajoute les tables Outbox et Inbox 
        // nécessaires à MassTransit
        modelBuilder.AddTransactionalOutboxEntities();
    }
}
```

Et la configuration du service :

```c#
builder.Services.AddMassTransit(x =>
{
    x.AddEntityFrameworkOutbox<AppDbContext>(o =>
    {
        // Utilise Postgres pour stocker les messages
        o.UsePostgres();
        // Envoie les messages automatiquement 
        // après le SaveChanges de EF Core
        o.UseBusOutbox();
    });

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.ConfigureEndpoints(context);
    });
});
```

#### Utilisation dans un service

```c#
public class OrderService
{
    private readonly AppDbContext _context;
    private readonly IPublishEndpoint _publishEndpoint;

    public OrderService(AppDbContext context, 
                        IPublishEndpoint publishEndpoint)
    {
        _context = context;
        _publishEndpoint = publishEndpoint;
    }

    public async Task CreateOrder(Order order)
    {
        // On ajoute la commande en base
        _context.Orders.Add(order);

        // On "publie" le message. Grâce à l'Outbox, 
        // MassTransit ne l'envoie pas à RabbitMQ tout de suite,
        // il le prépare dans la table Outbox du DbContext.
        await _publishEndpoint.Publish(new OrderCreated(order.Id));

        // Le SaveChanges valide la transaction SQL.
        // Si ça réussit, le message est en base.
        // MassTransit l'enverra ensuite à RabbitMQ.
        await _context.SaveChangesAsync();
    }
}
```

#### Exercice rapide 1.3

Dans le code ci-dessus, que se passe-t-il si `_context.SaveChangesAsync()` échoue (par exemple, problème de connexion à
Postgres) ?

##### **Correction exercice 1.3** {collapsible='true'}

Si `SaveChangesAsync` échoue, rien n'est écrit dans la base de données. Ni la commande, ni le message Outbox ne sont
sauvegardés. Le message ne sera jamais envoyé à RabbitMQ. Le système reste cohérent : pas de commande = pas de
notification de commande.

---

### Exercice de synthèse : La livraison garantie {id="exercice-1-synthese"}

Vous devez implémenter un système de création d'utilisateurs. Lorsqu'un utilisateur est créé, un message `UserCreated`
doit être envoyé pour que le service de mail puisse lui envoyer un message de bienvenue. Vous devez garantir que si la
base de données tombe, aucun mail n'est envoyé, et si le broker de message tombe, le mail finit par être envoyé quand il
revient en ligne.

**Consignes :**

1. Définissez l'entité `User`.
2. Configurez le `DbContext` avec l'outbox MassTransit.
3. Créez une méthode de création d'utilisateur utilisant la transaction.

#### **Correction exercice de synthèse** {collapsible='true'}

```c#
// 1. Entité métier
public class User 
{
    public Guid Id { get; set; }
    public string Email { get; set; }
}

// 2. DbContext configuré
public class UserDbContext : DbContext
{
    public DbSet<User> Users { get; set; }
    
    public UserDbContext(DbContextOptions<UserDbContext> options) 
        : base(options) { }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.AddTransactionalOutboxEntities();
    }
}

// 3. Logique de création
public class UserService
{
    private readonly UserDbContext _db;
    private readonly IPublishEndpoint _bus;

    public UserService(UserDbContext db, IPublishEndpoint bus)
    {
        _db = db;
        _bus = bus;
    }

    public async Task RegisterUser(string email)
    {
        var user = new User { Id = Guid.NewGuid(), Email = email };
        
        _db.Users.Add(user);
        
        // Prépare le message dans l'Outbox
        await _bus.Publish(new UserCreated { UserId = user.Id });

        // Valide tout atomiquement
        await _db.SaveChangesAsync();
    }
}
```

### Conclusion de la partie 1

Le Transactional Outbox Pattern est votre assurance vie contre la perte de données. En couplant l'écriture métier et l'
écriture du message dans une seule transaction SQL, vous éliminez l'incertitude liée au réseau. Cependant, comme nous
l'avons vu, ce mécanisme peut entraîner l'envoi de messages en double si le Relay redémarre après un crash. C'est ce que
nous allons apprendre à gérer dans la prochaine partie : l'Idempotence.

## 2. L'Idempotence : Gérer les doublons avec élégance

Dans la partie précédente, nous avons vu comment garantir qu'un message ne soit jamais perdu. Mais cette sécurité a un
prix : il arrive parfois qu'un message soit envoyé deux fois. Dans cette partie, nous allons apprendre à rendre nos
services "intelligents" pour qu'ils ne traitent pas deux fois la même information.

Imaginez que vous appuyiez sur le bouton d'appel de l'ascenseur. Que vous appuyiez une fois, dix fois ou que vous
restiez appuyé, l'ascenseur viendra une seule fois à votre étage. C'est cela, l'idempotence : la capacité d'une
opération à produire le même résultat, quel que soit le nombre de fois où elle est exécutée.

### 2.1 Pourquoi les doublons arrivent-ils ? {id="notion-2.1"}

Pourquoi un système informatique, censé être logique, nous enverrait-il deux fois la même commande ?

Imaginez un livreur qui vous apporte un colis. Il vous le donne, mais au moment où vous allez lui dire "Merci" (ce qui
confirme la réception), une rafale de vent ferme la porte et il n'entend rien. Dans le doute, le livreur revient 5
minutes plus tard et sonne à nouveau avec le même colis.

Dans RabbitMQ, c'est le mécanisme de **l'Accusé de Réception** (ACK pour Acknowledgment).

<deflist>
<def title="ACK (Acknowledgment)">
Signal envoyé par le consommateur au broker pour dire : "J'ai bien reçu et traité le message, tu peux le supprimer de la file".
</def>
</deflist>

Si votre service traite le message (ex: il débite un compte bancaire) mais qu'il crash juste avant d'envoyer l'ACK,
RabbitMQ va considérer que le message n'a pas été livré et va le renvoyer dès que le service redémarre.

```mermaid
sequenceDiagram
    participant B as Broker (RabbitMQ)
    participant C as Consommateur
    participant DB as Base de données
    B ->> C: Livraison Message#123
    C ->> DB: Mise à jour solde (+50€)
    Note right of C: CRASH avant l'envoi de l'ACK
    Note over B, C: Redémarrage du service
    B ->> C: Ré-envoi Message#123 (car pas d'ACK)
    C ->> DB: Mise à jour solde (+50€) à nouveau !
    Note right of DB: Erreur : 100€ ajoutés au lieu de 50€
```

#### Exercice rapide 2.1

Citez une opération de la vie quotidienne qui n'est **pas** idempotente.

##### **Correction exercice 2.1** {collapsible='true'}

Ajouter un sucre dans son café n'est pas idempotent. Si vous répétez l'opération trois fois, votre café sera trois fois
plus sucré. À l'inverse, allumer une lumière déjà allumée est une opération idempotente : l'état final est le même.

### 2.2 Stratégies d'Idempotence {id="notion-2.2"}

Comment transformer une opération "sucre dans le café" en opération "ascenseur" ?

Il existe deux approches principales pour gérer ce problème :

1. **L'Idempotence Naturelle (Sémantique) :** On conçoit l'opération pour qu'elle soit basée sur un état final plutôt
   que sur une addition.
    * *Non-idempotent :* `IncrementerSolde(50)`
    * *Idempotent :* `PasserStatutA(Payé)`
2. **L'Idempotence Technique (Inbox Pattern) :** On garde une trace de ce que l'on a déjà fait. C'est comme un videur de
   boîte de nuit qui coche les noms sur une liste : si vous essayez de rentrer une deuxième fois avec la même identité,
   il vous bloque.

En informatique, chaque message possède un `MessageId` unique. L'idée est de stocker cet ID dans une table `Inbox` une
fois le traitement terminé. Avant de traiter un nouveau message, on vérifie s'il est déjà dans la table.

#### Exercice rapide 2.2

Si vous recevez deux fois le message "Changer l'adresse de l'utilisateur par : 10 rue de la Paix", est-ce grave si vous
ne gérez pas l'idempotence technique ?

##### **Correction exercice 2.2** {collapsible='true'}

Non, car c'est une opération naturellement idempotente. Écrire deux fois la même adresse au même endroit ne change pas
le résultat final. Cependant, cela consomme des ressources (CPU, écriture disque) inutilement.

### 2.3 Mise en pratique : L'Inbox Pattern {id="notion-2.3"}

Comment implémenter techniquement ce fameux "videur" à l'entrée de notre service ?

MassTransit propose un mécanisme automatique appelé `Inbox`. Il utilise la même base de données que votre logique métier
pour garantir que la vérification du doublon et le traitement de la donnée se font dans la même transaction.

<procedure>
<step>

Le consommateur reçoit le message.

</step>
<step>

Une transaction SQL s'ouvre.

</step>
<step>

Le système vérifie si le `MessageId` existe déjà dans la table `ReceivedMessages` (la table Inbox).

</step>
<step>

Si oui, on ignore le message et on envoie l'ACK. Si non, on traite le message, on insère l'ID, et on commit.

</step>
</procedure>

Voici comment configurer le consommateur pour utiliser l'Inbox :

```c#
builder.Services.AddMassTransit(x =>
{
    x.AddConsumer<OrderProcessedConsumer>(typeof(OrderProcessedConsumerDefinition));

    x.AddEntityFrameworkOutbox<AppDbContext>(o =>
    {
        o.UsePostgres();
        // Active l'Inbox pour stocker les IDs des messages reçus
        o.UseBusOutbox();
    });

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.ConfigureEndpoints(context);
    });
});
```

Et voici comment coder un consommateur qui vérifie manuellement (si vous n'utilisez pas l'automatisme de MassTransit) :

```c#
public class PaymentConsumer : IConsumer<ProcessPayment>
{
    private readonly AppDbContext _db;

    public PaymentConsumer(AppDbContext db) => _db = db;

    public async Task Consume(ConsumeContext<ProcessPayment> context)
    {
        // On vérifie si ce MessageId a déjà été traité
        var alreadyProcessed = await _db.ProcessedMessages
            .AnyAsync(m => m.MessageId == context.MessageId);

        if (alreadyProcessed)
        {
            // On s'arrête là, le message est un doublon
            return; 
        }

        // --- Logique métier ---
        // Effectuer le paiement...

        // On enregistre que c'est fait
        _db.ProcessedMessages.Add(new ProcessedMessage 
        { 
            MessageId = context.MessageId.Value,
            ProcessedAt = DateTime.UtcNow 
        });

        await _db.SaveChangesAsync();
    }
}
```

#### Exercice rapide 2.3

Pourquoi est-il vital que la vérification dans la table Inbox et le traitement métier (ex: débiter le compte) soient
dans la même transaction `SaveChangesAsync()` ?

##### **Correction exercice 2.3** {collapsible='true'}

Si vous faites deux transactions séparées, vous risquez de valider le paiement mais de crasher avant d'enregistrer l'ID
dans l'Inbox. Au redémarrage, vous ne saurez pas que le paiement a été fait et vous le ferez une deuxième fois.
L'atomicité garantit "Tout ou rien".

---

### Exercice de synthèse : Le système de parrainage robuste {id="exercice-2-synthese"}

Vous développez un service de parrainage. Lorsqu'un utilisateur est parrainé, le parrain reçoit 10 points. Vous recevez
un message `RewardReferrer` contenant l'ID du parrain.

**Problème :** Si le message arrive en double à cause d'un problème réseau, le parrain ne doit pas recevoir 20 points !

**Consignes :**

1. Proposez une solution utilisant l'idempotence naturelle.
2. Proposez une solution utilisant l'idempotence technique (Inbox).

#### **Correction exercice de synthèse** {collapsible='true' id="correction-exercice-de-synth-se_1"}

**Solution 1 : Idempotence Naturelle**
On ne peut pas vraiment ici, car une récompense est cumulative par nature. Cependant, on pourrait inclure un
`ReferralId` unique dans le message. Au lieu de `AjouterPoints(10)`, on fait `EnregistrerRecompense(ReferralId, 10)`.
Si on essaie d'insérer le même `ReferralId` en base, une contrainte d'unicité (UNIQUE KEY) bloquera la transaction.

**Solution 2 : Idempotence Technique (Inbox)**

```c#
public class RewardConsumer : IConsumer<RewardReferrer>
{
    private readonly MyDbContext _context;

    public RewardConsumer(MyDbContext context) => _context = context;

    public async Task Consume(ConsumeContext<RewardReferrer> context)
    {
        // MassTransit gère l'Inbox automatiquement si configuré, 
        // mais voici la logique explicite :
        using var transaction = await _context.Database.BeginTransactionAsync();
        
        try {
            // 1. Vérifier si le message ID est déjà connu
            if (await _context.Inbox.AnyAsync(x => x.MessageId == context.MessageId))
                return;

            // 2. Logique métier
            var user = await _context.Users.FindAsync(context.Message.ReferrerId);
            user.Points += 10;

            // 3. Marquer comme traité
            _context.Inbox.Add(new InboxMessage { MessageId = context.MessageId.Value });
            
            await _context.SaveChangesAsync();
            await transaction.CommitAsync();
        }
        catch {
            await transaction.RollbackAsync();
            throw; // Permet à MassTransit de retenter plus tard
        }
    }
}
```

### Conclusion de la partie 2

L'idempotence est le complément indispensable du Transactional Outbox. Alors que l'Outbox garantit que le message est
envoyé **au moins une fois** (At-least-once), l'idempotence garantit que le message est traité comme s'il n'était arrivé
**qu'une seule fois**. Votre système est maintenant protégé contre les pertes et contre les doublons.

Mais que se passe-t-il si un message est correct, arrive une seule fois, mais que votre code contient un bug qui
l'empêche d'être traité ? C'est ce que nous verrons dans la Partie 3 avec les Dead Letter Queues.

## 3. Dead Letter Queues (DLQ) et Gestion des Erreurs Fatales

Dans les parties précédentes, nous avons sécurisé le transport et la réception des messages. Mais que se passe-t-il si
le message est parfaitement arrivé, qu'il n'est pas un doublon, mais que son contenu provoque une erreur systématique
dans votre code ? Dans cette partie, nous allons apprendre à isoler les messages "toxiques" pour éviter qu'ils ne
bloquent l'ensemble de votre usine logicielle.

Imaginez une chaîne de tri de courrier automatisée. Une enveloppe arrive, mais l'adresse est écrite avec une encre qui
fait planter le scanner optique. Si la machine essaie de lire l'enveloppe en boucle, toute la file d'attente s'arrête
derrière elle. Pour éviter cela, la machine doit éjecter cette enveloppe spécifique dans un bac séparé : le bac des
rebuts. C'est exactement le rôle d'une Dead Letter Queue (File de Lettres Mortes).

### 3.1 Typologie des erreurs : Transitoires vs Fatales {id="notion-3.1"}

Toutes les erreurs ne se valent pas. Saviez-vous que la plupart des problèmes informatiques se résolvent en attendant
simplement quelques secondes ?

Imaginez que vous essayiez d'appeler un ami. Si ça sonne occupé, vous réessayez deux minutes plus tard (erreur
transitoire). Si on vous dit "le numéro n'est pas attribué", appeler cent fois ne changera rien (erreur fatale).

Dans un système distribué, on distingue :

1. **Les Erreurs Transitoires :** Une micro-coupure réseau, un timeout de base de données ou un service momentanément
   surchargé.
    * *Solution :* Le **Retry** (on réessaie automatiquement).
2. **Les Erreurs Fatales (ou Poison Messages) :** Un bug dans votre code (NullReferenceException), une donnée qui ne
   respecte pas une règle métier ou un format de message invalide.
    * *Solution :* La **DLQ** (on met de côté pour analyse humaine).

#### Exercice rapide 3.1

Une `DivideByZeroException` survenue pendant le calcul d'une facture est-elle une erreur transitoire ou fatale ?

##### **Correction exercice 3.1** {collapsible='true'}

C'est une erreur fatale. Le calcul échouera à chaque tentative car les données d'entrée (le diviseur à zéro) ne
changeront pas d'elles-mêmes. Réessayer ne sert à rien, il faut corriger la donnée ou le code.

### 3.2 Le circuit de mise au rebut {id="notion-3.2"}

Comment un message finit-il par être "mis au rebut" dans MassTransit ?

Imaginez un employé qui essaie de monter un meuble. Il essaie une fois, ça rate. Il relit la notice, essaie une deuxième
fois, ça rate encore. Après trois tentatives infructueuses, il pose les pièces dans le carton "À vérifier plus tard" et
passe au meuble suivant pour ne pas perdre sa journée.

MassTransit gère ce cycle de vie automatiquement :

<procedure>
<step>

Le consommateur lève une exception.

</step>
<step>

MassTransit applique la politique de **Retry** (ex: 3 tentatives espacées de 5 secondes).

</step>
<step>

Si toutes les tentatives échouent, le message est déplacé vers une file nommée `nom_de_la_file_error`.

</step>
<step>

Le message original est conservé, enrichi de headers (en-têtes) contenant les détails de l'erreur.

</step>
</procedure>

```mermaid
graph TD
    A[Queue Principale] --> B{Consommateur}
    B -->|Échec| C[Retry Policy]
    C -->|Nouvel essai| B
    C -->|Nb max atteint| D[Dead Letter Queue _error]
    D --> E[Analyse / Correction]
```

Voici comment configurer une politique de Retry simple :

```c#
builder.Services.AddMassTransit(x =>
{
    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.ReceiveEndpoint("order-service", e =>
        {
            // Configure le retry
            e.UseMessageRetry(r => r.Interval(3, TimeSpan.FromSeconds(5)));
            
            e.ConfigureConsumer<OrderConsumer>(context);
        });
    });
});
```

#### Exercice rapide 3.2

Si j'ai 1000 messages dans ma file d'attente et que le premier est un "poison message" (erreur fatale) sans politique de
DLQ, que se passe-t-il pour les 999 suivants ?

##### **Correction exercice 3.2** {collapsible='true'}

Sans DLQ, le message reste en tête de file et est redélivré sans cesse (ou reste bloqué). Les 999 messages suivants
attendent indéfiniment, créant un goulot d'étranglement majeur. C'est ce qu'on appelle le "Head-of-line blocking".

### 3.3 Exploitation des DLQ : Analyser et Rejouer {id="notion-3.3"}

Que faire une fois que des messages sont arrivés dans la file `_error` ?

Une Dead Letter Queue n'est pas une poubelle, c'est une salle d'attente pour patients compliqués. La pire erreur serait
d'ignorer ces fichiers. Il faut surveiller leur taille. Si elle augmente, c'est le signe d'un bug en production ou d'une
corruption de données massive.

Pour traiter ces messages, on procède ainsi :

1. **Observation :** On utilise l'interface de RabbitMQ pour lire les en-têtes (headers) du message. Ils contiennent le
   `MT-Fault-StackTrace` (l'erreur exacte).
2. **Correction :** On corrige le bug dans le code du service.
3. **Réinjection (Move) :** On déplace les messages de la file `_error` vers la file principale pour qu'ils soient
   retraités avec le nouveau code.

<note>
MassTransit ajoute des informations cruciales dans les headers du message envoyé en DLQ : l'exception rencontrée, le service qui a échoué et l'heure précise du crash.
</note>

#### Exercice rapide 3.3

Pourquoi est-il dangereux de configurer un retry "infini" (Retry.Forever) ?

##### **Correction exercice 3.3** {collapsible='true'}

Si l'erreur est fatale, votre service va boucler à l'infini en consommant 100% du CPU, va saturer vos logs, et ne
traitera jamais les messages sains qui attendent derrière.

---

### Exercice de synthèse : Le générateur de PDF capricieux {id="exercice-3-synthese"}

Vous gérez un service qui génère des factures en PDF à partir de données JSON. Parfois, le service de génération de PDF
externe est indisponible (erreur transitoire). Parfois, le JSON contient des caractères invalides qui font planter votre
librairie C# (erreur fatale).

**Objectifs :**

1. Configurer une politique de retry robuste.
2. Expliquer comment vous traiterez un message qui finit en `pdf-service_error`.

#### **Correction exercice de synthèse** {collapsible='true' id="correction-exercice-de-synth-se_2"}

**1. Configuration du code :**

```c#
cfg.ReceiveEndpoint("pdf-service", e =>
{
    // On réessaie 5 fois avec un délai croissant 
    // (Incremental Retry) pour laisser le temps
    // au service externe de revenir en ligne.
    e.UseMessageRetry(r => r.Incremental(5, 
        TimeSpan.FromSeconds(2), 
        TimeSpan.FromSeconds(2)));

    e.ConfigureConsumer<PdfGeneratorConsumer>(context);
});
```

**2. Analyse et résolution :**

- Si le message est dans `pdf-service_error`, je consulte l'interface de RabbitMQ.
- Je lis l'en-tête `MT-Fault-ExceptionType`.
- Si c'est une `HttpRequestException`, c'est que le service PDF était injoignable trop longtemps. Je peux simplement "
  rejouer" le message.
- Si c'est une `JsonSerializationException`, je dois corriger le code qui génère le JSON dans le service amont avant de
  rejouer le message.

### Conclusion de la partie 3

La gestion des erreurs est ce qui sépare les développeurs juniors des seniors. En utilisant les Dead Letter Queues, vous
garantissez que votre système ne s'arrêtera jamais de fonctionner à cause d'une seule donnée malformée. Vous avez
maintenant un système qui ne perd rien (Outbox), qui ne fait pas de doublons (Idempotence) et qui isole ses propres
erreurs (DLQ). Il ne nous reste plus qu'à apprendre à suivre le fil d'Ariane à travers tous ces échanges : la
Corrélation.

## 4. Corrélation et Traçabilité : Suivre le fil d'Ariane

Dans les parties précédentes, nous avons rendu notre système extrêmement robuste. Cependant, une question subsiste :
quand quelque chose ne va pas dans un flux qui traverse cinq services différents, comment savoir quel service a fait
quoi, et à cause de quel message original ? Cette partie traite de l'observabilité, la capacité à comprendre l'état
interne d'un système à partir des données qu'il produit.

Imaginez que vous commandiez un meuble sur internet. Vous recevez un numéro de suivi. Ce numéro est le même pour le
vendeur, le transporteur, l'entrepôt logistique et vous-même. Si le colis est perdu, ce numéro unique permet de demander
à chaque intervenant : "Qu'avez-vous fait du colis n°XYZ ?". Sans ce numéro, vous devriez appeler chaque personne en
décrivant la couleur du carton, ce qui serait inefficace et source d'erreurs.

### 4.1 Propagation du Contexte et CorrelationId {id="notion-4.1"}

Comment lier entre eux des événements qui se produisent dans des serveurs différents à des heures différentes ?

Imaginez un patient qui entre à l'hôpital. On lui pose un bracelet avec un identifiant unique. Qu'il aille en
radiologie, en analyse de sang ou en consultation, cet identifiant est reporté sur chaque document. Les médecins peuvent
ainsi reconstruire tout le parcours du patient sans confusion.

En architecture microservices, cet identifiant s'appelle le **CorrelationId** (Identifiant de Corrélation). C'est un
GUID (Global Unique Identifier) qui est généré dès que l'action commence (souvent au niveau de l'API Gateway ou du
premier service) et qui est transmis dans les en-têtes (headers) de chaque message envoyé vers le broker.

```mermaid
sequenceDiagram
    participant API as API Gateway
    participant S1 as Service Commande
    participant S2 as Service Stock
    participant B as Broker (RabbitMQ)
    Note over API: Génère CorrelationId: A-123
    API ->> S1: Créer Commande (Id: A-123)
    S1 ->> B: Publie OrderCreated (Header: CorrelationId=A-123)
    B ->> S2: Délivre message (Header: CorrelationId=A-123)
    Note over S2: Log: "Traitement stock pour A-123"
```

MassTransit gère cela de manière quasi transparente. Si vous publiez un message depuis un contexte de consommation (un
`ConsumeContext`), MassTransit récupère automatiquement le `CorrelationId` du message entrant pour l'injecter dans le
message sortant.

<note>

Si vos messages implémentent l'interface `CorrelatedBy<Guid>`, MassTransit utilisera automatiquement la propriété `CorrelationId` comme identifiant principal.

</note>

#### Exercice rapide 4.1

Si le Service A envoie un message au Service B, et que le Service B envoie un message au Service C, quel service est
responsable de créer le `CorrelationId` original ?

##### **Correction exercice 4.1** {collapsible='true'}

C'est le service qui initie l'action métier (souvent le point d'entrée du système, comme une API Web ou un déclencheur
planifié). Une fois créé, cet ID est simplement "propagé" par les services suivants.

### 4.2 Logging structuré et Traçabilité distribuée {id="notion-4.2"}

Comment exploiter ces identifiants pour débugger efficacement ?

Imaginez que vous soyez détective. Vous avez des milliers de témoignages (les logs) écrits sur des morceaux de papier en
vrac. Si chaque témoignage commence par "Affaire n°56", il vous suffit de filtrer tous les papiers portant ce numéro
pour reconstituer le crime.

Le **Logging Structuré** consiste à ne pas envoyer de simples chaînes de caractères dans vos fichiers de logs, mais des
objets (souvent au format JSON). Cela permet à des outils comme Seq, ELK (Elasticsearch, Logstash, Kibana) ou
OpenTelemetry de filtrer instantanément les logs par `CorrelationId`.

<procedure>
<step>

Utiliser une bibliothèque de log structuré comme **Serilog**.

</step>
<step>

Configurer Serilog pour extraire le `CorrelationId` du contexte de MassTransit.

</step>
<step>

Utiliser un outil de visualisation centralisé pour agréger les logs de tous vos conteneurs Docker.

</step>
</procedure>

Voici comment on configure souvent Serilog en C# pour inclure ces données :

```c#
Log.Logger = new LoggerConfiguration()
    .Enrich.FromLogContext() // Permet d'ajouter des propriétés dynamiques
    .WriteTo.Console(outputTemplate: 
        "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj} {Properties:j}{NewLine}{Exception}")
    .CreateLogger();
```

Dans votre consommateur, MassTransit ajoute automatiquement des propriétés au log context :

```c#
public async Task Consume(ConsumeContext<CheckStock> context)
{
    // Grâce à l'enrichissement, le log contiendra 
    // automatiquement le MessageId et le CorrelationId 
    // fournis par le contexte MassTransit.
    _logger.LogInformation("Vérification du stock pour le produit {ProductId}", 
        context.Message.ProductId);
    
    // ...
}
```

#### Exercice rapide 4.2

Quel est l'avantage de chercher un `CorrelationId` dans un outil de log centralisé plutôt que d'ouvrir les fichiers
texte de chaque microservice un par un ?

##### **Correction exercice 4.2** {collapsible='true'}

La centralisation permet de voir les événements dans l'ordre chronologique réel à travers tout le système. On peut voir
que l'API a répondu en 50ms, mais que le traitement asynchrone en arrière-plan a échoué 2 secondes plus tard dans le
service de livraison, le tout sur un seul écran.

---

### Exercice de synthèse : Enquête sur une commande disparue {id="exercice-4-synthese"}

Un client se plaint : sa commande n°987 n'a jamais été expédiée, mais il a été débité. Vous avez trois services :
`OrderApi`, `PaymentService` et `ShippingService`.

**Consignes :**

1. Expliquez la démarche pour trouver l'origine du problème.
2. Écrivez un exemple de log structuré (format JSON) que l'on pourrait trouver dans le `PaymentService` pour cette
   commande.

#### **Correction exercice de synthèse** {collapsible='true' id="correction-exercice-de-synth-se_3"}

**1. Démarche de résolution :**

- Je cherche dans les logs de `OrderApi` la requête correspondant à la commande 987.
- Je récupère le `CorrelationId` associé à cette requête (ex: `b45a-88...`).
- Je filtre tous les logs de tous les services avec ce `CorrelationId`.
- Je regarde la chronologie :
    - Si je vois "Paiement validé" mais aucun log de `ShippingService`, le message a peut-être été perdu ou n'a jamais
      été envoyé.
    - Si je vois une erreur dans `ShippingService` avec ce `CorrelationId`, j'ai trouvé le coupable et la raison exacte
      du crash.

**2. Exemple de log JSON :**

```json
{
  "Timestamp": "2023-10-27T10:15:00.123Z",
  "Level": "Information",
  "MessageTemplate": "Paiement effectué pour la commande {OrderId}",
  "Properties": {
    "OrderId": "987",
    "CorrelationId": "b45a-88e2-4c11-9a22-334455667788",
    "Amount": 45.99,
    "Service": "PaymentService",
    "Environment": "Production"
  }
}
```

### Conclusion de la partie 4

La corrélation transforme un tas de logs illisibles en une suite logique d'événements métier. C'est l'outil ultime de
diagnostic. En combinant le `CorrelationId` avec les mécanismes de fiabilité (Outbox, Inbox, DLQ), vous avez maintenant
une architecture de messagerie complète, robuste et totalement transparente. Vous ne travaillez plus dans le noir, vous
pilotez un système industriel.

## TP : Construction d'un système de commande "Indestructible"

Ce TP va vous permettre de mettre en pratique l'ensemble des patterns de fiabilité étudiés dans ce
module. Nous allons construire un service de commande de pizzas qui doit garantir qu'aucune commande n'est perdue,
qu'aucun client n'est débité deux fois, et que les erreurs de préparation sont isolées pour analyse.

Dans ce scénario, vous jouez le rôle du développeur principal chez "UltraPizza". Votre mission est de rendre le système
de communication entre le service de Commande et le service de Cuisine totalement robuste.

### Objectifs du TP

- Mettre en place le Transactional Outbox avec EF Core et PostgreSQL.
- Simuler une panne du broker (RabbitMQ) et vérifier la résilience.
- Implémenter l'Inbox Pattern pour garantir l'idempotence.
- Configurer et exploiter une Dead Letter Queue pour les commandes invalides.

---

### Étape 1 : Infrastructure et Configuration de l'Outbox

Dans cette première étape, nous allons préparer l'environnement et configurer le service de Commande pour qu'il ne
puisse pas enregistrer une commande sans également prévoir l'envoi du message associé.

<procedure>
<step>

Démarrez une instance PostgreSQL et RabbitMQ via Docker Compose ou Multipass.

</step>
<step>

Créez un projet Web API C# nommé `Pizza.Ordering.Api`.

</step>
<step>

Configurez le `PizzaDbContext` pour intégrer les tables Outbox de MassTransit.

</step>
</procedure>

**Consigne :** Le service doit sauvegarder une entité `PizzaOrder` et publier un événement `OrderSubmitted`.

#### Correction Étape 1 {collapsible='true'}

**Fichier de configuration Docker (docker-compose.yml) :**

```yaml
services:
  postgres:
    image: postgres:latest
    environment:
      POSTGRES_DB: pizza_db
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"
      - "15672:15672"
```

**Configuration du DbContext :**

```c#
public class PizzaDbContext : DbContext
{
    public PizzaDbContext(DbContextOptions<PizzaDbContext> options) 
        : base(options) { }

    public DbSet<PizzaOrder> Orders { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        // Ajout des tables Outbox/Inbox de MassTransit
        modelBuilder.AddTransactionalOutboxEntities();
    }
}
```

**Configuration de MassTransit (Program.cs) :**

```c#
builder.Services.AddMassTransit(x =>
{
    x.AddEntityFrameworkOutbox<PizzaDbContext>(o =>
    {
        o.UsePostgres();
        o.UseBusOutbox();
    });

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("localhost");
    });
});
```

---

### Étape 2 : Simulation de panne et Résilience

L'objectif ici est de prouver que votre système est résilient. Vous allez "couper" la connexion à RabbitMQ et vérifier
que vous pouvez toujours prendre des commandes.

<procedure>
<step>

Lancez votre application.

</step>
<step>

Arrêtez le conteneur RabbitMQ (`docker stop`).

</step>
<step>

Envoyez une requête POST pour créer une commande.

</step>
<step>

Vérifiez dans la base de données PostgreSQL si la commande ET le message Outbox sont présents.

</step>
<step>

Relancez RabbitMQ et observez les logs de l'application.

</step>
</procedure>

#### Correction Étape 2 {collapsible='true'}

**Diagramme de séquence de la panne :**

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Pizza API
    participant DB as Postgres (Outbox)
    participant RMQ as RabbitMQ (OFFLINE)
    C ->> API: POST /orders
    API ->> DB: Transaction: Save Order + Save OutboxMsg
    DB -->> API: Success (Commit)
    API -->> C: 202 Accepted
    Note over API: Le Relay tente d'envoyer...
    API -x RMQ: Échec de connexion
    Note over RMQ: Redémarrage de RabbitMQ
    API ->> RMQ: Connexion rétablie
    API ->> DB: Lit OutboxMsg non traité
    API ->> RMQ: Publie OrderSubmitted
    API ->> DB: Marque OutboxMsg comme Traité
```

**Requête SQL pour vérifier l'Outbox :**

```sql
-- Voir les messages en attente d'envoi
SELECT *
FROM "OutboxMessage"
WHERE "ConsumedId" IS NULL;
```

---

### Étape 3 : Consommation Idempotente (Service Cuisine)

Nous allons maintenant créer le service `Pizza.Kitchen.Worker`. Ce service reçoit les commandes. Il doit être capable de
gérer les doublons de messages pour ne pas préparer deux fois la même pizza.

**Consigne :**

1. Utilisez l'Inbox Pattern de MassTransit.
2. Simulez une exception aléatoire juste après le traitement pour forcer RabbitMQ à renvoyer le message.

#### Correction Étape 3 {collapsible='true'}

**Le Consommateur Idempotent :**

```c#
public class PreparePizzaConsumer : IConsumer<OrderSubmitted>
{
    private readonly ILogger<PreparePizzaConsumer> _logger;

    public PreparePizzaConsumer(ILogger<PreparePizzaConsumer> logger)
    {
        _logger = logger;
    }

    public async Task Consume(ConsumeContext<OrderSubmitted> context)
    {
        var orderId = context.Message.OrderId;
        
        // Logique métier de préparation
        _logger.LogInformation("Préparation de la pizza pour la commande {Id}", 
            orderId);

        // Simulation d'un crash aléatoire AVANT l'ACK
        // Si ce code crash, RabbitMQ renverra le message.
        // Mais l'Inbox Pattern de MassTransit empêchera 
        // d'exécuter ce log une deuxième fois.
    }
}
```

**Configuration de l'Inbox (Program.cs du Worker) :**

```c#
x.AddConsumer<PreparePizzaConsumer>();

x.AddEntityFrameworkOutbox<KitchenDbContext>(o =>
{
    o.UsePostgres();
    // Active l'Inbox pour filtrer les doublons
    o.UseBusOutbox(); 
});
```

---

### Étape 4 : Gestion des commandes "Poison" (DLQ)

Certaines commandes arrivent avec des données impossibles (ex: une pizza "Ananas" alors que c'est interdit par le code
métier). Ces messages ne doivent pas bloquer la cuisine.

<procedure>
<step>

Modifiez le consommateur pour qu'il lève une `InvalidOperationException` si la pizza contient "Ananas".

</step>
<step>

Configurez une politique de Retry (3 fois).

</step>
<step>

Envoyez une commande "Ananas" et observez le déplacement du message dans RabbitMQ.

</step>
</procedure>

#### Correction Étape 4 {collapsible='true'}

**Logique de l'exception :**

```c#
if (context.Message.Toppings.Contains("Ananas"))
{
    throw new InvalidOperationException("Ingrédient non autorisé !");
}
```

**Configuration du Retry et de la DLQ :**

```c#
cfg.ReceiveEndpoint("kitchen-queue", e =>
{
    // Tentatives de sauvetage transitoire
    e.UseMessageRetry(r => r.Immediate(3));
    
    e.ConfigureConsumer<PreparePizzaConsumer>(context);
    
    // Note : Par défaut, MassTransit envoie en _error 
    // après épuisement des retries.
});
```

**Analyse :**
Dans l'interface de gestion de RabbitMQ (port 15672), vous verrez une file `kitchen-queue_error`. Le message s'y trouve.
En regardant les "Payload", vous verrez l'erreur "Ingrédient non autorisé !" dans les headers.

---

### Conclusion du TP

Vous avez maintenant un système de commande robuste :

1. **Zéro Perte :** Grâce à l'Outbox, même si RabbitMQ tombe, la commande est stockée.
2. **Zéro Doublon :** Grâce à l'Inbox, même si le réseau vacille, la cuisine ne prépare qu'une seule pizza.
3. **Isolation des erreurs :** Les commandes invalides ne bloquent pas le système et sont prêtes pour un audit dans la
   DLQ.

## Conclusion et Auto-évaluation

Félicitations ! Vous venez de franchir une étape cruciale dans votre parcours de Concepteur Développeur d'Application (CDA). Passer du développement d'applications monolithiques à la maîtrise des systèmes distribués résilients est un saut qualitatif majeur.

Vous avez appris qu'un système "industriel" ne se contente pas de fonctionner dans des conditions idéales. Il est conçu pour survivre aux pannes réseau, aux crashs de serveurs et aux erreurs de données. En maîtrisant le **Transactional Outbox**, l'**Idempotence**, les **Dead Letter Queues** et la **Corrélation**, vous disposez désormais de la boîte à outils nécessaire pour bâtir des architectures microservices fiables et auditables.

Gardez toujours à l'esprit que dans un système distribué, la question n'est pas de savoir *si* un composant va tomber, mais *quand* il va tomber. Votre rôle est de faire en sorte que ces défaillances soient invisibles pour l'utilisateur final et gérables pour les équipes d'exploitation.

---

## Auto-évaluation {id="evaluation-module"}

Ce questionnaire vous permet de vérifier votre compréhension des concepts de fiabilité et de consistance abordés dans ce module.

### Questions à Choix Multiple (QCM)

**Question 1 : Quel est l'objectif principal du Transactional Outbox Pattern ?**
- A) Accélérer l'envoi des messages vers RabbitMQ.
- B) Garantir que l'écriture en base de données et l'envoi du message sont atomiques.
- C) Remplacer totalement le broker de messages par une base de données.
- D) Chiffrer les messages avant leur envoi sur le réseau.

**Question 2 : Dans quel cas un message est-il envoyé vers une Dead Letter Queue (DLQ) ?**
- A) Dès que le consommateur lève une exception pour la première fois.
- B) Uniquement si le broker de messages (RabbitMQ) est saturé.
- C) Lorsque toutes les tentatives de réessai (Retry) ont échoué.
- D) Si le message n'a pas été lu par un consommateur après 10 secondes.

**Question 3 : Qu'est-ce qu'une opération idempotente ?**
- A) Une opération qui s'exécute en moins de 100 millisecondes.
- B) Une opération qui peut être répétée plusieurs fois sans changer le résultat final au-delà de l'appel initial.
- C) Une opération qui ne peut être exécutée que par un seul utilisateur à la fois.
- D) Une opération qui supprime automatiquement les messages après traitement.

**Question 4 : À quoi sert le CorrelationId dans un système distribué ?**
- A) À lier plusieurs messages entre eux pour suivre un flux métier complet à travers différents services.
- B) À définir la priorité d'un message dans la file d'attente.
- C) À identifier de manière unique l'utilisateur qui est connecté à l'application.
- D) À compresser la taille des messages JSON pour économiser de la bande passante.

**Question 5 : Pourquoi utilise-t-on l'Inbox Pattern plutôt que de simples logs pour gérer les doublons ?**
- A) Parce que l'Inbox Pattern est plus rapide à l'écriture.
- B) Pour permettre une vérification et un traitement métier au sein d'une même transaction SQL.
- C) Parce que les logs ne sont pas persistants en cas de crash du serveur.
- D) Pour éviter d'utiliser de l'espace disque sur le serveur de base de données.

---

### Questions ouvertes

**Question 6 : Expliquez le problème du "Dual Write" et pourquoi il est dangereux.**

**Question 7 : Quelle est la différence entre une erreur transitoire et une erreur fatale, et comment les traite-t-on différemment ?**

**Question 8 : Pourquoi le mode de livraison "At-least-once" (au moins une fois) est-il le plus utilisé, malgré le risque de doublons ?**

---

### Réponses à l'auto-évaluation {collapsible="true"}

#### Réponses au QCM

**Question 1 :** Réponse B. Le but est d'éviter qu'une commande soit sauvegardée sans que le message de notification ne soit envoyé (ou l'inverse).
**Question 2 :** Réponse C. La DLQ est le dernier recours après l'échec des politiques de retry.
**Question 3 :** Réponse B. C'est la capacité à garantir la consistance même en cas de réception multiple du même message.
**Question 4 :** Réponse A. Il sert de "fil d'Ariane" pour l'observabilité et le débogage inter-services.
**Question 5 :** Réponse B. L'utilisation d'une table Inbox dans la même transaction que les données métier garantit l'atomicité du "vérifier et traiter".

#### Réponses aux questions ouvertes

**Question 6 :**
Le "Dual Write" (double écriture) survient lorsqu'une application tente de mettre à jour deux systèmes distincts (ex: SQL et RabbitMQ) sans transaction globale. C'est dangereux car si le premier réussit (commit SQL) mais que le second échoue (crash réseau avant l'envoi du message), le système devient inconsistant : l'action est faite en base, mais le reste du monde n'est jamais prévenu. Il n'y a aucun moyen simple de "rejouer" l'action manquante sans un pattern comme l'Outbox.

**Question 7 :**
Une erreur transitoire est temporaire (coupure réseau, timeout DB). On la traite par des mécanismes de **Retry** (réessais automatiques) car il y a de fortes chances que cela fonctionne quelques secondes plus tard. Une erreur fatale est liée à une cause logique ou structurelle (bug code, donnée invalide). Réessayer est inutile et gaspille des ressources. On traite cela en isolant le message dans une **Dead Letter Queue (DLQ)** pour une analyse et une correction manuelle ou programmatique ultérieure.

**Question 8 :**
La livraison "At-least-once" est le meilleur compromis entre performance et fiabilité. Elle garantit qu'aucun message n'est perdu (au prix de possibles doublons). Le mode "Exactly-once" est extrêmement complexe et coûteux à mettre en œuvre au niveau du réseau. En acceptant le "At-least-once" côté broker et en gérant l'idempotence côté consommateur (via l'Inbox Pattern), on obtient un résultat final "Exactly-once" au niveau métier, de manière beaucoup plus simple et performante.

```c#
// Exemple de logique idempotente (Question 8)
public async Task Consume(ConsumeContext<MyMessage> context)
{
    // L'infrastructure garantit "At-least-once"
    // Le code ci-dessous transforme cela en "Exactly-once" métier
    if (await _db.Inbox.AnyAsync(x => x.MessageId == context.MessageId))
        return; // Ignorer le doublon

    await ProcessBusinessLogic(context.Message);
    _db.Inbox.Add(new InboxEntry { MessageId = context.MessageId });
    await _db.SaveChangesAsync();
}
```