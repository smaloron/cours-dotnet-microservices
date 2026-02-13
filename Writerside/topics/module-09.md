# Isolation et Stratégies de Partage de Données

Dans l'architecture monolithique classique, la base de données est le cœur battant et unique de l'application. Toutes
les données y sont centralisées, et les jointures SQL permettent de lier n'importe quelle information en un instant.
Cependant, cette centralisation devient un goulot d'étranglement dès que l'on cherche à passer à l'échelle ou à rendre
les équipes autonomes. Si dix microservices partagent la même base de données, une simple modification de colonne par
une équipe peut paralyser l'ensemble du système.

L'enjeu de ce module est d'apprendre à "couper le cordon". Nous allons découvrir comment passer d'un modèle où la donnée
est globalement cohérente à un modèle où chaque service est maître de ses informations. C'est un changement de paradigme
difficile : il faut accepter que la donnée ne soit pas immédiatement identique partout. C'est ce qu'on appelle la
cohérence éventuelle.

Maîtriser ces stratégies est indispensable pour construire des systèmes résilients. Sans une isolation stricte des
données, vous n'avez pas de microservices, vous avez un "monolithe distribué", qui cumule les complexités du réseau sans
offrir les avantages de la souplesse.

### L'analogie du festival culinaire

Imaginez un grand restaurant traditionnel (le monolithe) : il y a une seule cuisine et un seul immense garde-manger. Si
le chef décide de réorganiser les étagères, tout le monde est perturbé. Si le frigo tombe en panne, plus aucun plat ne
sort.

Imaginez maintenant un festival de Food Trucks (les microservices). Chaque camion est autonome :

- Le camion de burgers a son propre stock de viande.
- Le camion de glaces a son propre congélateur.
- Si le camion de glaces tombe en panne, vous pouvez toujours manger un burger.

Le défi survient lors d'une promotion : "Un burger acheté, une glace à moitié prix". Le camion de burgers doit informer
le camion de glaces qu'un client arrive avec un ticket. Ils ne partagent pas le même carnet de commandes, ils
communiquent. C'est exactement ce que nous allons mettre en place avec nos services C#.

### Les concepts fondamentaux

Pour bien comprendre les enjeux, nous devons définir trois piliers de la gestion de données moderne :

<deflist>
<def title="ACID (Atomicity, Consistency, Isolation, Durability)">
C'est le modèle traditionnel des bases de données relationnelles. Il garantit qu'une transaction est soit totalement réussie, soit totalement annulée, et que la base reste dans un état valide.
</def>
<def title="Théorème CAP (Consistency, Availability, Partition Tolerance)">
Ce théorème stipule qu'un système distribué ne peut garantir simultanément que deux de ces trois propriétés : la Cohérence (tous les nœuds voient la même donnée), la Disponibilité (chaque requête reçoit une réponse) et la Tolérance au partitionnement (le système continue de fonctionner malgré des coupures réseau).
</def>
<def title="BASE (Basically Available, Soft state, Eventual consistency)">
C'est l'opposé de ACID. On privilégie la disponibilité. L'état du système peut changer sans action immédiate (Soft state) et on accepte que les données deviennent cohérentes après un court instant (Eventual consistency).
</def>
</deflist>

### Visualisation de la transition

Voici la différence structurelle entre l'approche monolithique et l'approche par microservices :

```mermaid
graph TD
    subgraph Monolithe
        A[Service Commande] --- DB[(Base de données unique)]
        B[Service Produit] --- DB
        C[Service Client] --- DB
    end

    subgraph Microservices
        S1[Service Commande] --- DB1[(DB Commande)]
        S2[Service Produit] --- DB2[(DB Produit)]
        S3[Service Client] --- DB3[(DB Client)]
        S1 -. Message .-> S2
    end
```

### Objectifs du module

Au terme de ce module vous serez capable de :

- Justifier le choix d'une base de données par service auprès d'une équipe technique.
- Concevoir un modèle de lecture (Read Model) local pour éviter les appels API synchrones et coûteux.
- Expliquer les compromis du théorème CAP et pourquoi la cohérence éventuelle est nécessaire.
- Choisir le niveau d'isolation approprié (par schéma ou par instance) selon les contraintes de coût et de performance.
- Implémenter une réplication de données asynchrone entre deux services utilisant C# et PostgreSQL.
- Gérer l'expérience utilisateur (UX) face à des données qui ne sont pas encore synchronisées.

## 1. Le Pattern Database per Service

L'un des plus grands défis de la transition vers les microservices est de briser le "monolithe de données". Dans cette
partie, nous allons voir pourquoi et comment chaque microservice doit posséder sa propre base de données pour garantir
une véritable autonomie.

### Introduction à l'isolation des données

Pourquoi est-il risqué de laisser plusieurs services piocher dans la même base de données ? Imaginons que vous
travailliez dans une entreprise où tout le monde partage le même classeur Excel pour gérer les ventes, les stocks et les
fiches de paie. Dès qu'une personne modifie le format d'une colonne, les macros de trois autres collègues cessent de
fonctionner. C'est le problème du couplage fort.

L'intérêt d'isoler les données est de permettre à chaque équipe de faire évoluer son service sans demander la permission
aux autres. Si le service "Catalogue" veut passer de PostgreSQL à MongoDB pour mieux gérer des attributs de produits
variables, il doit pouvoir le faire sans impacter le service "Commande".

#### Analogie : Le tiroir à couverts vs La trousse personnelle

Dans une colocation (le monolithe), il y a un tiroir à couverts commun. Si quelqu'un range mal les fourchettes, tout le
monde perd du temps. Si le tiroir casse, personne ne peut manger.
Dans un campus étudiant (microservices), chaque étudiant a sa propre trousse avec ses propres couverts. Si un étudiant
perd sa cuillère, cela n'empêche pas son voisin de manger sa soupe. Chaque étudiant est responsable de l'entretien et du
choix de ses outils.

---

### 1.1 Pourquoi isoler les données ? {id="notion-1.1"}

Comment pouvons-nous garantir qu'un déploiement à 14h00 par l'équipe A ne causera pas un crash critique pour l'équipe B
qui n'était même pas au courant de la mise à jour ?

#### L'analogie du code de la route

Imaginez que pour changer la limitation de vitesse sur une route (modification de schéma), vous deviez obtenir l'accord
de tous les constructeurs automobiles du monde (tous les services). Le progrès serait impossible. En isolant les
données, chaque service définit ses propres "règles de circulation" internes.

#### Les trois piliers de l'isolation

<deflist>
<def title="Indépendance de déploiement">
Si le service Commande modifie sa table <code>orders</code> pour ajouter une colonne <code>delivery_instruction</code>, aucun autre service ne doit être recompilé ou redéployé.
</def>
<def title="Scalabilité différenciée">
Le service "Recherche" reçoit 100 fois plus de lectures que le service "Paiement". En isolant les bases, on peut booster le serveur de la Recherche (plus de RAM, lecture seule) sans payer le prix fort pour le serveur de Paiement.
</def>
<def title="Sécurité et conformité">
Le service "Utilisateur" contient des données RGPD sensibles. En isolant sa base, on peut restreindre l'accès réseau et chiffrer cette base spécifiquement, sans ralentir les autres services moins critiques.
</def>
</deflist>

#### Exemple de problème de couplage

```mermaid
graph TD
    subgraph "Situation à éviter (Couplage par la DB)"
        S_A[Service Facturation] -- " Lit la table 'Users' " --> DB[(Base de données commune)]
        S_B[Service Profil] -- " Modifie la table 'Users' " --> DB
    end
    note[Si Service Profil supprime la colonne 'LastName' pour 'FullName', Service Facturation crash]
```

#### Exercice rapide 1.1

Citez deux avantages majeurs de l'isolation des bases de données dans une architecture microservices.

#### Correction exercice 1.1 {collapsible="true"}

1. **L'autonomie de déploiement** : On peut modifier le schéma de données d'un service sans impacter les autres.
2. **La liberté technologique** : Chaque service peut choisir le type de base de données (SQL, NoSQL, Graphe) le mieux
   adapté à son besoin métier.

---

### 1.2 Les modes d'isolation (Granularité) {id="notion-1.2"}

Quelle est la "juste" distance à mettre entre les données de deux services ? Faut-il acheter deux serveurs différents ou
simplement créer deux dossiers ?

#### L'analogie de l'hébergement

- **L'isolation par instance** : C'est comme avoir deux maisons séparées. C'est le plus sûr, mais c'est cher (double
  abonnement électricité, taxes, etc.).
- **L'isolation par schéma** : C'est comme un immeuble avec deux appartements distincts. On partage les fondations (le
  serveur), mais chacun a sa porte et sa clé.
- **L'isolation par table** : C'est de la colocation dans la même chambre. On se promet de ne pas toucher aux affaires
  de l'autre, mais l'erreur est humaine et fréquente.

#### Comparaison technique

<tabs>
<tab title="Isolation par Instance">
Chaque microservice possède son propre serveur de base de données (conteneur Docker séparé).
- **Points forts** : Isolation totale des performances (un bug CPU sur l'un n'affecte pas l'autre).
- **Points faibles** : Coût d'administration et consommation de ressources élevés.
</tab>
<tab title="Isolation par Schéma">
Une seule instance PostgreSQL, mais des schémas logiques différents.
- **Points forts** : Moins de ressources consommées, gestion simplifiée des sauvegardes.
- **Points faibles** : Si l'instance tombe, tous les services tombent (Point de défaillance unique).
</tab>
</tabs>

#### Mise en œuvre SQL (PostgreSQL)

Voici comment préparer une isolation par schéma pour deux services :

```sql
-- Création du schéma pour le service Catalogue
CREATE SCHEMA catalog_service;

-- Création du schéma pour le service Commande
CREATE SCHEMA ordering_service;

-- Création d'utilisateurs dédiés pour garantir l'isolation
CREATE
USER catalog_user WITH PASSWORD 'p@ssword1';
CREATE
USER ordering_user WITH PASSWORD 'p@ssword2';

-- Attribution des droits limitée à chaque schéma
GRANT ALL PRIVILEGES ON SCHEMA
catalog_service TO catalog_user;
GRANT ALL PRIVILEGES ON SCHEMA
ordering_service TO ordering_user;

-- Empêcher catalog_user d'aller voir chez le voisin
REVOKE ALL ON SCHEMA ordering_service FROM catalog_user;
```

#### Exercice rapide 1.2

Écrivez la commande SQL pour créer un schéma nommé `shipping_service` dans PostgreSQL.

#### Correction exercice 1.2 {collapsible="true"}

```sql
CREATE SCHEMA shipping_service;
```

---

### Exercice de synthèse de la partie 1

Vous devez préparer l'infrastructure de données pour une application de e-commerce composée de deux services :
`Inventory` et `Sales`. Vous optez pour une isolation par schéma sur une instance PostgreSQL unique.

1. Créez les deux schémas.
2. Dans le schéma `inventory`, créez une table `stocks` (id, product_name, quantity).
3. Dans le schéma `sales`, créez une table `orders` (id, product_id, sale_date).
4. Expliquez pourquoi le service `Sales` ne peut pas faire un `JOIN` direct avec la table `stocks` dans une architecture
   microservices stricte.

#### Correction de l'exercice de synthèse {collapsible="true"}

**Étape 1, 2 et 3 : Script SQL**

```sql
-- Création des schémas
CREATE SCHEMA inventory;
CREATE SCHEMA sales;

-- Table pour le service Inventory
CREATE TABLE inventory.stocks
(
    id           SERIAL PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    quantity     INT DEFAULT 0
);

-- Table pour le service Sales
CREATE TABLE sales.orders
(
    id         SERIAL PRIMARY KEY,
    product_id INT NOT NULL, -- Référence logique, pas de Foreign Key physique
    sale_date  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Étape 4 : Pourquoi pas de JOIN ?**
Dans une architecture microservices, le service `Sales` ne doit pas connaître l'existence de la table
`inventory.stocks`. S'il fait une jointure SQL, il devient dépendant de la structure interne du service `Inventory`. Si
l'équipe `Inventory` décide de renommer la table `stocks` en `product_inventory`, le service `Sales` tombera en panne.
On préférera une communication via API ou via des événements pour récupérer ou synchroniser les données.

### Conclusion de la partie 1

Le pattern **Database per Service** est le socle de l'autonomie. En isolant les schémas ou les instances, nous
supprimons les dépendances cachées. Cependant, nous venons de créer un nouveau problème : comment récupérer le nom d'un
produit dans ma commande si je ne peux plus faire de jointure SQL entre mes deux schémas ? C'est ce que nous verrons
dans la prochaine partie.

## 2. Le problème de la Jointure Perdue

Maintenant que chaque service possède sa propre base de données, un défi majeur apparaît : comment afficher des
informations complètes à l'utilisateur ? Dans un monolithe, une simple jointure SQL (`JOIN`) permet de lier une commande
à un nom de produit. En microservices, ces données résident dans deux univers différents.

### Introduction à la fragmentation des données

Le problème de la "jointure perdue" survient lorsque le service A a besoin d'une information possédée par le service B
pour remplir son contrat métier.

Prenons l'exemple d'un récapitulatif de commande. Le service `Ordering` stocke le `ProductId` et le `Price` au moment de
l'achat. Mais pour l'affichage, l'utilisateur veut voir le nom du produit, sa photo et sa description. Ces informations
se trouvent dans la base du service `Catalog`. Puisque nous ne pouvons plus faire de `JOIN` entre deux bases de données
distinctes (souvent situées sur des serveurs différents), nous devons trouver des stratégies alternatives.

#### Analogie : Le cuisinier et le livreur

Imaginez une pizzeria.

- Le **Cuisinier** (Service Catalogue) connaît la recette et le nom des pizzas.
- Le **Livreur** (Service Commande) connaît l'adresse du client et le numéro de la pizza sur le bon de commande.

Si le livreur doit dire au client "Je vous apporte votre pizza 'Regina'", il a deux choix :

1. Demander au cuisinier le nom correspondant au numéro juste avant de partir (Appel synchrone).
2. Avoir une petite fiche mémo dans sa poche avec la liste "N°1 = Regina, N°2 = Calzone" (Réplication/Cache).
3. Laisser le client regarder le menu lui-même pour faire le lien (Agrégation Frontend).

---

### 2.1 Solution A : L'appel API Synchrone (Request/Response) {id="notion-2.1"}

Comment obtenir une donnée fraîche sans la stocker soi-même ? La méthode la plus intuitive est de demander l'information
au propriétaire au moment où on en a besoin.

#### L'analogie du traducteur

C'est comme utiliser un traducteur en temps réel lors d'une conversation. Dès que vous entendez un mot inconnu, vous
demandez sa traduction. C'est précis, mais si le traducteur s'endort ou met trop de temps à répondre, la conversation
s'arrête.

#### Fonctionnement technique

Le service `Ordering` effectue une requête HTTP (REST ou gRPC) vers le service `Catalog` pour récupérer les détails du
produit.

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant O as Service Commande
    participant C as Service Catalogue
    U ->> O: Consulter commande 123
    O ->> O: Récupère ProductId: 45
    O ->> C: GET /products/45
    C -->> O: { "name": "Clavier Mécanique", "price": 89.99 }
    O -->> U: Affiche Commande + Nom du produit
```

#### Avantages et Inconvénients

<deflist>
<def title="Avantages">
La donnée est toujours à jour (le nom du produit est le dernier enregistré). Pas de duplication de données.
</def>
<def title="Inconvénients">
Latence réseau ajoutée. Si le service Catalogue est en panne, le service Commande ne peut pas afficher la page (couplage temporel).
</def>
</deflist>

#### Exemple de code C# (Consommation API)

```c#
public class OrderService
{
    private readonly HttpClient _httpClient;

    public OrderService(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }

    public async Task<OrderDto> GetOrderDetails(int orderId)
    {
        // 1. Récupération de la commande en base locale
        var order = await _db.Orders.FindAsync(orderId);

        // 2. Appel au service externe pour le nom du produit
        var response = await _httpClient
            .GetAsync($"http://catalog-api/products/{order.ProductId}");
        
        if (response.IsSuccessStatusCode)
        {
            var product = await response.Content
                .ReadFromJsonAsync<ProductDto>();
            order.ProductName = product.Name;
        }

        return order;
    }
}
```

#### Exercice rapide 2.1

Quel est le risque principal de multiplier les appels synchrones entre services lors d'une requête utilisateur ?

#### Correction exercice 2.1 {collapsible="true"}

Le risque principal est la **dégradation de la disponibilité** (si un service tombe, toute la chaîne tombe) et
l'augmentation de la **latence** (les temps de réponse s'additionnent).

---

### 2.2 Solution B : La Réplication de Données (Asynchrone) {id="notion-2.2"}

Peut-on être autonome tout en ayant besoin des données des autres ? Oui, en gardant une copie locale des informations
essentielles.

#### L'analogie de l'annuaire téléphonique

Au lieu d'appeler les renseignements à chaque fois que vous voulez joindre un ami, vous notez son nom et son numéro dans
votre propre répertoire. Vous pouvez le joindre même si le service des renseignements est fermé. Par contre, si votre
ami change de numéro, votre répertoire n'est plus à jour tant qu'il ne vous a pas prévenu.

#### Le concept de "Read Model" (Modèle de lecture)

Le service `Ordering` crée une table miroir contenant uniquement ce dont il a besoin du catalogue (ex: ID et Nom).

```mermaid
graph LR
    C[Service Catalogue] -- " Événement: ProductRenamed " --> M{Bus de messages}
    M -- " Notification " --> O[Service Commande]
    O -- " Update " --> DB[(Table locale Product_Cache)]
```

#### Implémentation SQL (PostgreSQL)

Dans la base de données du service **Ordering**, on crée une table simplifiée :

```sql
-- Dans le schéma 'ordering'
CREATE TABLE ordering.product_cache
(
    product_id    INT PRIMARY KEY,
    display_name  VARCHAR(255) NOT NULL,
    current_price DECIMAL(10, 2)
);

-- La jointure devient à nouveau locale et performante
SELECT o.id, p.display_name, o.quantity
FROM ordering.orders o
         JOIN ordering.product_cache p ON o.product_id = p.product_id
WHERE o.id = 123;
```

#### Exercice rapide 2.2

Comment appelle-t-il le fait qu'une copie de donnée puisse être temporairement différente de l'originale ?

#### Correction exercice 2.2 {collapsible="true"}

On appelle cela la **cohérence éventuelle** (Eventual Consistency).

---

### 2.3 Solution C : L'agrégation au niveau du Frontend (BFF) {id="notion-2.3"}

Et si le travail de "jointure" n'était fait ni par le service A, ni par le service B, mais par un chef d'orchestre dédié
à l'interface ?

#### L'analogie du réceptionniste d'hôtel

Le réceptionniste ne fait pas le ménage et ne cuisine pas. Mais si vous lui demandez "Est-ce que ma chambre est prête et
mon petit-déjeuner réservé ?", il appelle le service d'étage, puis la cuisine, et vous donne une réponse globale.

#### Le pattern BFF (Backend For Frontend)

On crée une fine couche (souvent une Gateway ou un service dédié) qui appelle en parallèle les différents microservices
et assemble le JSON final pour le client (Web ou Mobile).

<note>
Cette approche est excellente pour réduire la logique métier dans les microservices, mais elle peut vite devenir complexe si elle doit gérer trop de sources de données.
</note>

---

### Exercice de synthèse de la partie 2

Une application de gestion de bibliothèque est découpée en deux services : `BookCatalog` et `Loans` (Prêts).
L'écran "Mes Emprunts" doit afficher le titre du livre et la date de retour prévue.

1. Identifiez la donnée qui appartient à `BookCatalog` et celle qui appartient à `Loans`.
2. Proposez une structure de table de "Cache" pour le service `Loans` si l'on choisit la réplication.
3. Quel service doit émettre un message si le titre d'un livre est modifié par un administrateur ?

#### Correction de l'exercice de synthèse {collapsible="true" id="correction-de-l-exercice-de-synth-se_1"}

**1. Répartition des données :**

- `BookCatalog` possède le `Title`, `Author`, `ISBN`.
- `Loans` possède le `LoanDate`, `DueDate`, `UserId` et le `BookId` (référence).

**2. Structure de la table de Cache dans `Loans` :**

```sql
CREATE TABLE loans.book_info_cache
(
    book_id INT PRIMARY KEY,
    title   VARCHAR(255) NOT NULL
);
```

**3. Émetteur du message :**
C'est le service `BookCatalog` qui est le "maître" de la donnée. C'est donc lui qui doit publier un événement (ex:
`BookTitleChanged`) pour que le service `Loans` puisse mettre à jour sa table de cache.

### Conclusion de la partie 2

La "jointure perdue" nous oblige à choisir entre **fraîcheur de la donnée** (Appel synchrone) et *
*performance/disponibilité** (Réplication). Dans un système robuste, on privilégie souvent la réplication pour les
données qui changent peu (noms, descriptions) et l'appel synchrone (ou la transaction) pour les données critiques et
volatiles (stocks, soldes bancaires). Nous allons maintenant voir comment mettre en œuvre techniquement cette
réplication grâce au messaging.

## 3. Implémenter la Réplication avec le Messaging

Dans la partie précédente, nous avons vu que la réplication de données est une solution puissante pour éviter les appels
API lents et fragiles. Mais comment s'assurer que notre "copie locale" ne devient pas obsolète au bout de cinq minutes ?
C'est ici qu'intervient le **Messaging**.

### Introduction à la synchronisation asynchrone

Le messaging (ou messagerie logicielle) permet à un service d'annoncer au monde : "Hé, quelque chose a changé chez
moi !". Les autres services, s'ils sont intéressés, attrapent cette information et mettent à jour leurs propres notes.
C'est le fondement de l'architecture pilotée par les événements (Event-Driven Architecture).

L'intérêt d'utiliser le messaging pour la réplication est double :

1. **Découplage** : Le service source n'a pas besoin de savoir qui l'écoute.
2. **Résilience** : Si le service destinataire est temporairement éteint, le message l'attend sagement dans une file d'
   attente (Queue).

#### Analogie : Le système de la Gazette Municipale

Imaginez que vous vivez dans une ville où chaque habitant gère son propre annuaire des commerces.

- **Approche Synchrone** : Vous appelez chaque magasin tous les matins pour vérifier s'ils sont ouverts. C'est épuisant.
- **Approche Messaging** : La mairie publie une "Gazette Municipale" (le Message Bus). Dès qu'un magasin change d'
  horaire, il envoie un petit article à la Gazette. Le lendemain, vous recevez la Gazette dans votre boîte aux lettres
  et vous mettez à jour votre annuaire personnel. Si vous étiez en vacances (service indisponible), les gazettes
  s'empilent dans votre boîte et vous les lirez à votre retour.

---

### 3.1 Identification des données nécessaires {id="notion-3.1"}

Faut-il tout copier ? Si le service `Catalogue` possède 50 colonnes pour un produit (poids, dimensions, couleur,
fournisseur, date de fabrication), le service `Commande` a-t-il besoin de tout cela ?

#### L'analogie du billet de train

Lorsque vous achetez un billet de train, le contrôleur a besoin de connaître votre **Nom**, votre **Numéro de siège** et
votre **Destination**. Il se fiche éperdument de connaître votre régime alimentaire ou votre numéro de carte de
fidélité, même si la compagnie ferroviaire possède ces informations dans sa base globale.

#### Le principe du "Lean Data" (Donnée Maigre)

En microservices, on ne réplique que le **Minimum Viable Data**. Plus vous copiez de colonnes, plus vous créez de
dépendances et plus vous consommez de stockage inutilement.

<tip>
Une bonne pratique consiste à ne copier que les données qui sont affichées sur les écrans de lecture du service de destination.
</tip>

#### Exercice rapide 3.1

Le service `Shipping` (Expédition) a besoin de savoir quand une commande est prête. Il doit imprimer une étiquette avec
l'adresse du client. Le service `Identity` possède :
`Id, FirstName, LastName, Email, HashedPassword, Street, City, ZipCode, LastLoginDate`.
Quelles données devriez-vous répliquer dans le service `Shipping` ?

#### Correction exercice 3.1 {collapsible="true"}

Uniquement : `Id, FirstName, LastName, Street, City, ZipCode`.
L'email, le mot de passe et la date de dernière connexion sont inutiles pour coller une étiquette sur un carton.

---

### 3.2 Flux de synchronisation {id="notion-3.2"}

Comment le message voyage-t-il techniquement entre nos services C# ? Nous allons utiliser un **Message Broker** (comme
RabbitMQ) et une bibliothèque appelée **MassTransit** pour simplifier les échanges.

#### Définition des composants

<deflist>
<def title="Événement (Event)">
Une classe C# simple (POCO) qui représente un fait passé. Son nom doit être au passé composé (ex: <code>ProductPriceChanged</code>).
</def>
<def title="Producteur (Publisher)">
Le service qui crée et envoie l'événement.
</def>
<def title="Consommateur (Consumer)">
Le service qui reçoit l'événement et effectue une action (ex: mettre à jour la DB).
</def>
</deflist>

#### Schéma du flux de réplication

```mermaid
graph TD
    subgraph "Service Catalogue"
        P_App[Code Métier] -->|1 . Update Price| P_DB[(Postgres Catalog)]
        P_App -->|2 . Publish| MT_P[MassTransit]
    end

    MT_P -->|3 . Message| RBQ[RabbitMQ Broker]

    subgraph "Service Commande"
        RBQ -->|4 . Delivery| MT_C[MassTransit Consumer]
        MT_C -->|5 . SQL Update| O_DB[(Postgres Order Cache)]
    end
```

#### Exemple de code C# : L'événement et le Consommateur

```c#
// 1. Définition du message (partagé via un projet 'Contract')
public record ProductPriceChanged
{
    public Guid ProductId { get; init; }
    public decimal NewPrice { get; init; }
}

// 2. Le consommateur dans le service Commande
public class ProductPriceChangedConsumer : 
    IConsumer<ProductPriceChanged>
{
    private readonly OrderDbContext _dbContext;

    public ProductPriceChangedConsumer(OrderDbContext dbContext)
    {
        _dbContext = dbContext;
    }

    public async Task Consume(ConsumeContext<ProductPriceChanged> context)
    {
        var msg = context.Message;
        var product = await _dbContext.ProductCache
            .FirstOrDefaultAsync(p => p.Id == msg.ProductId);

        if (product != null)
        {
            product.Price = msg.NewPrice;
            await _dbContext.SaveChangesAsync();
        }
    }
}
```

#### Exercice rapide 3.2

Pourquoi est-il préférable de nommer un message `ProductRenamed` plutôt que `UpdateProductName` ?

#### Correction exercice 3.2 {collapsible="true"}

Un événement représente un fait **passé** (ProductRenamed). Un nom comme `UpdateProductName` ressemble à un ordre ou une
commande (Command). En messaging, on publie des faits pour informer, on n'envoie pas d'ordres impératifs aux autres
services pour garder le découplage.

---

### 3.3 Initialisation (Le problème du Cold Start) {id="notion-3.3"}

Que se passe-t-il si vous lancez un nouveau microservice aujourd'hui, alors que le système tourne depuis deux ans ?
Votre table de cache sera vide car vous avez manqué tous les messages passés.

#### L'analogie du rattrapage de série

Si vous commencez à regarder une série à la saison 3 (nouveau service), vous ne comprenez rien à l'intrigue. Vous avez
besoin de regarder un résumé des saisons 1 et 2 (synchronisation initiale) avant de pouvoir suivre les épisodes diffusés
en direct à la télé (flux de messages temps réel).

#### Stratégies de rattrapage

<tabs>
<tab title="Export/Import Bulk">
On fait un export SQL du service source et on l'importe dans le service destination au démarrage.
- **Idéal pour** : Les volumes massifs de données.
</tab>
<tab title="Événements de synchronisation">
Le service source possède un endpoint API caché qui, lorsqu'il est appelé, republie tous les produits existants sur le bus de messages.
- **Idéal pour** : Garder la même logique de traitement (le consommateur habituel).
</tab>
</tabs>

#### Procédure de mise en service d'un nouveau cache

<procedure title="Étapes d'initialisation">
<step>Déployer le nouveau microservice avec sa base de données vide.</step>
<step>Lancer le Consumer de messages pour capturer les changements en cours.</step>
<step>Exécuter un script ou appeler un service de "Sync" pour récupérer l'état historique.</step>
<step>Le service est maintenant "Up-to-date" et autonome.</step>
</procedure>

---

### Exercice de synthèse de la partie 3

Vous devez implémenter la synchronisation des noms de catégories entre le service `BackOffice` et le service
`PublicWebsite`.

1. Définissez le `record` C# de l'événement.
2. Écrivez le code SQL pour créer la table de cache dans la base `PublicWebsite`.
3. Dessinez (ou décrivez) le flux du message depuis la modification en base BackOffice jusqu'à l'affichage sur le site
   web.

#### Correction de l'exercice de synthèse {collapsible="true" id="correction-de-l-exercice-de-synth-se_2"}

**1. Événement C# :**

```c#
public record CategoryRenamed(int Id, string NewName);
```

**2. SQL (Service PublicWebsite) :**

```sql
CREATE TABLE web.category_cache
(
    category_id INT PRIMARY KEY,
    name        VARCHAR(100) NOT NULL
);
```

**3. Flux de données :**

- L'administrateur change le nom dans `BackOffice`.
- `BackOffice` met à jour sa table `categories` et publie `CategoryRenamed`.
- RabbitMQ transporte le message vers la queue du `PublicWebsite`.
- Le `CategoryRenamedConsumer` du site web reçoit le message et fait un `UPDATE web.category_cache`.
- L'utilisateur qui rafraîchit la page du site web voit le nouveau nom via une requête SQL locale ultra-rapide sur
  `category_cache`.

### Conclusion de la partie 3

Le messaging est le système nerveux de vos microservices. Il permet de maintenir des copies de données locales (Read
Models) sans créer de dépendances directes entre vos bases de données. Cependant, cette méthode introduit un délai : la
donnée n'est pas mise à jour instantanément. C'est ce qu'on appelle la **Consistance Éventuelle**, et c'est ce que nous
allons apprendre à gérer dans la prochaine partie.

## 4. Gestion de la Consistance Éventuelle

Dans les parties précédentes, nous avons appris à isoler les données et à les répliquer via des messages. Cependant, ce
choix architectural a un prix : nous abandonnons la certitude que tout est synchronisé à l'instant T. Nous entrons dans
le monde de la **Consistance Éventuelle**.

### Introduction à la vérité distribuée

Dans un système distribué, la "vérité" n'est plus un point fixe dans une seule base de données. C'est un état qui se
propage. Si vous changez le prix d'un produit dans le service Catalogue, il faudra quelques millisecondes (ou secondes
en cas de forte charge) pour que le service Commande reçoive l'information et mette à jour sa table de cache.

Accepter ce délai est indispensable pour construire des systèmes à haute performance. Si vous refusez la consistance
éventuelle, vous êtes obligé de bloquer tout le système (verrous) jusqu'à ce que chaque base de données ait confirmé la
mise à jour, ce qui rend votre application lente et fragile.

#### Analogie : Le changement de prix au supermarché

Imaginez un grand supermarché. Le directeur décide de baisser le prix du café à 9h00 du matin.

- Il met à jour le prix dans l'ordinateur central (Service Catalogue).
- Un employé doit maintenant parcourir les rayons pour changer les étiquettes papier (Réplication/Messaging).
- Pendant que l'employé marche vers le rayon café, un client met un paquet dans son panier en voyant l'ancien prix.

Le système est en état d'**incohérence temporaire**. Le magasin accepte ce risque. Si le client arrive à la caisse et
que le prix a changé, le magasin a des règles métier pour gérer le conflit (souvent, on applique le prix le plus
avantageux pour le client). C'est exactement ce que nous devons coder.

---

### 4.1 Fenêtre d'incohérence {id="notion-4.1"}

Combien de temps dure le "mensonge" entre deux services ? C'est ce qu'on appelle la fenêtre d'incohérence.

#### Le concept de décalage temporel

La fenêtre d'incohérence est la durée totale entre l'écriture de la donnée source et la mise à jour finale de toutes les
copies. Elle dépend de la latence réseau, de la charge du Message Broker et de la rapidité du service consommateur.

#### Visualisation du délai

```mermaid
sequenceDiagram
    participant C as Service Catalogue
    participant B as Message Broker
    participant O as Service Commande
    Note over C: T0: Prix mis à jour (10€ -> 12€)
    C ->> B: Publish PriceChanged
    Note over O: L'utilisateur voit encore 10€
    Note right of B: Le message attend 200ms
    B ->> O: Livraison du message
    O ->> O: Update Cache local
    Note over O: T + 250ms: L'utilisateur voit 12€
```

#### Pourquoi est-ce acceptable ?

Dans 99,9% des cas d'usage web, un délai de 200ms est invisible pour l'œil humain. L'important n'est pas que ce soit
instantané, mais que ce soit **prévisible** et que le système finisse par converger vers le même état.

#### Exercice rapide 4.1

Si le service de messagerie tombe en panne pendant 1 heure, que devient la fenêtre d'incohérence ?

#### Correction exercice 4.1 {collapsible="true"}

La fenêtre d'incohérence s'élargit pour atteindre 1 heure. Pendant ce temps, les services dépendants afficheront des
données périmées (Stale Data), mais ils resteront fonctionnels (Disponibilité).

---

### 4.2 Techniques d'UX {id="notion-4.2"}

Comment éviter que l'utilisateur ne pense que l'application est "buggée" alors qu'elle est juste en train de se
synchroniser ?

#### L'analogie du bouton d'ascenseur

Quand vous appuyez sur le bouton de l'ascenseur, il s'allume immédiatement. Cela ne veut pas dire que l'ascenseur est
arrivé, mais cela vous confirme que votre demande a été enregistrée. C'est un retour visuel immédiat.

#### Stratégies d'interface

<tabs>
<tab title="Optimistic UI">
On affiche le résultat attendu immédiatement sur l'écran de l'utilisateur, avant même que le serveur n'ait confirmé. Si une erreur survient plus tard, on annule visuellement l'action.
</tab>
<tab title="Indicateurs de statut">
On utilise des libellés comme "En cours de traitement", "Synchronisation..." ou des icônes de chargement discrets pour informer que la donnée est en mouvement.
</tab>
<tab title="Polling / WebSockets">
Le frontend interroge le serveur (Polling) ou attend un signal (SignalR/WebSockets) pour rafraîchir la page dès que la consistance est atteinte.
</tab>
</tabs>

#### Exemple de flux avec retour visuel

```mermaid
graph TD
    A[Utilisateur clique sur 'Renommer'] --> B[Appel API]
    B --> C[Réponse 202 Accepted]
    C --> D[Interface affiche 'Modification en cours...']
    E[Message Bus reçoit l'info] --> F[Service de lecture mis à jour]
    F --> G[SignalR envoie une notification au navigateur]
    G --> H[L'interface affiche le nouveau nom]
```

#### Exercice rapide 4.2

Quelle méthode UX utiliseriez-vous pour une application de messagerie type WhatsApp pour donner l'impression d'
instantanéité ?

#### Correction exercice 4.2 {collapsible="true"}

L'**Optimistic UI**. On affiche le message dans la discussion dès que l'utilisateur appuie sur "Envoyer", puis on ajoute
une petite coche grise quand le serveur confirme la réception.

---

### 4.3 Gestion des conflits {id="notion-4.3"}

Que faire si deux vérités s'affrontent ? Par exemple, si une commande est validée avec un prix de 10€ alors que le prix
vient de passer à 12€ dans le catalogue.

#### L'analogie du surbooking

Les compagnies aériennes vendent parfois plus de places qu'il n'en existe (conflit potentiel). Si tout le monde se
présente, elles gèrent le conflit en offrant un dédommagement (surclassement, bon d'achat). C'est une **Action de
Compensation**.

#### Stratégies de résolution

<deflist>
<def title="Last Write Wins (Le dernier a raison)">
On écrase simplement la donnée précédente par la plus récente en se basant sur un horodatage (Timestamp).
</def>
<def title="Règle métier de tolérance">
Le service Commande vérifie : "Si l'écart de prix est inférieur à 5%, j'accepte la vente au prix du cache".
</def>
<def title="Action de Compensation">
On accepte l'erreur technique, mais on déclenche un processus métier correctif (ex: envoyer un email d'excuse ou 
annuler la commande avec remboursement automatique).
</def>
</deflist>

#### Exemple de code C# (Règle de validation)

```c#
public async Task PlaceOrder(OrderRequest request)
{
    // 1. Lecture du prix dans notre cache local (consistance éventuelle)
    var cachedProduct = await _db.ProductCache.FindAsync(request.ProductId);

    // 2. Logique métier de protection
    if (Math.Abs(cachedProduct.Price - request.SubmittedPrice) > 1.00m)
    {
        // Si l'écart est trop grand, on refuse ou on demande confirmation
        throw new BusinessException("Le prix a changé, veuillez vérifier.");
    }

    // 3. Sinon, on honore le prix affiché à l'utilisateur
    await CreateOrder(request);
}
```

#### Exercice rapide 4.3

Comment appelle-t-on le processus qui annule les effets d'une transaction qui a échoué dans un monde de consistance
éventuelle ?

#### Correction exercice 4.3 {collapsible="true"}

On appelle cela une **Transaction de Compensation** (souvent implémentée via le pattern Saga).

---

### Exercice de synthèse de la partie 4

Vous gérez un système de réservation de places de cinéma.
Le service `Room` gère les places disponibles.
Le service `Booking` gère les réservations.
Le système utilise la consistance éventuelle pour mettre à jour le nombre de places restantes sur le site web.

1. L'utilisateur voit "2 places restantes". Il en réserve 2. Au même moment, un autre utilisateur réserve la dernière
   place. Quel est le problème ?
2. Proposez une solution UX pour limiter ce problème.
3. Proposez une solution métier (compensation) si le conflit survient malgré tout.

#### Correction de l'exercice de synthèse {collapsible="true" id="correction-de-l-exercice-de-synth-se_3"}

**1. Le problème :**
C'est un conflit d'accès concurrent dû à la consistance éventuelle. Le cache affichait 2 places alors qu'en réalité (
dans le service `Room`), il n'en restait peut-être qu'une ou zéro.

**2. Solution UX :**
Mettre en place un compte à rebours ("Ces places sont réservées pour vous pendant 5 minutes") dès que l'utilisateur
commence le processus. Cela permet de verrouiller temporairement la ressource au niveau du service maître.

**3. Solution de compensation :**
Si la réservation échoue au moment du paiement final car la place a été prise entre-temps :

- Rembourser immédiatement l'utilisateur.
- Lui envoyer un code promo pour une prochaine séance en guise d'excuse.
- Lui proposer automatiquement la séance suivante.

### Conclusion de la partie 4

La consistance éventuelle n'est pas un bug, c'est une caractéristique des systèmes distribués. En tant que développeur,
votre rôle n'est pas de l'éliminer à tout prix, mais de la **rendre transparente pour l'utilisateur** grâce à une UX
intelligente et de prévoir des **règles métier de compensation** pour gérer les rares cas de conflit. Dans le TP final,
nous allons mettre tout cela en pratique !

## TP : Mise en œuvre de la réplication de données asynchrone

Ce TP a pour objectif de vous faire pratiquer l'isolation complète de deux services et la mise en place d'un mécanisme
de réplication pour résoudre le problème de la "jointure perdue".

### Présentation du cas pratique

Nous allons construire une version simplifiée d'un système de gestion de commandes :

1. **Service Catalogue** : Gère les produits (Nom, Prix). Il est le maître de l'information produit.
2. **Service Commande** : Gère les achats. Il a besoin du nom du produit pour afficher l'historique des commandes, mais
   il possède sa propre base de données.

Nous allons utiliser **Docker** pour héberger nos bases de données et **MassTransit** (avec RabbitMQ) pour faire
transiter les messages de mise à jour.

### Objectifs du TP

- Isoler physiquement les données dans deux bases PostgreSQL distinctes.
- Créer un contrat de message partagé.
- Implémenter un consommateur de messages pour maintenir un "Read Model" (cache local).
- Vérifier la consistance éventuelle en observant le délai de mise à jour.

---

### Étape 1 : Infrastructure et Isolation des données

Dans cette étape, nous allons simuler l'isolation par instance en utilisant Docker.

<procedure title="Préparation de l'environnement">
<step>
Créez un fichier <code>docker-compose.yml</code> pour lancer deux instances de PostgreSQL et un serveur RabbitMQ.
</step>
<step>
Configurez chaque instance PostgreSQL avec un nom de base de données différent : <code>catalog_db</code> et <code>order_db</code>.
</step>
</procedure>

```yaml
version: '3.8'
services:
  catalog-db:
    image: postgres
    environment:
      POSTGRES_DB: catalog_db
      POSTGRES_PASSWORD: password
    ports:
      - "5431:5432"

  order-db:
    image: postgres
    environment:
      POSTGRES_DB: order_db
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"

  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"
      - "15672:15672"
```

---

### Étape 2 : Définition du contrat et du modèle de données

Pour que deux services communiquent, ils doivent s'entendre sur le format du message. C'est ce qu'on appelle le *
*Contrat**.

<procedure title="Création du schéma de données">
<step>
Dans <code>catalog_db</code>, créez une table <code>products</code> avec les colonnes <code>id</code>, <code>name</code>, et <code>price</code>.
</step>
<step>
Dans <code>order_db</code>, créez une table <code>orders</code> et une table de cache nommée <code>product_cache</code> avec uniquement <code>id</code> et <code>name</code>.
</step>
</procedure>

```mermaid
classDiagram
    class ProductPriceChanged {
        +Guid ProductId
        +string NewName
    }
    note for ProductPriceChanged "Ceci est notre contrat de message"
```

---

### Étape 3 : Implémentation du Consommateur (Service Commande)

Vous devez maintenant coder le service qui va "écouter" les changements en provenance du Catalogue pour mettre à jour sa
table `product_cache`.

**Consignes pour le code :**

- Utilisez l'interface `IConsumer<T>` de MassTransit.
- Si le produit reçu dans le message existe déjà dans le cache, mettez-le à jour.
- S'il n'existe pas, créez-le.

---

### Étape 4 : Vérification de la jointure locale

Une fois la synchronisation en place, vous devez prouver que le service Commande peut afficher une commande complète (
avec le nom du produit) en interrogeant uniquement sa propre base de données `order_db`.

---

### Correction du TP {collapsible='true'}

#### 1. Script SQL Initial

```sql
-- Dans catalog_db
CREATE TABLE products
(
    id    UUID PRIMARY KEY,
    name  VARCHAR(255)   NOT NULL,
    price DECIMAL(10, 2) NOT NULL
);

-- Dans order_db
CREATE TABLE orders
(
    id         SERIAL PRIMARY KEY,
    product_id UUID NOT NULL,
    quantity   INT  NOT NULL
);

CREATE TABLE product_cache
(
    id   UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL
);
```

#### 2. Le contrat (Projet partagé)

```c#
namespace Shared.Contracts;

public record ProductUpdated
{
    public Guid Id { get; init; }
    public string Name { get; init; }
}
```

#### 3. Le Consommateur (Service Commande)

```c#
using MassTransit;
using Shared.Contracts;
using Microsoft.EntityFrameworkCore;

public class ProductUpdatedConsumer : IConsumer<ProductUpdated>
{
    private readonly OrderDbContext _context;

    public ProductUpdatedConsumer(OrderDbContext context)
    {
        _context = context;
    }

    public async Task Consume(ConsumeContext<ProductUpdated> context)
    {
        var message = context.Message;

        // Rechercher si le produit est déjà dans notre cache local
        var existingProduct = await _context.ProductCache
            .FirstOrDefaultAsync(p => p.Id == message.Id);

        if (existingProduct != null)
        {
            // Mise à jour
            existingProduct.Name = message.Name;
        }
        else
        {
            // Ajout au cache (Premier message reçu pour ce produit)
            _context.ProductCache.Add(new ProductCacheItem 
            { 
                Id = message.Id, 
                Name = message.Name 
            });
        }

        await _context.SaveChangesAsync();
        Console.WriteLine($"Cache mis à jour pour : {message.Name}");
    }
}
```

#### 4. La requête de vérification (Jointure locale)

Grâce au cache, le service Commande peut effectuer cette requête sans sortir de son périmètre :

```sql
-- Requête exécutée uniquement sur order_db
SELECT o.id    AS order_num,
       pc.name AS product_name,
       o.quantity
FROM orders o
         JOIN product_cache pc ON o.product_id = pc.id;
```

#### 5. Diagramme de séquence du TP

```mermaid
sequenceDiagram
    participant Admin as Admin Catalogue
    participant Catalog as Service Catalogue
    participant Bus as RabbitMQ
    participant Order as Service Commande
    participant OrderDB as DB Commande (Cache)
    Admin ->> Catalog: Change nom "PC" -> "PC Gamer"
    Catalog ->> Catalog: Update DB Catalogue
    Catalog ->> Bus: Publie ProductUpdated(Id, "PC Gamer")
    Bus ->> Order: Délivre message
    Order ->> OrderDB: UPDATE product_cache SET name = "PC Gamer"
    Note over Order, OrderDB: La donnée est maintenant cohérente
```

### Analyse de la solution

Dans ce TP, nous avons transformé un problème de réseau (interroger une API distante) en un problème de stockage local.

- **L'avantage** : Si le service Catalogue s'arrête, le service Commande continue de fonctionner car il possède sa
  propre table `product_cache`. Les requêtes sont également beaucoup plus rapides car elles restent à l'intérieur de la
  même base de données.
- **Le compromis** : Nous avons accepté que pendant quelques millisecondes, le nom dans le cache soit l'ancien. C'est la
  mise en pratique réelle de la consistance éventuelle.

## Conclusion et Auto-évaluation

Nous voici au terme de ce module consacré à l'isolation et aux stratégies de partage de données. Nous avons parcouru un
chemin important : de la sécurité rassurante des transactions ACID monolithiques vers le monde vaste et performant de la
cohérence éventuelle.

### Synthèse du module

Vous avez appris que l'autonomie d'un microservice commence par ses données. En appliquant le pattern **Database per
Service**, vous garantissez qu'une équipe peut modifier son schéma sans impacter les autres. Vous avez également
découvert que pour compenser la perte des jointures SQL, la réplication asynchrone via un bus de messages (comme
RabbitMQ avec MassTransit) est la solution la plus robuste. Elle permet de créer des **Read Models** (modèles de
lecture) locaux, rendant vos services plus rapides et plus résilients aux pannes des services voisins.


Gérer des données distribuées demande de la rigueur. On ne réplique pas pour le plaisir de copier des données, mais pour
répondre à un besoin métier de performance ou de disponibilité. Rappelez-vous toujours : la complexité d'un système
distribué est justifiée par ses capacités de montée en charge. Si votre application a peu d'utilisateurs, une isolation
par schéma sur une seule instance PostgreSQL est souvent le meilleur point de départ.

---

## Auto-évaluation

### Questions à choix multiple (QCM)

1. Quelle est la conséquence principale du partage d'une même base de données entre deux microservices ?
    - A. Une augmentation des coûts de stockage.
    - B. Une impossibilité d'utiliser le langage C#.
    - C. Un couplage fort qui empêche les déploiements indépendants.
    - D. Une amélioration systématique de la sécurité.

2. Dans le théorème CAP, quel compromis fait-on généralement lorsqu'on choisit la cohérence éventuelle (modèle BASE) ?
    - A. On sacrifie la disponibilité pour garantir la cohérence immédiate.
    - B. On sacrifie la cohérence immédiate pour garantir la disponibilité.
    - C. On sacrifie la tolérance au partitionnement réseau.
    - D. On abandonne l'utilisation des bases de données relationnelles.

3. Pourquoi privilégie-t-on le nommage au passé composé pour les messages (ex: ProductCreated) ?
    - A. Parce que c'est une convention imposée par le langage C#.
    - B. Pour indiquer qu'il s'agit d'un fait passé auquel les autres services doivent réagir.
    - C. Pour que le message soit traité plus rapidement par RabbitMQ.
    - D. Pour éviter les conflits avec les mots-clés SQL.

4. Qu'est-ce qu'un "Read Model" (modèle de lecture) dans un microservice ?
    - A. Une vue SQL complexe dans la base de données principale.
    - B. Un manuel d'utilisation destiné aux développeurs.
    - C. Une copie locale et simplifiée de données appartenant à un autre service.
    - D. Une interface utilisateur en lecture seule.

5. Quel mode d'isolation offre la meilleure séparation des performances mais au coût le plus élevé ?
    - A. L'isolation par table.
    - B. L'isolation par schéma.
    - C. L'isolation par instance (un serveur par service).
    - D. Le partage de base de données.

### Questions ouvertes

1. Expliquez avec vos propres mots le concept de "fenêtre d'incohérence".
2. Comparez l'appel API synchrone et la réplication asynchrone pour récupérer le nom d'un produit. Donnez un avantage et
   un inconvénient pour chaque méthode.
3. Qu'est-ce qu'une "action de compensation" et dans quel cas est-elle nécessaire ?

---

## Correction de l'auto-évaluation {collapsible="true"}

#### Réponses aux QCM

1. **Réponse C** : Le couplage par la base de données est le principal frein à l'agilité des microservices.
2. **Réponse B** : En acceptant que la donnée mette un peu de temps à se propager, on s'assure que le service reste
   disponible même si le réseau est lent.
3. **Réponse B** : Un événement est une notification d'un changement déjà effectué (fait accompli), ce qui permet de
   découpler l'émetteur du récepteur.
4. **Réponse C** : C'est une table de cache locale optimisée pour les besoins spécifiques d'affichage ou de traitement
   du service.
5. **Réponse C** : Avoir plusieurs instances PostgreSQL garantit qu'un service ne consommera pas les ressources CPU/RAM
   d'un autre, mais multiplie les coûts de licence ou de serveur.

#### Réponses aux questions ouvertes

**1. Fenêtre d'incohérence**
La fenêtre d'incohérence représente le court laps de temps pendant lequel deux services ne voient pas la même version d'
une donnée. C'est le délai entre le moment où la donnée est modifiée dans le service "maître" et le moment où le message
de mise à jour est traité par le service "esclave". Dans un système sain, ce délai se compte en millisecondes. Si ce
délai augmente (panne réseau, surcharge), la fenêtre s'élargit et les utilisateurs voient des données de plus en plus
périmées.

**2. Comparaison API vs Réplication**
<tabs>
<tab title="Appel API Synchrone">
- **Avantage** : Donnée toujours fraîche (pas de délai de synchronisation).
- **Inconvénient** : Dépendance forte (si le service distant tombe, le vôtre aussi) et latence réseau accrue.
</tab>
<tab title="Réplication Asynchrone">
- **Avantage** : Haute disponibilité et performance (jointure locale ultra-rapide).
- **Inconvénient** : Complexité de mise en œuvre et gestion de la cohérence éventuelle.
</tab>
</tabs>

**3. Action de compensation**
Une action de compensation est un processus métier déclenché pour annuler ou corriger les effets d'une opération qui s'
est avérée invalide après coup. Elle est nécessaire car, en microservices, on ne peut pas toujours annuler une
transaction (Rollback) sur plusieurs bases de données en même temps.

Exemple de code conceptuel :

```c#
if (paymentFailed) 
{
    // On ne peut pas faire de rollback SQL sur le service Stock 
    // car il a déjà validé son écriture.
    // On envoie donc un message pour "Compenser" l'action précédente.
    await _publishEndpoint.Publish(new CancelStockReservation(orderId));
}
```

