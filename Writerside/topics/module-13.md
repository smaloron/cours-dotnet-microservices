# L'Observabilité dans les architectures distribuées

Avez-vous déjà essayé de réparer une fuite d'eau dans une maison dont tous les tuyaux sont emmurés derrière du béton,
sans aucun plan ? C'est exactement le sentiment d'un développeur face à une application microservices qui tombe en panne
sans système d'observabilité.

Dans un environnement monolithique classique, débugger est une tâche relativement directe : vous consultez un seul
fichier de log, vous attachez éventuellement un débugger à votre processus unique, et vous suivez le fil de l'exécution.
Mais dès que vous basculez vers une architecture distribuée, la complexité explose. Une simple action de l'utilisateur (
comme valider un panier) peut déclencher une cascade d'appels entre cinq ou six services différents, chacun ayant sa
propre base de données et son propre cycle de vie.

Si le service de paiement échoue, est-ce à cause d'une lenteur de la base de données, d'un timeout réseau, ou d'un bug
dans le service de gestion des stocks qui a envoyé une donnée malformée ? Sans visibilité, vous êtes aveugle.

L'intérêt de ce module est de vous donner les yeux et les oreilles nécessaires pour comprendre ce qui se passe à l'
intérieur de vos systèmes complexes. Nous allons étudier comment transformer vos applications d'une "boîte noire"
impénétrable en un système transparent. Pour cela, nous utiliserons le standard de l'industrie : **OpenTelemetry** (
souvent abrégé **OTel**). OTel est un framework d'observabilité open-source qui permet de collecter des données de
manière standardisée, vous évitant ainsi d'être prisonnier d'un outil propriétaire (ce qu'on appelle le *Vendor
Lock-in*).

Nous allons structurer cette approche autour de ce que l'on appelle les "Trois Piliers de l'Observabilité" : les Logs,
les Traces et les Metrics. Pour visualiser ces piliers, imaginez le diagnostic d'un médecin :

1. **Les Metrics (Le Pouls) :** Ils indiquent que quelque chose va mal (ex: la fièvre monte).
2. **Les Traces (La Radiographie) :** Elles montrent exactement où le problème se situe dans la structure (ex: l'os est
   cassé à cet endroit précis).
3. **Les Logs (Le Carnet de Santé) :** Ils fournissent le détail textuel et chronologique de l'événement (ex: le patient
   est tombé à 14h32).

Voici une représentation visuelle de la circulation de l'information dans un système observable :

```plantuml
@startuml
skinparam handwritten false
skinparam monochrome true
skinparam packageStyle rect
skinparam defaultFontName Arial
skinparam shadowing false

node "Utilisateur" as user

package "Système Observé" {
    component "API Gateway" as api
    component "Service Commande" as order
    component "Service Stock" as stock
}

package "Stack d'Observabilité" {
    database "Prometheus\n(Metrics)" as metrics
    database "Jaeger\n(Traces)" as traces
    database "Loki / ELK\n(Logs)" as logs
}

user -> api : Requête HTTP
api -> order : Appel gRPC / HTTP
order -> stock : Vérification stock

api -.> metrics : "Taux d'erreur 2%"
order -.> traces : "Span: CreateOrder (200ms)"
stock -.> logs : "Erreur: ID 123 introuvable"

@enduml
```

<note>
L'observabilité ne se limite pas à savoir si un serveur est "allumé" ou "éteint". C'est la capacité de répondre à des questions que vous n'aviez pas prévues au moment de l'écriture du code.
</note>

### Objectifs du module

Au terme de ce module, vous serez capable de :

- **Implémenter des logs structurés** avec Serilog en C# pour permettre une analyse automatisée des données plutôt
  qu'une simple lecture humaine.
- **Configurer le traçage distribué** avec OpenTelemetry pour visualiser le cheminement complet d'une requête à travers
  plusieurs microservices.
- **Exposer des métriques de performance et de santé** (CPU, mémoire, taux d'erreur, latence) pour anticiper les pannes.
- **Déployer une stack d'observabilité complète** à l'aide de Docker, incluant des outils comme Jaeger pour les traces
  et Prometheus pour les métriques.
- **Distinguer et corréler les trois types de signaux** pour réduire radicalement le temps de diagnostic des erreurs en
  production.
- **Utiliser les standards OpenTelemetry** pour garantir que votre code reste indépendant des solutions de stockage (
  Grafana, Azure Monitor, Datadog, etc.).

## 1. Logs Structurés (Le "Quoi")

Cette partie est consacrée à la base de toute visibilité technique : le journal d'événements (log). Dans un système
distribué, la question n'est plus seulement de savoir "si" une erreur est survenue, mais de pouvoir filtrer et trier des
millions de messages pour trouver l'aiguille dans une botte de foin.

Imaginez une bibliothèque municipale immense où les retours de livres sont simplement notés sur des feuilles volantes
jetées en vrac dans une boîte. Si vous cherchez qui a rendu "Le Petit Prince" mardi dernier, vous devrez lire chaque
feuille une par une. C'est le problème des logs textuels classiques. Les logs structurés, eux, reviennent à remplir une
fiche de base de données pour chaque retour : vous pouvez alors demander au bibliothécaire (le système de logs) de vous
sortir instantanément tous les retours du mardi pour un titre précis.

### 1.1 Les limites des logs textuels {id="notion-1.1"}

Imaginez que vous gérez un restaurant. Chaque serveur note les commandes sur un calepin. Si un serveur écrit "Le client
a pris un café", un autre "1 Café pour la table 4", et un troisième "Café : 1", il devient impossible pour le gérant de
calculer rapidement combien de cafés ont été vendus dans la journée sans tout relire et interpréter manuellement.

En informatique, nous avons longtemps utilisé la méthode
`Console.WriteLine("L'utilisateur " + userId + " a acheté le produit " + productId);`. C'est ce qu'on appelle un log
textuel ou non structuré.

Pourquoi est-ce un problème ?

1. **Le coût du parsing** : Pour extraire l'ID utilisateur, une machine doit utiliser des expressions régulières (Regex)
   complexes et gourmandes en CPU.
2. **L'instabilité** : Si un développeur change un mot dans la phrase ("Le client" devient "L'abonné"), tous les scripts
   d'analyse cassent.
3. **Le manque de contexte** : On oublie souvent d'ajouter l'heure précise, le nom du serveur ou la version du logiciel.

```plantuml
@startuml
skinparam handwritten false
skinparam monochrome true
skinparam packageStyle rect
skinparam defaultFontName Arial
skinparam shadowing false

package "Log Textuel (Plat)" {
    [ "2023-10-01 10:00: Order 456 created by user 123" ] as raw
}

package "Analyseur" {
    [ Regex Parser ] as parser
}

raw -> parser : Lecture difficile
parser -> [ Erreur ! ] : Si le format change
@enduml
```

#### Exemple de différence

- **Non structuré** : `Log.Info("User 123 logged in from 192.168.1.1");`
- **Structuré** : `Log.Info("User {UserId} logged in from {IpAddress}", 123, "192.168.1.1");`

Dans la version structurée, le système stocke séparément le message original et les données (123 et l'IP).

#### Exercice rapide 1.1

Identifiez le problème majeur de cette ligne de log pour une analyse automatisée :
`Log.Error("Erreur fatale sur le serveur : " + ex.Message + " à " + DateTime.Now);`

**Correction exercice 1.1** {collapsible='true'}
Le problème est la concaténation de chaînes. L'ID de l'erreur (le message de l'exception) est mélangé au texte fixe. Une
machine ne pourra pas facilement regrouper toutes les erreurs du même type car le message change à chaque fois. De plus,
`DateTime.Now` est inutilement ajouté manuellement alors que les systèmes de logs le font automatiquement de manière
standardisée.

---

### 1.2 Serilog et le concept de Message Template {id="notion-1.2"}

Imaginez que vous utilisiez un tampon encreur pour marquer des documents. Le tampon a une partie fixe ("Reçu le :") et
une partie où vous insérez la date. Le format reste toujours identique, seule la donnée change.

**Serilog** est la bibliothèque de référence en .NET pour implémenter ce concept. Elle utilise des **Message Templates
**. Contrairement à l'interpolation de chaînes en C# (`$""`), le Message Template ne fusionne pas les données
immédiatement. Il garde les propriétés nommées intactes.

<deflist>
<def title="Sinks">
Destinations des logs (Console, Fichier, Base de données, Elasticsearch).
</def>
<def title="Message Template">
Une chaîne de caractères avec des jetons entre accolades, ex: <code>"Achat de {Quantity} articles"</code>.
</def>
<def title="Property">
La valeur associée à un jeton, qui sera stockée dans un champ séparé en JSON.
</def>
</deflist>

#### Configuration de base de Serilog

<procedure>
<step>Installer les packages NuGet : <code>Serilog</code>, <code>Serilog.Sinks.Console</code>.</step>
<step>Configurer le logger au démarrage de l'application.</step>
</procedure>

```c#
using Serilog;

class Program
{
    static void Main()
    {
        // Configuration initiale
        Log.Logger = new LoggerConfiguration()
            .WriteTo.Console() // Destination
            .CreateLogger();

        string productName = "Ordinateur";
        decimal price = 1200.50m;

        // Utilisation du Message Template
        // On ne met pas de '$' devant la chaîne !
        Log.Information("Produit {ProductName} vendu pour {Price} euros", 
            productName, price);

        Log.CloseAndFlush();
    }
}
```

#### Pourquoi c'est puissant ?

Si vous envoyez ce log vers une sortie JSON, le résultat ressemblera à ceci :

```json
{
  "Timestamp": "2023-10-27T14:00:00",
  "Level": "Information",
  "MessageTemplate": "Produit {ProductName} vendu pour {Price} euros",
  "Properties": {
    "ProductName": "Ordinateur",
    "Price": 1200.50
  }
}
```

#### Exercice rapide 1.2

Écrivez le code Serilog pour enregistrer une erreur lors d'un paiement, en capturant l'ID du client (`customerId`) et le
montant (`amount`).

**Correction exercice 1.2** {collapsible='true'}

```c#
int customerId = 789;
double amount = 45.99;

Log.Error("Échec du paiement pour le client {CustomerId} (Montant: {Amount})", 
    customerId, amount);
```

---

### 1.3 Enrichissement des logs {id="notion-1.3"}

Imaginez que chaque fois que vous envoyez une lettre, la poste ajoute automatiquement un tampon avec votre code postal
et le numéro de votre bureau de poste, sans que vous ayez à l'écrire vous-même. C'est l'**enrichissement**.

L'enrichissement permet d'ajouter automatiquement du contexte à **tous** les logs produits par un service, sans répéter
l'information dans chaque ligne de code.

#### Les enrichisseurs communs

- **EnvironmentName** : Développement, Staging, Production.
- **MachineName** : Le nom du serveur ou de l'instance Docker.
- **ThreadId** : Utile pour débugger des problèmes de concurrence.
- **Version** : La version actuelle de votre application.

```c#
Log.Logger = new LoggerConfiguration()
    .Enrich.WithProperty("Application", "OrderService")
    .Enrich.WithProperty("Environment", "Production")
    .WriteTo.Console()
    .CreateLogger();
```

#### Le LogContext (Enrichissement dynamique)

Parfois, vous voulez enrichir les logs uniquement durant une opération précise (par exemple, tout ce qui se passe
pendant le traitement d'une commande spécifique).

```c#
using (Serilog.Context.LogContext.PushProperty("OrderId", currentOrderId))
{
    // Tous les logs à l'intérieur de ce bloc possèderont 
    // la propriété OrderId automatiquement.
    Log.Information("Vérification des stocks");
    _stockService.Check();
    Log.Information("Validation finale");
}
```

#### Exercice rapide 1.3

Comment feriez-vous pour que chaque log de votre application contienne par défaut le nom du microservice "BillingAPI" ?

**Correction exercice 1.3** {collapsible='true'}
Il faut utiliser l'enrichisseur de propriété fixe lors de la configuration du logger :
`.Enrich.WithProperty("MicroserviceName", "BillingAPI")`

---

### 1.4 Centralisation et format JSON {id="notion-1.4"}

Imaginez que vous avez dix journaux intimes différents éparpillés dans dix maisons. Pour savoir ce que vous avez fait
l'été dernier, vous devriez voyager de maison en maison. La centralisation consiste à copier chaque page de ces journaux
dans un grand registre centralisé.

En microservices, les logs ne doivent pas rester sur le disque dur du conteneur (qui est éphémère). Ils doivent être
envoyés vers un collecteur. Le format **JSON** est le langage universel pour cet échange.

<tabs>
<tab title="Pourquoi le JSON ?">
Le JSON permet de conserver la structure des données. Un outil comme <b>Grafana Loki</b> ou <b>Elasticsearch</b> peut indexer ces champs JSON pour vous permettre de faire des recherches comme : <i>"Montre-moi toutes les erreurs où Price > 1000"</i>.
</tab>
<tab title="Configuration JSON">
Avec Serilog, on utilise souvent un formateur spécifique pour la console ou les fichiers.
<code-block>
.WriteTo.Console(new CompactJsonFormatter())
</code-block>
</tab>
</tabs>

#### Flux de données typique

1. **Application** : Produit un log structuré (Serilog).
2. **Sortie** : Le log est écrit sur la sortie standard (stdout) du conteneur Docker en JSON.
3. **Agent (ex: Promtail)** : Lit la sortie Docker et l'envoie au serveur central.
4. **Stockage (ex: Loki)** : Indexe les logs.
5. **Visualisation (ex: Grafana)** : L'utilisateur fait des requêtes.

```plantuml
@startuml
skinparam handwritten false
skinparam monochrome true
skinparam defaultFontName Arial
skinparam shadowing false

node "Conteneur Docker" {
    [Application C#] -> [Serilog (JSON)]
}

database "Loki (Stockage)" as storage

[Serilog (JSON)] -> [Agent de collecte] : Flux stdout
[Agent de collecte] -> storage : Push
storage -> [Grafana (Interface)] : Requête
@enduml
```

#### Exercice rapide 1.4

Vrai ou Faux : "Le format JSON est plus lourd que le texte pur, donc il ne faut l'utiliser qu'en cas de problème."

**Correction exercice 1.4** {collapsible='true'}
Faux. Bien que légèrement plus verbeux, le JSON est essentiel en production pour permettre le requêtage automatisé. Le
coût de stockage supplémentaire est largement compensé par le temps gagné lors du diagnostic d'un incident.

---

### Exercice de synthèse de la Partie 1

**Sujet : Le Système de Surveillance de Banque**

Vous devez mettre en place le système de logs pour une application bancaire. Lorsqu'un transfert d'argent échoue, vous
devez être capable de retrouver l'incident en filtrant par `TransactionId` ou par `SourceAccount`.

1. Configurez un logger Serilog qui écrit en Console.
2. Ajoutez un enrichisseur pour indiquer que nous sommes dans l'environnement "Development".
3. Simulez un transfert d'argent avec les variables : `transactionId = "TX-99001"`, `sourceAccount = "FR761234"`,
   `amount = 5000`.
4. Enregistrez un log de niveau "Warning" indiquant que le transfert est suspect car le montant dépasse le plafond, en
   utilisant des Message Templates.
5. Utilisez un `LogContext` pour que tous les messages suivants soient liés à cet ID de transaction.

**Correction exercice de synthèse** {collapsible='true'}

```c#
using Serilog;
using Serilog.Context;

// 1 & 2. Configuration
Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Debug()
    .Enrich.WithProperty("Environment", "Development")
    .WriteTo.Console()
    .CreateLogger();

// 3. Variables
string transactionId = "TX-99001";
string sourceAccount = "FR761234";
decimal amount = 5000m;

// 4. Log structuré avec Message Template
Log.Warning("Transfert suspect détecté. Compte: {SourceAccount}, Montant: {Amount}", 
    sourceAccount, amount);

// 5. Utilisation du contexte pour l'ID de transaction
using (LogContext.PushProperty("TransactionId", transactionId))
{
    Log.Information("Début de l'analyse de fraude");
    // Ce log aura TransactionId ET Environment dans ses propriétés JSON
    Log.Information("Analyse terminée : Plafond dépassé");
}

Log.CloseAndFlush();
```

---

### Conclusion de la Partie 1

Dans cette partie, nous avons appris que le log n'est pas qu'une simple ligne de texte pour humain, mais une donnée
structurée destinée à être traitée par des machines. Grâce à **Serilog** et aux **Message Templates**, nous séparons la
forme (le message) du fond (les données). L'enrichissement nous permet d'ajouter du contexte global sans effort, et le
format JSON prépare nos logs à être envoyés vers des systèmes de centralisation modernes.

C'est la première étape indispensable : sans logs structurés, vous savez qu'il y a un problème, mais vous ne pouvez pas
l'analyser efficacement à l'échelle d'un parc de microservices. Dans la partie suivante, nous verrons comment lier ces
logs entre différents services grâce aux **Traces**.

## 2. Traces Distribuées (Le "Où")

Si les logs nous disent ce qui s'est passé, les traces nous montrent où cela s'est passé et combien de temps chaque
étape a duré à travers tout votre écosystème de microservices.

Imaginez que vous commandez un colis en ligne. Pour vous, c'est une seule "transaction". Mais en coulisses, votre
commande passe par l'entrepôt, le centre de tri, le transporteur, et enfin le livreur. Si votre colis a du retard, vous
ne voulez pas juste savoir qu'il est "en route" ; vous voulez savoir à quelle étape précise il est bloqué. Le traçage
distribué, c'est le numéro de suivi de votre colis qui reste le même du début à la fin, quel que soit l'intervenant.

### 2.1 Concept de Trace et de Span {id="notion-2.1"}

Imaginez l'organisation d'un mariage. L'événement complet est la "Trace". Dans ce mariage, il y a plusieurs activités :
la cérémonie, le cocktail, le dîner. Chaque activité est une "Span". Le dîner peut lui-même être divisé en "
Sous-Spans" : entrée, plat, dessert. Si le dessert est servi en retard, cela impacte la durée totale de la Trace (le
mariage).

Dans un système informatique :

- **Trace** : Représente le chemin complet d'une requête, du clic de l'utilisateur jusqu'à la réponse finale. Elle
  possède un **TraceId** unique.
- **Span** : Représente une unité de travail spécifique (un appel à une base de données, un calcul, un appel vers une
  autre API). Elle possède un **SpanId** et le **TraceId** de sa trace parente.

```plantuml
@startuml
skinparam handwritten false
skinparam monochrome true
skinparam defaultFontName Arial
skinparam shadowing false

package "Trace ID: abc-123" {
    rectangle "Span: Requête API (Service Commande)" as s1
    rectangle "  Span: Validation Stock (Service Stock)" as s2
    rectangle "  Span: Appel DB (Postgres)" as s3
    rectangle "  Span: Paiement (Service Stripe)" as s4

    s1 -down-> s2
    s2 -down-> s3
    s1 -down-> s4
}
@enduml
```

<note>
Une Span a toujours une heure de début et une heure de fin. C'est ce qui permet de calculer la latence (le temps de réponse).
</note>

#### Exercice rapide 2.1

Si un Service A appelle un Service B, et que le Service B appelle une base de données, combien de Spans au minimum
composent cette Trace ?

**Correction exercice 2.1** {collapsible='true'}
Il y a au minimum 3 Spans :

1. La Span du Service A (le point d'entrée).
2. La Span du Service B (le traitement interne du service B).
3. La Span de l'appel à la base de données (l'opération de sortie du service B).

---

### 2.2 OpenTelemetry (OTel) et la propagation de contexte {id="notion-2.2"}

Comment le Service B sait-il qu'il doit utiliser le même `TraceId` que le Service A ? Imaginez deux espions qui doivent
s'échanger une mallette. Pour être sûrs qu'ils travaillent sur la même mission, ils utilisent un code secret écrit sur
un post-it collé sur la mallette.

En HTTP, ce "post-it" est un header standard appelé `traceparent` (norme W3C). **OpenTelemetry** est l'outil qui va
automatiquement lire et écrire ce header pour vous.

<deflist>
<def title="Instrumentation">
L'action d'ajouter du code pour collecter des données de télémétrie. Elle peut être automatique (via des bibliothèques) ou manuelle.
</def>
<def title="Propagation">
Le mécanisme qui transfère les identifiants de trace entre les services (généralement via les headers HTTP).
</def>
</deflist>

#### Exemple de configuration .NET avec OpenTelemetry

```c#
using OpenTelemetry.Trace;
using OpenTelemetry.Resources;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .SetResourceBuilder(ResourceBuilder.CreateDefault()
            .AddService("Service-Commande"))
        // Instrumentation automatique des requêtes entrantes
        .AddAspNetCoreInstrumentation()
        // Instrumentation automatique des appels HttpClient sortants
        .AddHttpClientInstrumentation()
        // Envoi des données vers un collecteur (ex: Jaeger)
        .AddOtlpExporter(opt => {
            opt.Endpoint = new Uri("http://jaeger:4317");
        })
    );
```

#### Exercice rapide 2.2

Quel header HTTP est principalement utilisé pour propager l'ID de trace selon le standard W3C ?

**Correction exercice 2.2** {collapsible='true'}
C'est le header `traceparent`. Il contient une version, le TraceID, le ParentSpanID et des drapeaux de traçage.

---

### 2.3 Visualisation avec Jaeger {id="notion-2.3"}

Imaginez que vous travaillez dans une tour de contrôle aérienne. Vous voyez les avions sur un écran, mais vous avez
aussi un graphique qui montre l'heure prévue et l'heure réelle de chaque décollage et atterrissage. Si un retard se
produit, vous voyez tout de suite quel avion bloque la piste.

**Jaeger** est l'outil de visualisation pour vos traces. Il présente les données sous forme de **Diagramme de Gantt**.

<procedure>
<step>L'application envoie les Spans terminées à Jaeger via le protocole OTLP.</step>
<step>Jaeger stocke ces Spans et les regroupe par TraceID.</step>
<step>Le développeur ouvre l'interface de Jaeger pour analyser une transaction.</step>
</procedure>

#### Ce que Jaeger nous apprend :

1. **La latence totale** : Combien de temps l'utilisateur a attendu.
2. **Le goulot d'étranglement** : Quelle Span a pris 80% du temps total ?
3. **Le chemin critique** : Quelles opérations s'exécutent en série (l'une après l'autre) et lesquelles s'exécutent en
   parallèle ?

```plantuml
@startuml
scale 100 as 100 pixels

concise "Service-A: /order" as A
concise "Service-B: /payment" as B
concise "Service-C: /stock" as C

@0
A is Processing #lightgrey
B is Idle

@10
B is Processing #grey

@300
B is Idle

@310
C is Processing #grey

@480
C is Idle

@500
A is Idle

legend top
  Visualisation type Jaeger (ms)
end legend

@enduml
```

#### Exercice rapide 2.3

Dans le diagramme ci-dessus, les services s'exécutent-ils en parallèle ou en série ?

**Correction exercice 2.3** {collapsible='true'}
Ils s'exécutent en série. On voit que la Span du `Service-C` ne commence qu'après la fin de la Span du `Service-B`. Si
on voulait optimiser, on pourrait essayer de les lancer en parallèle.

---

### 2.4 Tracing et Messagerie Asynchrone {id="notion-2.4"}

Imaginez que vous envoyez un courrier postal. Une fois la lettre postée, vous ne savez pas quand elle sera lue.
Cependant, la lettre contient toujours votre signature et la date d'envoi.

Dans un système distribué, les services communiquent souvent via un bus de messages (comme **RabbitMQ**). Le traçage
doit continuer même si la communication n'est pas directe (HTTP), mais asynchrone.

1. **Service A** (Producteur) : Crée un message et injecte le `TraceId` dans les propriétés (headers) du message
   RabbitMQ.
2. **Service B** (Consommateur) : Reçoit le message, extrait le `TraceId` des headers, et démarre une nouvelle Span liée
   à ce TraceId.

<tip>
Si vous utilisez la bibliothèque <b>MassTransit</b> en .NET, cette propagation est gérée de manière totalement transparente pour vous.
</tip>

#### Exercice rapide 2.4

Pourquoi est-il plus difficile de tracer une communication par message (RabbitMQ) qu'une communication par API (HTTP) ?

**Correction exercice 2.4** {collapsible='true'}
Car dans une API, la connexion est directe et immédiate. Avec un message, il peut s'écouler plusieurs minutes entre l'
envoi et la réception. L'outil de traçage doit être capable de "recoller" les morceaux malgré ce décalage temporel
important.

---

### Exercice de synthèse de la Partie 2

**Sujet : Diagnostic d'une lenteur de paiement**

Votre application de e-commerce est lente. Vous suspectez l'appel au service de paiement externe.

1. Un utilisateur appelle `POST /api/order`. (TraceID: `T1`)
2. Le `OrderService` démarre une Span `ProcessOrder`.
3. Le `OrderService` appelle le `StockService` (latence 50ms).
4. Le `OrderService` appelle le `PaymentService` (latence 2500ms).
5. Le `PaymentService` appelle la base de données SQL (latence 10ms).

**Questions :**

- Dessinez (ou décrivez) la structure des Spans.
- Identifiez le service responsable de la lenteur.
- Quelle Span est la "parente" de l'appel SQL ?

**Correction exercice de synthèse** {collapsible='true'}

**Structure des Spans :**

- Span Racine : `ProcessOrder` (2550ms+)
    - Span Enfant 1 : `StockCheck` (50ms)
    - Span Enfant 2 : `PaymentProcess` (2500ms)
        - Span Petit-Enfant : `SQL Query` (10ms)

**Analyse :**
Le service responsable de la lenteur est le **PaymentService** (2,5 secondes). On remarque cependant que l'appel SQL à
l'intérieur de ce service est très rapide (10ms). Le problème vient donc probablement du code logique du PaymentService
ou d'un appel externe vers une banque.

**Parent :**
La Span parente de l'appel SQL est la Span du `PaymentService`.

---

### Conclusion de la Partie 2

Le traçage distribué est la "carte d'identité" d'une requête dans un système complexe. Grâce à **OpenTelemetry** et au
header `traceparent`, nous pouvons suivre le fil d'Ariane à travers les services, les bases de données et les files
d'attente. En visualisant ces données dans **Jaeger**, nous passons du devinement ("je pense que c'est lent à cause de
la DB") à la certitude scientifique ("je vois que la DB répond en 10ms, mais que l'API de paiement met 2 secondes").

Maintenant que nous savons **ce qui** se passe (Logs) et **où** cela se passe (Traces), il nous reste à comprendre *
*comment** se porte le système globalement : c'est le rôle des **Metrics** que nous verrons dans la prochaine partie.

## 3. Metrics (Le "Comment")

Alors que les logs et les traces se concentrent sur des événements individuels, les métriques (Metrics) s'intéressent à
l'état de santé global de votre système.

Imaginez que vous pilotez un avion. Les logs seraient le journal de bord où vous notez chaque incident ("14h02 :
Turbulence détectée"). Les traces seraient le plan de vol détaillé. Mais pour piloter en toute sécurité, vous avez
surtout besoin d'un tableau de bord avec des aiguilles : l'altitude, la vitesse, le niveau de carburant. Ces aiguilles
ne vous racontent pas une histoire, elles vous donnent une valeur chiffrée à un instant T pour vous assurer que l'avion
ne va pas s'écraser. Les métriques sont les instruments de navigation de votre logiciel.

### 3.1 Les types de métriques {id="notion-3.1"}

Dans une voiture, vous avez différents types d'indicateurs : le compteur kilométrique qui ne fait qu'augmenter, la jauge
d'essence qui monte et descend, et le compteur de vitesse qui varie constamment. En informatique, nous classons les
métriques de la même manière.

En .NET, nous utilisons l'espace de noms `System.Diagnostics.Metrics` pour définir ces instruments.

<deflist>
<def title="Counter (Compteur)">
Une valeur qui ne peut que progresser ou être réinitialisée à zéro (ex: nombre total de requêtes, nombre de ventes).
</def>
<def title="Gauge (Jauge)">
Une valeur qui peut augmenter ou diminuer (ex: utilisation de la RAM, nombre d'utilisateurs connectés).
</def>
<def title="Histogram (Histogramme)">
Mesure la distribution des valeurs (ex: le temps de réponse). Il permet de savoir non seulement la moyenne, mais aussi combien de requêtes ont pris plus de 2 secondes.
</def>
</deflist>

#### Exemple de code en C#

```c#
using System.Diagnostics.Metrics;

// Création du compteur (l'instrument de mesure)
var myMeter = new Meter("Bank.OrderService", "1.0.0");

// 1. Un compteur pour les ventes
Counter<int> ordersCounter = myMeter.CreateCounter<int>(
    "orders_total", 
    description: "Nombre total de commandes passées"
);

// 2. Une jauge pour les sessions actives
ObservableGauge<int> activeUsers = myMeter.CreateObservableGauge(
    "active_users",
    () => GetLoggedInUsersCount(),
    description: "Utilisateurs actuellement en ligne"
);

// Utilisation
ordersCounter.Add(1, new TagList { { "product_type", "book" } });
```

#### Exercice rapide 3.1

Quel type de métrique utiliseriez-vous pour suivre le nombre d'articles actuellement présents dans un panier d'achat ?

**Correction exercice 3.1** {collapsible='true'}
Il faut utiliser une **Gauge**, car le nombre d'articles peut augmenter (ajout) ou diminuer (suppression). Un Counter ne
conviendrait pas car il ne peut pas redescendre.

---

### 3.2 Métriques techniques vs Métriques métier {id="notion-3.2"}

Imaginez un médecin qui examine un patient. Il vérifie les constantes vitales (pouls, tension) : ce sont les **métriques
techniques**. Mais il demande aussi au patient s'il arrive à marcher ou à travailler : ce sont les **métriques métier**.
Un serveur peut avoir un CPU parfait (technique) mais ne plus valider aucune commande (métier).

#### Les "Golden Signals" (Signaux d'Or)

Pour les métriques techniques, on se concentre généralement sur quatre piliers :

1. **Latence** : Temps nécessaire pour traiter une requête.
2. **Trafic** : Demande globale placée sur le système (requêtes/seconde).
3. **Erreurs** : Le taux de requêtes qui échouent.
4. **Saturation** : À quel point votre service est "plein" (ex: mémoire pleine).

#### Les métriques métier (Business Metrics)

Elles sont spécifiques à votre application :

- Chiffre d'affaires par minute.
- Nombre de comptes créés.
- Taux d'abandon de panier.

<note>
Corréler les deux est crucial. Si le taux d'abandon de panier (métier) augmente en même temps que la latence de la base de données (technique), vous avez trouvé la cause racine de votre perte d'argent.
</note>

#### Exercice rapide 3.2

Classez ces métriques : `CPU Usage`, `Revenue`, `Error Rate 500`, `Tickets Sold`.

**Correction exercice 3.2** {collapsible='true'}

- Techniques : `CPU Usage`, `Error Rate 500`.
- Métier : `Revenue`, `Tickets Sold`.

---

### 3.3 Stack Prometheus & Grafana {id="notion-3.3"}

Imaginez une station météo. Les capteurs (votre code) mesurent la température. Une unité centrale (Prometheus) vient
lire ces capteurs toutes les minutes et enregistre les données. Enfin, un écran dans votre salon (Grafana) affiche une
belle courbe de température pour la semaine.

#### Prometheus : Le modèle "Pull"

Contrairement aux logs qui sont envoyés par l'application, Prometheus fonctionne par **extraction** (scraping). Il
appelle périodiquement un point de terminaison de votre application (souvent `/metrics`) pour lire les valeurs
actuelles.

```plantuml
@startuml
skinparam handwritten false
skinparam monochrome true
skinparam defaultFontName Arial
skinparam shadowing false

node "Application .NET" as app {
    [Metrics Endpoint] as end
}

node "Serveur Prometheus" as prom {
    [Scraper] as scrape
    database "TSDB (Base de données\ntemporelle)" as tsdb
}

node "Visualisation" as visual {
    [Grafana Dashboard] as graf
}

scrape -right-> end : 1. Scrape (HTTP GET)
end -.left.> scrape : 2. Valeurs actuelles
scrape -> tsdb : 3. Stockage
graf -> tsdb : 4. Requête PromQL
@enduml
```

#### Grafana : La visualisation

Grafana ne stocke aucune donnée. Il se connecte à Prometheus et permet de créer des graphiques complexes. C'est ici que
vous créerez vos "Dashboards" (tableaux de bord) de surveillance.

#### Pourquoi utiliser Prometheus ?

- **Performance** : L'extraction est très légère pour l'application.
- **Fiabilité** : Si l'application tombe, Prometheus le sait immédiatement car il n'arrive plus à la contacter.

#### Exercice rapide 3.3

Dans le modèle Prometheus, est-ce l'application qui envoie ses données au serveur, ou le serveur qui vient les
chercher ?

**Correction exercice 3.3** {collapsible='true'}
C'est le serveur qui vient les chercher (modèle **Pull**). Cela permet d'éviter de submerger le serveur de surveillance
si l'application produit trop de données.

---

### Exercice de synthèse de la Partie 3

**Sujet : Tableau de bord d'un système de billetterie**

Vous gérez une plateforme de vente de billets de concert. Vous devez définir les instruments de mesure pour surveiller
un pic de charge lors de l'ouverture d'une billetterie pour une star internationale.

1. Proposez une métrique pour suivre le nombre de billets vendus. Quel est son type ?
2. Proposez une métrique pour suivre le temps d'attente des utilisateurs avant d'accéder au paiement. Quel est son
   type ?
3. Proposez une métrique pour surveiller si vos serveurs saturent en mémoire. Quel est son type ?
4. Expliquez comment vous pourriez détecter que le système est lent grâce à ces trois métriques.

**Correction exercice de synthèse** {collapsible='true'}

1. **Billets vendus** : Un **Counter** nommé `tickets_sold_total`. On veut voir la progression totale.
2. **Temps d'attente** : Un **Histogram** nommé `checkout_latency_seconds`. On veut connaître la répartition (combien
   attendent < 1s, combien > 10s).
3. **Mémoire serveur** : Une **Gauge** nommée `process_memory_usage_bytes`. La mémoire monte et descend selon
   l'activité.
4. **Analyse de corrélation** :
    - Si la `Gauge` (mémoire) est très haute,
    - Et que l' `Histogram` (latence) montre que 90% des utilisateurs attendent plus de 30 secondes,
    - Mais que le `Counter` (billets vendus) n'augmente plus...
    - **Conclusion** : Le serveur est saturé et ne parvient plus à traiter les transactions. Il faut redémarrer ou
      ajouter des serveurs.

---

### Conclusion de la Partie 3

Les métriques nous offrent une vue d'ensemble indispensable. Elles transforment des milliers d'événements complexes en
indicateurs simples et visuels. En combinant les **Counters**, les **Gauges** et les **Histograms**, nous pouvons
surveiller aussi bien la santé technique de nos serveurs que la réussite de nos objectifs commerciaux.

Grâce au couple **Prometheus et Grafana**, nous disposons d'une tour de contrôle puissante capable de nous alerter dès
qu'une anomalie statistique apparaît, avant même que les logs ne nous inondent de messages d'erreurs. Dans la partie
suivante, nous allons voir comment mettre tout cela en musique avec **OpenTelemetry** pour unifier ces trois piliers.

## 4. Instrumentation Pratique avec OpenTelemetry

Dans les parties précédentes, nous avons vu les concepts isolés des logs, des traces et des métriques. Cependant,
installer un outil différent pour chaque pilier reviendrait à avoir trois télécommandes différentes pour piloter une
seule télévision. C'est ici qu'intervient **OpenTelemetry** (OTel).

Imaginez que vous êtes un architecte construisant une ville intelligente. Au lieu de demander à chaque habitant
d'installer ses propres capteurs de pollution, de bruit et de trafic, vous installez un boîtier universel sur chaque
lampadaire. Ce boîtier collecte toutes les données et les envoie à un centre de traitement unique. OpenTelemetry est ce
boîtier universel pour vos applications : il unifie la collecte des trois piliers sous un seul standard.

### 4.1 Configuration du SDK OpenTelemetry {id="notion-4.1"}

Imaginez que vous configurez un smartphone pour un enfant. Vous devez définir "qui" est l'utilisateur (le nom du
service), "quelles" applications sont autorisées à collecter des données (les sources), et "où" ces données sont
envoyées (le compte cloud).

Le SDK (Software Development Kit) d'OpenTelemetry en .NET se configure au démarrage de l'application. On définit une *
*Resource** qui représente l'identité du service.

<deflist>
<def title="Resource">
Objet décrivant l'entité qui produit la télémétrie (ex: nom du service, version, instance ID).
</def>
<def title="Instrumentation">
Bibliothèques qui "écoutent" automatiquement les frameworks (ASP.NET Core, Entity Framework, HttpClient).
</def>
<def title="Provider">
L'objet central qui gère le cycle de vie de la collecte (TracerProvider pour les traces, MeterProvider pour les métriques).
</def>
</deflist>

#### Exemple de configuration globale dans Program.cs

```c#
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;
using OpenTelemetry.Metrics;

var builder = WebApplication.CreateBuilder(args);

// Définition de l'identité du service
var resourceBuilder = ResourceBuilder.CreateDefault()
    .AddService("Order-Processing-API", serviceVersion: "1.0.0");

builder.Services.AddOpenTelemetry()
    .WithTracing(tracerBuilder => tracerBuilder
        .SetResourceBuilder(resourceBuilder)
        .AddAspNetCoreInstrumentation() // Traces auto pour les requêtes HTTP
        .AddOtlpExporter()) // Envoi en format standard OTLP
    .WithMetrics(meterBuilder => meterBuilder
        .SetResourceBuilder(resourceBuilder)
        .AddAspNetCoreInstrumentation() // Métriques auto (nb requêtes, etc.)
        .AddOtlpExporter());
```

#### Exercice rapide 4.1

Pourquoi est-il important de définir une version de service dans le `ResourceBuilder` ?

**Correction exercice 4.1** {collapsible='true'}
Cela permet, lors de l'analyse dans Grafana ou Jaeger, de comparer les performances entre deux déploiements. On peut
ainsi voir si la version "1.1.0" a introduit une latence que la "1.0.0" n'avait pas.

---

### 4.2 Les Exporters et le protocole OTLP {id="notion-4.2"}

Imaginez que vous parlez plusieurs langues : français, anglais et espagnol. Si vous devez envoyer un rapport à dix pays
différents, vous allez passer votre temps à traduire. Le protocole **OTLP** (OpenTelemetry Protocol) est comme
l'Espéranto : c'est la langue unique qu'OpenTelemetry utilise pour envoyer des données vers n'importe quel outil
compatible.

Un **Exporter** est le composant chargé d'expédier les données hors de l'application.

<procedure>
<step>L'application collecte une Span ou une Métrique.</step>
<step>L'Exporter transforme cette donnée au format OTLP.</step>
<step>La donnée est envoyée via HTTP ou gRPC vers un <b>Collector</b> ou directement vers un outil (Jaeger, Prometheus).</step>
</procedure>

```plantuml
@startuml
skinparam handwritten false
skinparam monochrome true
skinparam defaultFontName Arial

package "Application .NET" {
    [Code Métier] -> [OTel SDK]
    [OTel SDK] -> [OTLP Exporter]
}

node "Infrastructure" {
    [OTLP Exporter] --down--> [OTel Collector] : Port 4317 (gRPC)
    [OTel Collector] --down--> [Jaeger]
    [OTel Collector] --down--> [Prometheus]
}
@enduml
```

<tip>
Utiliser un <b>OTel Collector</b> (un agent séparé) est une bonne pratique. Votre application lui envoie tout en bloc, et c'est lui qui gère la distribution vers les différents outils de stockage.
</tip>

#### Exercice rapide 4.2

Quel est l'avantage d'utiliser l'exportateur OTLP plutôt qu'un exportateur spécifique à Jaeger ?

**Correction exercice 4.2** {collapsible='true'}
L'exportateur OTLP est standard. Si vous décidez de changer Jaeger pour un autre outil (comme Honeycomb ou Azure
Monitor), vous n'avez pas besoin de modifier le code de votre application, juste la configuration de destination.

---

### 4.3 Corrélation : Lier Logs, Traces et Metrics {id="notion-4.3"}

Imaginez une enquête policière. Le détective a des empreintes digitales (Logs), une vidéo de surveillance (Trace) et les
statistiques de criminalité du quartier (Metrics). L'enquête progresse vraiment quand le détective réalise que l'
empreinte appartient à la personne sur la vidéo. C'est la **corrélation**.

OpenTelemetry permet d'injecter automatiquement le `TraceId` actuel dans vos logs Serilog. Ainsi, quand vous voyez une
erreur dans vos logs, vous avez un lien direct vers la trace complète.

#### Comment activer la corrélation avec Serilog ?

Il suffit d'ajouter une ligne à la configuration de Serilog pour qu'il lise le contexte d'OpenTelemetry.

```c#
Log.Logger = new LoggerConfiguration()
    .Enrich.FromLogContext()
    // Utilise l'enrichisseur OTel pour lier les IDs
    .WriteTo.Console(new CompactJsonFormatter())
    .CreateLogger();
```

Dans le log JSON généré, vous verrez apparaître :

```json
{
  "Timestamp": "2023-10-27T15:00:00",
  "Message": "Erreur lors du débit carte",
  "TraceId": "a1b2c3d4e5f6...",
  "SpanId": "b1c2d3..."
}
```

#### Exercice rapide 4.3

Si vous trouvez un log d'erreur avec un `TraceId`, que faites-vous pour comprendre l'origine du bug ?

**Correction exercice 4.3** {collapsible='true'}
Vous copiez ce `TraceId` et vous le collez dans la barre de recherche de **Jaeger**. Vous verrez alors tout le parcours
de la requête, les services appelés avant l'erreur, et les paramètres qui ont causé le crash.

---

### Exercice de synthèse de la Partie 4

**Sujet : Mise en place d'une infrastructure unifiée**

Vous devez configurer un service "ShippingAPI" (Service de livraison).

1. Configurez le SDK OpenTelemetry pour ce service.
2. Activez l'instrumentation pour SQL Client (pour voir les requêtes DB dans les traces).
3. Configurez un exportateur OTLP pointant vers un collecteur situé à l'adresse `http://otel-collector:4317`.
4. Écrivez une ligne de code qui enregistre une métrique personnalisée `package_shipped_total` chaque fois qu'un colis
   est envoyé.

**Correction exercice de synthèse** {collapsible='true'}

```c#
// 1, 2 & 3. Configuration dans Program.cs
builder.Services.AddOpenTelemetry()
    .WithTracing(t => t
        .AddService("ShippingAPI")
        .AddAspNetCoreInstrumentation()
        .AddSqlClientInstrumentation() // Instrumentation SQL
        .AddOtlpExporter(opt => opt.Endpoint = new Uri("http://otel-collector:4317"))
    )
    .WithMetrics(m => m
        .AddService("ShippingAPI")
        .AddAspNetCoreInstrumentation()
        .AddOtlpExporter(opt => opt.Endpoint = new Uri("http://otel-collector:4317"))
    );

// 4. Utilisation de la métrique métier
var meter = new Meter("ShippingAPI");
var counter = meter.CreateCounter<int>("package_shipped_total");

// Dans la méthode d'envoi de colis
counter.Add(1, new TagList { { "carrier", "FedEx" } });
```

---

### Conclusion de la Partie 4

L'instrumentation avec OpenTelemetry est la pièce finale du puzzle. Elle transforme les concepts théoriques des trois
piliers en une implémentation technique robuste et standardisée. En utilisant le protocole **OTLP**, vous garantissez
que votre application est prête pour le futur, capable d'envoyer ses signaux vers n'importe quelle plateforme moderne.
La puissance réside surtout dans la **corrélation** : la capacité de naviguer sans couture entre une statistique
globale, un log précis et une trace distribuée.

Vous disposez maintenant de toutes les connaissances pour rendre un système complexe totalement transparent et facile à
maintenir.

---

## TP : Mise en œuvre d'une architecture observable complète

Dans ce TP, vous allez transformer une API de gestion de commandes basique en un système hautement observable. Vous
allez mettre en place les trois piliers (Logs, Traces, Metrics) et les visualiser dans des outils professionnels.

### Objectif du TP

- Configurer une infrastructure de monitoring avec Docker.
- Implémenter des logs structurés avec Serilog.
- Mettre en place le traçage distribué avec OpenTelemetry et Jaeger.
- Exposer des métriques métier pour Prometheus.

### Architecture du TP

```plantuml
@startuml
skinparam handwritten false
skinparam monochrome true
skinparam packageStyle rect
skinparam defaultFontName Arial

package "Conteneur Application" {
    component "OrderAPI (.NET)" as api
}

package "Infrastructure Monitoring" {
    component "Jaeger (Traces)" as jaeger
    component "Prometheus (Metrics)" as prometheus
}

api -down-> jaeger : OTLP (Traces)
api -down-> prometheus : Scraping (Metrics)
api -right-> [Console] : Logs JSON
@enduml
```

---

### Étape 1 : Préparation de l'infrastructure {id="tp-step-1"}

Avant de coder, nous avons besoin des outils pour recevoir nos données. Nous allons utiliser Docker Compose.

<procedure>
<step>Créez un dossier nommé <code>ObservabilityTP</code>.</step>
<step>À l'intérieur, créez un fichier <code>docker-compose.yml</code>.</step>
<step>Configurez Jaeger pour les traces et Prometheus pour les métriques.</step>
</procedure>

**Correction Étape 1** {collapsible='true'}

```yaml
version: '3.8'

services:
  # Collecteur et interface de visualisation des traces
  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686" # Interface Web
      - "4317:4317"   # OTLP gRPC
      - "4318:4318"   # OTLP HTTP

  # Collecteur de métriques
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
```

Pour que Prometheus fonctionne, créez un fichier `prometheus.yml` à côté :

```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: 'order-api'
    static_configs:
      - targets: [ 'host.docker.internal:5000' ]
      # host.docker.internal permet de pointer vers votre PC
```

---

### Étape 2 : Création de l'application et Logs {id="tp-step-2"}

Nous allons créer l'API et configurer Serilog pour produire des logs structurés en JSON.

<procedure>
<step>Créez un projet Web API : <code>dotnet new webapi -n OrderApi</code>.</step>
<step>Installez les packages : <code>Serilog.AspNetCore</code> et <code>Serilog.Formatting.Compact</code>.</step>
<step>Configurez Serilog dans <code>Program.cs</code> pour écrire en JSON dans la console.</step>
</procedure>

**Correction Étape 2** {collapsible='true'}

```c#
using Serilog;
using Serilog.Formatting.Compact;

var builder = WebApplication.CreateBuilder(args);

// Configuration de Serilog
Log.Logger = new LoggerConfiguration()
    .Enrich.FromLogContext()
    .WriteTo.Console(new CompactJsonFormatter())
    .CreateLogger();

builder.Host.UseSerilog();

var app = builder.Build();

app.MapPost("/orders", (Order order) => {
    // Log structuré
    Log.Information("Traitement de la commande {OrderId} pour {Customer}", 
        order.Id, order.CustomerName);
    
    return Results.Ok(new { Status = "Created" });
});

app.Run("http://localhost:5000");

// Modèle de données
public record Order(int Id, string CustomerName, decimal Amount);
```

---

### Étape 3 : Instrumentation Traces et Metrics {id="tp-step-3"}

Nous allons maintenant ajouter OpenTelemetry pour suivre le chemin des requêtes et compter les commandes.

<procedure>
<step>Installez les packages : 
<code>OpenTelemetry.Extensions.Hosting</code>, 
<code>OpenTelemetry.Instrumentation.AspNetCore</code>, 
<code>OpenTelemetry.Exporter.OpenTelemetryProtocol</code>,
<code>OpenTelemetry.Exporter.Prometheus.HttpListener</code>.
</step>
<step>Configurez le SDK OpenTelemetry dans le <code>Program.cs</code>.</step>
<step>Créez un compteur personnalisé pour suivre le nombre total de commandes.</step>
</procedure>

**Correction Étape 3** {collapsible='true'}

```c#
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;
using System.Diagnostics.Metrics;

var builder = WebApplication.CreateBuilder(args);

// 1. Définition des métriques personnalisées
var myMeter = new Meter("OrderApi.Metrics", "1.0.0");
var orderCounter = myMeter.CreateCounter<int>("orders_processed_total");

// 2. Configuration OpenTelemetry
builder.Services.AddOpenTelemetry()
    .WithResources(res => res.AddService("OrderApi"))
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddOtlpExporter(opt => opt.Endpoint = new Uri("http://localhost:4317"))
    )
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()
        .AddMeter(myMeter.Name)
        // Expose un endpoint pour Prometheus sur le port 9464 par défaut
        .AddPrometheusExporter() 
    );

var app = builder.Build();

// Ajout du middleware pour exposer les métriques
app.UseOpenTelemetryPrometheusScrapingEndpoint();

app.MapPost("/orders", (Order order) => {
    // Incrémenter la métrique
    orderCounter.Add(1, new TagList { { "customer", order.CustomerName } });
    
    Log.Information("Commande {OrderId} validée", order.Id);
    return Results.Ok();
});

app.Run();
```

---

### Étape 4 : Validation et Analyse {id="tp-step-4"}

C'est l'heure de vérité. Nous allons générer du trafic et observer les résultats.

<procedure>
<step>Lancez l'infrastructure : <code>docker-compose up -d</code>.</step>
<step>Lancez votre API .NET : <code>dotnet run</code>.</step>
<step>Envoyez plusieurs requêtes POST vers <code>http://localhost:5000/orders</code> avec un outil comme Postman ou cURL.</step>
<step>Ouvrez Jaeger (<code>http://localhost:16686</code>) et cherchez le service "OrderApi".</step>
<step>Ouvrez Prometheus (<code>http://localhost:9090</code>) et cherchez la métrique <code>orders_processed_total</code>.</step>
</procedure>

**Correction Étape 4 (Guide d'analyse)** {collapsible='true'}

1. **Dans la Console** : Vous devriez voir des lignes JSON. Notez la présence des champs `TraceId` et `SpanId` ajoutés
   automatiquement grâce à l'enrichisseur de contexte et OpenTelemetry.
2. **Dans Jaeger** : En cliquant sur une trace, vous voyez la durée exacte de la requête HTTP. Si vous aviez un appel à
   une base de données, vous verriez une barre (Span) enfant sous la barre principale.
3. **Dans Prometheus** : Tapez `orders_processed_total` dans la barre de recherche et cliquez sur "Execute". Vous verrez
   la valeur augmenter à chaque requête. Si vous cliquez sur l'onglet "Graph", vous verrez l'évolution dans le temps.

---

### Conclusion du TP

Félicitations ! Vous avez transformé une application "aveugle" en un système professionnel prêt pour la production.

- Vos **Logs** sont structurés et prêts pour Elasticsearch/Loki.
- Vos **Traces** permettent de diagnostiquer la latence dans Jaeger.
- Vos **Metrics** permettent de créer des alertes de performance dans Prometheus.

### Synthèse : L'analogie du Check-up Médical

Pour conclure ce module sur l'observabilité, rappelons-nous notre analogie médicale :

- **Metrics (Le pouls et la tension)** : Vous permettent de savoir immédiatement que le patient (le système) ne va pas
  bien. C'est l'alerte. Elles sont légères et se conservent longtemps.
- **Traces (La radiographie)** : Vous montrent le squelette de l'interaction. Vous voyez précisément où "l'os" est cassé
  dans la chaîne d'appels distribuée.
- **Logs (Le carnet de santé)** : Contiennent les notes détaillées. C'est là que vous trouvez le message d'erreur exact,
  la valeur de la variable qui a causé le crash, et le contexte complet de l'événement.

Un bon développeur CDA (Concepteur Développeur d'Application) n'est pas celui qui ne fait jamais d'erreurs, 
mais celui qui construit des systèmes capables d'expliquer pourquoi ils ont échoué.

## Conclusion et Auto-évaluation

Félicitations pour avoir parcouru ce module intensif sur l'observabilité. Vous avez franchi une étape cruciale dans
votre parcours de Concepteur Développeur d'Application. Comprendre le fonctionnement d'un code est une chose, mais être
capable d'observer son comportement en conditions réelles d'exploitation en est une autre.

Nous avons vu qu'un système moderne ne peut pas se contenter de simples fichiers texte. L'observabilité repose sur une
synergie entre les logs structurés (le détail), les traces distribuées (le parcours) et les métriques (la santé
globale). Grâce à OpenTelemetry, vous disposez désormais d'un standard universel pour instrumenter vos applications C#
sans vous enfermer chez un fournisseur spécifique.

Le passage de la "boîte noire" à la "boîte de verre" est ce qui distingue un développeur junior d'un développeur capable
de gérer des systèmes à haute disponibilité.

---

## Auto-évaluation

Ce questionnaire vous permet de vérifier votre compréhension des concepts clés abordés dans ce module. Prenez le temps
d'y répondre sans consulter le support dans un premier temps.

### Questions à Choix Multiple (QCM)

**1. Quel est l'avantage principal des logs structurés par rapport aux logs textuels classiques ?**

- A) Ils prennent moins de place sur le disque dur.
- B) Ils permettent aux machines de filtrer et d'analyser les données sans utiliser de Regex complexes.
- C) Ils sont plus faciles à lire pour un humain dans un simple éditeur de texte.
- D) Ils suppriment automatiquement les erreurs de syntaxe dans le code C#.

**2. Quel header HTTP est utilisé par OpenTelemetry pour propager l'identité d'une trace entre deux services ?**

- A) `x-correlation-id`
- B) `trace-id-context`
- C) `traceparent`
- D) `authorization`

**3. Vous voulez mesurer le nombre d'utilisateurs actuellement connectés à votre application. Quel type de métrique est
le plus adapté ?**

- A) Counter
- B) Histogram
- C) Gauge
- D) Span

**4. Que signifie le modèle "Pull" utilisé par un serveur comme Prometheus ?**

- A) L'application pousse ses données vers le serveur dès qu'un événement survient.
- B) Le serveur vient lire les données sur un endpoint de l'application à intervalle régulier.
- C) L'utilisateur doit rafraîchir manuellement son navigateur pour voir les graphiques.
- D) Le serveur télécharge les fichiers de logs via un accès FTP.

**5. Dans OpenTelemetry, qu'est-ce qu'une "Span" ?**

- A) Une unité de mesure pour la mémoire vive.
- B) Le chemin complet d'une requête du début à la fin.
- C) Une unité de travail spécifique représentant une opération avec un début et une fin.
- D) Un format de fichier pour stocker les métriques.

### Questions ouvertes

1. Expliquez la différence fondamentale entre une Trace et un Log.
2. Pourquoi est-il fortement recommandé d'utiliser le protocole OTLP plutôt que des exportateurs spécifiques (comme
   l'exportateur direct pour Elasticsearch) ?
3. Comment la corrélation entre les logs et les traces aide-t-elle à la résolution d'incidents complexes ?

---

## Correction de l'auto-évaluation {collapsible="true"}

#### Réponses au QCM

1. **Réponse B** : L'intérêt majeur est de transformer le texte en données exploitables (souvent en JSON) pour faciliter
   le requêtage automatisé.
2. **Réponse C** : `traceparent` est le standard W3C adopté par OpenTelemetry.
3. **Réponse C** : Une **Gauge** est idéale pour une valeur qui fluctue (monte et descend).
4. **Réponse B** : Le serveur Prometheus "scrappe" (extrait) les données sur l'application.
5. **Réponse C** : Une Span est un segment d'une Trace (ex: un appel DB).

#### Réponse à la question ouverte 1

Un Log est un événement discret, une ligne de texte ou de donnée qui décrit un fait précis à un instant T (ex: "
Connexion réussie"). Une Trace, en revanche, représente le voyage complet d'une requête à travers plusieurs composants
ou services. Alors que le log est une vision isolée, la trace offre une vision contextuelle et temporelle, montrant les
liens de parenté entre les différentes opérations et leur durée respective.

#### Réponse à la question ouverte 2

Le protocole OTLP (OpenTelemetry Protocol) agit comme une couche d'abstraction standardisée. En l'utilisant, votre code
C# reste agnostique de la solution de stockage finale. Si vous souhaitez changer d'outil de monitoring (passer de Jaeger
à Azure Monitor par exemple), vous n'avez aucun changement de code à effectuer : il suffit de modifier la destination
dans votre configuration d'infrastructure ou votre collecteur. Cela évite le "Vendor Lock-in".

#### Réponse à la question ouverte 3

La corrélation consiste à injecter l'ID de la trace (TraceId) à l'intérieur de chaque log produit pendant cette trace.
Lorsqu'une erreur survient, elle apparaît dans les logs avec un message détaillé. Grâce au TraceId présent dans ce log,
le développeur peut basculer instantanément vers l'outil de traçage pour visualiser ce qui s'est passé juste avant
l'erreur dans les autres services, identifiant ainsi la cause racine (ex: un service en amont a envoyé une donnée
invalide).

```c#
// Exemple de log corrélé automatiquement via Serilog et OTel
// Le TraceId est injecté de manière transparente dans les propriétés
Log.Error("Échec du traitement de la commande {OrderId}", orderId);
```

