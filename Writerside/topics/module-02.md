# Introduction au DDD (Domain-Driven Design)

## Maîtriser la complexité au cœur du logiciel

Dans le monde du développement professionnel, nous sommes souvent confrontés à un phénomène redoutable : le **Big Ball
of Mud** (la grosse boule de boue). Au début d'un projet, tout semble simple. Mais au fur et à mesure que les
fonctionnalités s'ajoutent, le code devient un enchevêtrement de règles métier contradictoires. Une modification dans le
module de facturation brise étrangement le module de gestion des stocks. Pourquoi ? Parce que la structure du code ne
reflète pas la réalité du métier.

Le problème n'est pas votre maîtrise du langage C# ou de SQL, mais la manière dont vous décomposez le problème. Les
malentendus entre les développeurs et les experts métier (ceux qui connaissent les règles de l'entreprise) coûtent des
millions d'euros chaque année.

L'étude du **DDD** (**Domain-Driven Design** ou Conception Pilotée par le Domaine) dans sa dimension stratégique est
cruciale pour votre carrière de Concepteur Développeur. Elle vous donne les outils pour :

1. Communiquer sans ambiguïté avec les clients.
2. Découper une application complexe en services autonomes et gérables.
3. Prendre des décisions d'architecture éclairées (faut-il des microservices ou un monolithe ?).

Ce module vous apprendra à ne plus être un simple exécutant de tickets Jira, mais un véritable architecte capable de
traduire une vision métier en une structure logicielle pérenne.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Établir un **Ubiquitous Language** (Langage Ubiquitaire) pour aligner le code sur le jargon des experts métier.
- Identifier et classifier les **Subdomains** (Sous-domaines) d'une organisation pour prioriser les efforts de
  développement.
- Définir des **Bounded Contexts** (Contextes Bornés) afin d'isoler les responsabilités et d'éviter les modèles de
  données géants.
- Modéliser une **Context Map** (Carte des contextes) pour visualiser les relations techniques et organisationnelles
  entre les services.
- Choisir et implémenter des patterns de relation comme l'**ACL** (**Anti-Corruption Layer**) pour protéger l'intégrité
  de vos modèles.
- Arbitrer entre une architecture monolithique modulaire et une architecture en microservices en utilisant les principes
  du DDD.
- Utiliser **Docker** et **Multipass** pour simuler un environnement distribué où chaque service respecte ses frontières
  de contexte.

## 1. Fondations et Langage Commun (Ubiquitous Language)

Cette première partie se concentre sur le cœur du DDD : la communication. Avant d'écrire la moindre ligne de code, nous
devons nous assurer que nous comprenons le problème que nous essayons de résoudre. L'objectif ici est de réduire la
distance entre l'expert métier et le développeur.

### Analogie : Le plan de l'architecte

Imaginez que vous souhaitiez faire construire une maison. Vous parlez à l'architecte de "pièce de vie lumineuse".
L'architecte, lui, pense en termes de "coefficient d'exposition solaire" et de "baies vitrées à rupture de pont
thermique". Si vous ne tombez pas d'accord sur un vocabulaire commun, vous risquez de vous retrouver avec une serre
invivable au lieu d'un salon confortable. En informatique, le DDD est cet effort constant pour que le développeur et le
client parlent de la même chose avec les mêmes mots.

---

### 1.1 Philosophie du DDD {id="notion-1.1"}

Pourquoi certains logiciels deviennent-ils des "usines à gaz" illisibles après seulement quelques mois ?

Souvent, c'est parce que les développeurs se concentrent trop sur la technologie (la base de données, le framework,
l'interface) et oublient le **Domaine** : la raison d'être du logiciel.

<deflist>
<def title="Domain (Domaine)">
Le domaine est le secteur d'activité de l'entreprise (ex: l'assurance, la logistique, la santé). C'est le monde réel que votre logiciel doit modéliser.
</def>
<def title="Subdomain (Sous-domaine)">
Une partie spécifique du domaine. Par exemple, dans le domaine "E-commerce", nous avons des sous-domaines comme le "Catalogue", le "Paiement" ou la "Livraison".
</def>
<def title="Model (Modèle)">
Une abstraction simplifiée du domaine qui ne contient que les éléments nécessaires pour résoudre un problème spécifique.
</def>
</deflist>

Le DDD (Domain-Driven Design) propose de placer cette logique métier au centre de toutes les décisions architecturales.

#### Exemple de modélisation

Dans un logiciel de gestion de bibliothèque :

- Le domaine est la gestion du prêt de livres.
- Un sous-domaine est la gestion des retards.
- Le modèle "Livre" pour le prêt contiendra son `ISBN` et sa `Disponibilité`, mais ignorera peut-être sa
  `Couleur de couverture`, car c'est inutile pour le processus de prêt.

#### Exercice rapide 1.1

Identifiez le Domaine et deux Sous-domaines pour une application de gestion d'une Clinique Vétérinaire.

#### Correction exercice 1.1 {collapsible='true'}

- **Domaine** : Santé et soins animaliers.
- **Sous-domaines** :
    1. Gestion des dossiers médicaux (historique des soins).
    2. Planification des rendez-vous et urgences.
    3. Gestion des stocks de médicaments.

---

### 1.2 L'Ubiquitous Language (Langage Ubiquitaire) {id="notion-1.2"}

Avez-vous déjà remarqué que les développeurs parlent souvent de "Record", "Table", "ID" ou "Boolean", tandis que les
clients parlent de "Contrat", "Avenant" ou "Validation" ?

Ce décalage crée des erreurs de traduction. Le **Langage Ubiquitaire** consiste à créer un langage commun, parlé par
tout le monde et utilisé partout : dans les réunions, dans les spécifications, et surtout, **dans le code**.

#### Pourquoi est-ce vital ?

Si un Expert Métier (la personne qui connaît le métier) parle de "Geler une commande", le développeur ne doit pas écrire
une méthode `UpdateOrderStatus(3)`. Il doit écrire `FreezeOrder()`.

```plantuml
@startuml
skinparam handwritten false
skinparam monochrome true
package "Conversation Métier" {
  [Expert Métier] --> (Glossaire Commun) : "On valide le panier"
}
package "Code Source C#" {
  (Glossaire Commun) --> [Développeur] : "public void ValidateCart()"
}
@enduml
```

#### Comment construire ce langage ?

<procedure>
<step>Identifiez les verbes d'action utilisés par le métier (Valider, Expédier, Annuler).</step>
<step>Identifiez les noms (Client, Panier, Facture).</step>
<step>Créez un glossaire partagé et accessible.</step>
<step>Refusez les termes techniques dans les discussions métier.</step>
</procedure>

#### Exercice rapide 1.2

Traduisez cette phrase métier en un nom de méthode C# explicite : "Lorsqu'un client dépasse son découvert autorisé, nous
devons suspendre ses privilèges de retrait".

#### Correction exercice 1.2 {collapsible='true'}

```c#
// Mauvais exemple (trop générique)
public void SetStatus(int statusId);

// Bon exemple (Langage Ubiquitaire)
public void SuspendWithdrawalPrivileges();
```

---

### 1.3 Application au code : l'expressivité {id="notion-1.3"}

Comment rendre notre code C# "parlant" ?

L'analogie du tableau de bord est utile : sur une voiture, vous n'avez pas un bouton "Modifier l'état du moteur à 1".
Vous avez une clé pour "Démarrer". Le code doit être aussi explicite.

En DDD, on évite les classes "Anémiques" (des classes avec uniquement des propriétés `get; set;` sans logique). On
préfère des méthodes qui portent une intention métier.

#### Exemple concret

Considérons la gestion d'un compte bancaire.

```c#
// VERSION SANS DDD (Anémique)
// Le code est éparpillé, n'importe qui peut modifier la balance
public class BankAccount
{
    public decimal Balance { get; set; }
}

// Utilisation
account.Balance -= 500; // Pourquoi ? On ne sait pas.
```

```c#
// VERSION DDD (Expressive)
// La classe protège ses données et utilise le langage métier
public class BankAccount
{
    private decimal _balance;
    public decimal Balance => _balance;

    public void WithdrawMoney(decimal amount)
    {
        if (amount <= 0) 
            throw new ArgumentException("Le montant doit être positif");
            
        if (amount > _balance)
            throw new InvalidOperationException("Fonds insuffisants");

        _balance -= amount;
        // On pourrait ici déclencher un événement métier
    }
}

// Utilisation
account.WithdrawMoney(500); // L'intention est claire
```

#### Exercice rapide 1.3

Modifiez la classe suivante pour qu'elle soit expressive. Le métier dit : "On peut réinitialiser le mot de passe d'un
utilisateur, ce qui force le changement à la prochaine connexion".

```c#
public class User
{
    public string Password { get; set; }
    public bool MustChangePassword { get; set; }
}
```

#### Correction exercice 1.3 {collapsible='true'}

```c#
public class User
{
    private string _password;
    private bool _mustChangePassword;

    public void ResetPassword(string temporaryPassword)
    {
        _password = temporaryPassword;
        _mustChangePassword = true;
        // Logique métier : envoyer un email par exemple
    }
}
```

---

### Exercice ambitieux : Gestion d'un système de réservation de vols

**Objectif** : Appliquer le langage ubiquitaire et l'expressivité à un cas concret.

**Contexte** : Vous travaillez pour une compagnie aérienne. L'Expert Métier vous explique : "Un passager peut réserver
un siège. Si le vol est complet, on le met sur liste d'attente. Si le passager annule, on libère le siège et on propose
la place au premier de la liste d'attente."

**Travail à faire** :

1. Proposez une liste de 3 termes pour le langage ubiquitaire (en anglais pour le code).
2. Créez une classe C# `Flight` qui implémente la méthode `BookSeat(Passenger passenger)`.

#### Correction de l'exercice ambitieux {collapsible='true'}

**1. Glossaire :**

- Réserver un siège : `BookSeat`
- Liste d'attente : `WaitingList`
- Vol complet : `IsFlightFull`

**2. Implémentation C# :**

```plantuml
@startuml
class Flight {
    - int _capacity
    - List<Passenger> _confirmedPassengers
    - Queue<Passenger> _waitingList
    + void BookSeat(Passenger passenger)
    - bool IsFlightFull()
}
@enduml
```

```c#
public class Flight
{
    private readonly int _capacity;
    private readonly List<Passenger> _confirmedPassengers = new();
    private readonly Queue<Passenger> _waitingList = new();

    public Flight(int capacity)
    {
        _capacity = capacity;
    }

    public void BookSeat(Passenger passenger)
    {
        if (IsFlightFull())
        {
            _waitingList.Enqueue(passenger);
            // On utilise le langage métier dans les logs ou retours
            Console.WriteLine("Passager ajouté à la liste d'attente.");
            return;
        }

        _confirmedPassengers.Add(passenger);
        Console.WriteLine("Siège confirmé.");
    }

    private bool IsFlightFull() => _confirmedPassengers.Count >= _capacity;
}

public class Passenger { public string Name { get; set; } }
```

---

### Conclusion de la partie 1

En adoptant le DDD stratégique, vous avez appris que le code n'est pas une fin en soi, mais un outil pour traduire une
réalité métier. Le **Langage Ubiquitaire** est votre bouclier contre les bugs de conception. Dans la prochaine partie,
nous verrons comment découper une application imposante en morceaux plus petits et autonomes pour éviter que notre
langage commun ne devienne trop confus : les **Bounded Contexts**.

## 2. Bounded Contexts (L'Art du Découpage)

Cette deuxième partie aborde l'un des concepts les plus puissants et pourtant les plus mal compris du DDD : le **Bounded
Context** (Contexte Borné). Nous allons apprendre à tracer des frontières nettes dans notre logiciel pour éviter qu'il
ne devienne une masse informe de code interdépendant.

### Analogie : Le mot "Patron"

Imaginez le mot "Patron". Si vous êtes dans un atelier de couture, un "Patron" est un modèle en papier pour découper du
tissu. Si vous êtes dans une entreprise, le "Patron" est le directeur. Si vous essayez de créer un seul dictionnaire
pour toute l'entreprise sans préciser le contexte, vous allez créer une confusion totale. Le **Bounded Context**, c'est
définir la zone (la pièce, le service) dans laquelle un mot a une signification unique et précise.

---

### 2.1 Le concept de Bounded Context {id="notion-2.1"}

Pourquoi est-il dangereux de vouloir créer un modèle de données unique pour toute l'entreprise ?

Dans les grands systèmes, on finit souvent avec une classe "Dieu" (God Object), comme la classe `Produit`, qui possède
200 propriétés pour satisfaire tout le monde : le marketing, la logistique, la comptabilité et le SAV. Cela rend le code
fragile et impossible à faire évoluer.

Le **Bounded Context** consiste à dire : "Dans ce périmètre précis, mon modèle ressemble à ceci". On accepte d'avoir
plusieurs modèles différents pour une même entité du monde réel.

<deflist>
<def title="Bounded Context (Contexte Borné)">
Une frontière explicite à l'intérieur de laquelle un modèle de domaine particulier est défini et applicable.
</def>
<def title="Modèle de données éclaté">
Au lieu d'une table `Products` géante, on aura un modèle `Product` dans le contexte "Catalogue" et un autre modèle `Product` dans le contexte "Expédition".
</def>
</deflist>

#### Exemple concret : Le Produit

```plantuml
@startuml
skinparam monochrome true
skinparam packageStyle rectangle

package "Context: Catalogue" {
  class ProductCatalog {
    + string Name
    + string Description
    + decimal Price
  }
}

package "Context: Shipping" {
  class ProductShipping {
    + double Weight
    + double Width
    + double Height
  }
}
@enduml
```

#### Exercice rapide 2.1

Dans un système de gestion universitaire, l'entité "Étudiant" n'est pas la même pour le service "Inscriptions" (
administratif) et pour le service "Examens" (pédagogique). Citez une propriété qui appartient au contexte "Inscriptions"
mais qui est inutile pour le contexte "Examens".

#### Correction exercice 2.1 {collapsible='true'}

- Propriété pour **Inscriptions** : `AdresseDeFacturation` ou `RibParental`.
- Pourquoi ? Le professeur qui corrige l'examen a besoin de l'ID étudiant et de la note, mais n'a que faire des
  coordonnées bancaires de l'étudiant.

---

### 2.2 Identifier les frontières {id="notion-2.2"}

Comment savoir où couper ? C'est le défi majeur de l'architecte. Si vous coupez trop petit, vous créez des "
Nano-services" qui passent leur temps à bavarder. Si vous coupez trop large, vous créez un monolithe indigeste.

Voici des indicateurs (heuristiques) pour identifier une frontière :

<procedure>
<step>Sémantique : Le même mot commence à avoir des définitions différentes.</step>
<step>Humain : Deux équipes différentes travaillent sur ces fonctionnalités et ne se parlent presque jamais.</step>
<step>Cycle de vie : Une partie du système change tous les jours (ex: Promotions), tandis qu'une autre ne change jamais (ex: Archivage légal).</step>
</procedure>

<note>
Une bonne frontière de contexte correspond souvent à une frontière départementale dans l'entreprise réelle. C'est la loi de Conway : votre logiciel finit par ressembler à votre organigramme.
</note>

#### Exercice rapide 2.2

Vous travaillez pour un site de streaming vidéo. Vous avez le module "Lecture Vidéo" et le module "Facturation des
abonnements". Est-ce un seul Bounded Context ou deux ? Justifiez.

#### Correction exercice 2.2 {collapsible='true'}

Ce sont **deux Bounded Contexts**.

- Leurs cycles de vie sont différents (la facturation est mensuelle, la lecture est instantanée).
- Leurs besoins techniques sont différents (streaming haute performance vs transactions financières sécurisées).
- Les termes sont différents : "Bitrate/Codec" vs "TVA/Facture".

---

### 2.3 Distillation du Domaine {id="notion-2.3"}

Tous les Bounded Contexts n'ont pas la même valeur. Si vous consacrez autant d'énergie à coder votre système de gestion
des congés qu'à votre algorithme de recommandation (qui fait 90% de votre chiffre d'affaires), vous faites une erreur
stratégique.

Le DDD propose de classer les sous-domaines :

<deflist>
<def title="Core Domain (Cœur de métier)">
C'est là que réside votre valeur ajoutée, votre avantage concurrentiel. Vous devez y mettre vos meilleurs développeurs. C'est du code sur-mesure.
</def>
<def title="Supporting Subdomain (Sous-domaine de soutien)">
Nécessaire au business mais pas unique. Exemple : Un portail de saisie de stock. On peut le développer en interne, mais sans chercher l'excellence absolue.
</def>
<def title="Generic Subdomain (Sous-domaine générique)">
C'est ce que tout le monde fait de la même manière. Exemple : L'authentification, le paiement par carte, l'envoi d'emails. **Conseil : Achetez-le ou utilisez une librairie existante.**
</def>
</deflist>

#### Exemple visuel de priorité

```plantuml
@startuml
skinparam monochrome true
rectangle "Investissement de l'entreprise" {
  (Core Domain) <<Priorité Haute>>
  (Supporting) <<Priorité Moyenne>>
  (Generic) <<Priorité Basse / Achat>>
}
@enduml
```

#### Exercice rapide 2.3

Pour une application de type "Uber Eats", classez ces trois fonctionnalités :

1. Algorithme de mise en relation livreur/client.
2. Système de login (Email/Mot de passe).
3. Génération de PDF de facture.

#### Correction exercice 2.3 {collapsible='true'}

1. **Core Domain** : L'algorithme de mise en relation (c'est ce qui fait le succès du service).
2. **Generic Subdomain** : Le login (utilisez un service comme Auth0 ou Identity).
3. **Supporting Subdomain** : La génération de factures (nécessaire, mais pas révolutionnaire).

---

### Exercice ambitieux : Découpage d'un système de E-commerce

**Contexte** : Vous devez concevoir le backend d'un nouveau site de vente de vêtements en ligne. Les experts métier vous
décrivent les activités suivantes :

- Gestion des photos et descriptions des vêtements.
- Gestion des stocks en entrepôt.
- Paiement par carte bancaire.
- Calcul des frais de port selon le poids.
- Système de recommandations personnalisées ("Vous aimerez aussi...").

**Travail à faire** :

1. Identifiez 3 Bounded Contexts.
2. Pour chaque contexte, déterminez s'il est Core, Supporting ou Generic.
3. Pour le contexte "Entrepôt", proposez une structure SQL simple (PostgreSQL) pour stocker la localisation d'un
   produit.

#### Correction de l'exercice ambitieux {collapsible='true'}

**1 & 2. Identification et Classification :**

- **Ventes & Recommandations** : **Core Domain**. C'est ici qu'on convainc le client d'acheter.
- **Logistique (Stocks/Entrepôt)** : **Supporting Subdomain**. Très important pour le fonctionnement, mais assez
  classique.
- **Paiement** : **Generic Subdomain**. On utilisera une API externe comme Stripe.

**3. SQL pour le contexte Entrepôt (PostgreSQL) :**

```sql
-- Dans le contexte Logistique, on ne s'occupe que de l'emplacement physique
CREATE TABLE warehouse_stocks
(
    product_id         UUID PRIMARY KEY,
    aisle_number       INTEGER NOT NULL, -- Numéro d'allée
    shelf_level        INTEGER NOT NULL, -- Niveau d'étagère
    quantity_available INTEGER DEFAULT 0
);

-- Note : Le nom du produit ou son prix ne sont pas ici, 
-- car ils appartiennent au contexte "Catalogue".
```

---

### Conclusion de la partie 2

Le découpage en **Bounded Contexts** est l'acte de conception le plus important du DDD. Il nous permet de diviser pour
mieux régner. Plutôt que de subir la complexité d'un modèle unique, nous créons des petits mondes isolés où le code est
simple et le langage est clair. Mais comment ces "petits mondes" communiquent-ils entre eux ? C'est ce que nous verrons
dans la prochaine partie sur le **Context Mapping**.

## 3. Context Mapping (Relations entre Services)

Maintenant que nous avons découpé notre application en plusieurs "petits mondes" (les Bounded Contexts), une question
cruciale se pose : comment ces mondes discutent-ils entre eux sans créer un chaos technique ? Cette partie traite de la
diplomatie entre les services.

### Analogie : Les relations internationales

Imaginez que chaque Bounded Context soit un pays. Chaque pays a sa propre langue (Langage Ubiquitaire), ses propres
lois (Règles métier) et sa propre monnaie (Base de données).

- Certains pays sont alliés et partagent des ressources.
- Certains pays imposent leur monnaie aux autres.
- Certains pays utilisent des traducteurs à la frontière pour ne pas être pollués par la langue du voisin.
  La **Context Map**, c'est la carte diplomatique qui décrit ces relations.

---

### 3.1 La Carte des Contextes (Context Map) {id="notion-3.1"}

Comment visualiser l'ensemble de notre système ?

Une **Context Map** n'est pas un diagramme d'architecture technique détaillé (comme un diagramme de déploiement), mais
un schéma des flux d'informations et des rapports de force entre les contextes.

On utilise souvent deux lettres pour définir la relation de pouvoir :

- **U (Upstream / Amont)** : Le service qui envoie la donnée. Si l'amont change, l'aval est impacté.
- **D (Downstream / Aval)** : Le service qui reçoit la donnée. Il dépend de l'amont.

#### Exemple de Context Map simple

```plantuml
@startuml
skinparam monochrome true
skinparam shadowing false

rectangle "Context: Commande" as Order
rectangle "Context: Paiement" as Payment
rectangle "Context: Livraison" as Shipping

Order -down-> Payment : "U / D"
Order -down-> Shipping : "U / D"

note right of Order : Amont (U) : Décide de l'ID commande
note right of Payment : Aval (D) : Attend le montant
@enduml
```

#### Exercice rapide 3.1

Si le service "Authentification" change son format de jeton (Token) et que cela oblige le service "Profil Utilisateur" à
modifier son code, qui est l'Amont (Upstream) et qui est l'Aval (Downstream) ?

#### Correction exercice 3.1 {collapsible='true'}

- **Upstream (Amont)** : Le service "Authentification". C'est lui qui dicte le changement.
- **Downstream (Aval)** : Le service "Profil Utilisateur". Il subit le changement et doit s'adapter.

---

### 3.2 Patterns de relations {id="notion-3.2"}

Comment gérer concrètement la dépendance entre deux contextes ? Le DDD propose plusieurs stratégies selon le degré de
collaboration souhaité.

<deflist>
<def title="Anti-Corruption Layer (ACL)">
C'est une couche de traduction (une classe ou un service) qui transforme le modèle de l'autre contexte dans votre propre modèle. C'est indispensable pour rester autonome.
</def>
<def title="Shared Kernel (Noyau Partagé)">
Deux contextes partagent une petite partie de code (souvent une librairie de classes) ou une base de données commune. **Attention :** Cela crée un couplage fort.
</def>
<def title="Conformist (Conformiste)">
L'aval décide de suivre scrupuleusement le modèle de l'amont, sans traduction. C'est le cas quand vous utilisez une API comme celle de Stripe ou Twitter.
</def>
</deflist>

#### Exemple d'implémentation d'une ACL en C#

Imaginez que le service "Legacy" (ancien) nous envoie un utilisateur avec un format bizarre. Nous créons une couche de
protection (ACL) pour que notre nouveau code reste propre.

```c#
// Modèle du service externe (Sale et complexe)
public class ExternalUserRecord {
    public string FULL_NAME_V2 { get; set; }
    public string ADDR_STR { get; set; }
}

// Notre modèle propre (Langage Ubiquitaire)
public class Customer {
    public string Name { get; set; }
    public string Address { get; set; }
}

// L'Anti-Corruption Layer (ACL)
public class CustomerTranslator {
    public Customer ToInternalCustomer(ExternalUserRecord external) {
        return new Customer {
            Name = external.FULL_NAME_V2,
            Address = external.ADDR_STR
        };
    }
}
```

#### Exercice rapide 3.2

Votre équipe développe un nouveau service de gestion de stock. Vous devez récupérer des données d'un vieux logiciel de
comptabilité des années 90 dont les noms de colonnes sont en allemand et illisibles. Quel pattern de relation
choisissez-vous ? Justifiez.

#### Correction exercice 3.2 {collapsible='true'}

Il faut utiliser une **Anti-Corruption Layer (ACL)**.

- Pourquoi ? Pour éviter que le jargon technique obsolète et les termes allemands ne "polluent" votre nouveau code. Vous
  traduisez les données à l'entrée de votre service pour utiliser votre propre Langage Ubiquitaire.

---

### 3.3 Modes de communication {id="notion-3.3"}

Comment les données voyagent-elles physiquement entre les frontières ?

<tabs>
<tab title="Synchrone (API REST/gRPC)">
<note>Analogie : Un appel téléphonique.</note>
L'appelant attend une réponse immédiate. 
- **Avantage :** Simple à coder, réponse directe.
- **Inconvénient :** Si l'autre service est en panne, tout s'arrête (couplage temporel).
</tab>
<tab title="Asynchrone (Messages/Événements)">
<note>Analogie : Un email.</note>
Le service envoie un message ("CommandePassée") et continue son travail.
- **Avantage :** Grande résilience (si le destinataire est en panne, il traitera le message plus tard).
- **Inconvénient :** Plus complexe à déboguer.
</tab>
</tabs>

#### Schéma de communication asynchrone

```plantuml
@startuml
skinparam monochrome true

participant "Context: Vente" as Sale
queue "Message Broker" as Bus
participant "Context: Email" as Email

Sale -> Bus : Publie "OrderPlaced"
note over Sale : Travail terminé
... plus tard ...
Bus -> Email : Distribue "OrderPlaced"
Email -> Email : Envoie confirmation
@enduml
```

#### Exercice rapide 3.3

Pour un service de paiement par carte bancaire où l'utilisateur attend devant son écran, préférez-vous une communication
synchrone ou asynchrone ?

#### Correction exercice 3.3 {collapsible='true'}

**Synchrone**. L'utilisateur a besoin de savoir immédiatement si son paiement est accepté ou refusé pour finaliser sa
commande. L'asynchrone risquerait de laisser l'utilisateur dans l'incertitude trop longtemps.

---

### Exercice ambitieux : Conception d'une Context Map

**Contexte** : Vous concevez un système pour une plateforme de Streaming.

1. Le contexte **"Catalogue"** gère les films.
2. Le contexte **"Visionnage"** gère le lecteur vidéo.
3. Le contexte **"Facturation"** gère les abonnements.
4. Une base de données historique **"Legacy_Stats"** (très mal conçue) doit être lue par le Catalogue pour afficher les
   tendances.

**Travail à faire** :

1. Proposez une Context Map simplifiée (qui dépend de qui ?).
2. Proposez le pattern DDD approprié pour la relation entre **"Catalogue"** et **"Legacy_Stats"**.
3. Écrivez en C# l'interface d'un traducteur (ACL) qui transforme un `LegacyMovieStat` (avec une propriété
   `Total_Clicks_Count_v1`) en un objet `MovieTrend` (avec une propriété `ViewCount`).

#### Correction de l'exercice ambitieux {collapsible='true'}

**1. Context Map :**

- Facturation (U) -> Visionnage (D) : Le visionnage doit savoir si l'abonnement est valide.
- Catalogue (U) -> Visionnage (D) : Le visionnage a besoin de l'URL du film.
- Legacy_Stats (U) -> Catalogue (D).

**2. Pattern pour Legacy_Stats :**
**Anti-Corruption Layer (ACL)**. On ne veut pas que la mauvaise structure de la vieille base de données impacte la
propreté du Catalogue.

**3. Code C# :**

```c#
// Modèle de la vieille base (Upstream)
public class LegacyMovieStat {
    public string Movie_UUID { get; set; }
    public int Total_Clicks_Count_v1 { get; set; }
}

// Notre modèle propre (Downstream)
public class MovieTrend {
    public Guid MovieId { get; set; }
    public int ViewCount { get; set; }
}

// Interface de l'ACL
public interface ITrendTranslator {
    MovieTrend MapToTrend(LegacyMovieStat legacyData);
}

// Implémentation
public class TrendTranslator : ITrendTranslator {
    public MovieTrend MapToTrend(LegacyMovieStat legacyData) {
        return new MovieTrend {
            MovieId = Guid.Parse(legacyData.Movie_UUID),
            ViewCount = legacyData.Total_Clicks_Count_v1
        };
    }
}
```

---

### Conclusion de la partie 3

Le **Context Mapping** nous apprend que le code n'est pas une île isolée. Chaque service doit définir sa stratégie de
communication. L'utilisation systématique de l'**ACL** est souvent le meilleur investissement que vous puissiez faire
pour protéger votre domaine métier des changements extérieurs. Dans la dernière partie, nous verrons comment transformer
toutes ces frontières en une architecture de services concrète avec Docker.

## 4. Stratégie de Service et Arbitrage

Cette dernière partie du module stratégique est le moment où la théorie rencontre la réalité du déploiement. Nous allons
voir comment transformer nos frontières logiques (Bounded Contexts) en choix d'architecture concrets : Microservices,
Monolithe modulaire, et comment organiser les équipes autour de ces choix.

### Analogie : Le déménagement d'une entreprise

Imaginez une start-up qui commence dans un garage. Tout le monde est dans la même pièce (Monolithe). On se parle en
criant, c'est efficace au début. Puis l'entreprise grandit. Elle loue un étage entier avec des cloisons (Monolithe
modulaire). Enfin, elle devient une multinationale avec des bureaux dans différentes villes (Microservices). Chaque
configuration a ses avantages, mais déménager trop tôt dans des bureaux séparés alors qu'on n'est que trois est une
erreur coûteuse. Le DDD stratégique vous aide à savoir quand "déménager".

---

### 4.1 De la frontière au Microservice {id="notion-4.1"}

Une question revient souvent : "Est-ce qu'un Bounded Context est forcément un Microservice ?".

La réponse courte est : **Souvent, mais pas toujours**. Un Bounded Context est une frontière de sens, alors qu'un
Microservice est une frontière de déploiement (un processus séparé, une base de données séparée, un conteneur Docker
séparé).

<warning>
Évitez les **Nano-services** : Si deux services doivent s'appeler 50 fois par seconde pour accomplir une seule tâche métier, c'est qu'ils devraient probablement être dans le même contexte et le même service.
</warning>

#### Pourquoi isoler avec Docker ?

L'utilisation de Docker permet de garantir que chaque contexte possède son propre environnement.

```docker
# Exemple de Dockerfile pour un service de Catalogue (C#)
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["Catalog.Domain/Catalog.Domain.csproj", "Catalog.Domain/"]
RUN dotnet restore "Catalog.Domain/Catalog.Domain.csproj"
COPY . .
RUN dotnet build "Catalog.Domain.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "Catalog.Domain.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Catalog.Domain.dll"]
```

#### Exercice rapide 4.1

Vous avez deux contextes : "Facturation" et "Gestion de la TVA". La TVA change très rarement et ses règles sont dictées
par la Facturation. Faut-il en faire deux microservices séparés ?

#### Correction exercice 4.1 {collapsible='true'}

**Probablement pas**. On peut les garder dans le même microservice car ils sont très liés sémantiquement et évoluent
ensemble. En faire deux services créerait une complexité réseau inutile.

---

### 4.2 Savoir quand ne PAS faire de microservices {id="notion-4.2"}

On appelle cela la "Taxe Microservices" : latence réseau, complexité de déploiement, gestion des transactions
distribuées. Parfois, le **Monolithe Modulaire** est le meilleur choix.

<deflist>
<def title="Monolithe Modulaire">
Un seul projet C# (ou une seule solution) où les Bounded Contexts sont séparés par des dossiers ou des projets de librairies de classes, sans être des services séparés.
</def>
<def title="Cohésion">
La force du lien entre les éléments à l'intérieur d'un module.
</def>
<def title="Couplage">
Le degré de dépendance entre deux modules différents.
</def>
</deflist>

#### Stratégie recommandée

<procedure>
<step>Commencez par un Monolithe Modulaire propre avec des frontières DDD.</step>
<step>Identifiez les parties qui ont besoin de passer à l'échelle (besoin de plus de CPU/RAM).</step>
<step>Extrayez ces parties en Microservices uniquement quand c'est nécessaire.</step>
</procedure>

#### Exercice rapide 4.2

Quelle est la principale différence entre un monolithe "classique" et un monolithe "modulaire" ?

#### Correction exercice 4.2 {collapsible='true'}

Dans le monolithe **modulaire**, les frontières entre les contextes sont respectées (pas d'appels directs de base à
base, pas de dépendances circulaires entre modules), alors que dans un monolithe classique, tout le code est entremêlé.

---

### 4.3 Introduction à l'Event Storming {id="notion-4.3"}

Comment trouver ces fameuses frontières naturellement ? L'**Event Storming** est un atelier collaboratif où l'on place
des post-its sur un mur pour modéliser le métier.

Les éléments clés :

- **Orange (Événement)** : Quelque chose qui s'est passé (ex: "CommandePayée").
- **Bleu (Commande)** : Une action utilisateur (ex: "PayerCommande").
- **Jaune (Acteur)** : Qui fait l'action.

#### Visualisation du flux

```plantuml
@startuml
skinparam monochrome true
skinparam packageStyle rectangle

actor "Client" as User
rectangle "Commande" <<Command>> as Cmd
rectangle "PaiementAccepté" <<Event>> as Evt
database "Système" as Sys

User -> Cmd : "Valider Panier"
Cmd -> Sys : Traitement
Sys -> Evt : Génère l'événement
@enduml
```

#### Exercice rapide 4.3

Dans un processus de recrutement, citez un Événement (Orange) et une Commande (Bleu).

#### Correction exercice 4.3 {collapsible='true'}

- **Commande (Bleu)** : "Déposer une candidature".
- **Événement (Orange)** : "Candidature Reçue" ou "Entretien Planifié".

---

### 4.4 Loi de Conway et Organisation {id="notion-4.4"}

Melvin Conway a dit : "Les organisations qui conçoivent des systèmes sont contraintes de produire des designs qui sont
des copies de leurs structures de communication."

Si vous avez 3 équipes, vous aurez probablement 3 services. Le DDD suggère de faire l'inverse (le **Reverse Conway
Maneuver**) : définissez d'abord les Bounded Contexts idéaux, puis organisez vos équipes autour.

#### Règle d'or

Une équipe peut posséder plusieurs Bounded Contexts, mais un Bounded Context ne devrait jamais être partagé par deux
équipes différentes.

---

### Exercice ambitieux : Plan de déploiement Docker-Compose

**Contexte** : Vous avez décidé de séparer votre application E-commerce en deux services : `Ordering` (Commandes) et
`Identity` (Utilisateurs). Vous utilisez PostgreSQL comme base de données.

**Travail à faire** :

1. Proposez un fichier `docker-compose.yml` qui lance ces deux services avec chacun leur propre base de données
   PostgreSQL isolée.
2. Expliquez pourquoi chaque service a sa propre base de données au lieu d'une base commune.

#### Correction de l'exercice ambitieux {collapsible='true'}

**1. Fichier docker-compose.yml :**

```yaml
version: '3.8'

services:
  identity-db:
    image: postgres:15
    environment:
      POSTGRES_DB: identity_db
      POSTGRES_PASSWORD: password

  ordering-db:
    image: postgres:15
    environment:
      POSTGRES_DB: ordering_db
      POSTGRES_PASSWORD: password

  identity-service:
    build: ./IdentityService
    depends_on:
      - identity-db

  ordering-service:
    build: ./OrderingService
    depends_on:
      - ordering-db
```

**2. Explication :**
En DDD, l'isolation des données est fondamentale. Si `Ordering` accédait directement aux tables de `Identity`, un
changement de schéma dans les utilisateurs briserait le service de commande. En séparant les bases, on garantit
l'autonomie et on force la communication via des APIs ou des événements, respectant ainsi les frontières des Bounded
Contexts.

---

### Conclusion de la partie 4

Le DDD stratégique ne s'arrête pas au code C#, il influence directement votre infrastructure et votre organisation
humaine. En apprenant à arbitrer entre monolithisme et microservices, vous devenez un concepteur capable de gérer la
croissance technique d'un projet sans sacrifier la qualité. La clé est la **flexibilité** : savoir découper quand la
complexité l'exige, mais rester simple quand le domaine le permet.

## Travaux Pratiques : Redéfinition stratégique du système "EcoBike"

Ce TP final va vous permettre de mettre en pratique l'ensemble de la démarche DDD stratégique. Vous allez passer de
l'analyse d'un besoin métier flou à une architecture technique isolée et robuste.

### Le scénario métier

Vous intervenez pour la start-up "EcoBike" qui gère un parc de vélos électriques en libre-service. Jusqu'ici, leur
application était un petit script qui modifiait directement une base de données. Avec l'augmentation du nombre d'
utilisateurs, c'est devenu ingérable.

Le directeur métier vous donne les informations suivantes :

- "Nous voulons que les utilisateurs puissent déverrouiller un vélo avec leur application."
- "Si la batterie est en dessous de 10%, le vélo doit être déclaré 'Indisponible' et une équipe de maintenance doit être
  prévenue."
- "Les techniciens de maintenance, eux, voient le vélo différemment : ils s'intéressent à l'historique des pannes et au
  cycle de charge, pas à qui l'a loué."

---

### Étape 1 : Analyse et Langage Ubiquitaire

L'objectif est d'extraire les concepts clés et de classer les domaines.

<procedure>
<step>Identifiez 3 termes clés du langage ubiquitaire à partir du scénario.</step>
<step>Proposez un découpage en deux Bounded Contexts : "Location" (Rental) et "Maintenance".</step>
<step>Déterminez lequel est le Core Domain et lequel est le Supporting Subdomain.</step>
</procedure>

#### Correction étape 1 {collapsible='true'}

**1. Glossaire :**

- Déverrouiller -> `Unlock`
- Vélo indisponible -> `UnavailableBike`
- Cycle de charge -> `ChargingCycle`

**2. Bounded Contexts :**

- `RentalContext` (Location) : Gère le client, le déverrouillage, le tarif.
- `MaintenanceContext` (Maintenance) : Gère l'état technique, la batterie, les réparations.

**3. Classification :**

- **Core Domain** : `RentalContext`. C'est là que l'entreprise génère son chiffre d'affaires.
- **Supporting Subdomain** : `MaintenanceContext`. Indispensable mais secondaire par rapport à l'acte de location.

---

### Étape 2 : Modélisation et Isolation des données

Vous allez maintenant concevoir les schémas de base de données pour chaque contexte. Rappelez-vous : pas de base de
données partagée !

<procedure>
<step>Écrivez le script SQL pour le contexte "Rental" (PostgreSQL).</step>
<step>Écrivez le script SQL pour le contexte "Maintenance" (PostgreSQL).</step>
</procedure>

#### Correction étape 2 {collapsible='true'}

**SQL - RentalContext (Base de données rental_db) :**

```sql
-- Ici on se moque de la batterie, on veut savoir si le vélo est louable
CREATE TABLE rental_bikes
(
    bike_id         UUID PRIMARY KEY,
    is_locked       BOOLEAN DEFAULT TRUE,
    current_user_id UUID,
    hourly_rate     DECIMAL(10, 2)
);
```

**SQL - MaintenanceContext (Base de données maintenance_db) :**

```sql
-- Ici on se moque du tarif, on veut l'état technique
CREATE TABLE maintenance_bikes
(
    bike_id           UUID PRIMARY KEY,
    battery_level     INTEGER, -- Pourcentage 0-100
    last_service_date DATE,
    needs_repair      BOOLEAN DEFAULT FALSE
);
```

---

### Étape 3 : Logique métier expressive en C#

Nous allons implémenter la règle métier : "Un vélo ne peut pas être déverrouillé si la batterie est trop faible".

<procedure>
<step>Créez une classe `BikeRentalService` dans le contexte Rental.</step>
<step>Utilisez une interface `IMaintenanceGateway` pour simuler l'appel au contexte Maintenance (via une ACL).</step>
<step>Implémentez la méthode `UnlockBike`.</step>
</procedure>

#### Correction étape 3 {collapsible='true'}

```plantuml
@startuml
class BikeRentalService {
    + void UnlockBike(Guid bikeId)
}
interface IMaintenanceGateway {
    + int GetBatteryLevel(Guid bikeId)
}
BikeRentalService -> IMaintenanceGateway : "Consulte (ACL)"
@enduml
```

```c#
public interface IMaintenanceGateway
{
    // Cette interface sert d'Anti-Corruption Layer
    int GetBatteryLevel(Guid bikeId);
}

public class BikeRentalService
{
    private readonly IMaintenanceGateway _maintenanceGateway;

    public BikeRentalService(IMaintenanceGateway maintenanceGateway)
    {
        _maintenanceGateway = maintenanceGateway;
    }

    public void UnlockBike(Guid bikeId)
    {
        // On interroge le contexte maintenance via l'ACL
        int battery = _maintenanceGateway.GetBatteryLevel(bikeId);

        if (battery < 10)
        {
            throw new InvalidOperationException(
                "Impossible de déverrouiller : Batterie trop faible"
            );
        }

        // Logique de déverrouillage...
        Console.WriteLine($"Vélo {bikeId} déverrouillé avec succès.");
    }
}
```

---

### Étape 4 : Déploiement et Simulation

Enfin, vous allez préparer l'infrastructure pour isoler ces deux mondes à l'aide de Docker.

<procedure>
<step>Créez un fichier `docker-compose.yml` définissant les deux services de base de données.</step>
<step>Ajoutez un service pour le `RentalApi`.</step>
</procedure>

#### Correction étape 4 {collapsible='true'}

```yaml
version: '3.8'

services:
  # Base de données pour le contexte Rental
  rental-db:
    image: postgres:15
    environment:
      POSTGRES_DB: rental_db
      POSTGRES_PASSWORD: rental_secret
    ports:
      - "5431:5432"

  # Base de données pour le contexte Maintenance
  maintenance-db:
    image: postgres:15
    environment:
      POSTGRES_DB: maintenance_db
      POSTGRES_PASSWORD: maint_secret
    ports:
      - "5432:5432"

  # Notre API de location (Core Domain)
  rental-api:
    build: .
    environment:
      - ConnectionStrings__DefaultConnection=Host=rental-db;Database=rental_db;Username=postgres;Password=rental_secret
      - MaintenanceApiUrl=http://maintenance-api:80
    depends_on:
      - rental-db
```

---

### Conclusion du TP

En réalisant ce TP, vous avez transformé un besoin complexe en une solution structurée :

1. Vous avez **parlé le langage du métier**.
2. Vous avez **tracé des frontières** pour que la maintenance et la location ne se marchent pas sur les pieds.
3. Vous avez **protégé votre code** avec une ACL.
4. Vous avez **garanti l'autonomie** avec Docker.

C'est ainsi qu'on construit des systèmes qui durent des années plutôt que quelques mois !

## Conclusion et Auto-évaluation

Félicitations ! Vous venez de franchir une étape majeure dans votre parcours de Concepteur Développeur. Le DDD
stratégique n'est pas seulement une technique de programmation, c'est une manière de penser le logiciel comme une
réponse directe aux besoins d'une entreprise. Vous avez appris que la réussite d'un projet dépend autant de la clarté du
langage que de la qualité du code C#.

En maîtrisant le découpage en Bounded Contexts et la modélisation des relations via la Context Map, vous possédez
désormais les outils pour concevoir des architectures qui ne s'effondrent pas sous le poids de leur propre complexité.
Que vous choisissiez un monolithe modulaire ou des microservices, n'oubliez jamais : le domaine métier est votre
boussole.

---

## Auto-évaluation {id="evaluation-module"}

Testez vos connaissances sur les concepts fondamentaux du DDD stratégique abordés dans ce module.

### Questions ouvertes

1. Expliquez l'intérêt principal de l'Anti-Corruption Layer (ACL) lorsqu'on communique avec un service externe.
2. Pourquoi dit-on qu'un "Produit" peut exister dans plusieurs Bounded Contexts avec des attributs différents ?
3. Qu'est-ce que le "Core Domain" et pourquoi est-il crucial de bien l'identifier dès le début d'un projet ?

### Questions à Choix Multiple (QCM)

**1. Quel est l'objectif premier de l'Ubiquitous Language ?**

- A. Permettre aux développeurs de parler uniquement en termes de bases de données.
- B. Créer un langage commun entre experts métier et développeurs pour éviter les erreurs de traduction.
- C. Rendre le code plus rapide à l'exécution en utilisant des noms de variables courts.
- D. Documenter l'API pour les clients externes.

**2. Dans une relation "Customer/Supplier" (Client/Fournisseur), que signifie la lettre "U" sur une Context Map ?**

- A. User : L'utilisateur final du service.
- B. Utility : Un service générique comme l'envoi de mails.
- C. Upstream : Le service en amont qui produit la donnée et dont les changements impactent l'autre.
- D. Under : Un service de bas niveau (infrastructure).

**3. Qu'est-ce que la "Loi de Conway" nous apprend sur l'architecture logicielle ?**

- A. Que le code le plus simple est toujours le meilleur.
- B. Que la structure du logiciel finit par ressembler à la structure de communication de l'organisation.
- C. Que le nombre de microservices doit être égal au nombre de développeurs.
- D. Que la base de données doit être centralisée pour plus de sécurité.

**4. Parmi ces propositions, laquelle définit le mieux un "Generic Subdomain" ?**

- A. Une fonctionnalité révolutionnaire que personne d'autre ne possède.
- B. Un module complexe qui nécessite les meilleurs experts de l'entreprise.
- C. Une fonctionnalité nécessaire mais standard (ex: paiement, login) qui peut souvent être achetée ou sous-traitée.
- D. Le code qui contient toute la logique de calcul des prix.

**5. Quel est le risque principal de créer des "Nano-services" ?**

- A. Réduire la facture de l'hébergement Cloud.
- B. Augmenter la complexité réseau et le couplage temporel entre des services trop petits.
- C. Rendre le code trop facile à tester.
- D. Utiliser trop de RAM sur les postes de développement.

---

## Correction de l'auto-évaluation {collapsible="true"}

#### Réponses aux questions ouvertes

**1. Rôle de l'ACL**
L'Anti-Corruption Layer (ACL) sert de traducteur entre un modèle externe (souvent legacy ou tiers) et votre modèle
interne propre. Son rôle est de protéger votre Bounded Context contre la "pollution" par des concepts ou des termes
techniques qui ne correspondent pas à votre Langage Ubiquitaire. Elle transforme les données entrantes pour qu'elles
respectent vos propres règles métier.

**2. Le Produit dans plusieurs contextes**
Un même objet du monde réel a des significations différentes selon qui le regarde. Pour le "Catalogue", un produit est
une fiche descriptive avec un prix. Pour la "Logistique", c'est un poids et un volume à stocker. En séparant ces
modèles, on évite d'avoir une classe géante (God Object) ingérable, et on permet à chaque service d'évoluer de manière
autonome sans impacter les autres.

**3. Définition du Core Domain**
Le Core Domain est la partie du logiciel qui apporte la valeur ajoutée unique à l'entreprise, son avantage
concurrentiel. C'est ici que se trouve la logique métier la plus complexe et la plus stratégique. L'identifier permet de
concentrer les efforts de développement et les meilleurs talents sur ce qui fait réellement gagner de l'argent ou de la
notoriété à l'organisation.

#### Réponses aux QCM

1. **B** : Créer un langage commun entre experts métier et développeurs.
2. **C** : Upstream (Le service en amont).
3. **B** : La structure du logiciel ressemble à la structure de communication de l'organisation.
4. **C** : Une fonctionnalité nécessaire mais standard qui peut être achetée.
5. **B** : Augmenter la complexité réseau et le couplage temporel.

---

> **Note de fin du module**
> Vous avez maintenant toutes les clés stratégiques pour aborder la conception d'applications d'envergure. La prochaine
> étape sera d'explorer le **DDD Tactique**, qui se concentre sur l'implémentation concrète à l'intérieur d'un service (
> Entities, Value Objects, Aggregates). Continuez à pratiquer l'isolement des contextes et l'écoute active des experts
> métier !