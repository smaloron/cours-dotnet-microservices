# Communication Inter-services : Vers une architecture robuste et performante

Dans le monde du développement d'applications modernes, nous avons cessé de construire des blocs monolithiques pour
privilégier des architectures distribuées. Cependant, cette séparation physique des services introduit un défi majeur :
comment garantir que deux services distincts communiquent sans erreur et de manière efficace ?

Le problème majeur rencontré en production est souvent lié au **typage faible**. Lorsque vous utilisez un client HTTP
classique pour appeler une URL écrite "en dur" sous forme de chaîne de caractères et que vous manipulez du JSON brut,
vous naviguez à vue. Une simple faute de frappe dans l'URL ou un changement de nom de propriété dans le JSON du service
distant, et votre application s'effondre au moment de l'exécution. C'est ce qu'on appelle une rupture de contrat.

Imaginez une équipe de secouristes où chaque membre parle une langue différente. S'ils n'utilisent pas un protocole de
communication strict et un vocabulaire commun, la coordination échoue dès qu'une information est mal transmise. En
informatique, c'est la même chose : sans un contrat de communication solide, vos services deviennent des îles isolées et
fragiles.

L'intérêt de ce module est de vous apprendre à transformer ces échanges fragiles en dialogues sécurisés. Nous allons
explorer comment :

1. **Moderniser REST** pour rendre les appels réseaux aussi naturels et typés que l'appel d'une méthode locale grâce à
   Refit.
2. **Exploiter la puissance de gRPC** pour des communications internes ultra-rapides, utilisant un format binaire plutôt
   que textuel.

En maîtrisant ces outils, vous garantissez la stabilité de vos déploiements et optimisez les ressources de votre
infrastructure, qu'elle soit exécutée sur votre machine via Multipass ou déployée dans des conteneurs Docker.

Au terme de ce module vous serez capable de :

- Générer des clients d'API typés avec Refit pour éliminer les erreurs liées aux manipulations manuelles de
  `HttpClient`.
- Concevoir des contrats de communication stricts en utilisant le langage de définition d'interface Protocol Buffers.
- Implémenter et consommer des services gRPC haute performance en C#.
- Analyser et comparer les performances entre les formats JSON et binaire pour orienter vos choix architecturaux.
- Configurer un environnement multi-services simulé avec Docker et Multipass pour tester la communication en conditions
  réelles.

```mermaid
graph TD
    subgraph "Service Consommateur"
        A[Logique Métier] --> B{Contrat de Communication}
    end

    subgraph "Service Fournisseur"
        C[API / Service gRPC]
    end

    B -- " Appel Typé (Refit/gRPC) " --> C
    C -- " Réponse Structurée " --> B
```

Voici le contenu du chapitre avec tous les niveaux de titres augmentés d'un cran :

## 1. Moderniser l'approche REST avec Refit (HTTP Typé)

Cette partie se concentre sur l'amélioration de la productivité et de la fiabilité des communications entre vos
microservices. Nous allons apprendre à transformer des appels HTTP verbeux et fragiles en interfaces C# élégantes et
robustes.

L'objectif est de vous montrer comment automatiser la création de clients HTTP. En tant que
développeur, vous ne devriez pas passer votre temps à vérifier si vous avez bien écrit "/api/v1/products" ou si vous
avez correctement désérialisé un objet JSON.

Imaginons que vous commandiez un meuble dans un grand magasin.

- **L'approche classique (HttpClient) :** Vous devez aller dans l'entrepôt, trouver l'allée 12, l'étagère B, porter le
  carton, vérifier que toutes les vis sont présentes et le ramener chez vous.
- **L'approche Refit :** Vous donnez simplement la référence du produit à une borne automatique. Le système s'occupe de
  la logistique, vérifie la disponibilité et vous livre le meuble prêt à l'emploi.

### 1.1 Pourquoi Refit ? {id="notion-1.1"}

Dans le développement .NET, `HttpClient` est l'outil de base pour effectuer des requêtes web. Cependant, son utilisation
intensive génère beaucoup de code répétitif et augmente le risque d'erreurs humaines.

**Le problème du typage faible**
Lorsque vous utilisez `HttpClient`, vous manipulez souvent des chaînes de caractères pour construire vos URLs. Si vous
faites une faute de frappe, le compilateur ne vous préviendra pas. L'erreur n'apparaîtra qu'au moment de l'exécution,
provoquant un crash ou un comportement inattendu.

**La solution : La programmation déclarative**
Refit est une bibliothèque qui vous permet de définir votre API à l'aide d'une interface. Vous décrivez *ce que vous
voulez faire* (récupérer un utilisateur) plutôt que *comment le faire* (préparer la requête, gérer le JSON).

```mermaid
graph TD
    subgraph "Application"
        A[Code Métier] --> B[Interface C#]
    end
    B --> C{Générateur Refit}
    C --> D[Requête HTTP]
    D --> E[Service distant]
```

Voici une comparaison concrète entre les deux approches :

<tabs>
<tab title="HttpClient Standard">

```c#
// Beaucoup de plomberie technique
public async Task<User> GetUser(int id)
{
    var response = await _client.GetAsync($"/users/{id}");
    response.EnsureSuccessStatusCode();
    var json = await response.Content.ReadAsStringAsync();
    return JsonSerializer.Deserialize<User>(json);
}
```

</tab>
<tab title="Refit">

```c#
// L'implémentation est générée automatiquement
public interface IUserApi
{
    [Get("/users/{id}")]
    Task<User> GetUserAsync(int id);
}
```

</tab>
</tabs>

##### Exercice rapide 1.1

Pourquoi dit-on que Refit réduit le couplage fragile entre deux services ?

###### Correction exercice 1.1 {collapsible='true'}

Refit réduit le couplage fragile en remplaçant les chaînes de caractères (URLs) écrites manuellement par des méthodes
typées. Si la structure de l'API change, on modifie l'interface à un seul endroit, et le compilateur nous aide à
identifier les impacts partout dans le code.

---

### 1.2 Définition de l'Interface de Communication {id="notion-1.2"}

Pour utiliser Refit, nous devons définir un "contrat". Ce contrat prend la forme d'une interface C# décorée avec des
attributs spécifiques.

**Analogie du contrat de location**
Quand vous louez un appartement, le contrat stipule exactement ce que vous avez le droit de faire (habiter, sous-louer
ou non) et ce que le propriétaire doit fournir (eau, électricité). L'interface Refit est ce contrat : elle définit
quelles données peuvent circuler et par quel chemin.

**Les attributs principaux**

<deflist>
<def title="[Get(path)]">
Indique que la méthode effectue une lecture. Le chemin peut contenir des variables entre accolades.
</def>
<def title="[Post(path)]">
Indique une création de ressource.
</def>
<def title="[Body]">
Indique que le paramètre de la méthode doit être envoyé dans le corps de la requête (sérialisé en JSON).
</def>
<def title="[Query]">
Ajoute automatiquement des paramètres à l'URL (ex: ?page=1).
</def>
</deflist>

**Exemple de code : Interface de gestion de catalogue**

```c#
using Refit;
using System.Threading.Tasks;

public interface ICatalogApi
{
    // Récupération avec paramètre dans l'URL
    [Get("/products/{sku}")]
    Task<ProductResponse> GetBySkuAsync(string sku);

    // Envoi de données complexes
    [Post("/products")]
    Task<ProductResponse> CreateProductAsync(
        [Body] CreateProductRequest request
    );
}
```

<note>
Les noms des paramètres dans votre méthode C# doivent correspondre aux noms entre accolades dans l'attribut Refit.
</note>

##### Exercice rapide 1.2

Écrivez l'interface Refit permettant de supprimer un produit via une requête DELETE sur l'URL `/products/{id}`.

###### Correction exercice 1.2 {collapsible='true'}

```c#
public interface ICatalogApi
{
    [Delete("/products/{id}")]
    Task DeleteProductAsync(int id);
}
```

---

### 1.3 Configuration et Injection de Dépendances {id="notion-1.3"}

Une fois l'interface définie, il faut configurer l'application pour qu'elle sache où se trouve le service distant. .NET
utilise l'injection de dépendances pour gérer cela proprement.

**Analogie du standardiste**
L'injection de dépendances est comme un standardiste dans une entreprise. Quand vous demandez "Je veux parler au service
comptabilité", le standardiste sait quel numéro composer. Vous n'avez pas besoin de connaître le numéro interne, vous
demandez juste le service.

<procedure title="Configuration de Refit dans Program.cs">
<step>
Installer le package NuGet : <code>Refit.HttpClientFactory</code>.
</step>
<step>
Dans le fichier <code>Program.cs</code>, enregistrez le client.
</step>
<step>
Configurez l'adresse de base (BaseAddress).
</step>
</procedure>

**Exemple de configuration**

```c#
// Fichier Program.cs
var builder = WebApplication.CreateBuilder(args);

// On ajoute le client Refit au conteneur de services
builder.Services.AddRefitClient<ICatalogApi>()
    .ConfigureHttpClient(c => 
    {
        // URL du microservice distant (souvent en provenance de appsettings.json)
        c.BaseAddress = new Uri("http://catalog-service:8080");
    });
```

Une fois configuré, vous pouvez simplement injecter `ICatalogApi` dans vos contrôleurs ou vos services :

```c#
public class OrderService(ICatalogApi catalogApi)
{
    public async Task ProcessOrder(string sku)
    {
        // Utilisation transparente du client
        var product = await catalogApi.GetBySkuAsync(sku);
        // ... logique métier
    }
}
```

##### Exercice rapide 1.3

Quelle méthode d'extension permet d'enregistrer un client Refit dans le pipeline de services .NET ?

###### Correction exercice 1.3 {collapsible='true'}

Il s'agit de la méthode `AddRefitClient<T>()`, disponible après avoir installé le package `Refit.HttpClientFactory`.

---

### 1.4 Gestion avancée : Résilience et Authentification {id="notion-1.4"}

Dans un environnement distribué (Docker/Cloud), le réseau peut tomber, être lent ou nécessiter une sécurité stricte.

**Analogie de l'appel téléphonique persistant**
Si vous appelez quelqu'un et que ça coupe, vous n'abandonnez pas tout de suite : vous rappelez (Retry). Si le réseau est
vraiment mauvais, vous attendez 5 minutes avant de retenter (Circuit Breaker).

**Ajouter de la résilience avec Polly**
Polly est une bibliothèque qui s'intègre parfaitement avec Refit pour gérer les erreurs temporaires.

```c#
// Configuration avec une politique de réessai
builder.Services.AddRefitClient<ICatalogApi>()
    .ConfigureHttpClient(c => c.BaseAddress = new Uri("..."))
    .AddTransientHttpErrorPolicy(policy => 
        policy.WaitAndRetryAsync(3, _ => TimeSpan.FromSeconds(2))
    );
```

<tip>
Utilisez toujours des politiques de résilience pour les appels inter-services. Cela évite que la panne d'un petit service secondaire ne fasse s'écrouler toute votre application.
</tip>

**Gestion de l'authentification**
Pour passer un jeton (Token) de sécurité, Refit permet d'utiliser des `DelegatingHandler`. C'est un composant qui
intercepte la requête juste avant qu'elle ne parte pour y injecter un Header "Authorization".

##### Exercice rapide 1.4

À quoi sert un `DelegatingHandler` dans le contexte de Refit ?

###### Correction exercice 1.4 {collapsible='true'}

Il sert à intercepter les requêtes HTTP sortantes pour y ajouter des informations transversales, comme un jeton
d'authentification ou des logs, sans polluer le code de l'interface Refit.

---

### Exercice de synthèse : Partie 1

**Contexte :** Vous développez un microservice "Panier" (Basket) qui doit interroger un microservice "Stock".

**Travail à faire :**

1. Définissez une classe `StockItem` avec les propriétés `Id`, `ProductName` et `AvailableQuantity`.
2. Créez l'interface Refit `IStockClient` permettant de :
    - Récupérer l'état du stock pour un produit donné (GET `/inventory/{productId}`).
    - Réserver une quantité de produit (POST `/inventory/reserve` avec un corps d'objet contenant `ProductId` et
      `Quantity`).
3. Montrez comment configurer ce client dans le `Program.cs` en pointant sur `http://stock-api`.

##### Correction exercice de synthèse {collapsible='true'}

```c#
// 1. DTOs
public class StockItem
{
    public int Id { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public int AvailableQuantity { get; set; }
}

public class ReservationRequest
{
    public int ProductId { get; set; }
    public int Quantity { get; set; }
}

// 2. Interface Refit
public interface IStockClient
{
    [Get("/inventory/{productId}")]
    Task<StockItem> GetStockAsync(int productId);

    [Post("/inventory/reserve")]
    Task<bool> ReserveStockAsync([Body] ReservationRequest request);
}

// 3. Configuration Program.cs
// builder.Services.AddRefitClient<IStockClient>()
//    .ConfigureHttpClient(c => c.BaseAddress = new Uri("http://stock-api"));
```

---

### Conclusion de la partie 1

En utilisant Refit, vous avez sécurisé vos communications REST. Vous ne manipulez plus d'URLs brutes, mais des méthodes
C# claires. Votre code est plus lisible, plus facile à maintenir et plus robuste face aux erreurs réseau grâce à
l'intégration naturelle de Polly. C'est le standard actuel pour la communication HTTP entre services .NET.

## 2. Haute Performance avec gRPC

L'objectif de cette partie est de découvrir un autre monde : celui de la performance pure. Si Refit améliore notre
confort de développement sur du REST classique, gRPC (Google Remote Procedure Call) change radicalement la manière dont
les données circulent sur le réseau.

Imaginons que vous déménagiez.

- **REST (JSON) :** C'est comme transporter chaque objet un par un, sans carton. C'est facile de voir ce qu'on
  transporte (c'est lisible), mais c'est très lent et encombrant.
- **gRPC (Protobuf) :** C'est comme utiliser une machine de compression moléculaire. Vous compressez tout votre mobilier
  dans une petite boîte noire ultra-légère. À l'arrivée, une machine identique décompresse tout instantanément. C'est
  beaucoup plus rapide, même si un humain ne peut pas lire le contenu de la boîte pendant le transport.

### 2.1 Introduction à gRPC et HTTP/2 {id="notion-2.1"}

gRPC est un framework de communication moderne créé par Google. Contrairement à REST qui utilise le format texte (JSON
ou XML), gRPC utilise un format binaire.

**Pourquoi HTTP/2 change-t-il la donne ?**
gRPC repose exclusivement sur le protocole HTTP/2. Là où HTTP/1.1 (utilisé par le REST classique) ouvrait une nouvelle
connexion pour chaque demande, HTTP/2 utilise le **multiplexage**.

```mermaid
graph TD
    subgraph "HTTP/1.1 (Séquentiel)"
        A1[Requête 1] --> B1[Attente]
        B1 --> C1[Requête 2]
    end
    subgraph "HTTP/2 (Multiplexé)"
        A2[Requête 1] --- B2((Flux Unique))
        C2[Requête 2] --- B2
        D2[Requête 3] --- B2
    end
```

<deflist>
<def title="Binaire">
Les données sont transmises sous forme de 0 et de 1 compressés, et non en texte clair.
</def>
<def title="Multiplexage">
Capacité d'envoyer plusieurs messages en parallèle sur une seule connexion TCP.
</def>
<def title="Contrat Fort">
Il est impossible de communiquer sans avoir le fichier de définition exact.
</def>
</deflist>

#### Exercice rapide 2.1

Quel est le principal avantage du format binaire par rapport au format texte (JSON) ?

##### Correction exercice 2.1 {collapsible='true'}

Le format binaire est beaucoup plus compact (il prend moins de place sur le réseau) et beaucoup plus rapide à analyser
par l'ordinateur (CPU), car il n'a pas besoin de transformer du texte en objets.

---

### 2.2 Le contrat d'interface : Protobuf (.proto) {id="notion-2.2"}

Avec gRPC, on commence toujours par écrire un fichier `.proto`. C'est le contrat qui définit les données et les
services. On utilise le langage **Protocol Buffers**.

**Analogie de la recette de cuisine universelle**
Le fichier `.proto` est comme une recette écrite dans un langage mathématique universel. Peu importe que votre cuisinier
soit Français (C#), Italien (Java) ou Japonais (Go), ils liront tous la même recette et produiront exactement le même
plat.

**Syntaxe de base**

```protobuf
syntax = "proto3";

option csharp_namespace = "MyService.Grpc";

// Définition des données
message UserRequest {
  int32 user_id = 1; // Le chiffre 1 est un identifiant de champ
}

message UserResponse {
  int32 id = 1;
  string name = 2;
  string email = 3;
}

// Définition du service
service UserService {
  rpc GetUser(UserRequest) returns (UserResponse);
}
```

<warning>
Les numéros derrière les champs (`= 1`, `= 2`) ne sont pas des valeurs, mais des étiquettes uniques utilisées par le format binaire. Ne les changez jamais une fois le service en production !
</warning>

#### Exercice rapide 2.2

Dans un fichier `.proto`, comment appelle-t-on une structure de données ?

##### Correction exercice 2.2 {collapsible='true'}

On appelle cela un `message`.

---

### 2.3 Génération de code en C# {id="notion-2.3"}

Une fois le fichier `.proto` écrit, .NET va générer automatiquement les classes C# pour nous. On ne modifie jamais le
code généré.

<procedure title="Ajouter gRPC à un projet C#">
<step>
Ajouter le fichier <code>.proto</code> dans un dossier <code>Protos</code>.
</step>
<step>
Modifier le fichier <code>.csproj</code> pour déclarer le fichier proto.
</step>
<step>
Compiler le projet pour générer les classes.
</step>
</procedure>

**Exemple de configuration dans le .csproj**

```xml

<ItemGroup>
    <!-- Pour le serveur -->
    <Protobuf Include="Protos\user.proto" GrpcServices="Server"/>

    <!-- Pour le client -->
    <Protobuf Include="Protos\user.proto" GrpcServices="Client"/>
</ItemGroup>
```

#### Exercice rapide 2.3

Si je veux créer un service qui fournit des données, quelle valeur dois-je mettre dans l'attribut `GrpcServices` du
fichier projet ?

##### Correction exercice 2.3 {collapsible='true'}

Il faut mettre `GrpcServices="Server"`.

---

### 2.4 Implémentation Serveur {id="notion-2.4"}

Le serveur gRPC est une classe C# qui hérite d'une classe de base générée automatiquement à partir du fichier `.proto`.

**Analogie du formulaire à trous**
La classe générée est un formulaire avec des zones vides. Votre travail en tant que développeur est de remplir ces
zones (faire un `override`) avec votre logique métier.

**Exemple d'implémentation**

```c#
using Grpc.Core;
using MyService.Grpc;

public class UserGrpcService : UserService.UserServiceBase
{
    // On remplace la méthode vide par notre logique
    public override Task<UserResponse> GetUser(
        UserRequest request, 
        ServerCallContext context)
    {
        // Simulation de récupération de données
        return Task.FromResult(new UserResponse
        {
            Id = request.UserId,
            Name = "Alice",
            Email = "alice@example.com"
        });
    }
}
```

#### Exercice rapide 2.4

Quel mot-clé C# utilise-t-on pour implémenter une méthode définie dans le contrat gRPC ?

##### Correction exercice 2.4 {collapsible='true'}

On utilise le mot-clé `override`.

---

### 2.5 Implémentation Client {id="notion-2.5"}

Côté client, l'appel est très simple. On crée un canal de communication (`GrpcChannel`) et on instancie un client (le "
Stub").

**Exemple de code client**

```c#
using Grpc.Net.Client;
using MyService.Grpc;

// 1. Créer le canal vers le serveur
using var channel = GrpcChannel.ForAddress("http://localhost:5000");

// 2. Créer le client
var client = new UserService.UserServiceClient(channel);

// 3. Appeler la méthode
var response = await client.GetUserAsync(
    new UserRequest { UserId = 42 }
);

Console.WriteLine($"Utilisateur : {response.Name}");
```

<note>
Contrairement à REST, le client gRPC connaît déjà tous les types de données grâce au fichier .proto partagé.
</note>

---

### 2.6 Les 4 modes de communication {id="notion-2.6"}

gRPC n'est pas limité à l'échange simple Question/Réponse. Il propose 4 modes :

1. **Unaire (Unary) :** Le client envoie une requête, le serveur répond une fois (Classique).
2. **Streaming Serveur :** Le client envoie une requête, le serveur répond par un flux continu de données (ex: flux
   boursier).
3. **Streaming Client :** Le client envoie un flux de données, le serveur répond une seule fois (ex: upload de fichier).
4. **Streaming Bidirectionnel :** Les deux communiquent en continu (ex: Chat en temps réel).

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Serveur
    Note over C, S: Streaming Bidirectionnel
    C ->> S: Message 1
    S ->> C: Réponse A
    C ->> S: Message 2
    S ->> C: Réponse B
```

#### Exercice rapide 2.6

Quel mode de streaming utiliseriez-vous pour envoyer un flux de notifications en temps réel du serveur vers une
application ?

##### Correction exercice 2.6 {collapsible='true'}

Il faut utiliser le **Server Streaming** (Streaming Serveur).

---

### Exercice de synthèse : Partie 2

**Sujet :** Créer le contrat gRPC pour un service de calcul de météo.

1. Écrivez un fichier `weather.proto`.
2. Définissez un message `WeatherRequest` contenant une ville (string).
3. Définissez un message `WeatherResponse` contenant la température (float) et une description.
4. Définissez le service `WeatherProvider` avec une méthode `GetWeather`.

Correction exercice de synthèse {collapsible='true'}

```protobuf
syntax = "proto3";

option csharp_namespace = "WeatherApp.Grpc";

message WeatherRequest {
  string city = 1;
}

message WeatherResponse {
  float temperature = 1;
  string description = 2;
}

service WeatherProvider {
  rpc GetWeather(WeatherRequest) returns (WeatherResponse);
}
```

---

### Conclusion de la partie 2

gRPC est l'outil ultime pour la communication entre microservices internes (ce qu'on appelle le trafic "East-West").
Bien qu'il soit plus rigide que REST à cause du fichier de contrat obligatoire, il offre des performances inégalées et
une sécurité de typage absolue dès la compilation. Vous avez maintenant deux outils majeurs : Refit pour la flexibilité
et gRPC pour la puissance.

## 3. Duel de Performance (Benchmarking)

L'objectif de cette partie est de comprendre concrètement pourquoi le choix d'une technologie de communication n'est pas
qu'une question de goût, mais une décision technique majeure basée sur des chiffres. Nous allons comparer les
performances du format JSON (utilisé par Refit/REST) et du format Protobuf (utilisé par gRPC).

Imaginez que vous deviez envoyer un catalogue de 1000 pages par la poste.

- **Approche JSON :** Vous envoyez les 1000 pages imprimées. C'est lourd, ça coûte cher en timbres et le destinataire
  doit lire chaque page pour comprendre l'information.
- **Approche Protobuf :** Vous envoyez une clé USB contenant un fichier compressé. C'est extrêmement léger, le transport
  est quasi gratuit et le destinataire utilise un logiciel qui extrait les données instantanément.

### 3.1 Comparaison des formats de sérialisation {id="notion-3.1"}

La sérialisation est l'action de transformer un objet vivant dans la mémoire de votre programme (en C#) en une suite
d'octets transportables sur le réseau.

**JSON (JavaScript Object Notation)**
C'est un format texte. Sa force est d'être "auto-descriptif" : n'importe quel humain peut ouvrir un fichier JSON et
comprendre que `"firstName": "John"` signifie que le prénom est John. Mais cette clarté a un coût : on répète le mot "
firstName" pour chaque utilisateur envoyé !

**Protobuf (Protocol Buffers)**
C'est un format binaire. Il ne transporte pas le nom des propriétés, seulement leurs valeurs et leur numéro
d'identification (l'étiquette définie dans le `.proto`). Sans le fichier de contrat, les données sont illisibles.

```mermaid
graph LR
    subgraph "JSON (Texte)"
        A[Object C#] --> B["{ 'id': 1, 'name': 'Alice' }"]
    end
    subgraph "Protobuf (Binaire)"
        C[Object C#] --> D["01 05 41 6C 69 63 65"]
    end
    B -- " Lourd " --> E[Réseau]
    D -- " Léger " --> E
```

#### Exercice rapide 3.1

Pourquoi Protobuf nécessite-t-il obligatoirement le fichier `.proto` pour que le destinataire puisse lire les données ?

##### Correction exercice 3.1 {collapsible='true'}

Car les données binaires ne contiennent pas le nom des champs. Le fichier `.proto` sert de dictionnaire pour savoir que
le premier nombre correspond à l'ID et que la suite d'octets suivante correspond au Nom.

---

### 3.2 Analyse de la charge (Payload size) {id="notion-3.2"}

La "charge utile" (Payload) est la quantité réelle de données envoyées sur le réseau. Plus elle est petite, plus la
communication est rapide et moins elle consomme de bande passante (un point crucial pour les applications mobiles ou le
coût du cloud).

**Comparaison visuelle de la taille**

<tabs>
<tab title="JSON">

```json
{
  "userId": 12345,
  "status": "Active",
  "email": "user@example.com"
}
```

*Taille approximative : 65 octets*

</tab>
<tab title="Protobuf">

```text
08 B9 60 12 06 41 63 74 69 76 65 1A 10 75 73 65 72 40 ...
```

*Taille approximative : 30 octets*

</tab>
</tabs>

Dans cet exemple simple, Protobuf est déjà **deux fois plus petit**. Sur des millions de messages, l'économie est
colossale.

#### Exercice rapide 3.2

Si un message JSON pèse 1 Mo, quel est l'impact sur un serveur qui reçoit 1000 requêtes par seconde ?

##### Correction exercice 3.2 {collapsible='true'}

Le serveur devra absorber 1 Go de données par seconde, ce qui risque de saturer la carte réseau et d'augmenter la
latence. Réduire cette taille avec gRPC permettrait de traiter plus de clients avec le même matériel.

---

### 3.3 Latence et CPU {id="notion-3.3"}

La performance ne se limite pas à la taille du message. Elle concerne aussi le temps que prend le processeur (CPU) pour
traiter l'information.

**Le coût du parsing**

- **En JSON :** Le CPU doit lire la chaîne de caractères, chercher les guillemets, analyser les virgules, et convertir
  du texte en nombres. C'est une opération gourmande en ressources.
- **En Protobuf :** Les données sont déjà structurées pour être proches de la manière dont la mémoire d'un ordinateur
  fonctionne. Le CPU "déballe" les données presque sans effort.

<note>
Sur des appareils mobiles, utiliser gRPC au lieu de REST/JSON peut économiser de la batterie car le processeur travaille moins pour décoder les réponses du serveur.
</note>

**Le gain HTTP/2**
Comme nous l'avons vu, gRPC utilise HTTP/2 qui permet de compresser les en-têtes (Headers). Dans une requête HTTP
classique, les en-têtes sont souvent plus lourds que le message lui-même ! HTTP/2 élimine ce gaspillage.

#### Exercice rapide 3.3

Pourquoi le décodage du JSON est-il plus lent que celui de Protobuf pour le processeur ?

##### Correction exercice 3.3 {collapsible='true'}

Le JSON oblige le processeur à effectuer une analyse syntaxique (parsing) de texte complexe, alors que Protobuf fournit
des données structurées de manière binaire directement exploitables par la mémoire de l'ordinateur.

---

### Exercice de synthèse : Partie 3

**Sujet :** Calcul d'impact.
Vous avez un service qui envoie une liste de 100 coordonnées GPS (`Latitude` : double, `Longitude` : double) à des
camions de livraison toutes les secondes.

1. En JSON, chaque coordonnée ressemble à `{"lat": 48.8566, "lng": 2.3522}`. Calculez grossièrement le nombre de
   caractères pour 100 points.
2. En Protobuf, les noms de champs disparaissent et les nombres sont stockés en format binaire fixe (8 octets par
   double).
3. Quel format recommandez-vous pour une flotte de 5000 camions connectés en 4G ? Justifiez.

Correction exercice de synthèse {collapsible='true'}

1. En JSON : Chaque point fait environ 40 caractères. 100 points = 4000 octets (4 Ko) par message.
2. En Protobuf : 100 points * (8 + 8 octets) = 1600 octets (1.6 Ko) par message.
3. Recommandation : **gRPC/Protobuf**.
   Justification : Pour 5000 camions, l'économie de bande passante est de plus de 60%. Cela réduit les coûts de
   consommation de données mobiles et assure une meilleure réception dans les zones où la couverture réseau est faible,
   car les messages ont plus de chances de passer rapidement.

---

### Conclusion de la partie 3

La performance n'est pas qu'un luxe de développeur, c'est une nécessité économique et écologique. En choisissant gRPC
pour vos communications internes, vous réduisez la consommation de bande passante, vous libérez du temps processeur sur
vos serveurs et vous améliorez la réactivité globale de votre système. Cependant, comme nous le verrons dans la
prochaine partie, la performance brute n'est pas le seul critère de choix.

## 4. Stratégies de Choix (Architectural Decision)

L'objectif de cette partie est de vous donner une grille de lecture claire pour décider quelle technologie utiliser dans
vos futurs projets. Savoir coder est une chose, savoir choisir l'outil adapté au contexte est ce qui fait de vous un
Concepteur Développeur.

Imaginez que vous deviez livrer un colis.

- **Le vélo (REST/Refit) :** C'est flexible, il peut passer partout, tout le monde sait s'en servir et on peut
  facilement discuter avec le livreur. C'est parfait pour la livraison en ville (le Web public).
- **Le train de marchandises (gRPC) :** Il demande une infrastructure lourde (des rails, une gare), mais il transporte
  des tonnes de données à une vitesse incroyable entre deux points fixes. C'est parfait pour relier deux entrepôts (vos
  microservices internes).

### 4.1 Quand privilégier HTTP/Refit ? {id="notion-4.1"}

Bien que gRPC soit techniquement plus rapide, REST reste le roi incontesté de la communication web pour plusieurs
raisons fondamentales.

**Accessibilité et Public visé**
Si vous construisez une API que d'autres entreprises ou des développeurs tiers vont utiliser, REST est obligatoire. Tout
le monde sait envoyer une requête HTTP avec un navigateur, un terminal ou un outil comme Postman.

**Écosystème et Débogage**
REST est basé sur du texte (JSON). C'est un avantage immense pour le débogage : vous pouvez ouvrir l'onglet "Réseau" de
votre navigateur et lire directement ce qui circule.

<deflist>
<def title="Communication Front-end">
Les navigateurs web ont un support limité pour gRPC. REST est le choix naturel pour parler à une application React, Angular ou Vue.
</def>
<def title="APIs Publiques">
Si vous voulez que votre service soit facilement consommable par n'importe quel langage sans exiger de fichier de contrat, utilisez REST.
</def>
<def title="Simplicité de mise en œuvre">
Pour des services simples avec peu de trafic, la complexité de gRPC n'est pas forcément rentable.
</def>
</deflist>

#### Exercice rapide 4.1

Votre client souhaite une application mobile qui consomme des données météo. Quel protocole choisiriez-vous pour l'API
exposée sur internet ?

##### Correction exercice 4.1 {collapsible='true'}

**REST/Refit**. Les applications mobiles et les navigateurs privilégient REST pour sa simplicité d'intégration, sa
compatibilité avec tous les pare-feu standards et la facilité de débogage des requêtes HTTP classiques.

---

### 4.2 Quand privilégier gRPC ? {id="notion-4.2"}

gRPC brille dans l'obscurité de votre infrastructure, là où les utilisateurs ne voient rien, mais où les services se
parlent des milliers de fois par seconde.

**Communication "East-West"**
Dans une architecture microservices, le trafic "North-South" désigne l'entrée des clients vers vos serveurs. Le trafic "
East-West" désigne les échanges internes entre vos services. gRPC est le champion du trafic East-West.

**Contrats stricts et Polyglottisme**
Dans une grande entreprise, le service A peut être en C# et le service B en Go. Le fichier `.proto` sert de juge de
paix : il génère le code dans les deux langages, garantissant qu'ils parlent exactement la même langue sans aucune
erreur d'interprétation.

<tabs>
<tab title="Cas d'usage gRPC">

- Communication entre services internes.
- Systèmes de trading ou de calcul en temps réel.
- Objets connectés (IoT) avec peu de batterie et de bande passante.
- Microservices nécessitant du streaming bidirectionnel.

</tab>
<tab title="Points forts">

- Performance binaire ultra-rapide.
- Contrats de données impossibles à briser.
- Code généré automatiquement (gain de temps).

</tab>
</tabs>

#### Exercice rapide 4.2

Pourquoi gRPC est-il particulièrement utile dans une équipe où les développeurs utilisent des langages de programmation
différents ?

##### Correction exercice 4.2 {collapsible='true'}

Parce que le fichier `.proto` est indépendant du langage. On peut générer automatiquement les classes clientes et
serveurs en C#, Java, Go ou Python à partir du même contrat, ce qui garantit une compatibilité parfaite entre les
services.

---

### 4.3 Le modèle hybride {id="notion-4.3"}

En réalité, les architectures modernes ne choisissent pas l'un ou l'autre : elles utilisent les deux. On parle
d'architecture hybride.

**La passerelle (API Gateway)**
On place souvent une passerelle à l'entrée du système. Elle reçoit des requêtes REST du monde extérieur, puis les
transforme en appels gRPC ultra-rapides pour discuter avec les services internes.

```mermaid
graph TD
    subgraph "Monde Extérieur (Public)"
        User[Navigateur/Mobile]
    end

    subgraph "Infrastructure Interne (Privé)"
        Gateway[API Gateway]
        S1[Service Commande]
        S2[Service Paiement]
        S3[Service Stock]
    end

    User -- " REST / JSON " --> Gateway
    Gateway -- " gRPC (Rapide) " --> S1
    S1 -- " gRPC " --> S2
    S1 -- " gRPC " --> S3
```

<tip>
Utilisez gRPC pour tout ce qui reste "à la maison" (votre réseau interne) et REST pour tout ce qui sort "dans la rue" (internet public).
</tip>

#### Exercice rapide 4.3

Dans un modèle hybride, quel est le rôle de l'API Gateway ?

##### Correction exercice 4.3 {collapsible='true'}

Elle sert de traducteur : elle transforme les requêtes REST/JSON venant des clients externes en appels gRPC optimisés
pour les services internes de l'entreprise.

---

### Exercice de synthèse : Partie 4

**Scénario :** Vous concevez le système d'une banque en ligne.

1. Un service "MobileApp" doit consulter le solde du compte.
2. Un service interne "CalculInterets" doit scanner 10 millions de comptes chaque nuit en communiquant avec le service "
   BaseClients".

**Question :** Quelles technologies recommandez-vous pour le point 1 et pour le point 2 ? Justifiez votre choix.

Correction exercice de synthèse {collapsible='true'}

1. **Point 1 (MobileApp) : REST/Refit**. L'application mobile est sur un réseau public instable. REST est plus simple à
   sécuriser via des proxies standards et mieux supporté par les frameworks mobiles.
2. **Point 2 (CalculInterets) : gRPC**. Le volume est énorme (10 millions de comptes). La performance binaire et la
   réduction de la charge CPU/Réseau permettront de finir le traitement beaucoup plus rapidement et à moindre coût
   serveur.

---

### Conclusion de la partie 4

Le choix d'une technologie n'est jamais définitif, mais il doit être réfléchi.

- **Refit** est votre allié pour la productivité et la communication avec le monde extérieur.
- **gRPC** est votre moteur de course pour la performance interne et la rigueur contractuelle.

En tant que Concepteur Développeur d'Application, votre rôle est de construire des ponts adaptés au trafic qu'ils vont
supporter. Vous avez maintenant toutes les clés pour structurer des architectures microservices modernes, robustes et
scalables.

## TP : Orchestration d'un système de commande

L'objectif de ce TP est de mettre en pratique les deux modes de communication étudiés (REST/Refit et gRPC) au sein d'une
architecture microservices. Nous allons simuler un système d'e-commerce simplifié composé de deux services :

1. **ProductService (Le Fournisseur) :** Gère le catalogue des produits.
2. **OrderService (Le Consommateur) :** Gère les commandes et doit vérifier la disponibilité des produits.

```mermaid
graph LR
    subgraph "OrderService (Port 8081)"
        A[Gestion des Commandes]
    end
    subgraph "ProductService (Port 8080)"
        B[Catalogue Produits]
    end
    A -- " 1. Refit (REST) " --> B
    A -- " 2. Migration vers gRPC " --> B
```

---

### Phase 1 : Mise en place de la communication REST avec Refit

Dans cette première phase, nous allons créer une communication classique mais typée.

<procedure title="Étape 1 : Création du ProductService (Source de données)">
<step>
Créez une Web API ASP.NET Core nommée <code>ProductService</code>.
</step>
<step>
Définissez un modèle <code>Product</code> avec un ID, un Nom et un Prix.
</step>
<step>
Créez un endpoint GET <code>/products/{id}</code> qui retourne un produit factice.
</step>
</procedure>

<procedure title="Étape 2 : Configuration du OrderService avec Refit">
<step>
Créez un projet Web API nommé <code>OrderService</code>.
</step>
<step>
Installez le package NuGet <code>Refit.HttpClientFactory</code>.
</step>
<step>
Créez l'interface <code>IProductClient</code> correspondant à l'API du ProductService.
</step>
<step>
Configurez le client dans <code>Program.cs</code>.
</step>
</procedure>

**Code attendu pour l'interface Refit :**

```c#
public interface IProductClient
{
    [Get("/products/{id}")]
    Task<ProductDto> GetProductAsync(int id);
}

public record ProductDto(int Id, string Name, decimal Price);
```

---

### Phase 2 : Migration vers gRPC pour la performance

Nous allons maintenant ajouter une couche gRPC au `ProductService` pour permettre au `OrderService` de récupérer les
informations de manière plus performante.

<procedure title="Étape 3 : Création du contrat Protobuf">
<step>
Créez un dossier <code>Protos</code> dans les deux projets.
</step>
<step>
Créez un fichier <code>catalog.proto</code> partagé.
</step>
</procedure>

**Contenu du fichier catalog.proto :**

```protobuf
syntax = "proto3";

option csharp_namespace = "Ecommerce.Grpc";

service CatalogProvider {
  rpc GetProductInfo (ProductRequest) returns (ProductResponse);
}

message ProductRequest {
  int32 id = 1;
}

message ProductResponse {
  int32 id = 1;
  string name = 2;
  double price = 3;
}
```

<procedure title="Étape 4 : Implémentation du serveur (ProductService)">
<step>
Ajoutez le package <code>Grpc.AspNetCore</code>.
</step>
<step>
Modifiez le <code>.csproj</code> pour inclure le proto en tant que <code>Server</code>.
</step>
<step>
Créez la classe <code>CatalogService</code> qui hérite de <code>CatalogProvider.CatalogProviderBase</code>.
</step>
</procedure>

---

### Phase 3 : Déploiement et Test avec Docker

Pour simuler un environnement de production, nous allons conteneuriser nos services.

<procedure title="Étape 5 : Orchestration Docker">
<step>
Créez un <code>Dockerfile</code> pour chaque service.
</step>
<step>
Créez un fichier <code>docker-compose.yml</code> pour lier les deux services.
</step>
<step>
Utilisez le nom du service Docker dans l'URL de base du client (ex: <code>http://product-service:8080</code>).
</step>
</procedure>

---

### Correction du TP {collapsible='true'}

#### 1. Implémentation du serveur gRPC (ProductService)

```c#
// Services/CatalogGrpcService.cs
public class CatalogGrpcService : CatalogProvider.CatalogProviderBase
{
    public override Task<ProductResponse> GetProductInfo(
        ProductRequest request, 
        ServerCallContext context)
    {
        // Logique de simulation
        return Task.FromResult(new ProductResponse
        {
            Id = request.Id,
            Name = "Clavier Mécanique",
            Price = 89.99
        });
    }
}

// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddGrpc();
var app = builder.Build();
app.MapGrpcService<CatalogGrpcService>();
app.Run();
```

#### 2. Implémentation du client gRPC (OrderService)

```c#
// Dans le contrôleur de OrderService
[ApiController]
[Route("orders")]
public class OrderController : ControllerBase
{
    private readonly CatalogProvider.CatalogProviderClient _grpcClient;

    public OrderController(CatalogProvider.CatalogProviderClient grpcClient)
    {
        _grpcClient = grpcClient;
    }

    [HttpPost]
    public async Task<IActionResult> CreateOrder(int productId)
    {
        var request = new ProductRequest { Id = productId };
        var product = await _grpcClient.GetProductInfoAsync(request);
        
        return Ok(new { 
            Msg = "Commande créée", 
            ProductName = product.Name 
        });
    }
}
```

#### 3. Fichier Docker Compose (Orchestration)

```yaml
version: '3.8'
services:
  product-service:
    build: ./ProductService
    ports:
      - "8080:8080"
      - "5001:5001" # Port gRPC

  order-service:
    build: ./OrderService
    ports:
      - "8081:8080"
    environment:
      - ProductApi__BaseUrl=http://product-service:8080
      - GrpcSettings__Url=http://product-service:5001
    depends_on:
      - product-service
```

#### 4. Analyse de la démarche

Dans ce TP, nous avons d'abord établi une connexion via Refit. Cette étape est cruciale pour comprendre comment
simplifier REST. Ensuite, l'ajout de gRPC montre la puissance du contrat binaire. En utilisant Docker Compose, nous
avons appris que la communication inter-services ne se fait pas via `localhost`, mais via les noms de services définis
dans le fichier YAML, car Docker gère son propre système de noms (DNS).

## Conclusion et Auto-évaluation

Ce module vous a permis de franchir une étape cruciale dans votre parcours de Concepteur Développeur d'Application : passer d'une application isolée à un écosystème de services qui communiquent de manière professionnelle.

Nous avons vu que la communication inter-services ne se résume pas à envoyer du texte sur le réseau. C'est avant tout une question de **contrat** et de **fiabilité**. Que vous choisissiez la souplesse de **Refit** pour vos APIs REST ou la puissance binaire de **gRPC** pour vos flux internes, l'objectif reste le même : transformer des échanges fragiles en dialogues structurés et performants.

```mermaid
graph TD
    A[Besoin de communication] --> B{Contexte ?}
    B -- "Public / Web / Mobile" --> C[REST + Refit]
    B -- "Interne / Haute Performance" --> D[gRPC + Protobuf]
    C --> E[Productivité et Lisibilité]
    D --> F[Vitesse et Typage Fort]
    E --> G[Architecture Robuste]
    F --> G
```

En maîtrisant ces deux approches, vous êtes désormais capable de concevoir des systèmes capables de monter en charge (scalabilité) tout en restant faciles à maintenir.

---

### Auto-évaluation

Testez vos connaissances pour valider votre compréhension de ce module.

#### Questions à Choix Multiple (QCM)

**1. Quelle est la caractéristique principale d'une bibliothèque "déclarative" comme Refit ?**
- A) Elle oblige à écrire manuellement la sérialisation JSON.
- B) Elle permet de générer des interfaces graphiques automatiquement.
- C) Elle permet de définir le contrat d'une API via une interface sans écrire le code de la requête.
- D) Elle remplace totalement le besoin d'utiliser Docker.

**2. Dans un fichier Protobuf (.proto), à quoi servent les numéros après les champs (ex: `string name = 2;`) ?**
- A) À définir la valeur par défaut du champ.
- B) À identifier de manière unique le champ dans le format binaire pour assurer la compatibilité.
- C) À indiquer le nombre de caractères maximum autorisés.
- D) À définir l'ordre d'affichage dans la console.

**3. Pourquoi gRPC est-il considéré comme plus performant que REST/JSON ?**
- A) Parce qu'il utilise le format texte XML plus léger que le JSON.
- B) Parce qu'il ne nécessite aucune connexion réseau.
- C) Parce qu'il utilise exclusivement des serveurs sous Linux.
- D) Parce qu'il utilise un format binaire compact et le multiplexage de HTTP/2.

**4. Quel outil est généralement utilisé avec Refit pour gérer les tentatives de réessai (Retry) en cas de panne réseau ?**
- A) Polly
- B) Entity Framework
- C) Newtonsoft.Json
- D) Docker Compose

**5. Dans quelle situation est-il préférable de garder une API REST plutôt que de passer à gRPC ?**
- A) Pour la communication entre deux services back-end très sollicités.
- B) Pour l'envoi de gros fichiers binaires entre serveurs.
- C) Pour exposer une API publique destinée à des développeurs externes utilisant divers langages.
- D) Pour réduire la consommation CPU d'un service interne.

#### Questions Ouvertes

1.  Expliquez la différence entre le trafic "North-South" et le trafic "East-West" dans une architecture microservices, et précisez quelle technologie est privilégiée pour chacun.
2.  Pourquoi l'utilisation d'un fichier de contrat (`.proto`) est-elle à la fois une contrainte et un avantage majeur pour une équipe de développement ?
3.  Décrivez comment l'utilisation de Docker facilite le test des communications inter-services durant la phase de développement.

---

### Réponses à l'auto-évaluation {collapsible="true"}

#### Réponses au QCM

1.  **Réponse C** : Refit permet de définir le contrat via une interface, éliminant le code répétitif (boilerplate) de gestion des requêtes.
2.  **Réponse B** : Ces numéros (tags) sont essentiels en binaire pour identifier les données. Ils permettent d'ajouter des champs sans casser la compatibilité avec les anciennes versions.
3.  **Réponse D** : Le binaire réduit la taille des messages et HTTP/2 permet d'envoyer plusieurs requêtes simultanément sur le même canal.
4.  **Réponse A** : Polly est la bibliothèque de référence en .NET pour la résilience et la gestion des fautes temporaires.
5.  **Réponse C** : REST est le standard universel pour le Web public car il ne nécessite pas de partage de fichiers de contrat complexes et est lisible par tous.

#### Réponses aux questions ouvertes

**1. Trafic North-South vs East-West**
Le trafic North-South désigne les flux entrant et sortant de votre infrastructure (du client externe vers vos serveurs). On privilégie REST/Refit pour sa compatibilité universelle. Le trafic East-West désigne la communication entre vos microservices internes. On privilégie gRPC pour optimiser la latence, réduire la charge CPU et garantir un typage fort entre les services.

**2. Avantages et contraintes du contrat .proto**
C'est une contrainte car elle impose une étape supplémentaire de conception avant de coder et nécessite de partager ce fichier entre les services. C'est un avantage majeur car il sert de "source de vérité" unique. Il permet de générer automatiquement du code client/serveur sans erreur de typage, garantissant que si le contrat compile, la communication fonctionnera, quel que soit le langage utilisé (C#, Go, Python).

**3. Docker et communication inter-services**
Docker permet de simuler un réseau complet sur une seule machine. Grâce à Docker Compose, on peut donner des noms d'hôtes fixes aux services (ex: `product-api`). Au lieu d'utiliser des adresses IP variables ou des `localhost` instables, les services se contactent par leurs noms DNS internes. Cela permet de tester les configurations de Refit et gRPC dans des conditions identiques à celles de la production (Cloud/Kubernetes).

```c#
// Exemple de ce que Docker permet de simplifier dans la config :
builder.Services.AddRefitClient<IProductApi>()
    .ConfigureHttpClient(c => c.BaseAddress = new Uri("http://product-service")); 
    // "product-service" est le nom du conteneur Docker
```