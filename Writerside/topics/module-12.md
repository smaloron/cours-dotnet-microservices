# Sécurisation et Gestion de l'Identité dans les Architectures Distribuées

Imaginez que vous travaillez dans une petite entreprise familiale. Tout le monde se connaît. Si vous entrez dans le
bureau du comptable pour demander un document, il vous reconnaît physiquement et vous le donne. C'est l'image du *
*monolithe** : l'application est un bloc unique, elle connaît l'utilisateur via une session stockée dans sa propre
mémoire.

Maintenant, imaginez que cette entreprise devienne une multinationale avec des milliers de bureaux répartis dans le
monde entier, chacun géré par une équipe différente (nos **microservices**). Vous ne pouvez plus compter sur la
reconnaissance physique. Si vous demandez un accès à un serveur à Singapour depuis Paris, le serveur doit pouvoir
vérifier qui vous êtes, si votre identité est authentique et si vous avez le droit d'accéder à cette ressource précise,
sans avoir à appeler le siège social à chaque seconde.

Le passage aux architectures distribuées brise le périmètre de sécurité traditionnel. On ne peut plus se contenter d'un
simple "pare-feu" qui protège l'entrée. Dans ce nouveau paradigme, nous appliquons le principe du **Zero Trust** (Ne
jamais faire confiance, toujours vérifier). Chaque service, chaque requête, doit porter sa propre preuve d'identité,
vérifiable de manière autonome.

L'enjeu de ce module est de vous apprendre à transformer cette complexité en un système robuste et fluide. Nous allons
passer d'une sécurité artisanale à une infrastructure d'identité industrielle utilisant les standards mondiaux : *
*OAuth2** et **OpenID Connect**.

<note>
La sécurité n'est pas une option que l'on ajoute à la fin du projet, c'est une fondation sur laquelle repose toute la confiance de vos utilisateurs et la survie technique de votre écosystème.
</note>

### Objectifs du module

Au terme de ce module, vous serez capable de :

- Déployer et configurer un fournisseur d'identité (**Identity Provider**) centralisé comme **Keycloak** en utilisant *
  *Docker**.
- Expliquer le fonctionnement et la structure d'un **JSON Web Token (JWT)** ainsi que son rôle dans l'authentification
  sans état (stateless).
- Implémenter le middleware d'authentification et d'autorisation dans une application **ASP.NET Core** pour sécuriser
  des points d'accès API.
- Configurer des politiques d'accès fines basées sur les rôles (**RBAC**) et les revendications (**Claims**).
- Mettre en œuvre le flux **Client Credentials** pour sécuriser la communication directe entre deux microservices (
  Machine-to-Machine).
- Propager l'identité de l'utilisateur à travers plusieurs services en utilisant le **Token Relay Pattern** via une
  passerelle d'API (**API Gateway**).
- Utiliser des bibliothèques comme **Refit** ou les clients **gRPC** pour transmettre de manière transparente les jetons
  de sécurité.

<deflist title="Concepts clés">
<def title="Authentification">
L'acte de vérifier l'identité d'une entité (Qui êtes-vous ?).
</def>
<def title="Autorisation">
L'acte de vérifier les droits d'accès d'une entité (Qu'avez-vous le droit de faire ?).
</def>
<def title="JWT (JSON Web Token)">
Un standard ouvert (RFC 7519) qui définit une manière compacte et sécurisée de transmettre des informations entre des parties sous forme d'objet JSON.
</def>
<def title="IdP (Identity Provider)">
Un système qui crée, maintient et gère les informations d'identité tout en fournissant des services d'authentification aux applications.
</def>
</deflist>

## 1. Centralisation avec un Identity Provider (IdP)

Cette partie aborde la mise en place du "cerveau" de votre sécurité. Dans un système distribué, la pire erreur serait de
demander à chaque microservice de gérer sa propre base de données d'utilisateurs et sa propre logique de connexion.
Pourquoi ? Parce que si vous changez la règle de complexité des mots de passe, vous devriez modifier tous vos services.

L'Identity Provider (Fournisseur d'Identité) centralise cette responsabilité. C'est l'unique source de vérité qui
authentifie les utilisateurs et délivre des "laissez-passer" (tokens) que tous les autres services reconnaîtront.

### 1.1 Le choix de la solution technique {id="notion-1.1"}

Comment choisissez-vous un système de serrure pour un hôtel de 500 chambres ? Allez-vous forger chaque clé à la main (
développement maison) ou installer un système de cartes magnétiques industriel éprouvé (IdP) ?

Dans le monde du développement, créer son propre système d'authentification est souvent une mauvaise idée. La sécurité
est un métier à part entière. Voici les options qui s'offrent à vous :

- **Keycloak** : C'est le "Couteau Suisse" open-source. Il s'installe facilement via Docker. Il est extrêmement complet
  mais peut sembler complexe au début.
- **Duende IdentityServer** : C'est la solution de référence pour l'écosystème .NET. Elle s'intègre comme un middleware
  dans votre code C#. C'est très puissant pour les développeurs qui veulent garder le contrôle total en code.
- **SaaS (Auth0 / Azure AD B2C)** : Vous déléguez tout à un tiers. C'est sécurisé et rapide à mettre en place, mais cela
  devient vite coûteux et vous rend dépendant d'un fournisseur externe.

Pour notre apprentissage, nous allons privilégier **Keycloak** car il illustre parfaitement la séparation des
responsabilités entre l'identité et vos microservices C#.

```mermaid
graph TD
    User[Utilisateur] -->|1 . Demande de connexion| IdP[Keycloak / IdP]
    IdP -->|2 . Vérification identité| DB[(Base de données Users)]
    IdP -->|3 . Emission d'un Jeton - JWT| User
    User -->|4 . Requête + Jeton| Microservice[Microservice C#]
    Microservice -->|5 . Validation locale du jeton| Microservice
```

#### Mise en œuvre de Keycloak avec Docker

Pour démarrer un serveur d'identité localement, nous utilisons Docker. Voici un fichier de configuration simple.

```yaml
version: '3.8'

services:
  keycloak:
    image: quay.io/keycloak/keycloak:23.0
    command: start-dev
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: admin
    ports:
      - "8080:8080"
```

<procedure title="Lancement de l'environnement">
<step>Créez un fichier nommé <code>docker-compose.yml</code> avec le contenu ci-dessus.</step>
<step>Ouvrez un terminal dans le dossier et lancez <code>docker-compose up -d</code>.</step>
<step>Accédez à l'interface sur <code>http://localhost:8080</code>.</step>
</procedure>

<note>
Dans une infrastructure de production, on ne stocke jamais les identifiants admin en clair dans le fichier compose. On utilise des secrets Docker ou des variables d'environnement sécurisées.
</note>

#### Exercice rapide 1.1

Quelle solution choisiriez-vous pour un projet .NET où vous avez besoin d'une personnalisation totale du flux d'
authentification directement en C# ?

#### Correction exercice 1.1 {collapsible='true'}

La réponse est **Duende IdentityServer**. Puisqu'il s'exécute comme un middleware ASP.NET Core, il permet d'injecter des
services C# personnalisés pour valider les utilisateurs ou modifier le contenu des jetons directement dans votre langage
de prédilection.

---

### 1.2 Concepts clés de l'IdP : Realms, Clients et Scopes {id="notion-1.2"}

Imaginez un grand parc d'attractions.
Le **Realm** est le parc lui-même (ex: "Disneyland"). Tout ce qui se passe à l'intérieur appartient à cet univers.
Le **Client** est l'attraction ou la boutique (ex: "Space Mountain" ou "Boutique de souvenirs"). Chaque client doit être
déclaré auprès du parc pour avoir le droit d'opérer.
Le **Scope** est le type de ticket que vous possédez (ex: "Accès VIP" ou "Accès Enfant"). Il définit ce que vous avez le
droit de faire une fois dans l'attraction.

Dans Keycloak ou tout IdP moderne, nous retrouvons ces trois piliers :

<deflist title="Terminologie de l'IdP">
<def title="Realm">
Un espace isolé qui contient ses propres utilisateurs, groupes et configurations. On crée souvent un Realm par projet ou par environnement (Dev, Prod).
</def>
<def title="Client">
Une application qui demande à l'IdP d'authentifier un utilisateur. Il peut s'agir de votre application Web (Frontend), d'une application mobile, ou même d'un autre microservice.
</def>
<def title="Scope">
Une chaîne de caractères qui représente une autorisation demandée par le client. Par exemple, le scope <code>email</code> permet au client d'accéder à l'adresse mail de l'utilisateur.
</def>
</deflist>

#### Exemple de configuration d'un Client

Lorsqu'on déclare un microservice comme client dans l'IdP, on lui attribue un `ClientId` et souvent un `ClientSecret` (
un mot de passe pour le service lui-même).

```mermaid
classDiagram
    class Realm {
        +String Name
        +List Users
    }
    class Client {
        +String ClientId
        +String Secret
        +Boolean PublicClient
    }
    class Scope {
        +String Name
        +String Description
    }
    Realm "1" -- "*" Client: contient
    Client "*" -- "*" Scope: demande
```

#### Exercice rapide 1.2

Vous développez une application mobile et une API de gestion de stock. Combien de "Clients" devez-vous créer dans votre
Realm Keycloak ?

#### Correction exercice 1.2 {collapsible='true'}

Il faut créer **deux clients**.

1. Un client pour l'application mobile (souvent configuré en "Public Client" car on ne peut pas cacher de secret dans
   une application installée sur le téléphone de l'utilisateur).
2. Un client pour l'API de gestion de stock (souvent configuré en "Confidential" pour les échanges de service à
   service).

---

### Exercice de fin de partie : Configuration initiale de la sécurité

L'objectif est de préparer votre environnement Keycloak pour accueillir votre futur microservice de gestion de
commandes.

<procedure title="Configuration de l'IdP">
<step>Créez un Realm nommé <code>EcommerceRealm</code>.</step>
<step>Créez un utilisateur nommé <code>dev_user</code> avec le mot de passe <code>password123</code>.</step>
<step>Créez un Client nommé <code>order-service-api</code>. 
      Activez l'option "Client Authentication" (ce qui en fera un client confidentiel).</step>
<step>Dans l'onglet "Service Accounts Roles" du client, vérifiez que le client peut obtenir des jetons pour lui-même.</step>
<step>Créez un Client Scope nommé <code>orders:write</code>.</step>
</procedure>

#### Correction de l'exercice {collapsible='true'}

Pour valider votre configuration, vous devriez être capable d'obtenir un jeton d'accès via un appel HTTP (avec Postman
ou cURL) vers le point de terminaison suivant :
`POST http://localhost:8080/realms/EcommerceRealm/protocol/openid-connect/token`

Avec les paramètres suivants dans le corps de la requête (x-www-form-urlencoded) :

- `client_id`: `order-service-api`
- `client_secret`: `(votre_secret_genere_par_keycloak)`
- `grant_type`: `client_credentials`
- `scope`: `orders:write`

Si vous recevez un objet JSON contenant un `access_token`, votre infrastructure de centralisation est prête.

---

### Conclusion de la Partie 1

Nous avons vu que la centralisation de l'identité via un Identity Provider (IdP) comme Keycloak permet de sortir la
logique complexe de sécurité de nos microservices.

- Nous avons un **Realm** pour isoler nos données.
- Nous avons déclaré nos applications comme **Clients**.
- Nous avons défini des **Scopes** pour exprimer les permissions.

C'est la première pierre de notre architecture "Zero Trust". Dans la partie suivante, nous allons voir comment ce fameux
jeton (Token) circule entre nos services et comment lire les informations qu'il contient.

## 2. Le voyage du Token (JWT Flow)

Dans la partie précédente, nous avons mis en place notre serveur d'identité. Maintenant, imaginez que ce serveur est une
mairie qui délivre des passeports. Une fois que vous avez votre passeport, vous n'avez pas besoin de retourner à la
mairie à chaque fois que vous voulez prendre l'avion, entrer dans un musée ou franchir une frontière. Le document
lui-même contient la preuve de qui vous êtes et il est infalsifiable grâce au sceau officiel.

Dans une architecture microservices, le **JWT (JSON Web Token)** est ce passeport. L'objectif de cette partie est de
comprendre comment ce jeton est construit, comment il circule de service en service, et comment nos APIs vérifient sa
validité sans avoir à contacter l'IdP en permanence.

---

### 2.1 Anatomie d'un JSON Web Token (JWT) {id="notion-2.1"}

Pourquoi le JWT est-il devenu le standard absolu de l'identité moderne ?

Imaginez un billet de concert. Il contient le nom de l'artiste, la date, votre numéro de siège, et il possède un
hologramme de sécurité. N'importe quel agent de sécurité peut lire les informations et vérifier l'hologramme pour
s'assurer que le billet n'est pas une photocopie.

Un JWT fonctionne exactement de la même manière : c'est un objet JSON qui a été encodé et signé numériquement.

Un JWT est composé de trois parties distinctes séparées par des points (`.`) :

1. **Header (En-tête)** : Indique le type de jeton et l'algorithme de signature utilisé (souvent RS256).
2. **Payload (Charge utile)** : Contient les **Claims** (revendications). Ce sont les informations sur l'utilisateur (
   ID, email, rôles) et sur le jeton lui-même (date d'expiration).
3. **Signature** : Permet de vérifier que le jeton n'a pas été modifié en chemin. Elle est créée en combinant le header,
   le payload et une clé secrète connue du serveur.

```mermaid
graph TD
    subgraph JWT_Structure
        H[Header: Algorithme & Type]
        P[Payload: Données/Claims]
        S[Signature: Validation]
    end
    H -->|Base64Url| Enc1[Partie 1]
    P -->|Base64Url| Enc2[Partie 2]
    S -->|Base64Url| Enc3[Partie 3]
    Enc1 -.-> Full[Partie1.Partie2.Partie3]
    Enc2 -.-> Full
    Enc3 -.-> Full
```

<warning title="Attention à la confidentialité">
Le contenu d'un JWT est simplement encodé en Base64, il n'est **pas crypté**. N'importe qui peut lire les informations à l'intérieur (par exemple via le site jwt.io). Vous ne devez jamais stocker de données sensibles comme un mot de passe ou un numéro de carte bancaire dans le Payload d'un JWT.
</warning>

#### Exemple de Payload (Claims standards)

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "iat": 1516239022,
  "exp": 1516242622,
  "roles": [
    "admin",
    "editor"
  ]
}
```

<deflist title="Glossaire des Claims">
<def title="sub (Subject)">
L'identifiant unique de l'utilisateur (son ID en base de données).
</def>
<def title="exp (Expiration Time)">
Le moment précis où le jeton ne sera plus valide.
</def>
<def title="iat (Issued At)">
La date de création du jeton.
</def>
<def title="iss (Issuer)">
L'URL de l'Identity Provider qui a généré le jeton.
</def>
</deflist>

#### Exercice rapide 2.1

Si un utilisateur modifie manuellement son rôle de `user` à `admin` dans la partie Payload d'un JWT qu'il a reçu,
pourquoi le microservice va-t-il rejeter la requête ?

#### Correction exercice 2.1 {collapsible='true'}

Le microservice va rejeter la requête car lors de la vérification, il va recalculer la **Signature**. Comme le contenu
du Payload a changé, la signature générée ne correspondra plus à la signature jointe au jeton. La validation échouera.

---

### 2.2 Le Gateway comme Gardien (Entry Point) {id="notion-2.2"}

Comment gérez-vous l'entrée d'une boîte de nuit ? Vous avez un videur à la porte principale qui vérifie les cartes
d'identité. S'il laisse passer quelqu'un, les barmans à l'intérieur n'ont plus besoin de vérifier l'identité complète,
ils font confiance au travail du videur.

Dans notre architecture, l'**API Gateway** (YARP ou Ocelot) joue le rôle du videur. Elle intercepte la requête, vérifie
si le JWT est présent et valide. Si c'est le cas, elle transmet la requête aux services internes. C'est ce qu'on appelle
le **Token Relay Pattern**.

#### Schéma de propagation du Token

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant G as API Gateway (YARP)
    participant S as Order Service
    U ->> G: GET /orders (Header: Authorization Bearer JWT)
    Note over G: Validation du JWT<br/>(Signature + Expiration)
    G ->> S: GET /internal/orders (Relay JWT)
    S ->> S: Extraction des Claims (User ID)
    S -->> G: JSON Data
    G -->> U: JSON Data
```

#### Configuration de base dans l'API Gateway

Si vous utilisez YARP (le reverse proxy de Microsoft), la configuration consiste à s'assurer que le header
`Authorization` est bien transmis. Par défaut, YARP transmet la plupart des headers.

<note>
L'avantage de valider le token à la Gateway est d'économiser des ressources. Si le token est expiré, la requête est rejetée immédiatement sans même toucher vos microservices métiers.
</note>

#### Exercice rapide 2.2

Dans un système où la Gateway fait le travail de "videur", est-il tout de même nécessaire que le microservice interne
vérifie le jeton ?

#### Correction exercice 2.2 {collapsible='true'}

**Oui**, c'est une recommandation du modèle **Zero Trust**. Si un attaquant parvient à pénétrer votre réseau interne et
à appeler le microservice directement en contournant la Gateway, le microservice doit être capable de se défendre
lui-même en demandant un jeton valide.

---

### 2.3 Communication Service-à-Service (Machine-to-Machine) {id="notion-2.3"}

Parfois, un microservice doit en appeler un autre sans qu'un utilisateur humain ne soit à l'origine de l'action. Par
exemple, un service de "Reporting" qui tourne la nuit et appelle le service "Stock" pour générer un bilan.

Il n'y a pas d'identifiant/mot de passe d'utilisateur ici. On utilise le flux **Client Credentials**. Le service
s'identifie en tant qu'application auprès de Keycloak.

#### Exemple de récupération de token en C#

Voici comment un service peut demander son propre jeton pour appeler un confrère.

```c#
public async Task<string> GetServiceTokenAsync()
{
    var client = new HttpClient();
    // Appel vers le endpoint de token de Keycloak
    var response = await client.PostAsync(
        "http://keycloak:8080/realms/Ecommerce/protocol/openid-connect/token",
        new FormUrlEncodedContent(new Dictionary<string, string>
        {
            { "grant_type", "client_credentials" },
            { "client_id", "reporting-service" },
            { "client_secret", "votre_secret_tres_protege" }
        })
    );

    var content = await response.Content.ReadAsStringAsync();
    // Extraction simplifiée du jeton
    return content; 
}
```

#### Exercice rapide 2.3

Quelle est la principale différence entre le flux "Authorization Code" (pour les humains) et "Client Credentials" (pour
les machines) ?

#### Correction exercice 2.3 {collapsible='true'}

Dans le flux **Client Credentials**, il n'y a pas d'étape de connexion interactive (pas d'écran de login). L'application
fournit directement ses propres identifiants (ID et Secret) pour prouver son identité.

---

### Exercice de fin de partie : Simulation d'un voyage de jeton

Vous allez simuler manuellement le flux complet entre un client, la Gateway et un service.

<procedure title="Exercice pratique">
<step>

Utilisez Postman pour obtenir un token auprès de Keycloak pour l'utilisateur <code>dev_user</code> créé en partie 1.

</step>

<step>

Copiez ce token et décodez-le sur le site <a href="https://jwt.io">jwt.io</a>. Identifiez le claim <code>sub</code>.

</step>

<step>

Simulez une requête de la Gateway vers un microservice en créant une requête HTTP vers un endpoint fictif, en ajoutant manuellement le header <code>Authorization: Bearer <votre_token></code>.

</step>

<step>

Expliquez comment le microservice pourrait extraire l'ID de l'utilisateur sans interroger de base de données.

</step>

</procedure>

#### Correction de l'exercice {collapsible='true'}

Le microservice n'a pas besoin de base de données pour connaître l'utilisateur car l'information est "auto-contenue"dans
le JWT.

1. Le microservice reçoit le jeton.
2. Il vérifie la signature avec la clé publique de Keycloak.
3. Il lit la valeur associée à la clé `"sub"` dans le JSON du Payload.
   C'est cet ID qui sera utilisé pour filtrer les données (ex: `SELECT * FROM Orders WHERE UserId = 'valeur_du_sub'`).

---

### Conclusion de la Partie 2

Nous avons compris que le JWT est le vecteur d'identité privilégié des architectures distribuées.

- Il est **stateless** (sans état) : le serveur n'a pas besoin de stocker de session en mémoire.
- Il est **portable** : il voyage de la Gateway aux services internes.
- Il permet une communication **Machine-to-Machine** sécurisée.

Cependant, posséder un passeport valide ne signifie pas que vous avez le droit d'entrer partout. Dans la partie
suivante, nous allons voir comment utiliser les informations contenues dans ce jeton pour autoriser ou interdire des
actions précises dans notre code C#.

## 3. Autorisation Fine (Scopes & Claims)

Entrer dans un bâtiment sécurisé est une chose, mais avoir le droit d'ouvrir le coffre-fort ou d'accéder à la salle des
serveurs en est une autre. Dans les deux parties précédentes, nous avons vu comment prouver notre identité (
Authentification). Maintenant, nous allons nous concentrer sur ce que nous avons le droit de faire une fois identifiés (
Autorisation).

Cette partie est cruciale car elle définit la logique métier de votre sécurité : comment s'assurer qu'un utilisateur ne
puisse pas supprimer la commande d'un autre ou qu'un simple employé ne puisse pas modifier les salaires.

---

### 3.1 Authentification vs Autorisation {id="notion-3.1"}

Imaginez que vous allez à l'aéroport.
L'**Authentification**, c'est le moment où vous montrez votre passeport à la police aux frontières. Ils vérifient que
vous êtes bien la personne sur la photo.
L'**Autorisation**, c'est quand vous présentez votre carte d'embarquement à la porte de l'avion. Même si votre passeport
est valide, vous n'entrerez pas dans l'avion pour Tokyo si votre billet est pour Lisbonne.

En .NET, cette distinction se traduit par deux étapes distinctes dans le traitement d'une requête :

1. **L'Authentification** : Est-ce que le jeton JWT est valide ? Si oui, l'objet `HttpContext.User` est rempli avec les
   informations du jeton.
2. **L'Autorisation** : Est-ce que cet utilisateur possède le rôle ou la permission nécessaire pour cette action
   précise ?

```mermaid
graph TD
    Request[Requête HTTP] --> Auth{Authentification}
    Auth -- Non --> 401[401 Unauthorized]
    Auth -- Oui --> Pop[Remplit ClaimsPrincipal]
    Pop --> AuthZ{Autorisation}
    AuthZ -- Non --> 403[403 Forbidden]
    AuthZ -- Oui --> Controller[Exécution du Contrôleur]
```

<note>
Notez bien la différence de code de retour : 
- 401 (Unauthorized) signifie "Je ne sais pas qui vous êtes".
- 403 (Forbidden) signifie "Je sais qui vous êtes, mais vous n'avez pas le droit d'être ici".
</note>

#### Exercice rapide 3.1

Un utilisateur se connecte avec succès mais tente d'accéder à une page d'administration alors qu'il est un simple
visiteur. Quel code de statut HTTP l'API doit-elle renvoyer ?

#### Correction exercice 3.1 {collapsible='true'}

Elle doit renvoyer un code **403 Forbidden**. L'utilisateur est bien authentifié (on sait qui il est), mais il n'a pas
les droits suffisants (l'autorisation échoue).

---

### 3.2 Politiques d'autorisation (Policy-based) {id="notion-3.2"}

Imaginez un club privé qui a des règles complexes : "Pour entrer dans la zone VIP, vous devez avoir plus de 21 ans, être
membre depuis un an et porter une cravate". Plutôt que de vérifier chaque critère manuellement à l'entrée de chaque
salle, le club définit une politique "Accès VIP".

ASP.NET Core utilise ce même concept de **Policies**. Au lieu de vérifier des rôles simples, on crée des politiques qui
regroupent plusieurs critères.

#### Implémentation en C#

On configure les politiques dans le fichier `Program.cs` :

```c#
builder.Services.AddAuthorization(options =>
{
    // Politique simple basée sur un rôle
    options.AddPolicy("RequireAdminRole", 
        policy => policy.RequireRole("admin"));

    // Politique plus complexe basée sur des Claims
    options.AddPolicy("AtLeast21", 
        policy => policy.RequireClaim("age", "21", "22", "23"));
    
    // Politique exigeant plusieurs conditions
    options.AddPolicy("StrictManager", 
        policy => policy.RequireRole("manager")
                        .RequireClaim("department", "IT"));
});
```

Pour utiliser ces politiques, on utilise l'attribut `[Authorize]` sur nos contrôleurs ou nos méthodes :

```c#
[ApiController]
[Route("api/[controller]")]
public class AdminController : ControllerBase
{
    [HttpGet]
    [Authorize(Policy = "RequireAdminRole")]
    public IActionResult GetSensitiveData()
    {
        return Ok("Données confidentielles");
    }
}
```

#### Exercice rapide 3.2

Pourquoi est-il préférable d'utiliser des politiques (`Policies`) plutôt que de vérifier directement les rôles (
`Roles = "Admin"`) dans vos contrôleurs ?

#### Correction exercice 3.2 {collapsible='true'}

L'utilisation de politiques offre une meilleure **abstraction**. Si demain la règle pour être considéré comme "Admin"
change (par exemple, il faut désormais un claim supplémentaire), vous ne modifiez le code qu'à un seul endroit (dans
`Program.cs`) au lieu de parcourir tous vos contrôleurs pour changer les attributs.

---

### 3.3 Vérification des Scopes {id="notion-3.3"}

Dans le monde des microservices, on parle souvent de **Scopes**.
Analogie : Lorsque vous installez une application sur votre téléphone, elle vous demande l'autorisation d'accéder à vos
photos ou à votre micro. Ce sont des scopes. L'application (le Client) n'est pas "vous", mais elle agit en votre nom
avec un périmètre limité.

Dans une API, nous vérifions si le jeton contient le scope nécessaire. Les scopes sont généralement présents dans le
claim `scope` ou `scp`.

#### Exemple de vérification de Scope en .NET

```c#
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanWriteOrders", policy =>
        policy.RequireAuthenticatedUser()
              .RequireClaim("scope", "orders.write"));
});
```

<tip>
Le scope définit ce que l'**application** a le droit de faire, tandis que les rôles ou les claims de l'utilisateur définissent ce que l'**humain** a le droit de faire. La combinaison des deux garantit une sécurité maximale.
</tip>

#### Exercice rapide 3.3

Si un utilisateur est administrateur, mais qu'il utilise une application tierce qui n'a que le scope `read_only`,
doit-il pouvoir supprimer une commande ?

#### Correction exercice 3.3 {collapsible='true'}

**Non**. Même si l'utilisateur a les droits de le faire, l'application qu'il utilise est limitée par ses propres scopes.
La sécurité doit vérifier l'intersection des droits de l'utilisateur et des droits de l'application (scopes).

---

### 3.4 Autorisation basée sur les ressources {id="notion-3.4"}

C'est le niveau de sécurité le plus fin.
Analogie : Vous avez la clé de votre chambre d'hôtel (Autorisation). Mais cette clé ne doit pas ouvrir la chambre 204 si
vous occupez la 205. Le système doit vérifier que la ressource que vous tentez de manipuler vous appartient.

Cela ne peut pas se faire via un simple attribut `[Authorize]`, car le framework ne sait pas à l'avance quelle ressource
vous allez demander en base de données.

#### Démarche de résolution

1. Récupérer l'ID de l'utilisateur depuis le jeton (le claim `sub`).
2. Récupérer l'objet en base de données (ex: la commande).
3. Comparer l'ID du propriétaire de l'objet avec l'ID de l'utilisateur.

#### Exemple de code en C#

```c#
[HttpGet("{orderId}")]
[Authorize]
public async Task<IActionResult> GetOrder(int orderId)
{
    // 1. Extraire l'ID utilisateur du Token
    var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;

    // 2. Chercher la commande en base
    var order = await _context.Orders.FindAsync(orderId);

    if (order == null) return NotFound();

    // 3. Vérification de propriété
    if (order.OwnerId != userId && !User.IsInRole("Admin"))
    {
        return Forbid(); // 403
    }

    return Ok(order);
}
```

---

### Exercice de fin de partie : Système de gestion de documents

Vous devez concevoir la logique d'autorisation pour un service de gestion de documents.
Les règles sont les suivantes :

1. Tout utilisateur authentifié peut voir les documents publics.
2. Seuls les utilisateurs avec le claim `department: "HR"` peuvent voir les documents de type "Contrat".
3. Un utilisateur ne peut supprimer un document que s'il en est l'auteur (`AuthorId`).

<procedure title="Travail à faire">
<step>Proposez une configuration de politique (Policy) pour la règle n°2 dans <code>Program.cs</code>.</step>
<step>Écrivez la méthode de contrôleur <code>DeleteDocument(int id)</code> qui implémente la règle n°3.</step>
</procedure>

#### Correction de l'exercice {collapsible='true'}

**Étape 1 : Configuration de la politique**

```c#
options.AddPolicy("HRPolicy", policy => 
    policy.RequireClaim("department", "HR"));
```

**Étape 2 : Implémentation du contrôleur**

```c#
[HttpDelete("{id}")]
[Authorize]
public async Task<IActionResult> DeleteDocument(int id)
{
    var currentUserId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
    var document = await _db.Documents.FindAsync(id);

    if (document == null) return NotFound();

    // Vérification de propriété
    if (document.AuthorId != currentUserId)
    {
        // On renvoie Forbid car l'utilisateur existe mais n'a pas le droit
        return Forbid(); 
    }

    _db.Documents.Remove(document);
    await _db.SaveChangesAsync();

    return NoContent();
}
```

---

### Conclusion de la Partie 3

L'autorisation est le mécanisme qui transforme une identité brute en un système de permissions cohérent.

- Nous avons appris à distinguer le **401** du **403**.
- Nous avons vu comment les **Policies** permettent de centraliser des règles métier complexes.
- Nous avons compris l'importance des **Scopes** pour limiter les privilèges des applications clientes.
- Nous avons implémenté l'**autorisation sur les ressources** pour protéger les données individuelles des utilisateurs.

Dans la partie suivante, nous allons passer à la pratique pure en configurant le middleware .NET pour qu'il sache parler
à notre serveur Keycloak.

## 4. Implémentation technique en .NET

Jusqu'à présent, nous avons compris la théorie : nous avons un serveur d'identité (Keycloak), nous savons ce qu'est un
jeton (JWT) et comment définir des règles (Policies). C'est comme si nous avions le plan d'un système de sécurité
complexe et les serrures prêtes à être posées.

L'objectif de cette partie est de passer à l'action : installer ces serrures dans nos applications ASP.NET Core. Nous
allons apprendre à configurer notre code pour qu'il sache parler à Keycloak, vérifier les jetons automatiquement et
propager cette identité vers les autres services.

---

### 4.1 Configuration du Middleware et du JWT Bearer {id="notion-4.1"}

Imaginez que vous installez un traducteur automatique à l'entrée d'une ambassade. Chaque fois qu'un visiteur arrive et
présente un document, le traducteur vérifie l'authenticité du document auprès du pays d'origine et traduit les
informations pour les gardes.

En .NET, ce traducteur est le package `Microsoft.AspNetCore.Authentication.JwtBearer`. Il va intercepter chaque requête
HTTP, extraire le jeton du header `Authorization`, et le valider.

#### Installation du package

Vous devez d'abord ajouter le package NuGet nécessaire :

```bash
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
```

#### Configuration dans Program.cs

C'est ici que l'on connecte notre API à Keycloak. Le point le plus important est l'URL de l'**Authority**. C'est l'
adresse de votre Keycloak. L'API va s'y connecter au démarrage pour télécharger les clés publiques nécessaires à la
vérification de la signature.

```c#
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

var builder = WebApplication.CreateBuilder(args);

// 1. Configuration des services d'authentification
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    // URL de votre Realm Keycloak (accessible depuis le conteneur Docker)
    options.Authority = "http://localhost:8080/realms/EcommerceRealm";
    options.RequireHttpsMetadata = false; // Uniquement pour le développement local
    
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateAudience = false, // On peut affiner ici pour vérifier l'ID du client
        NameClaimType = "preferred_username", // Mappe le claim Keycloak au User.Identity.Name
        RoleClaimType = "roles" // Mappe les rôles pour UseIsInRole()
    };
});

builder.Services.AddAuthorization();

var app = builder.Build();

// 2. Ordre crucial des Middlewares
app.UseAuthentication(); // Qui êtes-vous ?
app.UseAuthorization();  // Qu'avez-vous le droit de faire ?

app.MapControllers();
app.Run();
```

<warning title="L'ordre des middlewares">
L'ordre entre `app.UseAuthentication()` et `app.UseAuthorization()` est vital. Si vous inversez les deux, l'application tentera de vérifier vos droits avant même de savoir qui vous êtes. Résultat : vous recevrez systématiquement une erreur 403 ou 401.
</warning>

#### Exercice rapide 4.1

Pourquoi n'avons-nous pas besoin de copier la clé secrète de Keycloak dans notre fichier `appsettings.json` pour
vérifier la signature des jetons ?

#### Correction exercice 4.1 {collapsible='true'}

Grâce à la propriété `options.Authority`, le middleware .NET utilise le protocole **OpenID Connect** pour récupérer
automatiquement la clé publique de Keycloak (via l'endpoint `.well-known/openid-configuration`). Comme Keycloak signe
les jetons avec une clé privée et que nous vérifions avec la clé publique correspondante (cryptographie asymétrique),
nous n'avons jamais besoin de manipuler le secret de signature.

---

### 4.2 Sécuriser les appels entre services avec Refit {id="notion-4.2"}

Imaginez un service de messagerie interne dans une entreprise. Lorsqu'un employé envoie un colis d'un département à un
autre, il doit coller une copie de son badge sur le colis pour que le département destinataire accepte de l'ouvrir.

Lorsque notre microservice A appelle le microservice B (via une interface **Refit**), il doit transmettre le jeton JWT
de l'utilisateur. On utilise pour cela un `DelegatingHandler`. C'est un petit composant qui va s'insérer dans le
pipeline HTTP pour ajouter automatiquement le header d'autorisation.

#### Création du Handler de propagation

```c#
public class AuthHeaderHandler : DelegatingHandler
{
    private readonly IHttpContextAccessor _httpContextAccessor;

    public AuthHeaderHandler(IHttpContextAccessor httpContextAccessor)
    {
        _httpContextAccessor = httpContextAccessor;
    }

    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, 
        CancellationToken cancellationToken)
    {
        // Récupération du token depuis la requête entrante
        var token = await _httpContextAccessor.HttpContext
            .GetTokenAsync("access_token");

        if (!string.IsNullOrEmpty(token))
        {
            // Ajout du token à la requête sortante
            request.Headers.Authorization = 
                new AuthenticationHeaderValue("Bearer", token);
        }

        return await base.SendAsync(request, cancellationToken);
    }
}
```

#### Enregistrement du client Refit

```c#
builder.Services.AddTransient<AuthHeaderHandler>();

builder.Services.AddRefitClient<IOrderApi>()
    .ConfigureHttpClient(c => c.BaseAddress = new Uri("http://order-service"))
    .AddHttpMessageHandler<AuthHeaderHandler>();
```

```mermaid
sequenceDiagram
    participant Client
    participant ServiceA as Service A (API)
    participant Handler as AuthHeaderHandler
    participant ServiceB as Service B (API)
    Client ->> ServiceA: Requête + JWT
    Note over ServiceA: JWT stocké dans HttpContext
    ServiceA ->> Handler: Appel via Refit
    Handler ->> Handler: Extrait le JWT du HttpContext
    Handler ->> ServiceB: Requête sortante + JWT (Relay)
    ServiceB -->> ServiceA: Réponse
    ServiceA -->> Client: Réponse
```

#### Exercice rapide 4.2

Quel est le rôle de `IHttpContextAccessor` dans le code ci-dessus ?

#### Correction exercice 4.2 {collapsible='true'}

`IHttpContextAccessor` permet d'accéder au `HttpContext` de la requête actuelle depuis une classe qui n'est pas un
contrôleur (comme notre Handler). C'est lui qui nous permet de "pêcher" le jeton de l'utilisateur d'origine pour le
transmettre plus loin.

---

### 4.3 Sécuriser gRPC avec CallCredentials {id="notion-4.3"}

Si Refit est comme une lettre postale, **gRPC** est comme un tube pneumatique ultra-rapide. Le protocole est différent (
binaire sur HTTP/2), mais le besoin de sécurité reste le même.

Pour gRPC, on n'utilise pas de `DelegatingHandler` classique, mais des `CallCredentials`.

#### Exemple de configuration client gRPC

```c#
builder.Services.AddGrpcClient<Order.OrderClient>(o =>
{
    o.Address = new Uri("https://order-service:5001");
})
.AddCallCredentials((context, metadata) =>
{
    // On récupère le token comme pour Refit
    var token = // ... logique de récupération ...
    if (!string.IsNullOrEmpty(token))
    {
        metadata.Add("Authorization", $"Bearer {token}");
    }
    return Task.CompletedTask;
});
```

<note>
Sur le serveur gRPC, la sécurisation se fait exactement de la même manière qu'une API Web classique avec l'attribut <code>[Authorize]</code> au-dessus de l'implémentation du service.
</note>

---

### Exercice de fin de partie : Mise en place de la chaîne de confiance

L'objectif est de configurer une API "Gateway" qui reçoit un jeton et le transmet à un "Service Stock".

<procedure title="Étapes de réalisation">
<step>Créez une classe <code>SecurityConfig</code> avec une méthode d'extension pour <code>IServiceCollection</code> qui configure le JWT Bearer (utilisez les paramètres de la notion 4.1).</step>
<step>Implémentez un <code>DelegatingHandler</code> qui vérifie si le token est présent dans le <code>HttpContext</code> avant de l'ajouter.</step>
<step>Configurez un client HttpClient nommé "StockClient" dans <code>Program.cs</code> qui utilise ce handler.</step>
</procedure>

#### Correction de l'exercice {collapsible='true'}

**Fichier SecurityExtensions.cs**

```c#
public static class SecurityExtensions
{
    public static void AddCustomAuthentication(this IServiceCollection services)
    {
        services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
            .AddJwtBearer(options =>
            {
                options.Authority = "http://localhost:8080/realms/Ecommerce";
                options.RequireHttpsMetadata = false;
                options.TokenValidationParameters = new TokenValidationParameters
                {
                    ValidateAudience = false
                };
            });
    }
}
```

**Fichier Program.cs**

```c#
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHttpContextAccessor();
builder.Services.AddCustomAuthentication();
builder.Services.AddTransient<AuthHeaderHandler>();

builder.Services.AddHttpClient("StockClient", c =>
{
    c.BaseAddress = new Uri("http://stock-api/");
})
.AddHttpMessageHandler<AuthHeaderHandler>();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
// ...
```

---

### Conclusion de la Partie 4

Nous avons maintenant un système fonctionnel où :

- Notre application valide les jetons émis par Keycloak.
- Les middlewares sont correctement ordonnés pour garantir la sécurité.
- L'identité de l'utilisateur "voyage" automatiquement de service en service grâce aux handlers HTTP ou aux credentials
  gRPC.

Vous avez maintenant les clés pour construire une architecture microservices où chaque service connaît l'identité de l'
appelant sans compromis sur la performance. Dans la dernière partie, nous aborderons quelques concepts avancés pour
parfaire votre expertise.

## 5. Sécurité Avancée et Patterns de Conception

Jusqu'à présent, nous avons construit une base solide : un serveur d'identité, des jetons qui circulent et des
politiques d'accès. C'est comme avoir une maison avec de bonnes serrures et des badges pour les employés. Cependant,
dans le monde réel, des situations complexes surviennent : que se passe-t-il si un badge est volé ? Comment s'assurer
que les clés de la serrure n'ont pas été falsifiées ? Comment protéger les utilisateurs qui utilisent un navigateur web
vulnérable ?

Cette partie explore les mécanismes avancés qui transforment une sécurité "standard" en une forteresse résiliente,
capable de réagir aux imprévus et de protéger les données les plus sensibles.

---

### 5.1 Validation de la signature et JWKS {id="notion-5.1"}

Comment un policier sait-il qu'un tampon sur un document officiel est authentique ? Il possède un registre de tous les
sceaux officiels du pays. S'il a un doute, il consulte ce registre pour comparer l'empreinte.

En informatique, le **JWKS (JSON Web Key Set)** est ce registre. C'est un point de terminaison (endpoint) fourni par
Keycloak qui liste les clés publiques utilisées pour signer les jetons. Votre microservice télécharge ces clés pour
vérifier que le JWT qu'il reçoit a bien été signé par VOTRE serveur Keycloak et pas par un imposteur.

#### Pourquoi c'est important ?

Si vous tournez vos clés de signature (pour des raisons de sécurité, on change souvent les clés tous les 3 ou 6 mois),
le microservice doit pouvoir récupérer la nouvelle clé publique sans que vous ayez à redémarrer ou à reconfigurer votre
code C#.

```mermaid
sequenceDiagram
    participant API as Microservice .NET
    participant IDP as Keycloak (IdP)
    API ->> IDP: GET /.well-known/openid-configuration
    IDP -->> API: URL du JWKS (ex: /certs)
    API ->> IDP: GET /realms/Ecommerce/protocol/openid-connect/certs
    IDP -->> API: Liste des clés publiques (JWKS)
    Note over API: Cache des clés en mémoire
    Note over API: Validation du JWT avec la clé correspondante
```

#### Documentation technique

Le middleware .NET gère cela automatiquement si vous renseignez correctement la propriété `Authority`. Il ira chercher
le document de configuration et les clés de manière transparente.

#### Exercice rapide 5.1

Si vous coupez la connexion réseau entre votre microservice et Keycloak juste après le démarrage de l'API, est-ce que
l'authentification des utilisateurs continuera de fonctionner ?

#### Correction exercice 5.1 {collapsible='true'}

**Oui, temporairement**. Le middleware .NET garde les clés publiques en cache mémoire. Tant que les clés ne changent pas
sur Keycloak et que le cache n'expire pas, le microservice peut valider les signatures de manière autonome sans
solliciter le réseau.

---

### 5.2 Le défi de la révocation de Token {id="notion-5.2"}

Imaginez que vous vendiez des billets de concert sous forme de QR Code imprimé. Une fois que le fan a son billet, vous
n'avez aucun moyen "à distance" de détruire le papier s'il s'avère que le paiement a été rejeté. Le billet est valide
jusqu'à la date du concert.

C'est le problème du JWT. Comme il est **stateless** (sans état), une fois émis, il est valide jusqu'à sa date d'
expiration (`exp`). Si un utilisateur se déconnecte ou si son compte est suspendu, son jeton reste utilisable dans la
nature.

#### Stratégies de résolution

1. **Durée de vie courte** : On émet des jetons valides seulement 5 ou 15 minutes. Pour rester connecté, l'application
   utilise un **Refresh Token** pour en obtenir un nouveau.
2. **Liste de révocation (Blacklist)** : Le service vérifie auprès d'une base de données rapide (Redis) si l'ID du
   jeton (`jti`) a été banni.
3. **Introspection** : Le microservice demande à Keycloak à chaque requête si le jeton est toujours actif. (Attention :
   cela annule l'intérêt de performance du JWT).

<tip>
La bonne pratique est d'utiliser des Access Tokens de courte durée (5 min) et des Refresh Tokens sécurisés. Cela limite la "fenêtre de tir" d'un attaquant en cas de vol de jeton.
</tip>

#### Exercice rapide 5.2

Quel est l'inconvénient majeur de la stratégie d'introspection (demander à Keycloak la validité à chaque fois) ?

#### Correction exercice 5.2 {collapsible='true'}

L'inconvénient est la **perte de performance** et la création d'un **point de défaillance unique**. Si Keycloak est
ralenti ou indisponible, plus aucun microservice ne peut répondre, même si le jeton présenté est parfaitement valide.

---

### 5.3 Le pattern BFF (Backend For Frontend) {id="notion-5.3"}

Où gardez-vous vos clés de maison ? Sur le paillasson (LocalStorage du navigateur) ou dans la poche d'un concierge de
confiance (Serveur Backend) ?

Stocker un JWT dans le navigateur (LocalStorage ou SessionStorage) est dangereux : si un pirate réussit une attaque
XSS (injection de script), il peut voler le jeton.
Le pattern **BFF** propose que le Frontend ne voit jamais le JWT.

#### Fonctionnement du BFF

1. Le Frontend parle à un petit serveur dédié (le BFF).
2. L'authentification entre le navigateur et le BFF se fait par un **Cookie sécurisé** (HttpOnly, SameSite=Strict).
3. Le BFF stocke le JWT dans sa propre mémoire (ou une session sécurisée).
4. Lorsque le Frontend fait une requête, le BFF remplace le cookie par le JWT avant d'appeler les microservices.

```mermaid
graph TB
    Browser[Navigateur / SPA] -- Cookie Sécurisé --> BFF[Backend For Frontend]
    subgraph Trusted Zone
        BFF -- JWT Bearer --> API[Microservices]
    end
```

<note>
Le BFF est aujourd'hui la recommandation officielle de l'IETF pour les applications Web modernes (SPA) afin d'éviter les vols de jetons.
</note>

#### Exercice rapide 5.3

Pourquoi un script malveillant ne peut-il pas voler un jeton si on utilise un cookie avec l'attribut `HttpOnly` ?

#### Correction exercice 5.3 {collapsible='true'}

L'attribut `HttpOnly` interdit à tout code JavaScript d'accéder au contenu du cookie. Seul le navigateur peut lire le
cookie pour l'envoyer automatiquement lors des requêtes HTTP vers le serveur.

---

### Exercice de fin de partie : Analyse d'architecture

Vous travaillez sur une application bancaire. Le client souhaite une sécurité maximale.
On vous propose l'architecture suivante :

- Une application React qui stocke le JWT dans le `localStorage`.
- Des jetons valides pendant 24 heures pour éviter que l'utilisateur ne se reconnecte trop souvent.
- Pas de vérification de révocation.

<procedure title="Travail à faire">
<step>Identifiez au moins 3 failles de sécurité majeures dans cette proposition.</step>
<step>Proposez une amélioration pour chaque faille en utilisant les notions de la partie 5.</step>
</procedure>

#### Correction de l'exercice {collapsible='true'}

1. **Faille : Stockage en LocalStorage.**
   *Risque* : Vol de jeton via XSS.
   *Solution* : Implémenter le pattern **BFF** et utiliser des cookies HttpOnly.
2. **Faille : Durée de vie de 24h.**
   *Risque* : Si un jeton est volé, l'attaquant a 24h pour vider le compte.
   *Solution* : Réduire l'Access Token à 10 minutes et utiliser des **Refresh Tokens**.
3. **Faille : Pas de révocation.**
   *Risque* : Impossible de couper l'accès si l'utilisateur signale une fraude.
   *Solution* : Utiliser des jetons courts (point 2) ou mettre en place une **Blacklist** dans Redis pour les jetons
   signalés.

---

### Conclusion de la Partie 5

Nous avons exploré les coulisses de la sécurité haute disponibilité :

- La validation dynamique via **JWKS** assure la flexibilité des clés de cryptage.
- La gestion de la **révocation** traite le cas difficile de l'invalidation d'un système sans état.
- Le pattern **BFF** protège nos utilisateurs contre les attaques web les plus courantes.

Vous avez maintenant une vision complète : de la configuration Docker de Keycloak jusqu'aux patterns de conception
avancés. Vous êtes prêts pour le TP final qui va regrouper l'ensemble de ces compétences.

## TP : Sécurisation d'un système de gestion de commandes

Dans ce TP, vous allez mettre en œuvre une architecture sécurisée complète. L'objectif est de simuler un environnement
réel où un service client doit interroger un service de commandes de manière sécurisée, tout en gérant des accès
restreints pour les utilisateurs finaux.

### Scénario du TP

L'entreprise "SecureCart" souhaite sécuriser son infrastructure. Vous devez :

1. Mettre en place le serveur d'identité (Keycloak).
2. Créer une API de gestion de commandes (`OrderService`) protégée par JWT.
3. Implémenter des règles d'accès : seuls les administrateurs peuvent supprimer des commandes.
4. Créer un second service (`CustomerService`) qui doit appeler l'API de commandes pour obtenir l'historique d'un
   client.

---

### Étape 1 : Infrastructure et Identité

<procedure title="Configuration de l'environnement">
<step>Créez un fichier <code>docker-compose.yml</code> contenant un service Keycloak et une base de données PostgreSQL pour les commandes.</step>
<step>Démarrez les services et créez un Realm nommé <code>SecureCartRealm</code>.</step>
<step>Créez deux rôles dans le Realm : <code>customer</code> et <code>administrator</code>.</step>
<step>Créez un utilisateur <code>alice</code> (rôle customer) et <code>bob</code> (rôle administrator).</step>
<step>Créez un client "Confidential" nommé <code>order-api</code>.</step>
</procedure>

### Étape 2 : Création de l'API Orders sécurisée

L'objectif est de créer une API ASP.NET Core qui n'accepte que les porteurs d'un jeton valide.

<procedure title="Développement de OrderService">
<step>Initialisez un projet Web API .NET.</step>
<step>Ajoutez le package <code>Microsoft.AspNetCore.Authentication.JwtBearer</code>.</step>
<step>Configurez l'authentification dans <code>Program.cs</code> pour pointer vers votre instance Keycloak.</step>
<step>Créez un contrôleur <code>OrdersController</code> avec deux méthodes : 
    <ul>
        <li><code>GetOrders()</code> : Accessible par tous les utilisateurs authentifiés.</li>
        <li><code>DeleteOrder(int id)</code> : Accessible uniquement par les administrateurs.</li>
    </ul>
</step>
</procedure>

### Étape 3 : Communication inter-services

Vous devez maintenant créer un service `CustomerService` qui agira en tant qu'application "Machine-to-Machine".

<procedure title="Développement de CustomerService">
<step>Créez un second projet Web API.</step>
<step>Utilisez la bibliothèque <strong>Refit</strong> pour définir l'interface d'appel vers <code>OrderService</code>.</step>
<step>Implémentez un <code>DelegatingHandler</code> qui récupère un jeton via le flux <strong>Client Credentials</strong> auprès de Keycloak avant chaque appel vers l'API Orders.</step>
</procedure>

---

### Correction du TP {collapsible='true'}

#### 1. Configuration Docker et SQL

```yaml
version: '3.8'
services:
  keycloak:
    image: quay.io/keycloak/keycloak:23.0
    command: start-dev
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: admin
    ports:
      - "8080:8080"

  postgres-db:
    image: postgres:15
    environment:
      POSTGRES_DB: orders_db
      POSTGRES_USER: user_admin
      POSTGRES_PASSWORD: password_secure
    ports:
      - "5432:5432"
```

Pour la base de données PostgreSQL, voici la structure attendue :

```sql
-- Création de la table des commandes
CREATE TABLE IF NOT EXISTS orders
(
    id
    SERIAL
    PRIMARY
    KEY,
    customer_id
    VARCHAR
(
    50
) NOT NULL,
    amount DECIMAL
(
    10,
    2
) NOT NULL,
    status VARCHAR
(
    20
) DEFAULT 'Pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    );

-- Insertion de données de test
INSERT INTO orders (customer_id, amount, status)
VALUES ('alice_id', 150.00, 'Shipped'),
       ('alice_id', 45.99, 'Pending');
```

#### 2. Architecture de la solution

```mermaid
graph TB
    subgraph External
        Alice[Utilisateur Alice]
    end
    subgraph Internal_Zone
        Keycloak[Keycloak IdP]
        OrderAPI[Order Service API]
        CustAPI[Customer Service API]
    end
    Alice -->|1 . Login| Keycloak
    Alice -->|2 . Request + JWT| OrderAPI
    CustAPI -->|3 . Client Credentials| Keycloak
    CustAPI -->|4 . Internal Call + JWT| OrderAPI
```

#### 3. Code de l'API OrderService (Program.cs)

```c#
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

var builder = WebApplication.CreateBuilder(args);

// Configuration de la sécurité
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = "http://localhost:8080/realms/SecureCartRealm";
        options.RequireHttpsMetadata = false;
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateAudience = false,
            // Keycloak place les rôles dans le claim "realm_access"
            RoleClaimType = "roles" 
        };
    });

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy => policy.RequireRole("administrator"));
});

builder.Services.AddControllers();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
app.Run();
```

#### 4. Contrôleur de commandes (OrdersController.cs)

```c#
[ApiController]
[Route("api/[controller]")]
[Authorize] // Nécessite d'être authentifié pour tout le contrôleur
public class OrdersController : ControllerBase
{
    private static readonly List<Order> Orders = new()
    {
        new Order { Id = 1, CustomerId = "alice", Amount = 150 },
        new Order { Id = 2, CustomerId = "bob", Amount = 300 }
    };

    [HttpGet]
    public IActionResult GetAll()
    {
        // Tout utilisateur authentifié peut voir les commandes
        return Ok(Orders);
    }

    [HttpDelete("{id}")]
    [Authorize(Policy = "AdminOnly")] // Seul Bob (Admin) pourra passer ici
    public IActionResult Delete(int id)
    {
        var order = Orders.FirstOrDefault(o => o.Id == id);
        if (order == null) return NotFound();
        
        Orders.Remove(order);
        return NoContent();
    }
}

public class Order 
{
    public int Id { get; set; }
    public string CustomerId { get; set; } = string.Empty;
    public decimal Amount { get; set; }
}
```

#### 5. Client Credentials dans CustomerService

Ce composant permet au `CustomerService` de s'authentifier lui-même pour appeler l'API de commandes.

```c#
public class MachineToMachineHandler : DelegatingHandler
{
    private readonly IHttpClientFactory _clientFactory;

    public MachineToMachineHandler(IHttpClientFactory clientFactory)
    {
        _clientFactory = clientFactory;
    }

    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, 
        CancellationToken cancellationToken)
    {
        // Logique simplifiée pour obtenir un token via Client Credentials
        var client = _clientFactory.CreateClient();
        var response = await client.PostAsync("http://localhost:8080/token_endpoint", 
            new FormUrlEncodedContent(new Dictionary<string, string>
            {
                ["grant_type"] = "client_credentials",
                ["client_id"] = "customer-service-api",
                ["client_secret"] = "secret_genere_par_keycloak"
            }));

        var tokenResponse = await response.Content.ReadFromJsonAsync<TokenResponse>();
        
        // On ajoute le token à la requête vers OrderService
        request.Headers.Authorization = 
            new AuthenticationHeaderValue("Bearer", tokenResponse.AccessToken);

        return await base.SendAsync(request, cancellationToken);
    }
}
```

#### 6. Validation du TP

Pour valider votre travail :

1. Tentez d'appeler `GET /api/orders` sans token -> vous devez recevoir un **401**.
2. Connectez-vous avec Alice via Postman, puis appelez `DELETE /api/orders/1` -> vous devez recevoir un **403**.
3. Connectez-vous avec Bob, puis appelez `DELETE /api/orders/1` -> vous devez recevoir un **204**.
4. Appelez l'endpoint du `CustomerService` qui déclenche l'appel interne -> il doit réussir grâce au flux
   Machine-to-Machine.

## Conclusion

Félicitations ! Vous venez de traverser l'un des piliers les plus complexes mais aussi les plus gratifiants de l'
architecture microservices : la gestion de l'identité et de la sécurité.

Nous avons quitté le monde rassurant mais limité des sessions en mémoire pour embrasser un écosystème **Zero Trust** où
chaque service est capable de valider l'identité d'un appelant de manière autonome grâce aux **JWT**. Vous avez appris
qu'un Identity Provider comme **Keycloak** n'est pas seulement un annuaire d'utilisateurs, mais le garant de la
confiance au sein de votre système.

En maîtrisant la distinction entre **Authentification** et **Autorisation**, et en sachant propager ces informations à
travers vos services avec C#, vous possédez désormais les compétences nécessaires pour concevoir des applications
professionnelles, prêtes pour le déploiement en production.

<tip>
Continuez à pratiquer en essayant d'intégrer Keycloak dans vos projets personnels. La sécurité est un muscle qui se développe avec l'expérience et la confrontation à des cas d'usage variés.
</tip>

---

## Auto-évaluation

Testez vos connaissances pour vérifier que vous avez bien assimilé les concepts clés du module.

### Questions à choix multiples (QCM)

**1. Quelle est la fonction principale du "Header" dans un JSON Web Token (JWT) ?**

- A) Stocker les rôles de l'utilisateur.
- B) Indiquer l'algorithme utilisé pour la signature du jeton.
- C) Contenir la date d'expiration du jeton.
- D) Identifier l'ID de l'utilisateur.

**2. Dans une architecture microservices, que signifie une erreur HTTP 403 Forbidden ?**

- A) L'utilisateur n'a pas fourni de jeton d'authentification.
- B) Le jeton fourni a expiré.
- C) L'utilisateur est reconnu, mais il n'a pas les droits pour accéder à cette ressource.
- D) Le serveur d'identité (Keycloak) est hors ligne.

**3. Pourquoi privilégie-t-on le flux "Client Credentials" plutôt que "Authorization Code" pour la communication entre
deux microservices ?**

- A) Parce qu'il permet de crypter les données transmises.
- B) Parce qu'il ne nécessite pas l'intervention d'un utilisateur humain pour s'authentifier.
- C) Parce qu'il est plus rapide à décoder.
- D) Parce qu'il permet de stocker des mots de passe en base de données locale.

**4. Quel est l'avantage majeur du pattern BFF (Backend For Frontend) en termes de sécurité ?**

- A) Il permet de supprimer totalement l'utilisation des jetons JWT.
- B) Il crypte la base de données de l'application.
- C) Il évite de stocker des jetons sensibles dans le LocalStorage du navigateur en utilisant des cookies sécurisés.
- D) Il permet de connecter plusieurs Realms Keycloak en même temps.

**5. À quoi sert la propriété "Authority" dans la configuration du middleware JwtBearer en .NET ?**

- A) À définir le mot de passe de l'administrateur de l'API.
- B) À indiquer l'URL de l'Identity Provider pour récupérer automatiquement les clés publiques de validation.
- C) À lister les adresses IP autorisées à appeler l'API.
- D) À nommer le service dans le tableau de bord Docker.

### Questions ouvertes

1. Expliquez le principe du **Zero Trust** dans une architecture distribuée et pourquoi le périmètre de sécurité
   traditionnel (pare-feu) n'est plus suffisant.
2. Un utilisateur se plaint qu'il peut toujours accéder à l'application pendant 10 minutes après que son compte a été
   désactivé dans Keycloak. Expliquez techniquement pourquoi et comment y remédier.
3. Quel est le rôle du composant `DelegatingHandler` lors d'un appel entre deux microservices avec Refit ou HttpClient ?

---

### Correction de l'auto-évaluation {collapsible="true"}

#### Réponses aux QCM

1. **B** : Le Header sert avant tout à indiquer comment le jeton a été signé (ex: RS256).
2. **C** : Le 403 indique un échec d'autorisation (droits insuffisants), contrairement au 401 qui est un échec
   d'authentification (identité inconnue).
3. **B** : Le flux Client Credentials est dédié aux communications "Machine-to-Machine" sans interface graphique.
4. **C** : Le BFF sécurise les applications web en utilisant des cookies HttpOnly, invisibles pour les scripts
   malveillants.
5. **B** : C'est le lien vers l'IdP qui permet au service de se configurer tout seul (via le document .well-known).

#### Réponses aux questions ouvertes

**1. Le principe du Zero Trust**
Le Zero Trust part du principe que le réseau interne n'est pas plus sûr que le réseau externe. Dans un monolithe, une
fois le pare-feu franchi, tout est accessible. En microservices, chaque service agit comme une forteresse indépendante.
Il ne fait pas confiance à la Gateway par défaut et exige que chaque requête entrante présente une preuve d'identité
valide (JWT). Cela empêche un attaquant qui aurait pénétré un service de se déplacer librement vers les autres (
mouvement latéral).

**2. Le problème de la révocation du JWT**
C'est dû à la nature "stateless" (sans état) du JWT. Le microservice valide le jeton localement en vérifiant sa
signature et sa date d'expiration sans consulter Keycloak. Tant que le jeton n'a pas atteint son claim `exp`, il reste
valide. Pour y remédier, on peut :

- Réduire la durée de vie des jetons (ex: 5 minutes).
- Implémenter une "Blacklist" dans un cache rapide comme Redis.
- Utiliser l'introspection (mais cela réduit les performances).

**3. Le rôle du DelegatingHandler**
Le `DelegatingHandler` agit comme un middleware pour les requêtes HTTP sortantes. Son rôle est d'intercepter l'appel
avant qu'il ne quitte le microservice A, d'aller chercher le JWT (soit dans le contexte de l'utilisateur actuel, soit en
demandant un nouveau jeton Machine-to-Machine), et de l'insérer dans le header `Authorization: Bearer <token>`. Cela
permet de rendre la sécurité transparente pour le développeur qui utilise le client API.

```c#
// Exemple schématique de l'ajout du header
protected override async Task<HttpResponseMessage> SendAsync(
    HttpRequestMessage request, 
    CancellationToken ct)
{
    var token = await _tokenService.GetTokenAsync();
    request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);
    return await base.SendAsync(request, ct);
}
```


