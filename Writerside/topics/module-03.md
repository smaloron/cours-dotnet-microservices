# Clean Architecture

Dans le monde du développement logiciel, nous sommes souvent confrontés à un défi majeur : la gestion de la complexité
sur le long terme. Au début d'un projet, tout semble simple et rapide. Cependant, à mesure que les fonctionnalités
s'ajoutent, le code devient souvent une "grande boule de boue" (Big Ball of Mud) où une modification dans la base de
données peut casser l'affichage de l'utilisateur, ou bien où le changement d'une règle métier nécessite de modifier des
contrôleurs API et des scripts SQL.

Avez-vous déjà ressenti cette frustration de ne plus oser modifier une ligne de code par peur de déclencher une réaction
en chaîne imprévue ?

Le concept de Clean Architecture, popularisé par Robert C. Martin (connu sous le nom de Uncle Bob) en 2012, apporte une
réponse structurée à ce problème. Elle s'inspire de concepts plus anciens comme l'Architecture Hexagonale (Alistair
Cockburn) et l'Architecture en Oignon (Jeffrey Palermo). Son principe fondamental est simple, mais puissant : séparer la
logique métier des détails techniques.

L'intérêt majeur de cette approche est de rendre votre application :

1. **Indépendante des frameworks** : Le cœur de votre métier ne doit pas dépendre d'une bibliothèque tierce ou d'un
   outil spécifique.
2. **Testable** : Vous pouvez valider vos règles métier sans avoir besoin d'une base de données, d'un serveur web ou de
   n'importe quel élément externe.
3. **Indépendante de l'interface utilisateur** : Vous pouvez passer d'une interface Web à une interface console ou
   mobile sans toucher à la logique interne.
4. **Indépendante de la base de données** : Votre métier ne sait pas s'il est stocké dans PostgreSQL, SQL Server ou un
   simple fichier JSON.

Imaginez que vous concevez un moteur de voiture. La Clean Architecture consiste à faire en sorte que ce moteur puisse
fonctionner aussi bien dans un châssis de berline que dans un camion, et qu'il puisse être testé sur un banc d'essai
sans même avoir besoin de roues ou d'un tableau de bord.

Dans ce module, nous allons décomposer cette architecture en quatre couches distinctes et apprendre à les implémenter en
C# afin de produire un code robuste, évolutif et professionnel.

```plantuml
@startuml
skinparam handwritten false
skinparam monochrome true
skinparam packageStyle rectangle
skinparam shadowing false

package "Présentation (API)" #F9F9F9 {
}

package "Infrastructure" #E2E2E2 {
}

package "Application" #C0C0C0 {
}

package "Domaine" #808080 {
}

"Présentation (API)" --> "Application"
"Infrastructure" --> "Application"
"Application" --> "Domaine"

note right of "Domaine"
  Cœur métier
  Zéro dépendance
end note

note right of "Application"
  Cas d'utilisation
  Orchestration
end note

@enduml
```

### Objectifs du module

Au terme de ce module, vous serez capable de :

- Structurer une solution .NET en suivant les principes de séparation des couches de la Clean Architecture.
- Concevoir un Domaine riche en utilisant des Entités et des `Value Objects (Objets de Valeur) immuables.
- Implémenter des Cas d'Utilisation (Use Cases) isolés au sein de la couche Application.
- Configurer la persistance des données avec Entity Framework Core dans la couche Infrastructure en respectant
  l'inversion de dépendance.
- Exposer des fonctionnalités métier via des points d'entrée API minimalistes et sécurisés.
- Mettre en place une gestion globale des erreurs et une validation automatique des données entrantes.

## 1. Définition de la Couche Domaine

Cette première partie se concentre sur le cœur de votre système : le Domaine. Imaginez que vous construisez un jeu de
société complexe. Avant de décider si la boîte sera en carton ou en plastique (Infrastructure), ou comment les joueurs
vont interagir avec le plateau (Interface), vous devez définir les règles immuables : comment on gagne, ce qu'un joueur
a le droit de faire, et ce qu'est un pion. C'est précisément le rôle de la couche Domaine.

L'utilité fondamentale de cette couche est de protéger votre logique métier contre les changements technologiques. Si
vous décidez de changer de base de données, vos règles métier ne doivent pas bouger d'un iota.

Dans cette section, nous allons explorer les briques de base qui constituent un modèle de domaine riche et robuste.

### 1.1 Les Entités et l'Identité {id="notion-1.1"}

Avez-vous déjà remarqué que deux personnes peuvent porter exactement le même nom et le même prénom, tout en étant deux
individus distincts ? Ce qui les différencie, c'est leur identité (comme un numéro de sécurité sociale).

Comment représenter un objet qui a un cycle de vie et que l'on doit suivre dans le temps ? C'est le rôle de l'Entité.
Une **Entity** est un objet défini non pas par ses attributs, mais par un identifiant unique et continu.

```plantuml
@startuml
skinparam handwritten false
skinparam monochrome true
skinparam shadowing false

class Member {
    - Guid _id
    - string _firstName
    - string _lastName
    + Member(Guid id, string firstName, string lastName)
    + void UpdateName(string newFirstName, string newLastName)
}
@enduml
```

```c#
public abstract class Entity
{
    // Identifiant unique universel
    public Guid Id { get; protected set; }

    protected Entity(Guid id)
    {
        Id = id;
    }

}

public class Member : Entity
{
public string FirstName { get; private set; }
public string LastName { get; private set; }

    public Member(Guid id, string firstName, string lastName) 
        : base(id)
    {
        // Validation basique dans le constructeur
        if (string.IsNullOrWhiteSpace(firstName))
            throw new ArgumentException("Le prénom est requis");

        FirstName = firstName;
        LastName = lastName;
    }

    // Une entité expose des méthodes métier, pas juste des setters
    public void Rename(string newFirstName, string newLastName)
    {
        FirstName = newFirstName;
        LastName = newLastName;
    }

}
```

<deflist>
<def title="Encapsulation">
Le fait de mettre les setters en 'private' empêche de modifier l'objet n'importe comment depuis l'extérieur. On force l'utilisation de méthodes métier explicites.
</def>
<def title="Guid">
Globally Unique Identifier. Un identifiant de 128 bits quasi-certain d'être unique au monde, idéal pour les systèmes distribués.
</def>
</deflist>

#### **Exercice 1 :** Créez une classe `Product` qui hérite de `Entity`. Elle doit avoir un nom et une quantité en

stock.
Empêchez la quantité d'être négative.

#### **Correction exercice 1** {collapsible='true'}

```c#
public class Product : Entity
{
    public string Name { get; private set; }
    public int StockQuantity { get; private set; }

    public Product(Guid id, string name, int initialStock) : base(id)
    {
        if (initialStock < 0) throw new Exception("Stock invalide");
        Name = name;
        StockQuantity = initialStock;
    }

    public void RemoveStock(int amount)
    {
        if (amount > StockQuantity) throw new Exception("Stock insuffisant");
        StockQuantity -= amount;
    }
}
```

### 1.2 Les Objets de Valeur (Value Objects) {id="notion-1.2"}

Imaginez un billet de 20 euros. Si vous l'échangez contre un autre billet de 20 euros, cela n'a aucune importance pour
vous. Pourquoi ? Parce que ce billet n'a pas d'identité propre dans votre portefeuille ; seule sa valeur compte.

Un **Value Object** est un objet qui n'a pas d'identité. Il est défini uniquement par ses propriétés. S'il a les mêmes
valeurs, c'est le même objet. Ils sont **immuables** : on ne change pas leur valeur, on en crée un nouveau si
nécessaire.

<tabs>
<tab title="Concept C#">

```c#
public record Address(
    string Street, 
    string City, 
    string ZipCode);

// En C#, 'record' est parfait pour les Value Objects
// car il gère l'égalité par valeur automatiquement.
```

</tab>
<tab title="Exemple avec Validation">

```c#
public record Money
{
    public decimal Amount { get; init; }
    public string Currency { get; init; }

    public Money(decimal amount, string currency)
    {
        if (amount < 0) 
            throw new ArgumentException("Montant négatif interdit");
        
        Amount = amount;
        Currency = currency;
    }

}
```

</tab>
</tabs>

<tip>
Utilisez les Value Objects pour tout ce qui est plus complexe qu'une simple chaîne de caractères : adresses, prix, plages de dates, numéros de téléphone.
</tip>

### 1.3 Les Exceptions de Domaine {id="notion-1.3"}

Lorsqu'un arbitre siffle une faute au football, il n'arrête pas le match parce que le serveur de la FIFA est en panne.
Il l'arrête parce qu'une règle du jeu a été enfreinte.

Les **Domain Exceptions** sont des erreurs qui concernent les règles métier, pas la technique. On les utilise pour
signaler que le système refuse de faire une action car elle violerait une règle.

```c#
public class DomainException : Exception
{
    public DomainException(string message) : base(message) { }
}

public class InsufficientFundsException : DomainException
{
public InsufficientFundsException()
: base("Le solde du compte est insuffisant pour cette opération.") { }
}
```

### 1.4 Les Interfaces de Dépôts (Repositories) {id="notion-1.4"}

Imaginez que vous commandez un livre. Vous vous fichez de savoir si le magasin le prend dans une étagère en bois ou s'il
utilise un robot dans un entrepôt géant. Tout ce que vous voulez, c'est que le contrat "Donne moi le livre avec cet
ISBN" soit rempli.

Dans le Domaine, on définit des **Interfaces**. On dit "J'ai besoin d'un moyen de sauvegarder un Membre", mais on ne dit
pas comment (SQL, NoSQL, Fichier).

```plantuml
@startuml
skinparam monochrome true
interface IMemberRepository {
    + GetById(Guid id) : Member
    + Add(Member member) : void
    + SaveChanges() : void
}
@enduml
```

### 1.5 Les Événements de Domaine (Domain Events) {id="notion-1.5"}

Quand une commande est payée, plusieurs choses doivent se passer : le stock doit être diminué, un email de confirmation
doit partir, et le service comptabilité doit être prévenu. Plutôt que de tout coder au même endroit, on lance une
alerte : "L'événement 'CommandePayée' a eu lieu !".

Un **Domain Event** est un message qui décrit quelque chose qui s'est passé dans le passé au sein du domaine.

```c#
public interface IDomainEvent { }

public record OrderPlacedEvent(Guid OrderId, DateTime OccurredOn) : IDomainEvent;
```

---

### Exercice ambitieux : Le Système de Bibliothèque {id="exercice-partie-1"}

**Énoncé :**
Vous devez modéliser le cœur d'un système de gestion de bibliothèque.

1. Créez un Value Object `ISBN` qui valide qu'une chaîne n'est pas vide.
2. Créez une Entité `Book` possédant un `ISBN`, un titre et un statut (Disponible ou Emprunté).
3. Ajoutez une méthode métier `Borrow()` dans `Book`. Si le livre est déjà emprunté, levez une
   `BookAlreadyBorrowedException`.
4. Définissez l'interface `IBookRepository`.

#### **Correction de l'exercice** {collapsible='true'}

```c#

// 1. Value Object
public record Isbn
{
    public string Value { get; init; }
    public Isbn(string value)
    {
        if (string.IsNullOrWhiteSpace(value)) 
            throw new DomainException("ISBN invalide");
        Value = value;
    }
}

// 3. Exception
public class BookAlreadyBorrowedException : DomainException
{
public BookAlreadyBorrowedException() : base("Livre déjà emprunté") { }
}

// 2. Entity
public class Book : Entity
{
public Isbn Isbn { get; private set; }
public string Title { get; private set; }
public bool IsBorrowed { get; private set; }

    public Book(Guid id, Isbn isbn, string title) : base(id)
    {
        Isbn = isbn;
        Title = title;
        IsBorrowed = false;
    }

    public void Borrow()
    {
        if (IsBorrowed) throw new BookAlreadyBorrowedException();
        IsBorrowed = true;
    }

}

// 4. Interface
public interface IBookRepository
{
Task<Book?> GetByIsbnAsync(Isbn isbn);
Task AddAsync(Book book);
}

```

### Conclusion de la Partie 1

La couche Domaine est le sanctuaire de votre application. En isolant vos règles métier dans des Entités et des Value
Objects, vous créez un code qui est à la fois une documentation vivante de votre métier et une forteresse contre les
bugs techniques. Souvenez-vous : le Domaine ne connaît rien de la base de données ou de l'Internet. Il ne connaît que le
Métier.

## 2. La Couche Application : Les Cas d'Utilisation

Imaginez que vous avez tous les ingrédients de qualité (le Domaine) pour cuisiner un plat exceptionnel. Cependant, les
ingrédients ne se cuisinent pas tout seuls. Il vous faut une recette qui dise : "Prends la viande, fais-la d'abord
dorer, puis ajoute les légumes."

La couche **Application** est cette recette. Elle ne sait pas quel type de poêle vous utilisez (Infrastructure), mais
elle orchestre le mouvement des ingrédients pour réaliser un objectif précis. C'est ici que nous définissons ce que l'
utilisateur peut concrètement faire avec notre système.

Dans cette section, nous allons voir comment transformer une intention utilisateur en une action coordonnée sur notre
domaine.

### 2.1 Les Cas d'Utilisation (Use Cases) {id="notion-2.1"}

Avez-vous déjà observé un chef d'orchestre ? Il ne joue d'aucun instrument pendant le concert. Son rôle est de s'assurer
que le violoniste et le pianiste commencent exactement au bon moment.

En Clean Architecture, un **Use Case** (ou Cas d'Utilisation) est un chef d'orchestre. Il reçoit une demande, va
chercher les entités nécessaires dans le dépôt (Repository), appelle les méthodes de ces entités, et sauvegarde le
résultat.

```plantuml
@startuml
skinparam monochrome true
participant "Application" as A
participant "Repository" as R
participant "Domain Entity" as E

A -> R : GetById(id)
R -> A : Return Entity
A -> E : PerformAction()
E -> A : Done
A -> R : SaveChanges()
@enduml
```

```c#
public class BorrowBookUseCase
{
    private readonly IBookRepository _repository;

    public BorrowBookUseCase(IBookRepository repository)
    {
        _repository = repository;
    }

    public async Task ExecuteAsync(Guid bookId)
    {
        // 1. Récupération
        var book = await _repository.GetByIdAsync(bookId);
        
        if (book == null) throw new Exception("Livre introuvable");

        // 2. Action métier (définie dans le domaine)
        book.Borrow();

        // 3. Persistance
        await _repository.UpdateAsync(book);
    }

}
```

### 2.2 Les DTOs (Data Transfer Objects) {id="notion-2.2"}

Imaginez que vous postulez pour un emploi. Vous n'envoyez pas votre personne physique par la poste ; vous envoyez un
CV (un document contenant uniquement les données nécessaires).

Un **DTO** est un objet simple (souvent un `record` en C#) utilisé pour transporter des données entre l'API et la couche
Application. On ne veut jamais exposer nos Entités de domaine directement à l'extérieur pour ne pas coupler notre
logique interne au monde externe.

```c#
// DTO d'entrée (Request)
public record CreateBookRequest(string Title, string Isbn);

// DTO de sortie (Response)
public record BookResponse(Guid Id, string Title, bool IsBorrowed);
```

<note>
Les DTOs ne contiennent aucune logique. Ce sont des sacs de données.
</note>

### 2.3 La Validation Applicative {id="notion-2.3"}

Avant d'entrer dans une zone sécurisée, un garde vérifie que vous avez bien une pièce d'identité et qu'elle est au bon
format. Il ne vérifie pas si vous êtes une "bonne personne" (ça, c'est le métier), il vérifie juste le document.

Nous utilisons **FluentValidation** pour vérifier que les DTOs entrants sont corrects (titre non vide, format d'email
valide, etc.) avant même de toucher au domaine.

```c#
using FluentValidation;

public class CreateBookValidator : AbstractValidator<CreateBookRequest>
{
public CreateBookValidator()
{
RuleFor(x => x.Title)
.NotEmpty().WithMessage("Le titre est obligatoire")
.MaximumLength(100);

        RuleFor(x => x.Isbn)
            .Length(13).WithMessage("L'ISBN doit faire 13 caractères");
    }

}
```

### 2.4 Le Mapping {id="notion-2.4"}

Lorsque vous passez d'une langue à une autre, vous avez besoin d'un traducteur qui prend les concepts de l'un pour les
mettre dans les mots de l'autre.

Le **Mapping** consiste à copier les données d'une Entité vers un DTO. Faire cela manuellement est fastidieux. Des
outils comme **Mapster** ou **AutoMapper** automatisent ce processus.

```c#
// Exemple avec Mapster
public BookResponse Handle(Book book)
{
    // On projette l'entité vers le DTO de réponse
    return book.Adapt<BookResponse>();
}
```

#### **Exercice 2 :** Créez un DTO `UserResponse` avec `Id` et `FullName`. Écrivez une méthode manuelle qui

transforme une
entité `Member` (vue en partie 1) en ce DTO.

#### **Correction exercice 2** {collapsible='true'}

```c#
public record UserResponse(Guid Id, string FullName);

public UserResponse MapToResponse(Member member)
{
return new UserResponse(
member.Id,
$"{member.FirstName} {member.LastName}"
);
}
```

### 2.5 Interfaces de Services Externes {id="notion-2.5"}

Si votre recette dit "envoie un message de confirmation", elle ne doit pas préciser si c'est par pigeon voyageur, par
mail ou par SMS.

La couche Application définit des interfaces pour les services dont elle a besoin, mais qui ne sont pas du domaine (
infrastructure).

```c#
public interface IEmailService
{
    Task SendWelcomeEmailAsync(string email, string name);
}
```

---

### Exercice ambitieux : Création d'un Membre {id="exercice-partie-2"}

**Énoncé :**
Implémentez le cas d'utilisation "Enregistrer un nouveau membre".

1. Créez le DTO `RegisterMemberRequest` (FirstName, LastName, Email).
2. Créez le validateur FluentValidation pour ce DTO.
3. Créez la classe `RegisterMemberHandler`. Elle doit :
    - Vérifier si l'email n'est pas déjà utilisé (via `IMemberRepository`).
    - Créer l'entité `Member`.
    - Sauvegarder.
    - Envoyer un mail de bienvenue via `IEmailService`.

#### **Correction de l'exercice** {collapsible='true'}

```c#
public record RegisterMemberRequest(
    string FirstName, 
    string LastName, 
    string Email);

public class RegisterMemberHandler
{
private readonly IMemberRepository _repository;
private readonly IEmailService _emailService;

    public RegisterMemberHandler(
        IMemberRepository repository, 
        IEmailService emailService)
    {
        _repository = repository;
        _emailService = emailService;
    }

    public async Task HandleAsync(RegisterMemberRequest request)
    {
        // On pourrait ajouter une validation ici
        
        var member = new Member(
            Guid.NewGuid(), 
            request.FirstName, 
            request.LastName
        );

        await _repository.AddAsync(member);
        await _emailService.SendWelcomeEmailAsync(
            request.Email, 
            request.FirstName
        );
    }

}
```

### Conclusion de la Partie 2

La couche Application est le ciment de votre architecture. Elle transforme les intentions de vos utilisateurs en actions
concrètes sur votre Domaine. En utilisant des DTOs et des interfaces, elle garantit que votre logique métier reste
isolée et pure, tout en orchestrant des processus complexes comme la validation et les appels de services externes.

## 3. La Couche Infrastructure : Les Détails Techniques

La couche **Infrastructure** est le bras armé de votre application. Si le Domaine est le cerveau (les règles) et
l'Application le système nerveux (l'orchestration), l'Infrastructure représente les muscles et les outils : la base de
données, le serveur de mail, le système de fichiers ou les API tierces.

L'utilité de cette couche est d'isoler toute la complexité technique et les dépendances vers des outils externes. En
concentrant la technique ici, vous permettez au reste de l'application de rester "pur" et facile à tester.

Dans cette section, nous allons transformer nos interfaces abstraites en outils concrets et performants.

### 3.1 Persistance avec Entity Framework Core {id="notion-3.1"}

Imaginez un traducteur qui travaille dans un tribunal. D'un côté, un témoin parle une langue ancienne (les Objets C#) et
de l'autre, le juge écrit dans un registre officiel (les tables SQL). Le traducteur doit s'assurer que chaque nuance est
conservée lors du passage de l'un à l'autre.

**Entity Framework Core (EF Core)** joue ce rôle de traducteur (ORM - Object Relational Mapper). Il fait le pont entre
vos entités de domaine et votre base de données **PostgreSQL**.

```plantuml
@startuml
skinparam monochrome true
package "Domain" {
    class Member <<Entity>>
}
package "Infrastructure" {
    class ApplicationDbContext <<DbContext>>
    class MemberConfiguration <<Mapping>>
}
ApplicationDbContext o-- MemberConfiguration
MemberConfiguration ..> Member : maps
@enduml
```

<tabs>
<tab title="Mapping C# (Fluent API)">

```c#
public class MemberConfiguration : IEntityTypeConfiguration<Member>
{
    public void Configure(EntityTypeBuilder<Member> builder)
    {
        builder.ToTable("members");
        builder.HasKey(m => m.Id);

        builder.Property(m => m.FirstName)
            .IsRequired()
            .HasMaxLength(50);
            
        builder.Property(m => m.LastName)
            .IsRequired()
            .HasMaxLength(50);
    }

}
```

</tab>
<tab title="SQL (PostgreSQL)">

```sql
-- Structure générée par EF Core pour Postgresql
CREATE TABLE IF NOT EXISTS members
(
    id
    UUID
    PRIMARY
    KEY,
    first_name
    VARCHAR
(
    50
) NOT NULL,
    last_name VARCHAR
(
    50
) NOT NULL
    );
```

</tab>
</tabs>

> **Exercice 3 :** Écrivez le code SQL pour créer une table `products` correspondant à l'entité `Product` (Id, Name,
> StockQuantity).
>
> **Correction exercice 3** {collapsible='true'}
>
> ```sql
> CREATE TABLE products (
>     id UUID PRIMARY KEY,
>     name VARCHAR(100) NOT NULL,
>     stock_quantity INTEGER NOT NULL DEFAULT 0,
>     CONSTRAINT chk_stock_positive CHECK (stock_quantity >= 0)
> );
> ```

### 3.2 Implémentation des Repositories {id="notion-3.2"}

Imaginez un bibliothécaire à qui vous donnez une liste de courses. Il connaît parfaitement l'organisation des
rayonnages, sait quels livres sont en réserve et comment utiliser l'échelle pour atteindre le sommet. Vous, vous voulez
juste votre livre.

L'implémentation du **Repository** dans l'Infrastructure utilise le `DbContext` pour effectuer les opérations réelles
sur la base de données, tout en respectant l'interface définie dans le Domaine.

```c#
public class SqlMemberRepository : IMemberRepository
{
    private readonly ApplicationDbContext _context;

    public SqlMemberRepository(ApplicationDbContext context)
    {
        _context = context;
    }

    public async Task<Member?> GetByIdAsync(Guid id)
    {
        return await _context.Members
            .FirstOrDefaultAsync(m => m.Id == id);
    }

    public async Task AddAsync(Member member)
    {
        await _context.Members.AddAsync(member);
        await _context.SaveChangesAsync();
    }

}
```

### 3.3 Services Externes : Mail et Stockage {id="notion-3.3"}

Imaginez que vous envoyez un colis. Vous déposez votre boîte au guichet de la poste. Vous ne savez pas si elle partira
par camion, par train ou par avion. Vous faites confiance au système postal pour utiliser le bon canal technique.

L'Infrastructure contient les implémentations pour communiquer avec le monde extérieur (SMTP pour les mails, Azure/AWS
pour le stockage).

```c#
public class SmtpEmailService : IEmailService
{
    public async Task SendWelcomeEmailAsync(string email, string name)
    {
        // Ici, on utiliserait une bibliothèque comme MailKit 
        // pour envoyer un vrai mail via un serveur SMTP.
        Console.WriteLine($"Mail envoyé à {email} : Bienvenue {name} !");
        await Task.CompletedTask;
    }
}
```

### 3.4 Sécurité et Identité {id="notion-3.4"}

Imaginez un vigile à l'entrée d'un immeuble de bureaux. Il vérifie votre badge, s'assure qu'il n'est pas périmé et
regarde à quels étages vous avez le droit d'accéder. Le vigile ne décide pas des règles de l'entreprise, il les applique
techniquement.

En .NET, on utilise souvent **ASP.NET Core Identity**. L'Infrastructure configure les magasins d'utilisateurs et les
jetons JWT (JSON Web Tokens).

<warning>
Ne stockez jamais de mots de passe en clair. Utilisez toujours des fonctions de hachage robustes (BCrypt, Argon2), ce que Identity fait par défaut.
</warning>

### 3.5 Caching avec Redis {id="notion-3.5"}

Imaginez que vous cuisinez souvent la même recette. Au lieu d'aller chercher le sel à la cave à chaque fois, vous en
gardez un petit pot sur votre plan de travail. C'est beaucoup plus rapide.

Le **Caching** consiste à stocker des données fréquemment consultées dans une mémoire ultra-rapide (comme Redis) pour
soulager la base de données principale.

```c#
// Exemple d'utilisation d'un cache distribué
public class CachedMemberRepository : IMemberRepository
{
    private readonly IMemberRepository _inner;
    private readonly IDistributedCache _cache;

    // Pattern Decorator : on enveloppe le repo SQL 
    // pour ajouter une couche de cache
    public async Task<Member?> GetByIdAsync(Guid id)
    {
        // Logique de récupération dans Redis...
        // Si absent, appel à _inner.GetByIdAsync(id)...
    }

}
```

---

### Exercice ambitieux : Persistance d'un Système de Bibliothèque {id="exercice-partie-3"}

**Énoncé :**
Vous allez mettre en place l'infrastructure pour le système de bibliothèque.

1. Configurez le mapping EF Core pour l'entité `Book` (vue en Partie 1). L'ISBN doit être stocké comme une simple chaîne
   de caractères (Conversion de valeur).
2. Implémentez `SqlBookRepository`.
3. Écrivez le fichier `docker-compose.yml` pour lancer une base de données PostgreSQL.

**Correction de l'exercice** {collapsible='true'}

<procedure>
<step>
Mapping EF Core avec conversion de Value Object :

```c#
public class BookConfiguration : IEntityTypeConfiguration<Book>
{
    public void Configure(EntityTypeBuilder<Book> builder)
    {
        builder.HasKey(b => b.Id);

        // On convertit le Value Object Isbn en string pour la DB
        builder.Property(b => b.Isbn)
            .HasConversion(
                isbn => isbn.Value,
                value => new Isbn(value))
            .HasMaxLength(13);
    }

}
```

</step>
<step>
Configuration Docker :

```yaml
version: '3.8'
services:
  db:
    image: postgres:latest
    environment:
      POSTGRES_DB: library_db
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: password123
    ports:
      - "5432:5432"
```

</step>
</procedure>

### Conclusion de la Partie 3

L'Infrastructure est la couche qui rend votre application "réelle". En séparant soigneusement l'implémentation
technique (SQL, SMTP, Docker) des interfaces, vous garantissez que votre application est interchangeable. Demain, si
vous passez de PostgreSQL à MongoDB, seule cette couche sera impactée. Votre métier, lui, restera intact.

## 4. La Couche API : Le Point d'Entrée

La couche **API (ou Présentation)** est la façade de votre bâtiment. Imaginez la réception d'un grand hôtel : c'est l'
unique point de contact pour les clients. Le réceptionniste ne fait pas le ménage et ne cuisine pas les repas ; il prend
les commandes, vérifie l'identité des clients et transmet les demandes aux bons services (la couche Application).

L'utilité de cette couche est de gérer la communication avec le monde extérieur (le Web). Elle s'occupe du protocole
HTTP, de la sécurité des accès et de la mise en forme des réponses pour que l'utilisateur (ou une application mobile)
comprenne ce qui s'est passé.

Dans cette section, nous allons voir comment exposer nos cas d'utilisation de manière professionnelle et sécurisée.

### 4.1 Points d'entrée (Endpoints) {id="notion-4.1"}

Imaginez un guichet de banque. Il y a une fente pour déposer des chèques et une autre pour retirer de l'argent. Chaque
fente a une fonction précise. Si vous essayez de retirer de l'argent par la fente des chèques, cela ne fonctionnera pas.

En ASP.NET Core, nous utilisons des **Contrôleurs** ou des **Minimal APIs** pour définir ces "fentes" (les routes). La
règle d'or est la simplicité : un contrôleur ne doit contenir aucune logique métier.

```plantuml
@startuml
skinparam monochrome true
participant "Client (Web)" as C
participant "Controller" as API
participant "Application Layer" as APP

C -> API : POST /api/books (JSON)
API -> APP : Call RegisterBookUseCase
APP -> API : Return Result
API -> C : 201 Created + Location
@enduml
```

```c#
[ApiController]
[Route("api/[controller]")]
public class BooksController : ControllerBase
{
    private readonly CreateBookHandler _handler;

    public BooksController(CreateBookHandler handler)
    {
        _handler = handler;
    }

    [HttpPost]
    public async Task<IActionResult> Create(CreateBookRequest request)
    {
        // On délègue tout le travail à la couche Application
        var bookId = await _handler.HandleAsync(request);

        // On retourne un code HTTP 201 (Créé)
        return CreatedAtAction(nameof(Get), new { id = bookId }, null);
    }

}
```

<tip>
Privilégiez les codes de retour HTTP explicites : 200 (OK), 201 (Created), 400 (Bad Request), 404 (Not Found).
</tip>

### 4.2 Middlewares et Gestion des Erreurs {id="notion-4.2"}

Imaginez un filet de sécurité sous un trapéziste. Si le trapéziste tombe (une erreur survient), le filet le rattrape
pour éviter une catastrophe. Le public (l'utilisateur) voit que quelque chose s'est passé, mais le spectacle ne s'arrête
pas dans le chaos.

Un **Middleware** est un composant qui intercepte toutes les requêtes. Nous l'utilisons pour attraper les exceptions n'
importe où dans notre code et les transformer en réponses JSON propres.

```c#
public class ExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;

    public ExceptionHandlingMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (DomainException ex)
        {
            // Erreur métier = 400 Bad Request
            context.Response.StatusCode = 400;
            await context.Response.WriteAsJsonAsync(new { error = ex.Message });
        }
        catch (Exception)
        {
            // Erreur technique inconnue = 500 Internal Server Error
            context.Response.StatusCode = 500;
            await context.Response.WriteAsJsonAsync(new { error = "Erreur interne" });
        }
    }

}
```

### 4.3 Injection de Dépendances (DI) {id="notion-4.3"}

Imaginez un standardiste qui connecte des fiches de téléphone. Quand une personne demande "le service comptabilité", le
standardiste sait exactement quelle fiche brancher sur quelle prise.

L'**Injection de Dépendances** est le mécanisme qui permet de lier nos interfaces (ex: `IBookRepository`) à leurs
implémentations concrètes (ex: `SqlBookRepository`). Tout cela se configure dans la classe `Program.cs`.

```c#
// Dans Program.cs
var builder = WebApplication.CreateBuilder(args);

// On enregistre les services par couche
builder.Services.AddScoped<IBookRepository, SqlBookRepository>();
builder.Services.AddScoped<CreateBookHandler>();
builder.Services.AddDbContext<ApplicationDbContext>(options =>
options.UseNpgsql(builder.Configuration.GetConnectionString("Default")));

var app = builder.Build();
```

> **Exercice 4 :** Expliquez la différence entre `AddScoped` et `AddSingleton`.
>
> **Correction exercice 4** {collapsible='true'}
>
> `AddScoped` crée une nouvelle instance de l'objet pour chaque requête HTTP. C'est l'idéal pour les Repositories et les
> DbContext.
> `AddSingleton` crée une seule et unique instance pour toute la durée de vie de l'application (utile pour des caches ou
> des configurations).

### 4.4 Configuration et Swagger {id="notion-4.4"}

Imaginez le mode d'emploi d'un appareil électronique. Il vous liste toutes les prises disponibles et ce qu'elles font.

**Swagger (OpenAPI)** génère automatiquement cette documentation pour votre API. Cela permet aux autres développeurs (
ceux qui font le Front-end par exemple) de tester vos endpoints sans lire votre code.

```c#
// Activation de la documentation automatique
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}
```

---

### Exercice ambitieux : Finalisation de l'API {id="exercice-partie-4"}

**Énoncé :**
Vous allez créer le point d'entrée pour emprunter un livre.

1. Créez un contrôleur `LendingController`.
2. Ajoutez une méthode `Borrow` qui prend un `Guid bookId` en paramètre d'URL.
3. Injectez le cas d'utilisation `BorrowBookUseCase` (créé en Partie 2).
4. Gérez le retour : si tout va bien, retournez un `204 No Content`. Si le livre est déjà emprunté (Exception de
   domaine), laissez le middleware gérer l'erreur.

#### **Correction de l'exercice** {collapsible='true'}

```c#
[ApiController]
[Route("api/lending")]
public class LendingController : ControllerBase
{
    private readonly BorrowBookUseCase _useCase;

    public LendingController(BorrowBookUseCase useCase)
    {
        _useCase = useCase;
    }

    [HttpPost("borrow/{bookId:guid}")]
    public async Task<IActionResult> Borrow(Guid bookId)
    {
        // L'appel au Use Case peut lever une exception
        // Le middleware s'occupera de la transformer en 400
        await _useCase.ExecuteAsync(bookId);

        // Succès sans donnée de retour particulière
        return NoContent();
    }

}
```

### Conclusion de la Partie 4

La couche API est l'ambassadeur de votre application. En la gardant minimaliste et en déléguant tout le travail
intelligent aux couches internes, vous vous assurez que votre interface est interchangeable. Si demain vous décidez de
remplacer votre API Web par une file de messages (RabbitMQ), votre logique métier (Domaine + Application) ne changera
pas d'une virgule. C'est là toute la puissance de la Clean Architecture.

## TP Final : Système de Gestion de Stock (Warehouse Service)

Bienvenue dans ce TP final ! Vous allez mettre en pratique l'intégralité des concepts de la Clean Architecture en
construisant un microservice de gestion de stock pour un entrepôt.

Ce TP est divisé en 4 étapes progressives. Chaque étape doit être validée avant de passer à la suivante.

### Énoncé du TP

L'objectif est de créer un service capable de :

1. Enregistrer des produits avec un niveau de stock initial.
2. Diminuer le stock lors d'une sortie de marchandise.
3. Garantir qu'un produit ne tombe jamais en stock négatif.
4. Persister les données dans une base PostgreSQL s'exécutant dans Docker.

---

#### Étape 1 : Le Cœur du Métier (Domaine)

Dans cette étape, vous devez définir les règles fondamentales de votre application sans vous soucier de la base de
données.

**Tâches :**

- Créez une classe de base `Entity`.
- Créez un Value Object `SKU` (Stock Keeping Unit) qui représente l'identifiant commercial (ex: "PROD-123"). Il doit
  être non vide.
- Créez l'entité `Product` avec un `SKU`, un nom et une quantité.
- Ajoutez une méthode `AdjustStock(int amount)` dans `Product`. Si le résultat est inférieur à zéro, levez une
  `DomainException`.

#### Étape 2 : Les Commandes (Application)

Il s'agit maintenant d'orchestrer les mouvements de produits.

**Tâches :**

- Créez un DTO `CreateProductRequest`.
- Créez un validateur FluentValidation pour vérifier que le SKU respecte un format (ex: commence par "PRD-").
- Implémentez le cas d'utilisation `RegisterProductHandler` qui utilise une interface `IProductRepository`.

#### Étape 3 : La Persistance (Infrastructure)

C'est ici que nous rendons le système réel.

**Tâches :**

- Configurez le `DbContext` pour PostgreSQL.
- Implémentez `SqlProductRepository`.
- Créez un fichier `docker-compose.yml` pour lancer PostgreSQL.

#### Étape 4 : L'Exposition (API)

Dernière étape : permettre au monde extérieur d'utiliser votre service.

**Tâches :**

- Créez un `ProductsController`.
- Configurez l'injection de dépendances dans `Program.cs`.
- Ajoutez un middleware pour transformer vos exceptions de domaine en erreurs HTTP 400.

---

### Correction du TP Final {collapsible='true'}

#### 1. Couche Domaine

```plantuml
@startuml
skinparam monochrome true
class Product <<Entity>> {
    + Sku Sku
    + string Name
    + int Quantity
    + AdjustStock(int)
}
class Sku <<ValueObject>> {
    + string Value
}
Product *-- Sku
@enduml
```

```c#
public record Sku
{
    public string Value { get; init; }
    public Sku(string value)
    {
        if (string.IsNullOrWhiteSpace(value))
            throw new DomainException("SKU invalide");
        Value = value;
    }
}

public class Product : Entity
{
public Sku Sku { get; private set; }
public string Name { get; private set; }
public int Quantity { get; private set; }

    public Product(Guid id, Sku sku, string name, int quantity) : base(id)
    {
        Sku = sku;
        Name = name;
        Quantity = quantity < 0 ? 0 : quantity;
    }

    public void AdjustStock(int amount)
    {
        if (Quantity + amount < 0)
            throw new DomainException("Stock insuffisant");
        Quantity += amount;
    }
}
```

#### 2. Couche Application

```c#
public record CreateProductRequest(string Sku, string Name, int InitialStock);

public class RegisterProductHandler
{
private readonly IProductRepository _repository;

    public RegisterProductHandler(IProductRepository repository)
    {
        _repository = repository;
    }

    public async Task HandleAsync(CreateProductRequest request)
    {
        var sku = new Sku(request.Sku);
        var product = new Product(
            Guid.NewGuid(), 
            sku, 
            request.Name, 
            request.InitialStock
        );

        await _repository.SaveAsync(product);
    }
}
```

#### 3. Couche Infrastructure

<tabs>
<tab title="Docker Compose">

```yaml
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: password
      POSTGRES_DB: warehouse
    ports:
      - "5432:5432"
```

</tab>
<tab title="SQL Schema">

```sql
CREATE TABLE products
(
    id       UUID PRIMARY KEY,
    sku      VARCHAR(20) UNIQUE NOT NULL,
    name     VARCHAR(200)       NOT NULL,
    quantity INTEGER            NOT NULL DEFAULT 0
);
```

</tab>
</tabs>

#### 4. Couche API (Program.cs)

```c#
var builder = WebApplication.CreateBuilder(args);

// Injection des dépendances
builder.Services.AddDbContext<WarehouseDbContext>(opt =>
opt.UseNpgsql(builder.Configuration.GetConnectionString("Db")));

builder.Services.AddScoped<IProductRepository, SqlProductRepository>();
builder.Services.AddScoped<RegisterProductHandler>();

var app = builder.Build();

app.MapPost("/products", async (
CreateProductRequest req,
RegisterProductHandler handler) =>
{
await handler.HandleAsync(req);
return Results.Created($"/products/{req.Sku}", req);
});

app.Run();
```

## Conclusion et bilan du module Clean Architecture

Félicitations pour avoir parcouru ce module intensif sur la Clean Architecture ! Vous disposez désormais des fondations
nécessaires pour construire des applications .NET de qualité professionnelle, capables de résister à l'épreuve du temps
et de l'évolution des technologies.

Le voyage ne s'arrête pas ici. L'adoption de la Clean Architecture demande de la discipline et une pratique régulière.
Au début, vous aurez peut-être l'impression d'écrire plus de code pour des fonctionnalités simples, mais vous réaliserez
rapidement que ce temps investi est largement rentabilisé dès que votre projet commence à grandir ou que vous devez
effectuer des tests automatisés.

Souvenez-vous des trois piliers que nous avons bâtis :

1. **L'indépendance** : Votre métier est le roi, la technologie n'est qu'un serviteur.
2. **La clarté** : Chaque fichier a une place et une responsabilité unique.
3. **La robustesse** : En isolant les effets de bord dans l'Infrastructure, vous rendez votre cœur métier invulnérable
   aux erreurs techniques.

Continuez à expérimenter, à refactoriser vos anciens projets et à appliquer ces principes. C'est ainsi que vous passerez
de simple codeur à véritable concepteur logiciel.

---

### Auto-évaluation

Ce questionnaire vous permet de vérifier votre compréhension des concepts abordés. Prenez le temps de répondre
honnêtement avant de consulter les corrections.

#### Questions à choix multiples (QCM)

**Question 1 : Dans quelle couche définit-on l'interface `IUserRepository` ?**

- A) La couche Infrastructure
- B) La couche API
- C) La couche Domaine
- D) La couche Application

**Question 2 : Quelle est la caractéristique principale d'un Value Object ?**

- A) Il possède un identifiant unique (Guid)
- B) Il est immuable et défini par ses attributs
- C) Il peut être modifié directement via des setters publics
- D) Il contient uniquement des méthodes techniques

**Question 3 : Dans quel sens les dépendances doivent-elles pointer ?**

- A) De l'extérieur (Infrastructure/API) vers l'intérieur (Domaine)
- B) Du Domaine vers l'Application
- C) De l'Infrastructure vers l'API
- D) Toutes les couches dépendent de l'Infrastructure

**Question 4 : Quel est le rôle principal de la couche Application ?**

- A) Gérer les connexions à la base de données SQL
- B) Mapper les routes HTTP vers les contrôleurs
- C) Définir les règles de validation de la base de données
- D) Orchestrer les cas d'utilisation et les entités du domaine

**Question 5 : Où se trouve l'implémentation concrète de l'envoi de mails (SMTP) ?**

- A) Dans le Domaine
- B) Dans l'Infrastructure
- C) Dans l'Application
- D) Dans les contrôleurs API

#### Questions ouvertes

**Question 6 :** Expliquez l'intérêt majeur de séparer la logique métier (Domaine) de la persistance des données
(Infrastructure).

**Question 7 :** Comment différencie-t-on une Entité d'un Value Object lors de la modélisation d'un domaine ?

**Question 8 :** Pourquoi utilise-t-on des DTOs pour communiquer avec la couche API plutôt que d'exposer directement
nos Entités de domaine ?

---

### Correction de l'auto-évaluation {collapsible="true"}

#### Réponses aux QCM

1. **C** : Le Domaine définit le besoin (l'interface), l'Infrastructure y répond (l'implémentation).
2. **B** : Un Value Object n'a pas d'identité, il est défini par sa valeur.
3. **A** : C'est le principe d'inversion de dépendance. Le cœur ne dépend de rien.
4. **D** : L'Application contient les "scripts" de vos cas d'utilisation.
5. **B** : Tout ce qui touche à un système externe est une préoccupation d'infrastructure.

#### Réponses aux questions ouvertes

**Question 6 : Intérêt de la séparation Domaine/Infrastructure**
La séparation permet de protéger les règles métier des changements technologiques. En isolant le métier, vous pouvez
tester vos règles sans base de données, ce qui rend les tests plus rapides et fiables. Cela permet également de changer
de technologie (ex: passer de SQL à NoSQL) sans avoir à réécrire ou à risquer de casser la logique fondamentale de
l'entreprise.

**Question 7 : Entité vs Value Object**
Une Entité se définit par son identité unique qui persiste dans le temps, même si ses autres attributs changent (ex: un
utilisateur reste le même utilisateur s'il change de nom). Un Value Object se définit uniquement par la combinaison de
ses valeurs. Si une valeur change, c'est un nouvel objet. On utilise une Entité pour les objets ayant un cycle de vie et
un Value Object pour les attributs descriptifs complexes.

```c#
// Entity : Identité unique
public class Member(Guid id) : Entity(id); 

// Value Object : Égalité par les valeurs
public record Money(decimal Amount, string Currency);
```

**Question 8 : Utilité des DTOs**
Les DTOs servent de contrat stable entre le monde extérieur et l'application. Ils permettent de :

1. Ne pas exposer de données sensibles présentes dans les entités.
2. Éviter les problèmes de sérialisation circulaire.
3. Faire évoluer le modèle de domaine interne sans casser les applications clientes (mobiles ou web) qui consomment
   l'API.
4. Optimiser la taille des messages en n'envoyant que le strict nécessaire.