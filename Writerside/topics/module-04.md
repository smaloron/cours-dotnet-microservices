# Architecture CQRS et Pattern Mediator avec MediatR

Imaginez que vous gérez un restaurant très fréquenté. Au début, vous êtes seul : vous prenez les commandes, vous
cuisinez, vous servez les boissons et vous encaissez les clients. Tant que vous avez deux ou trois clients, tout va
bien. Mais dès que la salle se remplit, vous devenez le goulot d'étranglement. Si un client demande l'addition (une
lecture d'information) pendant que vous dressez une assiette complexe (une écriture/action), tout le système s'arrête.

En développement logiciel, c'est exactement ce qui se passe avec l'approche **CRUD** (Create, Read, Update, Delete)
traditionnelle. On utilise souvent le même modèle de données et la même logique pour afficher une information (Query) et
pour modifier l'état du système (Command). Cela conduit à des contrôleurs "obèses", des services trop complexes et une
application difficile à faire évoluer sans tout casser.

Le module **Architecture CQRS et Pattern Mediator** vous apprendra à séparer ces responsabilités pour créer des
applications robustes, testables et prêtes pour la mise à l'échelle.

## Pourquoi étudier ce module ?

Le passage du statut de développeur junior à celui de concepteur-développeur d'application nécessite de maîtriser des
modèles d'architecture qui résolvent des problèmes de complexité réelle.

<note>
CQRS (Command Query Responsibility Segregation) n'est pas qu'une technique de codage, c'est une philosophie de conception qui stipule que la structure pour lire une donnée ne doit pas nécessairement être la même que celle pour l'écrire.
</note>

L'intérêt d'étudier ce module est triple :

1. **La Maintenabilité** : En isolant chaque action métier dans une classe unique (un Handler), vous réduisez
   radicalement le risque de régressions lors de modifications.
2. **La Performance** : Vous apprendrez à optimiser vos requêtes de lecture sans être limité par les contraintes de
   validation nécessaires à l'écriture.
3. **Le Découplage** : Grâce au pattern Mediator, vos composants ne se connaissent plus directement. Ils communiquent
   par messages, comme des services postaux indépendants.

## Objectifs du module

Au terme de ce module vous serez capable de :

- **Distinguer** clairement les intentions de modification (Commands) des demandes d'information (Queries).
- **Implémenter** le pattern Mediator à l'aide de la bibliothèque MediatR dans une application Web API ASP.NET Core.
- **Découpler** vos contrôleurs API de la logique métier pour obtenir des points d'entrée ultra-légers.
- **Concevoir** des modèles de données distincts pour la lecture (DTOs optimisés) et l'écriture (Modèles de domaine).
- **Industrialiser** les traitements transverses comme la validation automatique, le logging et la gestion des
  transactions grâce aux Pipeline Behaviors.
- **Configurer** un environnement de développement conteneurisé avec Docker pour héberger votre base de données
  PostgreSQL nécessaire aux exercices.

---

### Aperçu du flux de données avec MediatR

Voici comment circulera l'information dans vos futurs projets. Le contrôleur ne sait pas "comment" traiter la demande,
il sait juste à "qui" l'envoyer.

```mermaid
graph TD
    subgraph Client_Layer
        A[Client / UI]
    end

    subgraph API_Layer
        B[Controller]
    end

    subgraph MediatR_Internal
        C{Mediator / Bus}
        D[Command Handler]
        E[Query Handler]
    end

    subgraph Data_Layer
        F[(PostgreSQL Write)]
        G[(PostgreSQL Read)]
    end

    A -->|Request| B
    B -->|Send Command/Query| C
    C -->|Dispatch| D
    C -->|Dispatch| E
    D -->|Update| F
    E -->|Fetch| G
    F -.->|Sync| G
```

<tip>
Ce schéma illustre la séparation des responsabilités : le Mediator agit comme un répartiteur, s'assurant que chaque message arrive à la bonne destination sans que l'émetteur et le récepteur ne soient liés.
</tip>

Voici le contenu avec tous les niveaux de titres augmentés d'un cran (ex: `#` devient `##`, `###` devient `####`,
etc.) :

## 1. Fondamentaux du pattern CQRS

Le développement d'applications commence souvent par une approche simple : le CRUD. Cependant, à mesure qu'une
application grandit, cette simplicité devient une chaîne qui entrave la performance et la clarté du code. Ce chapitre
explore pourquoi et comment séparer nos intentions pour mieux régner sur notre base de code.

#### 1.1. Limites de l'approche CRUD traditionnelle {id="notion-1.1"}

Avez-vous déjà essayé d'utiliser un seul et même formulaire pour à la fois inscrire un nouvel étudiant, modifier ses
notes, et afficher son bulletin de fin d'année ?

Imaginez un couteau suisse. C'est pratique en camping, mais pour un chef de cuisine, c'est un outil médiocre : la lame
est trop petite pour découper de la viande et le tournevis ne sert à rien pour éplucher des légumes. En programmation,
utiliser un modèle unique pour lire et écrire des données, c'est comme utiliser ce couteau suisse partout.

##### Le problème du modèle unique

Dans une architecture CRUD classique avec Entity Framework Core, nous utilisons souvent la même classe `Product` pour :

1. Enregistrer un produit en base (avec toutes les contraintes de validation).
2. Afficher une liste simplifiée sur un mobile.
3. Générer un rapport comptable complexe avec des calculs de taxes.

Cela crée des problèmes majeurs :

- **Sur-chargement (Over-fetching)** : On récupère 50 colonnes alors qu'on n'en affiche que 3.
- **Complexité des DTO** : On finit avec des dizaines de DTO qui s'entremêlent dans un seul service.
- **Performance** : Les jointures SQL nécessaires pour l'affichage ralentissent les mises à jour simples.

##### Exemple de problème concret

Regardez ce service "tout-en-un" typique :

```c#
public class ProductService
{
    // Ce service devient un "God Object" qui gère tout
    // Il contient à la fois de la logique de calcul, 
    // de la validation et de la transformation de données.
    public async Task<ProductDto> GetProductForDisplay(int id) { /* ... */ }
    public async Task UpdateStock(int id, int quantity) { /* ... */ }
    public async Task CreateProduct(CreateProductCommand cmd) { /* ... */ }
}
```

##### Exercice rapide 1.1

Identifiez dans votre expérience un cas où une modification pour un affichage (Lecture) a cassé une fonctionnalité
d'enregistrement (Écriture).

**Correction exercice 1.1** {collapsible='true'}

Un exemple classique est la modification d'un champ en base de données pour le rendre "Optionnel" afin de faciliter un
affichage, ce qui entraîne plus tard une erreur `NullReferenceException` dans la logique métier d'enregistrement qui s'
attendait à ce que ce champ soit toujours rempli.

#### 1.2. Définition du CQRS {id="notion-1.2"}

Pourquoi demandons-nous au même objet de répondre à une question ("Quelle est l'adresse du client ?") et d'exécuter un
ordre ("Change l'adresse du client !") ?

Le CQRS (Command Query Responsibility Segregation) propose une séparation radicale entre ces deux intentions. C'est
comme dans une administration : il y a un guichet pour déposer des dossiers (Écriture) et une borne tactile pour
consulter son dossier (Lecture).

##### Les deux piliers du CQRS

<deflist>
<def title="Command (Commande)">
Une intention de modifier l'état du système. 
Exemple : `ChangeProductPrice`.
Une commande ne devrait jamais retourner de données, sauf éventuellement un identifiant ou un accusé de réception.
Elle représente un changement métier.
</def>
<def title="Query (Requête)">
Une demande d'information.
Exemple : `GetProductById`.
Une requête ne modifie jamais la base de données. Elle est dite "idempotente" (on peut l'appeler 100 fois sans changer le système).
</def>
</deflist>

##### Diagramme de flux CQRS

```mermaid
graph TD
    User([Utilisateur])

    subgraph "Application"
        Direction{Type d'action ?}
        Cmd[Commandes - Ecriture]
        Qry[Requêtes - Lecture]
    end

    subgraph "Base de Données"
        DB[(PostgreSQL)]
    end

    User --> Direction
    Direction -->|Modifier| Cmd
    Direction -->|Lire| Qry
    Cmd -->|INSERT/UPDATE/DELETE| DB
    Qry -->|SELECT| DB
```

##### Exercice rapide 1.2

Parmi les actions suivantes, déterminez s'il s'agit d'une **Command** ou d'une **Query** :

1. `CalculerTotalPanier`
2. `ValiderCommande`
3. `ChangerMotDePasse`
4. `RechercherArticlesParNom`

**Correction exercice 1.2** {collapsible='true'}

1. **Query** : C'est un calcul à partir de données existantes, pas de modification d'état.
2. **Command** : Cela change le statut d'une commande en base.
3. **Command** : Cela modifie une donnée sensible.
4. **Query** : Simple lecture de données avec filtre.

#### 1.3. Séparation des modèles de données {id="notion-1.3"}

Dans la vie courante, la fiche technique détaillée d'un moteur de voiture (utilisée par le mécanicien pour la réparer)
est très différente du tableau de bord (utilisé par le conducteur pour lire sa vitesse). Pourquoi utiliser le même objet
en C# ?

En CQRS, on sépare les modèles pour qu'ils soient parfaitement adaptés à leur usage.

##### Le Modèle de Domaine (Écriture)

Il contient la logique métier, les règles de validation et les contraintes d'intégrité. C'est ici que l'on utilise
Entity Framework Core avec Postgres.

##### Le Modèle de Vue / DTO (Lecture)

Il est plat, simple et optimisé pour l'affichage. On peut souvent utiliser des outils plus rapides comme **Dapper** ou
des vues SQL pour le remplir.

##### Structure SQL pour l'exemple

Voici la table PostgreSQL qui servira de base à nos exemples :

```sql
-- Création de la table pour l'écriture
CREATE TABLE products
(
    id             SERIAL PRIMARY KEY,
    name           VARCHAR(100)   NOT NULL,
    price_ht       DECIMAL(10, 2) NOT NULL,
    stock_quantity INTEGER                  DEFAULT 0,
    is_active      BOOLEAN                  DEFAULT TRUE,
    created_at     TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Exemple de vue optimisée pour la lecture (Query)
CREATE VIEW view_product_catalog AS
SELECT id,
       name,
       (price_ht * 1.20) as price_ttc, -- Calcul pour l'UI
       CASE
           WHEN stock_quantity > 0 THEN 'En stock'
           ELSE 'Rupture'
           END           as status
FROM products
WHERE is_active = TRUE;
```

##### Exercice rapide 1.3

Pourquoi est-il avantageux d'utiliser une `VIEW` SQL pour une Query plutôt que de faire le calcul du prix TTC en C# dans
un service ?

**Correction exercice 1.3** {collapsible='true'}

Utiliser une vue permet de déléguer le calcul au moteur de base de données (très performant pour les opérations
d'ensemble) et de réduire la charge de travail de l'application. Cela permet aussi d'avoir une structure de donnée prête
à l'emploi (DTO) sans logique complexe dans le code C#.

---

#### Exercice de synthèse du chapitre 1

Vous devez concevoir le système de gestion d'une bibliothèque. Appliquez les principes CQRS pour l'action "Emprunter un
livre".

<procedure title="Étapes de conception">
<step>
Identifiez si "Emprunter un livre" est une Command ou une Query.
</step>
<step>
Listez les données nécessaires en entrée.
</step>
<step>
Listez les vérifications métier à faire (Côté Écriture).
</step>
<step>
Listez les données que l'utilisateur veut voir après l'action (Côté Lecture).
</step>
</procedure>

**Correction de l'exercice de synthèse** {collapsible='true'}

1. **Type** : C'est une **Command** car elle modifie l'état du stock et crée un lien d'emprunt.
2. **Entrées** : `UserId`, `BookId`.
3. **Logique d'écriture** :
    - Le livre est-il disponible ?
    - L'utilisateur a-t-il déjà trop d'emprunts en cours ?
    - Diminuer le stock.
4. **Logique de lecture** :
    - Afficher la liste des emprunts actifs de l'utilisateur avec la date de retour prévue.
    - Ici, on utilisera un DTO `UserLoanDto` différent de l'entité `Loan`.

### Conclusion du chapitre 1

Nous avons vu que l'approche CRUD classique montre ses limites dès que l'application devient complexe. Le pattern CQRS
offre une solution élégante en séparant les intentions de lecture et d'écriture. Cette séparation permet de rendre le
code plus modulaire, plus performant et surtout plus facile à maintenir. Dans le prochain chapitre, nous verrons comment
mettre cela en musique avec le pattern Mediator.

Voici le contenu du chapitre 2 avec tous les niveaux de titres augmentés d'un cran :

## 2. Découplage avec le Pattern Mediator & MediatR

Dans le chapitre précédent, nous avons appris à séparer mentalement les lectures des écritures. Mais comment traduire
cela techniquement dans notre code sans créer un chaos de dépendances ? C'est ici qu'intervient le "Médiateur".

#### 2.1. Le Pattern Mediator {id="notion-2.1"}

Imaginez une tour de contrôle dans un aéroport international. Si chaque pilote devait communiquer directement avec tous
les autres pilotes pour éviter les collisions, le système s'effondrerait sous le poids des communications. Au lieu de
cela, chaque pilote parle uniquement à la **tour de contrôle** (le médiateur). La tour centralise les informations et
donne les instructions.

En programmation, le pattern Mediator fait exactement la même chose : il empêche les objets de se référer explicitement
les uns aux autres, ce qui rend votre code beaucoup plus souple.

##### Pourquoi est-ce utile ?

Sans médiateur, vos contrôleurs API ressemblent souvent à ceci :

- Injection du service de stock.
- Injection du service d'e-mail.
- Injection du service de paiement.
- Injection du logger.

Le contrôleur devient un "carrefour" trop complexe. Avec un médiateur, le contrôleur ne connaît qu'un seul objet : le
`IMediator`.

##### Schéma de communication

```mermaid
graph TD
    subgraph "Sans Mediator (Couplage fort)"
        C1[Controller] --> S1[Service Stock]
        C1 --> S2[Service Email]
        C1 --> S3[Service Log]
    end

    subgraph "Avec Mediator (Découplage)"
        C2[Controller] --> M[Mediator]
        M --> H1[Handler Stock]
        M --> H2[Handler Email]
        M --> H3[Handler Log]
    end
```

##### Exercice rapide 2.1

Dans l'analogie de la tour de contrôle, si un pilote veut atterrir, est-ce lui qui décide quel autre avion doit
s'écarter ?

**Correction exercice 2.1** {collapsible='true'}

Non. Le pilote envoie une intention ("Je veux atterrir"). C'est la tour de contrôle (le médiateur) qui coordonne
l'action avec les autres avions. En code, le contrôleur envoie une "Command", et c'est le Mediator qui trouve le "
Handler" pour l'exécuter.

#### 2.2. Anatomie d'une requête MediatR {id="notion-2.2"}

Pour faire fonctionner ce système dans le monde .NET, nous utilisons la bibliothèque **MediatR**. Elle repose sur trois
composants essentiels.

<deflist>
<def title="Le Message (IRequest)">
C'est un simple objet (souvent un `record` en C#) qui contient les données nécessaires à l'action. C'est le "Quoi".
</def>
<def title="Le Handler (IRequestHandler)">
C'est la classe qui contient la logique métier. Elle reçoit le message et traite l'action. C'est le "Comment".
</def>
<def title="Le Médiateur (IMediator)">
C'est le service qui fait le lien. Vous lui donnez une `IRequest`, il trouve le `IRequestHandler` correspondant et lui transmet.
</def>
</deflist>

##### Exemple de code concret

Voici comment on définit une demande pour obtenir le nom d'un produit.

```c#
// 1. Le Message : On demande une chaîne de caractères (string)
public record GetProductNameQuery(int Id) : IRequest<string>;

// 2. Le Handler : Il contient la logique
public class GetProductNameHandler 
    : IRequestHandler<GetProductNameQuery, string>
{
    public async Task<string> Handle(
        GetProductNameQuery request, 
        CancellationToken cancellationToken)
    {
        // Simulation d'une recherche en base
        return await Task.FromResult($"Produit {request.Id}");
    }
}
```

##### Exercice rapide 2.2

Si je crée une commande pour supprimer un utilisateur `DeleteUserCommand`, quel type de retour devrais-je spécifier dans
`IRequest<T>` si je ne veux rien renvoyer ?

**Correction exercice 2.2** {collapsible='true'}

On utilise généralement `IRequest<Unit>` (Unit est le type spécial de MediatR pour dire "rien/void") ou simplement
`IRequest` (qui revient au même dans les versions récentes).

#### 2.3. Implémentation pratique {id="notion-2.3"}

Maintenant, passons à l'action. Comment intégrer cela dans une API ASP.NET Core et comment organiser nos fichiers ?

##### Étape 1 : Configuration du conteneur

Il faut d'abord dire à ASP.NET Core d'aller chercher tous les "Handlers" dans votre projet.

```c#
// Dans Program.cs
builder.Services.AddMediatR(cfg => 
    cfg.RegisterServicesFromAssembly(typeof(Program).Assembly));
```

##### Étape 2 : Nettoyage du Controller

Regardez la différence de propreté dans vos points d'entrée API.

<tabs>
<tab title="Avant (Sans MediatR)">

```c#
[ApiController]
[Route("[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _service;
    private readonly ILogger<ProductsController> _logger;

    public ProductsController(IProductService service, 
                              ILogger<ProductsController> logger)
    {
        _service = service;
        _logger = logger;
    }

    [HttpGet("{id}")]
    public async Task<IActionResult> Get(int id)
    {
        var product = await _service.GetByIdAsync(id);
        return Ok(product);
    }
}
```

</tab>
<tab title="Après (Avec MediatR)">

```c#
[ApiController]
[Route("[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IMediator _mediator;

    public ProductsController(IMediator mediator) 
        => _mediator = mediator;

    [HttpGet("{id}")]
    public async Task<IActionResult> Get(int id)
    {
        // On envoie juste la query, le mediator fait le reste
        var result = await _mediator.Send(new GetProductQuery(id));
        return Ok(result);
    }
}
```

</tab>
</tabs>

##### Organisation par "Features" (Fonctionnalités)

Au lieu de ranger vos fichiers par type (tous les Controllers ensemble, tous les Services ensemble), la bonne pratique
avec MediatR est de regrouper par **fonctionnalité**.

<note>
L'approche "Feature Folder" (ou Vertical Slice Architecture) consiste à mettre dans un même dossier `CreateProduct` : la Command, le Handler, et le DTO de réponse. Cela permet de trouver tout ce qui concerne une action en un seul coup d'œil.
</note>

##### Exercice rapide 2.3

Pourquoi l'organisation par "Features" facilite-t-elle le travail en équipe sur un gros projet ?

**Correction exercice 2.3** {collapsible='true'}

Car deux développeurs travaillant sur deux fonctionnalités différentes (ex: `GestionStock` et `Facturation`) ne
modifieront jamais les mêmes fichiers. Cela réduit drastiquement les conflits de fusion (merge conflicts) dans Git.

---

#### Exercice de synthèse du chapitre 2

Vous allez simuler la mise en place d'un système de changement de mot de passe.

<procedure title="Mission : Refactoring">
<step>
Créez un `record` nommé `ChangePasswordCommand` prenant un `UserId` et le `NewPassword`.
</step>
<step>
Créez la classe `ChangePasswordHandler`. Pour l'instant, contentez-vous d'afficher dans la console : "Le mot de passe de l'utilisateur X a été changé".
</step>
<step>
Imaginez le code du contrôleur qui utilise `_mediator.Send()`.
</step>
</procedure>

**Correction de l'exercice de synthèse** {collapsible='true'}

```c#
// 1. La Commande
public record ChangePasswordCommand(int UserId, string NewPassword) 
    : IRequest<bool>;

// 2. Le Handler
public class ChangePasswordHandler 
    : IRequestHandler<ChangePasswordCommand, bool>
{
    public async Task<bool> Handle(
        ChangePasswordCommand request, 
        CancellationToken ct)
    {
        Console.WriteLine($"Utilisateur {request.UserId} : " +
                          $"nouveau mot de passe : {request.NewPassword}");
        return await Task.FromResult(true);
    }
}

// 3. Le Controller (extrait)
[HttpPost("change-password")]
public async Task<IActionResult> ChangePassword(ChangePasswordCommand cmd)
{
    var success = await _mediator.Send(cmd);
    return success ? Ok() : BadRequest();
}
```

### Conclusion du chapitre 2

Nous avons découvert comment le pattern Mediator agit comme un chef d'orchestre, simplifiant nos contrôleurs et isolant
chaque action métier dans son propre Handler. Cette structure est le socle indispensable pour implémenter proprement le
CQRS. Dans le chapitre suivant, nous verrons comment optimiser concrètement nos accès aux données pour les Commands et
les Queries.

Voici le contenu du chapitre 3 avec tous les niveaux de titres augmentés d'un cran :

## 3. Gestion des Commands et des Queries

Maintenant que nous avons notre chef d'orchestre (MediatR), il est temps de donner des partitions différentes à nos
musiciens. Dans le monde du CQRS, on ne traite pas une demande d'affichage comme on traite un ordre de modification.
C'est la différence entre consulter le menu d'un restaurant et passer une commande en cuisine.

#### 3.1. Implémenter les Queries {id="notion-3.1"}

Imaginez que vous feuilletez un album photo. Vous voulez voir les images rapidement, tourner les pages sans effort. Vous
n'avez pas besoin du négatif original, ni des outils de retouche, ni de savoir comment la photo a été développée. Vous
voulez juste le résultat final.

Une **Query** (Requête) est exactement comme cela. Son seul but est de récupérer des données pour les afficher. Elle
doit être rapide, légère et ne jamais modifier ce qu'elle lit.

##### Optimiser la lecture avec EF Core

En C#, quand nous utilisons Entity Framework Core pour une Query, nous devons désactiver le "Change Tracker". Par
défaut, EF Core surveille chaque objet récupéré pour voir si vous allez le modifier. Pour une simple lecture, c'est un
gaspillage de mémoire et de CPU.

```c#
// Exemple d'un Handler de lecture optimisé
public class GetActiveProductsHandler 
    : IRequestHandler<GetActiveProductsQuery, List<ProductDto>>
{
    private readonly AppDbContext _context;

    public GetActiveProductsHandler(AppDbContext context) 
        => _context = context;

    public async Task<List<ProductDto>> Handle(
        GetActiveProductsQuery request, 
        CancellationToken ct)
    {
        return await _context.Products
            .AsNoTracking() // On désactive le suivi pour la performance
            .Where(p => p.IsActive)
            .Select(p => new ProductDto { // Mapping vers un DTO
                Id = p.Id,
                Name = p.Name,
                Price = p.PriceHt
            })
            .ToListAsync(ct);
    }
}
```

<tip>
L'utilisation de `.AsNoTracking()` peut améliorer les performances de lecture de 20% à 30% sur de gros volumes de données.
</tip>

##### Le Mapping vers les DTOs

Pourquoi ne pas renvoyer directement l'entité de la base de données ?

1. **Sécurité** : Vous pourriez exposer des données sensibles (ex: mot de passe, hash).
2. **Contrat** : Si vous changez votre table en base de données, vous ne voulez pas casser l'affichage de votre client
   mobile ou web.

##### Exercice rapide 3.1

Si vous devez faire une recherche textuelle très complexe sur des millions de lignes, devriez-vous utiliser EF Core ou
une requête SQL brute via Dapper dans votre Query Handler ?

**Correction exercice 3.1** {collapsible='true'}

Dapper ou le SQL brut est souvent préférable pour les Queries complexes. En CQRS, il est tout à fait autorisé (et
conseillé) d'utiliser Dapper pour les Queries (vitesse) et EF Core pour les Commands (logique métier).

#### 3.2. Implémenter les Commands {id="notion-3.2"}

Signer un contrat de vente est une action sérieuse. Avant de poser votre signature, le notaire vérifie votre identité,
s'assure que vous avez les fonds, et vérifie que le vendeur est bien le propriétaire. Une fois signé, le monde a
changé : la maison appartient à quelqu'un d'autre.

Une **Command** est cette signature. Elle représente une intention métier qui doit être validée rigoureusement avant
d'impacter la base de données.

##### Le flux d'une Command

Une commande suit généralement ce chemin :

1. Réception des données.
2. Validation des règles métier (ex: "Le stock est-il suffisant ?").
3. Persistance (sauvegarde).
4. Retour d'un résultat (succès ou erreur).

##### Exemple de Command avec logique métier

```c#
public class UpdateStockHandler 
    : IRequestHandler<UpdateStockCommand, Result>
{
    private readonly AppDbContext _context;

    public UpdateStockHandler(AppDbContext context) 
        => _context = context;

    public async Task<Result> Handle(
        UpdateStockCommand request, 
        CancellationToken ct)
    {
        var product = await _context.Products
            .FindAsync(new object[] { request.ProductId }, ct);

        if (product == null) 
            return Result.Failure("Produit introuvable");

        // Logique métier : on ne peut pas avoir un stock négatif
        if (product.StockQuantity + request.Amount < 0)
            return Result.Failure("Stock insuffisant");

        product.StockQuantity += request.Amount;
        
        await _context.SaveChangesAsync(ct);
        return Result.Success();
    }
}
```

##### Diagramme de séquence d'une Command

```mermaid
sequenceDiagram
    participant API as Controller
    participant M as Mediator
    participant H as CommandHandler
    participant DB as Postgres
    API ->> M: Send(CreateOrderCommand)
    M ->> H: Handle(Command)
    H ->> H: Valider règles métier
    H ->> DB: INSERT Order
    DB -->> H: OK (ID généré)
    H -->> M: Return Success(ID)
    M -->> API: 201 Created
```

##### Gérer les retours : Result Pattern vs Exceptions

Dans une Command, évitez de lancer des exceptions pour des erreurs "prévues" (ex: stock insuffisant). Utilisez un objet
`Result` qui contient soit la valeur de succès, soit un message d'erreur. Cela rend votre code plus prévisible et plus
facile à lire.

##### Exercice rapide 3.2

Dans une architecture CQRS stricte, une Command doit-elle retourner l'objet complet qui vient d'être créé en base de
données ?

**Correction exercice 3.2** {collapsible='true'}

Idéalement non. Une Command devrait retourner soit `void`, soit un identifiant (GUID/Int), soit un objet de statut. Si
l'interface a besoin de l'objet complet, elle doit ensuite déclencher une **Query** séparée. Cela maintient la
séparation stricte des responsabilités.

---

#### Exercice de synthèse du chapitre 3

Vous devez implémenter la fonctionnalité "Archiver un utilisateur".

<procedure title="Travail à réaliser">
<step>
Créez la Query `GetUserSummary` qui récupère uniquement le nom et l'email via une vue SQL ou un `Select` optimisé.
</step>
<step>
Créez la Command `ArchiveUserCommand`. Elle doit vérifier si l'utilisateur n'est pas déjà archivé avant de passer le booléen `IsActive` à `false` en base.
</step>
<step>
Écrivez le code SQL PostgreSQL pour créer la table `users` nécessaire.
</step>
</procedure>

**Correction de l'exercice de synthèse** {collapsible='true'}

```sql
-- SQL pour PostgreSQL
CREATE TABLE users
(
    id        SERIAL PRIMARY KEY,
    username  VARCHAR(50)         NOT NULL,
    email     VARCHAR(100) UNIQUE NOT NULL,
    is_active BOOLEAN DEFAULT TRUE
);
```

```c#
// 1. La Query (Lecture)
public record GetUserSummaryQuery(int Id) : IRequest<UserDto>;

// 2. La Command (Ecriture)
public record ArchiveUserCommand(int Id) : IRequest<bool>;

public class UserHandler : 
    IRequestHandler<ArchiveUserCommand, bool>
{
    private readonly AppDbContext _db;
    public UserHandler(AppDbContext db) => _db = db;

    public async Task<bool> Handle(ArchiveUserCommand req, CancellationToken ct)
    {
        var user = await _db.Users.FindAsync(req.Id);
        if (user == null || !user.IsActive) return false;
        
        user.IsActive = false; // Action d'archivage
        await _db.SaveChangesAsync(ct);
        return true;
    }
}
```

### Conclusion du chapitre 3

Nous avons appris à traiter les Queries et les Commands comme deux citoyens différents. Les Queries sont optimisées pour
la consultation (rapides, sans suivi d'état), tandis que les Commands sont les gardiennes de l'intégrité de nos
données (validation métier, transaction). Dans le chapitre suivant, nous verrons comment automatiser des tâches
répétitives sur tous nos Handlers sans dupliquer de code.

Voici le contenu du chapitre avec tous les titres augmentés d'un niveau (le titre principal passe en H2, les sections en
H3, etc.).

## 4. Les Pipeline Behaviors avec MediatR

Ce chapitre aborde la capacité d'intercepter les flux de données dans une architecture CQRS (Command Query
Responsibility Segregation). Jusqu'à présent, vous avez appris à isoler vos commandes et vos requêtes. Cependant, dans
une application réelle, de nombreuses tâches sont répétitives : vérifier la validité des données, logger les actions de
l'utilisateur ou mesurer le temps d'exécution. Plutôt que de copier-coller ce code dans chaque Handler, nous allons
utiliser les Pipeline Behaviors pour centraliser ces aspects transverses.

### 4.1 Le concept de Middleware MediatR {id="notion-4.1"}

#### 3. La structure en oignon du pipeline

Imaginez que vous envoyez un véhicule dans un tunnel de lavage automatique. Le véhicule (votre requête) doit passer par
plusieurs étapes (brosses, rinçage, séchage) avant d'atteindre la sortie (le résultat). Chaque étape s'exécute dans un
ordre précis, traite le véhicule, puis le passe à l'étape suivante.

Comment pouvons-nous exécuter du code systématiquement avant et après nos Handlers sans modifier ces derniers ?

Dans MediatR, cela s'appelle un `IPipelineBehavior`. C'est un composant qui entoure l'exécution de votre Handler. Cela
permet de respecter le principe de responsabilité unique (Single Responsibility Principle) en gardant vos Handlers
concentrés uniquement sur la logique métier.

Le diagramme suivant illustre comment une requête traverse les comportements avant d'atteindre le Handler final.

```plantuml
@startuml
skinparam handwritten false
skinparam monochrome true
skinparam packageStyle rect
skinparam defaultFontName Arial
skinparam shadowing false

participant "Mediator" as M
participant "Logging\nBehavior" as B1
participant "Validation\nBehavior" as B2
participant "Handler" as H

M -> B1 : Send(Request)
activate B1
B1 -> B2 : Handle(next)
activate B2
B2 -> H : Handle(next)
activate H
H --> B2 : Result
deactivate H
B2 --> B1 : Result
deactivate B2
B1 --> M : Result
deactivate B1
@enduml
```

Pour implémenter un comportement, vous devez implémenter l'interface `IPipelineBehavior<TRequest, TResponse>`.

```c#
public class LoggingBehavior<TRequest, TResponse> 
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    public async Task<TResponse> Handle(
        TRequest request, 
        RequestHandlerDelegate<TResponse> next, 
        CancellationToken cancellationToken)
    {
        // Code exécuté AVANT le Handler
        var response = await next(); // Appel du comportement suivant
        // Code exécuté APRÈS le Handler
        
        return response;
    }
}
```

#### 3. Syntaxes essentielles

- `TRequest` : Le type de la requête entrante.
- `TResponse` : Le type de la réponse attendue.
- `RequestHandlerDelegate<TResponse> next` : Un délégué qui représente l'appel au prochain maillon de la chaîne (un
  autre behavior ou le handler final).
- `where TRequest : IRequest<TResponse>` : Une contrainte générique indispensable pour que MediatR puisse lier le
  comportement aux requêtes.

#### 3. Exemple : Un comportement de traçage simple

Voici un comportement qui indique simplement dans la console quand une requête commence et se termine.

```c#
public class TraceBehavior<TRequest, TResponse> 
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    public async Task<TResponse> Handle(
        TRequest request, 
        RequestHandlerDelegate<TResponse> next, 
        CancellationToken cancellationToken)
    {
        Console.WriteLine($"Début : {typeof(TRequest).Name}");
        
        var response = await next();
        
        Console.WriteLine($"Fin : {typeof(TRequest).Name}");
        
        return response;
    }
}
```

#### 3. Exercice rapide 1

Créez un comportement nommé `GlobalExceptionBehavior` qui entoure l'appel à `next()` par un bloc `try...catch` pour
intercepter toutes les erreurs et les afficher dans la console.

##### Correction exercice 1 {collapsible='true'}

```c#
public class GlobalExceptionBehavior<TRequest, TResponse> 
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    public async Task<TResponse> Handle(
        TRequest request, 
        RequestHandlerDelegate<TResponse> next, 
        CancellationToken cancellationToken)
    {
        try
        {
            return await next();
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Erreur lors de {typeof(TRequest).Name}: {ex.Message}");
            throw; // On relance l'exception après l'avoir loggée
        }
    }
}
```

### 4.2 Logging Centralisé {id="notion-4.2"}

#### 3. La boîte noire du système

Pensez à la boîte noire d'un avion. Elle n'aide pas l'avion à voler, mais elle enregistre tout ce qui se passe. Si un
problème survient, c'est le premier endroit où l'on regarde. En développement, si un utilisateur signale un bug, savoir
exactement quelles données ont été envoyées à quelle commande est un gain de temps inestimable.

Pourquoi devriez-vous automatiser le logging de vos commandes et requêtes ?

Parce que le logging manuel dans chaque Handler est source d'erreurs et de pollution visuelle. En centralisant le
logging, vous garantissez que 100% de vos intentions métier sont tracées de manière cohérente.

#### 3. Implémentation du Logging Behavior

Nous allons utiliser l'interface `ILogger` de .NET pour enregistrer les informations.

```c#
public class LoggingBehavior<TRequest, TResponse> 
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    private readonly ILogger<LoggingBehavior<TRequest, TResponse>> _logger;

    public LoggingBehavior(ILogger<LoggingBehavior<TRequest, TResponse>> logger)
    {
        _logger = logger;
    }

    public async Task<TResponse> Handle(
        TRequest request, 
        RequestHandlerDelegate<TResponse> next, 
        CancellationToken cancellationToken)
    {
        _logger.LogInformation("Exécution de la requête {Name}", typeof(TRequest).Name);
        
        // On peut même sérialiser la requête pour voir les données
        // Attention aux données sensibles en production !
        
        var response = await next();

        _logger.LogInformation("Fin de la requête {Name}", typeof(TRequest).Name);

        return response;
    }
}
```

#### 3. Enregistrement dans le conteneur IoC

Pour que MediatR utilise ce comportement, il faut l'enregistrer dans le fichier `Program.cs`. L'ordre d'enregistrement
est crucial car il détermine l'ordre d'exécution.

```c#
builder.Services.AddMediatR(cfg => {
    cfg.RegisterServicesFromAssembly(typeof(Program).Assembly);
    
    // Ajout du behavior
    cfg.AddOpenBehavior(typeof(LoggingBehavior<,>));
});
```

#### 3. Exercice rapide 2

Modifiez le `LoggingBehavior` pour qu'il n'affiche un message de fin que si la réponse n'est pas nulle.

##### Correction exercice 2 {collapsible='true'}

```c#
public async Task<TResponse> Handle(
    TRequest request, 
    RequestHandlerDelegate<TResponse> next, 
    CancellationToken cancellationToken)
{
    _logger.LogInformation("Traitement de {Request}", typeof(TRequest).Name);
    
    var response = await next();

    if (response != null)
    {
        _logger.LogInformation("Traitement terminé avec succès.");
    }

    return response;
}
```

### 4.3 Validation Automatique avec FluentValidation {id="notion-4.3"}

#### 3. Le filtrage à l'entrée

Imaginez un service de tri postal. Avant même de décider dans quel camion mettre une lettre, une machine vérifie si
l'adresse est lisible et si le code postal existe. Si l'enveloppe est vide ou l'adresse absente, elle est rejetée
immédiatement sans consommer de ressources de transport.

Est-il logique de laisser une commande arriver jusqu'à la base de données pour se rendre compte que le nom du produit
est vide ?

La réponse est non. Nous voulons valider les données le plus tôt possible. FluentValidation est une bibliothèque C# qui
permet de définir des règles de validation de manière très expressive. En la combinant avec MediatR, nous pouvons
bloquer les requêtes invalides avant qu'elles n'atteignent nos Handlers.

#### 3. Mise en place de la validation

<procedure>
<step>Installer les packages NuGet : <code>FluentValidation.DependencyInjectionExtensions</code>.</step>
<step>Créer un validateur pour une commande spécifique.</step>
<step>Créer le <code>ValidationBehavior</code> générique.</step>
</procedure>

Voici comment définir une règle pour une commande `CreateUserCommand` :

```c#
public class CreateUserValidator : AbstractValidator<CreateUserCommand>
{
    public CreateUserValidator()
    {
        RuleFor(x => x.Email).NotEmpty().EmailAddress();
        RuleFor(x => x.Password).MinimumLength(8);
    }
}
```

Voici le `ValidationBehavior` qui va utiliser tous les validateurs injectés :

```c#
public class ValidationBehavior<TRequest, TResponse> 
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;

    public ValidationBehavior(IEnumerable<IValidator<TRequest>> validators)
    {
        _validators = validators;
    }

    public async Task<TResponse> Handle(
        TRequest request, 
        RequestHandlerDelegate<TResponse> next, 
        CancellationToken cancellationToken)
    {
        if (_validators.Any())
        {
            var context = new ValidationContext<TRequest>(request);
            
            var validationResults = await Task.WhenAll(
                _validators.Select(v => v.ValidateAsync(context, cancellationToken))
            );

            var failures = validationResults
                .SelectMany(r => r.Errors)
                .Where(f => f != null)
                .ToList();

            if (failures.Count != 0)
                throw new ValidationException(failures);
        }
        
        return await next();
    }
}
```

#### 3. Exercice rapide 3

Écrivez un validateur FluentValidation pour une commande `UpdateStockCommand` qui contient une propriété `Quantity` (
doit être supérieure à 0) et `ProductId` (ne doit pas être vide).

##### Correction exercice 3 {collapsible='true'}

```c#
public class UpdateStockValidator : AbstractValidator<UpdateStockCommand>
{
    public UpdateStockValidator()
    {
        RuleFor(x => x.ProductId)
            .NotEmpty()
            .WithMessage("L'identifiant produit est requis");
            
        RuleFor(x => x.Quantity)
            .GreaterThan(0)
            .WithMessage("La quantité doit être positive");
    }
}
```

### 4.4 Gestion des performances et monitoring {id="notion-4.4"}

#### 3. Le chronomètre du coach

Un coach sportif utilise un chronomètre pour identifier si un athlète ralentit sur une portion spécifique du parcours.
Sans cet outil, il sait que l'athlète est fatigué, mais il ne sait pas exactement où il perd du temps. En informatique,
c'est la même chose : on sait que l'application est "lente", mais on ne sait pas quelle commande en est la cause.

Comment détecter automatiquement les goulots d'étranglement sans ajouter des chronomètres manuels partout ?

Nous pouvons créer un comportement de monitoring qui mesure le temps d'exécution de chaque Handler et émet une alerte (
un warning dans les logs) si ce temps dépasse un certain seuil (par exemple 500ms).

#### 3. Implémentation du PerformanceBehavior

```c#
public class PerformanceBehavior<TRequest, TResponse> 
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    private readonly Stopwatch _timer;
    private readonly ILogger<TRequest> _logger;

    public PerformanceBehavior(ILogger<TRequest> logger)
    {
        _timer = new Stopwatch();
        _logger = logger;
    }

    public async Task<TResponse> Handle(
        TRequest request, 
        RequestHandlerDelegate<TResponse> next, 
        CancellationToken cancellationToken)
    {
        _timer.Start();

        var response = await next();

        _timer.Stop();

        var elapsedMilliseconds = _timer.ElapsedMilliseconds;

        if (elapsedMilliseconds > 500)
        {
            var requestName = typeof(TRequest).Name;
            _logger.LogWarning(
                "Requête lente : {Name} ({Elapsed} ms)", 
                requestName, elapsedMilliseconds
            );
        }

        return response;
    }
}
```

#### 3. Gestion des transactions (Concept)

Bien que nous n'écrivions pas de code SQL complexe ici, sachez que les Pipeline Behaviors sont l'endroit idéal pour
gérer les transactions de base de données.

<note>
Un TransactionBehavior peut ouvrir une transaction PostgreSQL au début du pipeline et faire un "COMMIT" uniquement si le Handler s'est terminé sans erreur. En cas d'exception, il fait un "ROLLBACK".
</note>

#### 3. Exercice rapide 4

À votre avis, si vous enregistrez le `ValidationBehavior` après le `PerformanceBehavior`, le temps de validation
sera-t-il inclus dans la mesure de performance ?

##### Correction exercice 4 {collapsible='true'}

Oui, car MediatR empile les comportements comme des couches d'oignon. Le premier comportement enregistré est la couche
la plus externe. S'il appelle `next()`, il attend que tout ce qui est à l'intérieur (les autres behaviors + le handler)
soit terminé avant d'arrêter son chronomètre.

### Exercice ambitieux : Pipeline complet de gestion de commandes {id="exercice-ambitieux"}

Vous devez mettre en place une infrastructure robuste pour une application de gestion de stock. L'objectif est de créer
une chaîne de traitement qui :

1. Log l'intention de l'utilisateur.
2. Valide que les données sont correctes.
3. Mesure le temps d'exécution.
4. Gère les erreurs de manière centralisée.

#### Énoncé

1. Définissez une commande `CreateProductCommand` avec un nom et un prix.
2. Créez un validateur pour cette commande (Nom non vide, Prix > 0).
3. Implémentez un `LoggingBehavior` et un `PerformanceBehavior`.
4. Configurez MediatR pour utiliser ces comportements dans le bon ordre.

#### Correction de l'exercice ambitieux {collapsible='true'}

**1. La Commande et son Validateur**

```c#
public record CreateProductCommand(string Name, decimal Price) : IRequest<int>;

public class CreateProductValidator : AbstractValidator<CreateProductCommand>
{
    public CreateProductValidator()
    {
        RuleFor(v => v.Name).NotEmpty().MaximumLength(200);
        RuleFor(v => v.Price).GreaterThan(0);
    }
}
```

**2. Le Handler (Simulation)**

```c#
public class CreateProductHandler : IRequestHandler<CreateProductCommand, int>
{
    public async Task<int> Handle(
        CreateProductCommand request, 
        CancellationToken cancellationToken)
    {
        // Simulation d'un traitement en base de données
        await Task.Delay(100, cancellationToken);
        return 42; // ID simulé
    }
}
```

**3. Configuration dans Program.cs**

Il est crucial d'ajouter les comportements dans l'ordre où l'on souhaite qu'ils s'exécutent (de l'extérieur vers l'
intérieur).

```c#
builder.Services.AddValidatorsFromAssembly(typeof(Program).Assembly);

builder.Services.AddMediatR(cfg => {
    cfg.RegisterServicesFromAssembly(typeof(Program).Assembly);
    
    // 1. On log d'abord (couche la plus externe)
    cfg.AddOpenBehavior(typeof(LoggingBehavior<,>));
    
    // 2. On mesure la performance (inclut la validation + le handler)
    cfg.AddOpenBehavior(typeof(PerformanceBehavior<,>));
    
    // 3. On valide (si invalide, on ne va pas au handler)
    cfg.AddOpenBehavior(typeof(ValidationBehavior<,>));
});
```

**4. Diagramme de séquence final**

```plantuml
@startuml
skinparam ParticipantPadding 20
skinparam BoxPadding 10
skinparam sequenceMessageAlign center

box "Pipeline MediatR" #LightBlue
participant "LoggingBehavior" as L #LightYellow
participant "PerformanceBehavior" as P #LightGreen
participant "ValidationBehavior" as V #LightCoral
end box

participant "ProductHandler" as H #LightSkyBlue

autonumber

[-> L : <b>Send(Command)</b>
activate L #FFAAAA

L -> P : next()
activate P #AAFFAA

P -> V : next()
activate V #AAAAFF

note right of V 
  ✅ Vérification des
  règles FluentValidation
end note

V -> H : next()
activate H #FFE4B5

H --> V : <color:green><b>Result (ID 42)</b></color>
deactivate H

V --> P : Result
deactivate V

note right of P 
  ⏱️ Calcul du temps
  d'exécution
end note

P --> L : Result
deactivate P

L -->] : <color:green><b>Result</b></color>
deactivate L

@enduml
```

### Conclusion

Les Pipeline Behaviors transforment MediatR d'un simple médiateur en un puissant moteur de flux de travail. En séparant
la logique technique (logging, validation, performance) de la logique métier (le handler), vous obtenez un code :

- **Plus lisible** : Vos handlers ne font que leur travail métier.
- **Plus maintenable** : Une modification de la stratégie de logging se fait à un seul endroit.
- **Plus robuste** : Il est impossible d'oublier de valider une commande si le pipeline s'en occupe automatiquement.

Dans le prochain chapitre, nous verrons comment mettre tout cela en pratique dans un projet réel avec Docker et
PostgreSQL.

## TP Final : Système de Gestion d'Inventaire en Architecture CQRS

Ce TP a pour objectif de synthétiser l'ensemble des notions abordées dans le module. Vous allez construire une micro-API de gestion de produits en utilisant C#, MediatR pour le pattern CQRS, et PostgreSQL hébergé dans un conteneur Docker.

### Objectifs du TP

<deflist>
<def title="CQRS">
Command Query Responsibility Segregation : Séparation des lectures et des écritures.
</def>
<def title="MediatR">
Bibliothèque implémentant le pattern Mediator pour découpler les composants.
</def>
<def title="FluentValidation">
Bibliothèque de validation de données par règles typées.
</def>
</deflist>

Au terme de ce TP, vous aurez mis en place :
- Une infrastructure de base de données isolée avec Docker.
- Un flux complet de création de données (Command) avec validation et logging.
- Un flux de lecture (Query) optimisé.
- Un pipeline de monitoring des performances.

---

### Énoncé du TP

#### Étape 1 : Préparation de l'infrastructure (Docker)

L'objectif est de simuler un environnement de production en utilisant Docker pour héberger votre base de données PostgreSQL.

<procedure>
<step>Créez un fichier <code>docker-compose.yml</code> à la racine de votre projet.</step>
<step>Configurez un service <code>db</code> utilisant l'image <code>postgres:latest</code>.</step>
<step>Définissez les variables d'environnement pour le mot de passe et le nom de la base (<code>inventory_db</code>).</step>
<step>Créez un script SQL nommé <code>init.sql</code> pour créer une table <code>products</code>.</step>
</procedure>

#### Étape 2 : Modèle de données et SQL

La table `products` doit contenir les colonnes suivantes :
- `id` : clé primaire (Auto-incrément).
- `name` : texte (non nul).
- `sku` : Stock Keeping Unit, identifiant unique métier (non nul).
- `price` : décimal (supérieur à 0).
- `stock_quantity` : entier (supérieur ou égal à 0).

#### Étape 3 : Implémentation de la partie écriture (Command)

Vous devez implémenter la création d'un produit.

1.  Créez une commande `CreateProductCommand`.
2.  Ajoutez une validation avec FluentValidation : le `sku` doit respecter un format précis (ex: 3 lettres suivies de 5 chiffres).
3.  Implémentez le `CreateProductHandler`. Ce handler doit insérer les données en base.

#### Étape 4 : Implémentation de la partie lecture (Query)

Vous devez implémenter la récupération d'un produit par son ID.

1.  Créez une requête `GetProductByIdQuery`.
2.  Implémentez le handler associé. Pour la lecture, nous n'utiliserons pas de logique complexe, juste une récupération directe.

#### Étape 5 : Pipelines transverses

Mettez en place deux Pipeline Behaviors :
1.  **LoggingBehavior** : Affiche dans la console le nom de chaque commande exécutée.
2.  **PerformanceBehavior** : Mesure le temps d'exécution et affiche un avertissement si le handler met plus de 200ms.

---

### Correction du TP {collapsible='true'}

#### 1. Configuration Docker et SQL

Fichier `docker-compose.yml` :

```yaml
version: '3.8'
services:
  db:
    image: postgres:latest
    container_name: inventory_postgres
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: password123
      POSTGRES_DB: inventory_db
    ports:
      - "5432:5432"
    volumes:
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
```

Fichier `init.sql` (Syntaxe PostgreSQL) :

```sql
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    sku VARCHAR(50) UNIQUE NOT NULL,
    price DECIMAL(10, 2) NOT NULL CHECK (price > 0),
    stock_quantity INTEGER NOT NULL DEFAULT 0
);

-- Insertion d'un jeu d'essai
INSERT INTO products (name, sku, price, stock_quantity)
VALUES ('Ecran 27 pouces', 'SCR-12345', 299.99, 10);
```

#### 2. Diagramme d'architecture du TP

Le diagramme suivant montre comment les composants vont interagir au sein de votre application C#.

```plantuml
@startuml
skinparam componentStyle rectangle

package "Web API" {
    [ProductsController]
}

package "Application Logic (MediatR)" {
    [LoggingBehavior] --> [PerformanceBehavior]
    [PerformanceBehavior] --> [ValidationBehavior]
    [ValidationBehavior] --> [Command/Query Handler]
}

package "Infrastructure" {
    database "PostgreSQL" as DB
}

[ProductsController] ..> [LoggingBehavior] : IMediator.Send()
[Command/Query Handler] ..> DB : Npgsql / Dapper
@enduml
```

#### 3. Implémentation C# (Modèles et MediatR)

<tabs>
<tab title="Commands">

```c#
// Commande pour créer un produit
public record CreateProductCommand(
    string Name, 
    string Sku, 
    decimal Price, 
    int Stock) : IRequest<int>;

// Handler pour la création
public class CreateProductHandler : IRequestHandler<CreateProductCommand, int>
{
    // Note : Dans un vrai projet, on injecterait une IDbConnection
    public async Task<int> Handle(
        CreateProductCommand request, 
        CancellationToken cancellationToken)
    {
        // Simulation de l'insertion SQL
        Console.WriteLine($"Insertion du produit {request.Sku} en base...");
        return 1; // Retourne l'ID généré
    }
}
```

</tab>
<tab title="Queries">

```c#
// DTO pour la vue
public record ProductDto(int Id, string Name, string Sku, decimal Price);

// Requête de lecture
public record GetProductByIdQuery(int Id) : IRequest<ProductDto>;

// Handler pour la lecture
public class GetProductByIdHandler : IRequestHandler<GetProductByIdQuery, ProductDto>
{
    public async Task<ProductDto> Handle(
        GetProductByIdQuery request, 
        CancellationToken cancellationToken)
    {
        // Simulation de la lecture SQL optimisée
        return new ProductDto(request.Id, "Produit simulé", "SKU-000", 99.99m);
    }
}
```

</tab>
<tab title="Validation">

```c#
public class CreateProductValidator : AbstractValidator<CreateProductCommand>
{
    public CreateProductValidator()
    {
        RuleFor(x => x.Name).NotEmpty();
        RuleFor(x => x.Price).GreaterThan(0);
        // Expression régulière : 3 lettres majuscules, un tiret, 5 chiffres
        RuleFor(x => x.Sku).Matches(@"^[A-Z]{3}-\d{5}$")
            .WithMessage("Le SKU doit être au format AAA-12345");
    }
}
```

</tab>
</tabs>

#### 4. Configuration du Pipeline (Program.cs)

Voici comment assembler tous les composants pour qu'ils fonctionnent de manière fluide.

```c#
var builder = WebApplication.CreateBuilder(args);

// Enregistrement de FluentValidation
builder.Services.AddValidatorsFromAssembly(typeof(Program).Assembly);

// Configuration de MediatR avec les Behaviors dans l'ordre
builder.Services.AddMediatR(cfg => {
    cfg.RegisterServicesFromAssembly(typeof(Program).Assembly);
    
    // Ordre : Logging -> Performance -> Validation
    cfg.AddOpenBehavior(typeof(LoggingBehavior<,>));
    cfg.AddOpenBehavior(typeof(PerformanceBehavior<,>));
    cfg.AddOpenBehavior(typeof(ValidationBehavior<,>));
});

builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();
app.Run();
```

#### 5. Le Contrôleur API

Grâce à MediatR, le contrôleur est extrêmement simple et ne change jamais, quelle que soit la complexité de la logique métier.

```c#
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IMediator _mediator;

    public ProductsController(IMediator mediator)
    {
        _mediator = mediator;
    }

    [HttpPost]
    public async Task<ActionResult<int>> Create(CreateProductCommand command)
    {
        // Le médiateur s'occupe de trouver le handler et d'exécuter les behaviors
        var id = await _mediator.Send(command);
        return Ok(id);
    }

    [HttpGet("{id}")]
    public async Task<ActionResult<ProductDto>> Get(int id)
    {
        var result = await _mediator.Send(new GetProductByIdQuery(id));
        return result != null ? Ok(result) : NotFound();
    }
}
```

<tip>
Pour tester ce TP, lancez d'abord votre conteneur avec <code>docker-compose up -d</code>, puis exécutez votre application .NET. Utilisez un outil comme Postman ou Swagger pour envoyer une requête POST avec un SKU invalide et observez comment le pipeline bloque la requête avant d'atteindre le Handler.
</tip>

## Synthèse du module et auto-évaluation

Félicitations ! Vous venez de franchir une étape majeure dans votre parcours de concepteur développeur. En maîtrisant le pattern CQRS (Command Query Responsibility Segregation) et le médiateur MediatR, vous avez appris à transformer une application monolithique "fourre-tout" en un système modulaire, robuste et évolutif.

Imaginez que vous êtes passé d'un petit restaurant où le chef fait tout (prend les commandes, cuisine, fait la vaisselle, encaisse) à une brigade de cuisine professionnelle où chaque poste est spécialisé. Cette organisation permet de gérer beaucoup plus de clients sans sacrifier la qualité.

Ce que vous devez retenir :
- **CQRS** n'est pas qu'une séparation de fichiers, c'est une séparation d'intentions. On ne traite pas une modification (écriture) comme une simple consultation (lecture).
- **MediatR** agit comme un chef d'orchestre. Il permet à vos contrôleurs de rester "maigres" en déléguant toute la logique métier à des Handlers isolés.
- **Les Pipelines** sont vos meilleurs alliés pour automatiser les tâches répétitives comme la validation et le logging, garantissant que votre code métier reste pur et lisible.

L'utilisation de **Docker** pour isoler votre base de données PostgreSQL vous donne enfin la flexibilité nécessaire pour tester vos schémas de lecture et d'écriture dans un environnement proche de la production.

---

### Auto-évaluation

Testez vos connaissances sur l'architecture CQRS et MediatR. Prenez le temps de répondre avant de consulter les corrections.

#### Questions à choix multiple (QCM)

**1. Dans une architecture CQRS, quel est le rôle principal d'une Query ?**
- A. Modifier l'état du système et retourner un objet complexe.
- B. Valider les données envoyées par l'utilisateur avant l'insertion.
- C. Récupérer des données sans provoquer d'effets de bord sur le système.
- D. Gérer les transactions de la base de données PostgreSQL.

**2. Quel est l'avantage principal de l'utilisation du pattern Mediator via MediatR ?**
- A. Augmenter la vitesse d'exécution du code SQL.
- B. Réduire le couplage direct entre l'émetteur d'une requête et son récepteur.
- C. Remplacer totalement Entity Framework par Dapper.
- D. Créer automatiquement des conteneurs Docker pour l'application.

**3. Dans un Pipeline Behavior MediatR, à quoi sert l'appel à `await next()` ?**
- A. À terminer immédiatement l'exécution de la requête en cours.
- B. À passer la main au comportement suivant ou au Handler final.
- C. À redémarrer le chronomètre du PerformanceBehavior.
- D. À annuler la transaction en cours en cas d'erreur.

**4. Quelle est la bonne pratique concernant le retour d'une Command ?**
- A. Retourner l'intégralité de l'objet métier mis à jour avec toutes ses relations.
- B. Ne rien retourner ou retourner seulement une information minimale (ex: un ID ou un booléen).
- C. Retourner une vue HTML complète pour l'interface utilisateur.
- D. Les Commands ne peuvent pas avoir de type de retour dans MediatR.

**5. Où doit-on idéalement placer la logique de validation des formats de données (ex: format d'un SKU) ?**
- A. Directement dans le constructeur du contrôleur API.
- B. Dans un Pipeline Behavior utilisant FluentValidation.
- C. Uniquement dans les contraintes CHECK de la base de données PostgreSQL.
- D. Dans le script `docker-compose.yml`.

#### Questions ouvertes

1. Expliquez pourquoi l'utilisation d'un modèle de données unique pour la lecture et l'écriture peut devenir problématique dans une application à forte charge.
2. Décrivez le flux d'une requête MediatR, de l'appel dans le contrôleur jusqu'à l'exécution du Handler, en incluant un Pipeline Behavior.
3. Quel est l'intérêt d'utiliser un `PerformanceBehavior` global plutôt que d'ajouter des chronomètres manuellement dans chaque méthode de service ?

---

### Correction de l'auto-évaluation {collapsible="true"}

#### Réponses aux QCM

1. **Réponse C** : Une Query (requête) est par définition une opération de lecture pure. Elle ne doit jamais modifier les données (pas d'effets de bord).
2. **Réponse B** : Le médiateur supprime la dépendance directe. Le contrôleur ne connaît pas le Handler, il connaît seulement le message (Request).
3. **Réponse B** : `next()` est un délégué qui permet de continuer la chaîne de responsabilité. Si vous ne l'appelez pas, le Handler ne sera jamais exécuté.
4. **Réponse B** : Pour respecter la séparation des responsabilités, une commande doit confirmer l'action. Si l'on veut les données complètes, on utilise ensuite une Query.
5. **Réponse B** : Centraliser la validation dans un behavior permet de garantir que le Handler ne reçoit que des données valides, sans polluer le code métier.

#### Réponses aux questions ouvertes

**1. Problème du modèle unique**
Le modèle unique (souvent une entité EF Core) est optimisé pour la cohérence des données. En lecture, on a souvent besoin de données provenant de plusieurs tables (jointures). Utiliser le modèle d'écriture oblige à charger des objets lourds et complexes, ce qui ralentit les performances. CQRS permet d'avoir des DTO de lecture "plats" et optimisés, distincts des modèles d'écriture riches en logique métier.

**2. Flux d'une requête MediatR**
Le contrôleur appelle `_mediator.Send(command)`. Le médiateur identifie les `IPipelineBehavior` enregistrés. Il exécute le premier behavior (ex: Logging). Ce behavior appelle `next()`, ce qui déclenche le behavior suivant (ex: Validation). Si la validation réussit, `next()` est appelé et le `IRequestHandler` correspondant est enfin exécuté. Une fois le Handler terminé, la réponse "remonte" à travers les behaviors (permettant au chronomètre du PerformanceBehavior de s'arrêter) jusqu'au contrôleur.

**3. Intérêt du PerformanceBehavior**
La centralisation permet de respecter le principe DRY (Don't Repeat Yourself). Au lieu d'avoir des centaines de lignes de code de monitoring éparpillées, vous avez une seule classe de 20 lignes qui couvre 100% de votre application. Cela facilite la maintenance : si vous voulez changer le seuil d'alerte de 500ms à 200ms, vous ne modifiez qu'un seul fichier.

```c#
// Exemple concis de PerformanceBehavior
public async Task<TResponse> Handle(TRequest request, 
    RequestHandlerDelegate<TResponse> next, 
    CancellationToken ct)
{
    var sw = Stopwatch.StartNew();
    try {
        return await next();
    }
    finally {
        if (sw.ElapsedMilliseconds > 200)
            _logger.LogWarning("Lenteur détectée");
    }
}
```