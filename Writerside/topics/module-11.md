# Résilience et Tolérance aux pannes avec Polly

Dans le monde du développement d'applications modernes, particulièrement avec les architectures distribuées et les
microservices, nous devons accepter une vérité fondamentale : tout ce qui peut échouer finira par échouer. Imaginez que
vous construisez un pont. Vous ne le concevez pas seulement pour les jours de beau temps, mais vous prévoyez des
articulations pour le vent et des matériaux capables de supporter des variations de température extrêmes. En
informatique, c'est ce qu'on appelle le Design for Failure (Conception pour la défaillance).

Le problème majeur n'est pas qu'un service tombe en panne, mais la manière dont votre application réagit à cette panne.
Sans stratégie de résilience, une micro-coupure réseau ou un service tiers un peu lent peut provoquer un effet domino :
votre application attend indéfiniment une réponse, consomme toute sa mémoire vive (RAM) et finit par s'arrêter
totalement, entraînant une interruption de service pour tous vos utilisateurs.

L'intérêt d'étudier ce module est d'apprendre à intégrer Polly, une bibliothèque .NET incontournable, qui agit comme un
bouclier intelligent pour vos appels de services. Elle vous permet de définir des politiques de survie : retenter une
opération, s'arrêter temporairement pour laisser un serveur respirer, ou proposer une solution de secours.

Voici une représentation du problème de l'effet domino sans résilience :

```mermaid
graph TD
    User(Utilisateur) -->|Requête| WebApp[Web Application]
    WebApp -->|Appel API| ServiceA[Service de Paiement]
    ServiceA -->|Lenteur/Panne| ServiceB[Base de données]

    subgraph "Effet Domino"
        ServiceA -.->|Bloque les threads| WebApp
        WebApp -.->|Saturation| User
    end

    style ServiceB fill: #f96, stroke: #333
    style WebApp fill: #f66, stroke: #333
```

<deflist>
<def title="Résilience">
Capacité d'un système à continuer de fonctionner, éventuellement en mode dégradé, malgré l'apparition de pannes dans ses composants.
</def>
<def title="Polly">
Une bibliothèque .NET (SDK - Software Development Kit) spécialisée dans la gestion des politiques de résilience et de tolérance aux pannes de manière fluide et expressive.
</def>
<def title="Effet Domino">
Phénomène où la défaillance d'un composant entraîne la défaillance en cascade de tous les composants qui dépendent de lui.
</def>
</deflist>

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Distinguer une erreur transitoire (récupérable) d'une erreur fatale pour adopter la stratégie de réponse adéquate.
- Configurer et implémenter une stratégie de Retry (Réessai) avec Exponential Backoff (Délai croissant) et Jitter (Bruit
  aléatoire) pour stabiliser les échanges réseau.
- Mettre en place un Circuit Breaker (Disjoncteur) pour protéger vos services d'une saturation inutile lors d'une panne
  majeure d'une dépendance.
- Concevoir des solutions de Fallback (Plan B) pour garantir une expérience utilisateur fonctionnelle même en cas de
  défaillance technique.
- Construire des Resilience Pipelines (Pipelines de résilience) complexes en combinant plusieurs politiques avec Polly
  v8.
- Intégrer proprement ces mécanismes dans une architecture ASP.NET Core en utilisant l'injection de dépendances et le
  IHttpClientFactory.

## 1. Le Retry Pattern : L'art de l'obstination intelligente

Cette partie aborde la stratégie de résilience la plus intuitive, mais aussi la plus cruciale : le redoublement
d'effort.
En informatique, comme dans la vie, un échec n'est pas toujours définitif. Apprendre à distinguer un obstacle temporaire
d'un mur infranchissable permet de rendre vos applications beaucoup plus robustes sans intervention humaine.

Imaginez que vous essayez d'appeler un ami au téléphone. Si vous tombez directement sur sa messagerie, vous n'allez pas
supprimer son contact et déclarer qu'il n'existe plus. Vous allez probablement attendre une minute et retenter l'appel,
en supposant qu'il était peut-être dans un tunnel ou que son téléphone redémarrait. C'est exactement ce que nous allons
faire avec nos services C#.

### 1.1 Stratégie de Retry simple {id="notion-1.1"}

Pourquoi abandonner dès la première seconde ? Dans un environnement réseau, une micro-coupure de quelques millisecondes
peut faire échouer une requête HTTP.

**L'analogie du quotidien :**
Imaginez que vous insérez une clé dans une serrure un peu ancienne. Parfois, elle ne tourne pas du premier coup. Vous ne
changez pas la serrure immédiatement : vous retirez légèrement la clé, vous secouez un peu, et vous réessayez. Souvent,
la deuxième ou troisième tentative est la bonne.

En programmation, le **Retry** consiste à réexécuter une opération qui a échoué dans l'espoir qu'elle réussisse lors
d'une tentative ultérieure.

```mermaid
graph TD
    Start((Début)) --> Call[Appel du Service]
    Call --> Success{Succès ?}
    Success -- Oui --> End((Fin))
    Success -- Non --> CheckLimit{Limite atteinte ?}
    CheckLimit -- Oui --> Fail((Erreur Fatale))
    CheckLimit -- Non --> Wait[Attente courte]
    Wait --> Call
```

Avec Polly v8, nous utilisons un `ResiliencePipeline` pour configurer ce comportement.

```c#
using Polly;
using Polly.Retry;

// Configuration d'une stratégie de retry simple
var options = new RetryStrategyOptions
{
    // On tente 3 fois en plus de l'appel initial
    MaxRetryAttempts = 3,
    // On définit ce qui déclenche un retry (ici toutes les exceptions)
    ShouldHandle = new PredicateBuilder().Handle<Exception>(),
    // Délai fixe entre chaque tentative
    Delay = TimeSpan.FromSeconds(1)
};

// Construction du pipeline
ResiliencePipeline pipeline = new ResiliencePipelineBuilder()
    .AddRetry(options)
    .Build();

// Utilisation du pipeline
await pipeline.ExecuteAsync(async token =>
{
    // Votre code instable ici (ex: appel API)
    Console.WriteLine("Tentative d'appel...");
    throw new Exception("Erreur réseau temporaire");
}, CancellationToken.None);
```

<deflist>
<def title="MaxRetryAttempts">
Le nombre maximum de tentatives de réessai après l'échec initial.
</def>
<def title="ShouldHandle">
Un prédicat qui définit quelles erreurs ou quels résultats (ex: Code HTTP 500) doivent déclencher un réessai.
</def>
<def title="ExecuteAsync">
La méthode qui encapsule votre code métier pour lui appliquer la politique de résilience.
</def>
</deflist>

<note>
Le Retry simple avec un délai fixe est utile pour des erreurs très courtes, mais il peut saturer un service qui a déjà du mal à répondre s'il est utilisé de manière trop agressive.
</note>

**Exercice rapide 1 :**
Configurez un pipeline Polly qui retente une opération au maximum 5 fois si une exception de type `HttpRequestException`
survient.

**Correction exercice 1** {collapsible='true'}

```c#
var options = new RetryStrategyOptions
{
    MaxRetryAttempts = 5,
    ShouldHandle = new PredicateBuilder()
        .Handle<HttpRequestException>(),
    Delay = TimeSpan.FromMilliseconds(500)
};

var pipeline = new ResiliencePipelineBuilder()
    .AddRetry(options)
    .Build();
```

---

### 1.2 Exponential Backoff (Délai croissant) {id="notion-1.2"}

Est-il logique de harceler un service toutes les secondes s'il est en train de redémarrer ? Probablement pas.

**L'analogie du quotidien :**
Si vous demandez à un enfant de ranger sa chambre et qu'il ne le fait pas, lui demander toutes les 2 secondes va juste
l'énerver (et vous épuiser). Si vous lui demandez, puis revenez 5 minutes plus tard, puis 15 minutes plus tard, vous lui
laissez le temps de réagir tout en maintenant la pression.

Le **Exponential Backoff** (retrait exponentiel) augmente le temps d'attente entre chaque tentative (ex: 2s, 4s, 8s,
16s...). Cela permet de laisser au service cible le temps de récupérer d'une surcharge.

```c#
var options = new RetryStrategyOptions
{
    MaxRetryAttempts = 4,
    // On utilise le mode exponentiel
    BackoffType = DelayBackoffType.Exponential,
    // Temps de base pour le calcul
    BaseDelay = TimeSpan.FromSeconds(2),
    ShouldHandle = new PredicateBuilder().Handle<Exception>()
};
```

<warning>
Attention à ne pas configurer un nombre de tentatives trop élevé avec un backoff exponentiel, car l'utilisateur final pourrait attendre plusieurs minutes devant son écran.
</warning>

**Exercice rapide 2 :**
Si la `BaseDelay` est de 1 seconde et que le `BackoffType` est `Exponential`, quel sera approximativement le délai avant
la 3ème tentative de réessai ?

**Correction exercice 2** {collapsible='true'}
Le délai double à chaque fois.
Initial : 0s
Retry 1 : 1s
Retry 2 : 2s
Retry 3 : 4s
Le délai sera de 4 secondes avant la troisième tentative de réessai.

---

### 1.3 L'importance du "Jitter" (Bruit aléatoire) {id="notion-1.3"}

Que se passe-t-il si 1000 instances de votre microservice tentent de contacter une base de données au même moment et
échouent toutes ?

**L'analogie du quotidien :**
Imaginez 50 personnes devant une caisse automatique de supermarché qui tombe en panne. Si toutes ces personnes attendent
exactement 10 minutes (délai fixe) pour se ruer à nouveau sur la machine dès qu'elle redémarre, elles vont créer une
nouvelle bousculade et risquent de refaire tomber le système. Si chacune revient à un moment aléatoire entre 8 et 12
minutes, le flux est lissé.

Le **Jitter** ajoute une variation aléatoire au délai de réessai. Cela évite le phénomène de "Thundering Herd" (troupeau
rugissant) où tous les clients attaquent le serveur au même instant exact.

<tabs>
<tab title="Configuration avec Jitter">

```c#
var options = new RetryStrategyOptions
{
    MaxRetryAttempts = 5,
    BackoffType = DelayBackoffType.Exponential,
    BaseDelay = TimeSpan.FromSeconds(1),
    // Active le Jitter (activé par défaut dans Polly v8)
    UseJitter = true, 
    ShouldHandle = new PredicateBuilder().Handle<Exception>()
};
```

</tab>
<tab title="Pourquoi l'utiliser">
Le Jitter est une "bonne pratique" indispensable en production. Sans lui, vos cycles de retry s'alignent et créent des pics de trafic artificiels qui peuvent achever un serveur déjà affaibli.
</tab>
</tabs>

**Exercice rapide 3 :**
Citez le nom du phénomène que le Jitter permet d'éviter.

**Correction exercice 3** {collapsible='true'}
Il permet d'éviter le phénomène de **Thundering Herd** (ou troupeau rugissant).

---

### Exercice de synthèse de la partie 1



Vous travaillez sur un système de gestion de stocks. Vous devez créer un service capable d'appeler une API externe de
vérification de prix. Cette API est instable et renvoie souvent des erreurs.
Vous devez configurer un pipeline de résilience Polly qui :

1. Tente l'opération 3 fois maximum en cas d'échec.
2. Utilise un délai exponentiel commençant à 1 seconde.
3. Intègre du Jitter pour ne pas surcharger l'API.
4. Affiche dans la console un message d'avertissement à chaque fois qu'une tentative échoue, en précisant le numéro de
   la tentative.

#### Correction de l'exercice de synthèse {collapsible='true'}

<procedure>
<step title="Préparation des options">
On définit la stratégie de retry en configurant les propriétés de délai et de logging.
</step>
<step title="Utilisation de OnRetry">
On utilise la propriété `OnRetry` pour intercepter l'événement de réessai et afficher le message.
</step>
</procedure>

```c#
using Polly;
using Polly.Retry;

public class PriceService
{
    public async Task GetPriceWithResilience()
    {
        // 1. Définition des options
        var retryOptions = new RetryStrategyOptions
        {
            MaxRetryAttempts = 3,
            BackoffType = DelayBackoffType.Exponential,
            BaseDelay = TimeSpan.FromSeconds(1),
            UseJitter = true,
            ShouldHandle = new PredicateBuilder().Handle<Exception>(),
            
            // 2. Log des tentatives
            OnRetry = args =>
            {
                Console.WriteLine($"Tentative n°{args.AttemptNumber + 1} " +
                    $"suite à : {args.Outcome.Exception?.Message}");
                return default;
            }
        };

        // 3. Construction du pipeline
        var pipeline = new ResiliencePipelineBuilder()
            .AddRetry(retryOptions)
            .Build();

        // 4. Exécution
        await pipeline.ExecuteAsync(async token =>
        {
            // Simulation d'un appel API qui échoue
            throw new Exception("L'API de prix ne répond pas");
        });
    }
}
```

---

### Conclusion de la partie 1

Le **Retry Pattern** est votre première ligne de défense. En utilisant le backoff exponentiel et le jitter, vous passez
d'une tentative brute et potentiellement nuisible à une stratégie de récupération sophistiquée qui respecte les
ressources de votre système et de vos partenaires.

Cependant, le Retry a une limite : si le service cible est totalement hors service pour les 10 prochaines minutes,
retenter l'appel (même avec un délai) est une perte de temps et de ressources. C'est là qu'intervient le **Circuit
Breaker**, que nous verrons dans la prochaine partie.

## 2. Le Circuit Breaker : Protéger le système contre l'effondrement

Dans la partie précédente, nous avons vu comment le Retry permet de s'obstiner intelligemment. Mais que se passe-t-il si
le service que vous appelez est totalement hors service (crash serveur, base de données corrompue, maintenance de 2
heures) ? Continuer à envoyer des requêtes, même avec un délai, ne fera qu'aggraver la situation en consommant vos
ressources et en surchargeant un serveur qui essaie peut-être de redémarrer.

C'est ici qu'intervient le **Circuit Breaker** (Disjoncteur). Son rôle est simple : si ça ne marche manifestement pas,
on arrête tout pendant un certain temps.

### 2.1 L'analogie électrique et les trois états {id="notion-2.1"}

Pourquoi continuer à envoyer de l'électricité dans un circuit qui fait des étincelles ?

**L'analogie du quotidien :**
Pensez au disjoncteur de votre tableau électrique. Si un appareil est défectueux et crée un court-circuit, le
disjoncteur "saute". Il coupe le courant pour éviter que les fils ne brûlent ou que l'incendie ne se propage. Pour que
le courant revienne, vous devez attendre ou réparer l'appareil, puis réenclencher le bouton.

En informatique, le Circuit Breaker de Polly suit une machine à états rigoureuse :

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Seuil d'échec atteint
    Open --> HalfOpen: Délai d'attente expiré
    HalfOpen --> Open: Nouvel échec
    HalfOpen --> Closed: Succès du test
```

<deflist>
<def title="Closed (Fermé)">
L'état normal. Les requêtes passent librement. Polly surveille les erreurs.
</def>
<def title="Open (Ouvert)">
Le circuit a détecté trop d'erreurs. Il bloque immédiatement tous les appels sortants. Une exception `BrokenCircuitException` est levée instantanément sans même tenter l'appel réseau.
</def>
<def title="Half-Open (Semi-ouvert)">
Après un délai de repos, le circuit laisse passer une seule requête (ou quelques-unes) pour "tâter le terrain". Si elle réussit, on referme le circuit. Si elle échoue, on le rouvre immédiatement.
</def>
</deflist>

**Exemple de code pour un circuit simple :**

```c#
using Polly;
using Polly.CircuitBreaker;

var options = new CircuitBreakerStrategyOptions
{
    // On gère toutes les exceptions
    ShouldHandle = new PredicateBuilder().Handle<Exception>(),
    // Le circuit s'ouvre après 3 échecs consécutifs
    MinimumThroughput = 3,
    // Temps pendant lequel on bloque tout avant de tester (Half-Open)
    BreakDuration = TimeSpan.FromSeconds(30)
};

var pipeline = new ResiliencePipelineBuilder()
    .AddCircuitBreaker(options)
    .Build();
```

**Exercice rapide 1 :**
Dans quel état se trouve le circuit si Polly bloque une requête avant même qu'elle ne soit envoyée sur le réseau ?

**Correction exercice 1** {collapsible='true'}
Le circuit est dans l'état **Open** (Ouvert).

---

### 2.2 Seuils de déclenchement et échantillonnage {id="notion-2.2"}

Comment décider qu'un service est "suffisamment en panne" pour couper le circuit ?

**L'analogie du quotidien :**
Imaginez un serveur dans un restaurant. Si un client se plaint de la soupe, le serveur ne ferme pas la cuisine
immédiatement. Par contre, si sur les 10 derniers clients, 8 se plaignent que la soupe est froide (ratio de 80%), le
serveur décide de suspendre les commandes de soupe et d'aller voir ce qui ne va pas en cuisine.

Polly permet de configurer cette sensibilité de deux manières :

1. **Consecutive Failures :** Le circuit saute après X échecs à la suite.
2. **Failure Ratio :** Le circuit saute si un certain pourcentage de requêtes échoue sur une période donnée.

```c#
var advancedOptions = new CircuitBreakerStrategyOptions
{
    ShouldHandle = new PredicateBuilder().Handle<Exception>(),
    // On regarde sur une fenêtre de 30 secondes
    SamplingDuration = TimeSpan.FromSeconds(30),
    // On ne prend pas de décision avant d'avoir eu au moins 10 appels
    MinimumThroughput = 10,
    // On ouvre le circuit si plus de 50% des appels échouent
    FailureRatio = 0.5,
    BreakDuration = TimeSpan.FromMinutes(1)
};
```

<tip>
Le `MinimumThroughput` est essentiel. Il évite qu'une seule erreur sur un seul appel (1/1 = 100% d'échec) ne fasse sauter le circuit inutilement au démarrage de l'application.
</tip>

**Exercice rapide 2 :**
Si `FailureRatio` est fixé à 0.1, quel pourcentage d'erreurs déclenchera l'ouverture du circuit ?

**Correction exercice 2** {collapsible='true'}
Le circuit s'ouvrira si le taux d'échec atteint ou dépasse **10%**.

---

### Exercice de synthèse de la partie 2



Vous intégrez un service de géolocalisation externe. Ce service est parfois saturé. Vous voulez protéger votre
application :

1. Si le service échoue 3 fois de suite, vous voulez arrêter de l'appeler pendant 15 secondes.
2. Vous devez afficher dans la console un message quand le circuit s'ouvre ("Danger : Circuit Ouvert !") et quand il se
   referme ("Retour à la normale : Circuit Fermé").
3. Simulez 5 appels qui échouent pour voir le comportement.

#### Correction de l'exercice de synthèse {collapsible='true'}

```c#
using Polly;
using Polly.CircuitBreaker;

public class GeoService
{
    public async Task RunDemo()
    {
        var cbOptions = new CircuitBreakerStrategyOptions
        {
            ShouldHandle = new PredicateBuilder().Handle<Exception>(),
            // Seuil de déclenchement
            MinimumThroughput = 3,
            BreakDuration = TimeSpan.FromSeconds(15),
            
            // Événements de cycle de vie
            OnOpened = args => 
            {
                Console.WriteLine("Danger : Circuit Ouvert !");
                return default;
            },
            OnClosed = args => 
            {
                Console.WriteLine("Retour à la normale : Circuit Fermé");
                return default;
            }
        };

        var pipeline = new ResiliencePipelineBuilder()
            .AddCircuitBreaker(cbOptions)
            .Build();

        // Simulation d'appels
        for (int i = 1; i <= 5; i++)
        {
            try
            {
                Console.WriteLine($"Appel n°{i}...");
                await pipeline.ExecuteAsync(async token => 
                {
                    throw new Exception("Erreur service Géo");
                });
            }
            catch (BrokenCircuitException)
            {
                Console.WriteLine("Appel bloqué par le disjoncteur.");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Erreur interceptée : {ex.Message}");
            }
        }
    }
}
```

---

### Conclusion de la partie 2

Le **Circuit Breaker** est l'outil ultime pour garantir la **stabilité systémique**. Il empêche votre application de
s'épuiser à essayer de contacter un service "mort" et permet à ce service de récupérer sans être bombardé de requêtes.

Cependant, une question reste en suspens : quand le circuit est ouvert et que l'appel est bloqué, que répond-on à
l'utilisateur ? On ne peut pas juste lui afficher une erreur technique brute. C'est là que le **Fallback Pattern** (le
Plan B) entre en jeu, sujet de notre prochaine partie.

## 3. Le Fallback Pattern : Prévoir un Plan B élégant

Dans les parties précédentes, nous avons appris à insister (Retry) et à nous protéger (Circuit Breaker). Mais du point
de vue de l'utilisateur final, si le service ne répond toujours pas, il reçoit une erreur. Le **Fallback Pattern** (
Solution de repli) est la stratégie qui consiste à ne jamais laisser l'utilisateur face à une page d'erreur si une
alternative, même imparfaite, existe.

### 3.1 Définition d'une réponse de secours {id="notion-3.1"}

Pourquoi dire "Je ne sais pas" quand on peut dire "Voici ce que j'ai de plus proche" ?

**L'analogie du quotidien :**
Imaginez que vous allez à la boulangerie pour acheter un croissant. Le boulanger n'en a plus. Au lieu de vous dire
simplement "On n'en a plus" et de vous laisser partir le ventre vide, il vous propose : "Je n'ai plus de croissants,
mais il me reste des pains au chocolat, cela vous convient-il ?". C'est un fallback. Le résultat n'est pas exactement
celui espéré, mais l'objectif (déjeuner) est rempli.

En développement, le Fallback permet de renvoyer :

- Une valeur statique par défaut.
- Des données provenant d'un cache (même un peu ancien).
- Une liste générique au lieu d'une liste personnalisée.

```mermaid
graph TD
    Start((Appel Service)) --> Try{Essayer}
    Try -- Succès --> Success((Résultat Nominal))
    Try -- Échec définitif --> Fallback[Action de Repli]
    Fallback --> Degraded((Résultat Dégradé))
```

<deflist>
<def title="Valeur dégradée">
Une réponse qui n'est pas optimale mais qui permet à l'application de rester fonctionnelle.
</def>
<def title="Silence stratégique">
Le fait de masquer une erreur mineure (ex: un widget de météo qui ne s'affiche pas) pour ne pas bloquer l'affichage du reste de la page.
</def>
</deflist>

**Exercice rapide 1 :**
Citez un exemple de Fallback pour un site de e-commerce dont le moteur de recommandation personnalisée est en panne.

**Correction exercice 1** {collapsible='true'}
Afficher une liste statique des "Meilleures ventes" ou des "Produits populaires" à la place des recommandations
personnalisées.

---

### 3.2 Implémentation technique du Fallback {id="notion-3.2"}

Le Fallback intervient généralement en dernier recours, après que toutes les tentatives de Retry ont échoué ou si le
Circuit Breaker est ouvert.

**L'analogie du quotidien :**
C'est comme le système de secours dans un hôpital. Si le réseau électrique principal lâche (échec), et que la ligne de
secours ne s'active pas (deuxième échec), le groupe électrogène (Fallback) démarre automatiquement pour maintenir les
machines vitales en marche.

Avec Polly v8, le Fallback est défini pour retourner une valeur spécifique en cas d'exception.

```c#
using Polly;
using Polly.Fallback;

// On définit une stratégie qui retourne une chaîne de caractères
var fallbackOptions = new FallbackStrategyOptions<string>
{
    ShouldHandle = new PredicateBuilder<string>().Handle<Exception>(),
    // La valeur à retourner en cas d'échec total
    FallbackAction = args => 
    {
        return Outcome.FromResultAsValue("Données temporairement indisponibles");
    }
};

var pipeline = new ResiliencePipelineBuilder<string>()
    .AddFallback(fallbackOptions)
    .Build();

// Si l'action échoue, 'result' contiendra le message par défaut
string result = await pipeline.ExecuteAsync(async token => 
{
    throw new Exception("Panne totale");
    return "Données réelles"; // Ne sera jamais atteint
});
```

<note>

Notez que pour le Fallback, on utilise souvent la version générique `ResiliencePipelineBuilder<T>` car Polly a besoin de savoir quel type de donnée retourner en remplacement de l'appel original.

</note>

**Exercice rapide 2 :**
Quelle est la différence majeure entre le type de retour d'un `ExecuteAsync` avec un pipeline classique et un pipeline
incluant un Fallback ?

**Correction exercice 2** {collapsible='true'}
Avec un Fallback, `ExecuteAsync` ne lèvera généralement pas d'exception (si celle-ci est gérée), il retournera toujours
une valeur (soit la bonne, soit celle de secours).

---

### Exercice de synthèse de la partie 3



Vous développez une application météo. Vous appelez un service professionnel pour obtenir la température. Si ce service
échoue, vous devez :

1. Tenter un Fallback qui essaie de lire la température depuis un fichier local (simulé).
2. Si même la lecture du fichier échoue, retourner une valeur de sécurité de "0.0".
3. Affichez un message dans la console pour indiquer que le mode "Secours" est activé.

#### Correction de l'exercice de synthèse {collapsible='true'}

<procedure>
<step title="Définition du type de retour">
Nous allons manipuler des `double` pour la température.
</step>
<step title="Configuration de l'action de repli">
Utiliser `FallbackAction` pour injecter la logique de récupération.
</step>
</procedure>

```c#
using Polly;
using Polly.Fallback;

public class WeatherService
{
    public async Task<double> GetTemperature()
    {
        var fallbackOptions = new FallbackStrategyOptions<double>
        {
            ShouldHandle = new PredicateBuilder<double>()
                .Handle<Exception>(),
            FallbackAction = args =>
            {
                Console.WriteLine("Mode secours : lecture fichier local...");
                // On simule une valeur par défaut ou une lecture fichier
                return Outcome.FromResultAsValue(15.5);
            }
        };

        var pipeline = new ResiliencePipelineBuilder<double>()
            .AddFallback(fallbackOptions)
            .Build();

        return await pipeline.ExecuteAsync(async token =>
        {
            // Simulation d'une panne du service météo
            throw new HttpRequestException("Service météo HS");
        });
    }
}
```

---

### Conclusion de la partie 3

Le **Fallback Pattern** transforme une erreur fatale en une expérience utilisateur dégradée mais acceptable. C'est la
touche finale qui rend une application "professionnelle" : elle ne s'arrête jamais brutalement.

Cependant, dans la réalité, on n'utilise pas ces stratégies seules. On veut souvent réessayer *puis* couper le circuit
si ça persiste *puis* proposer un plan B. Dans la prochaine partie, nous verrons comment combiner toutes ces forces dans
un **Resilience Pipeline** complet.

## 4. Les Politiques combinées : Construire une armure complète

Jusqu'à présent, nous avons étudié chaque stratégie de résilience séparément. En production, ces outils ne s'utilisent
presque jamais seuls. C'est leur combinaison qui crée une véritable "armure" pour votre application. Cependant, l'ordre
dans lequel vous assemblez ces couches est crucial : tout comme on ne met pas ses chaussettes par-dessus ses chaussures,
on ne place pas un Retry n'importe où par rapport à un Circuit Breaker.

### 4.1 L'ordre des politiques (Resilience Pipeline) {id="notion-4.1"}

Pourquoi l'ordre de superposition des couches change-t-il tout au résultat final ?

**L'analogie du quotidien :**
Imaginez la sécurité d'un club privé très sélect.

1. À l'entrée de la rue, il y a un **panneau d'information** (Fallback) : "Si le club est fermé, allez au bar d'en
   face".
2. À la porte, un **vigile** (Circuit Breaker) : si une bagarre vient d'éclater à l'intérieur, il bloque l'entrée à tout
   le monde pour 10 minutes.
3. Une fois devant le vigile, si vous avez oublié votre carte, il vous autorise à **fouiller vos poches trois fois** (
   Retry) avant de vous refuser l'entrée.

Si vous inversiez l'ordre et mettiez le panneau "Bar d'en face" (Fallback) tout au fond derrière le vigile, les gens
resteraient bloqués dans la rue sans solution.

Dans Polly, le flux d'exécution traverse les politiques de l'extérieur vers l'intérieur.

```mermaid
graph TD
    Request([Requête]) --> Fallback[<b>1. Fallback</b><br/>Plan B final]
    Fallback --> CB[<b>2. Circuit Breaker</b><br/>Protection système]
    CB --> Retry[<b>3. Retry</b><br/>Obstination locale]
    Retry --> Call{{Appel API}}
    Call -- Erreur --> Retry
    Retry -- Échec Final --> CB
    CB -- Circuit Ouvert --> Fallback
    Fallback -- Retourne Plan B --> User([Utilisateur])
```

<deflist>
<def title="The Policy Wrap (Pipeline)">
L'action d'envelopper un appel dans plusieurs couches de protection.
</def>
<def title="Ordre recommandé">
Généralement : Fallback (extérieur) -> Circuit Breaker -> Retry (intérieur).
</def>
</deflist>

**Exemple de construction d'un pipeline combiné :**

```c#
var pipeline = new ResiliencePipelineBuilder<HttpResponseMessage>()
    .AddFallback(new FallbackStrategyOptions<HttpResponseMessage>
    {
        ShouldHandle = new PredicateBuilder<HttpResponseMessage>().Handle<Exception>(),
        FallbackAction = args => Outcome.FromResultAsValue(new HttpResponseMessage(System.Net.HttpStatusCode.OK))
    })
    .AddCircuitBreaker(new CircuitBreakerStrategyOptions<HttpResponseMessage>
    {
        ShouldHandle = new PredicateBuilder<HttpResponseMessage>().Handle<Exception>(),
        MinimumThroughput = 2,
        BreakDuration = TimeSpan.FromSeconds(30)
    })
    .AddRetry(new RetryStrategyOptions<HttpResponseMessage>
    {
        ShouldHandle = new PredicateBuilder<HttpResponseMessage>().Handle<Exception>(),
        MaxRetryAttempts = 3,
        BackoffType = DelayBackoffType.Exponential
    })
    .Build();
```

**Exercice rapide 1 :**
Si le Retry est à l'extérieur du Circuit Breaker, que se passe-t-il si le circuit est ouvert ?

**Correction exercice 1** {collapsible='true'}
Le Retry va essayer de relancer l'opération plusieurs fois, mais chaque tentative sera immédiatement bloquée par le
Circuit Breaker. On gaspille des cycles de CPU pour rien. C'est pourquoi le Retry doit être à l'intérieur.

---

### 4.2 Utilisation de Polly avec IHttpClientFactory {id="notion-4.2"}

Comment éviter de configurer manuellement Polly à chaque fois que vous faites un appel HTTP ?

**L'analogie du quotidien :**
C'est comme le standard téléphonique d'une grande entreprise. Vous ne configurez pas les règles de transfert d'appel sur
chaque téléphone de chaque bureau. Vous configurez tout au niveau du standard central (le centraliseur). Quand un
employé décroche, il bénéficie automatiquement des règles de l'entreprise.

En .NET, nous utilisons l'injection de dépendances pour enregistrer nos pipelines et les attacher à nos clients HTTP.

<tabs>
<tab title="Configuration (Program.cs)">

```c#
// Enregistrement d'un pipeline nommé
builder.Services.AddResiliencePipeline("my-api-pipeline", builder =>
{
    builder
        .AddRetry(new RetryStrategyOptions { MaxRetryAttempts = 3 })
        .AddTimeout(TimeSpan.FromSeconds(5));
});

// Attachement à un client HTTP
builder.Services.AddHttpClient("MyClient")
    .AddResilienceHandler("main-handler", builder =>
    {
        builder.AddRetry(new RetryStrategyOptions());
        builder.AddCircuitBreaker(new CircuitBreakerStrategyOptions());
    });
```

</tab>
<tab title="Utilisation (Service)">

```c#
public class MyService(IHttpClientFactory clientFactory)
{
    public async Task CallApi()
    {
        var client = clientFactory.CreateClient("MyClient");
        // Ce client possède déjà les politiques de retry et CB
        var response = await client.GetAsync("https://api.test.com");
    }
}
```

</tab>
</tabs>

<tip>
L'utilisation de `AddResilienceHandler` est la méthode moderne et recommandée dans .NET 8 pour coupler Polly et `HttpClient`. Elle gère automatiquement la télémétrie et les logs.
</tip>

**Exercice rapide 2 :**
Quel est le nom de l'interface à injecter pour récupérer un client HTTP configuré dans le `Program.cs` ?

**Correction exercice 2** {collapsible='true'}
Il s'agit de l'interface `IHttpClientFactory`.

---

### Exercice de synthèse de la partie 4



Vous devez configurer un pipeline de résilience complet pour un service de paiement.

1. Le pipeline doit d'abord tenter un **Retry** (3 fois, exponentiel).
2. Il doit inclure un **Circuit Breaker** qui s'ouvre après 2 échecs consécutifs.
3. Il doit se terminer par un **Fallback** qui retourne un objet `PaymentResponse` avec un statut "PENDING" (En attente)
   au lieu de faire planter l'application.
4. Le pipeline doit être enregistré dans l'injection de dépendances sous le nom "PaymentPipeline".

#### Correction de l'exercice de synthèse {collapsible='true'}

```c#
using Polly;
using Microsoft.Extensions.DependencyInjection;

// L'objet de réponse
public record PaymentResponse(string Status);

// Dans Program.cs ou une classe d'extension
public static void ConfigureResilience(IServiceCollection services)
{
    services.AddResiliencePipeline<PaymentResponse>("PaymentPipeline", builder =>
    {
        builder
            // 1. Fallback (Le plus à l'extérieur)
            .AddFallback(new()
            {
                ShouldHandle = new PredicateBuilder<PaymentResponse>().Handle<Exception>(),
                FallbackAction = args => Outcome.FromResultAsValue(new PaymentResponse("PENDING"))
            })
            // 2. Circuit Breaker
            .AddCircuitBreaker(new()
            {
                ShouldHandle = new PredicateBuilder<PaymentResponse>().Handle<Exception>(),
                MinimumThroughput = 2,
                BreakDuration = TimeSpan.FromMinutes(1)
            })
            // 3. Retry (Le plus à l'intérieur)
            .AddRetry(new()
            {
                ShouldHandle = new PredicateBuilder<PaymentResponse>().Handle<Exception>(),
                MaxRetryAttempts = 3,
                BackoffType = DelayBackoffType.Exponential
            });
    });
}
```

---

### Conclusion de la partie 4

Félicitations ! Vous savez maintenant construire des pipelines de résilience complets. Vous avez compris que l'ordre des
politiques définit la manière dont votre système réagit : le **Retry** gère les problèmes éphémères, le **Circuit
Breaker** gère les crises, et le **Fallback** assure la continuité du service pour l'utilisateur.

Dans la dernière partie, nous ferons un tour rapide des nouveautés de Polly v8 pour vous assurer que vous utilisez les
syntaxes les plus performantes et modernes.

## 5. Nouveautés Polly v8 : La Résilience Moderne en .NET

La version 8 de Polly n'est pas une simple mise à jour, c'est une réécriture complète pensée pour le .NET moderne (Core,
5, 6, 7 et surtout 8+). Elle apporte des gains de performance massifs et une syntaxe beaucoup plus cohérente. Si vous
travaillez sur des applications à fort trafic, cette version est indispensable car elle consomme beaucoup moins de
mémoire que ses prédécesseurs.

Imaginez que vous passiez d'un vieux coffre à outils où chaque clé appartient à un jeu différent à un établi
professionnel ultra-moderne où tout est standardisé, magnétique et s'intègre parfaitement à votre atelier (le framework
.NET).

### 5.1 Resilience Strategies vs Policies {id="notion-5.1"}

Pourquoi avoir changé le nom et la manière de construire nos protections ?

**L'analogie du quotidien :**
Dans les versions précédentes (v7), créer une politique Polly, c'était comme commander des plats séparés dans un
restaurant (une pizza, puis une boisson, puis un dessert). En v8, on utilise un **Pipeline**. C'est comme un menu
dégustation pré-établi : tout est déjà assemblé dans le bon ordre par le chef (le développeur) et le serveur (le
pipeline) vous apporte l'ensemble de manière fluide.

En v8, on ne parle plus de "Policy" mais de "Resilience Strategy". Plusieurs stratégies sont combinées dans un
`ResiliencePipeline`.

```mermaid
graph LR
    subgraph "Ancienne API (v7)"
        P1[Policy] --> Wrap[PolicyWrap]
        P2[Policy] --> Wrap
    end

    subgraph "Nouvelle API (v8)"
        B[Builder] --> S1[Strategy 1]
        S1 --> S2[Strategy 2]
        S2 --> Pipeline[Resilience Pipeline]
    end
```

**Comparaison de syntaxe :**

<tabs>
<tab title="Version 8 (Moderne)">

```c#
// Unifié, fluide et thread-safe par défaut
var pipeline = new ResiliencePipelineBuilder()
    .AddRetry(new RetryStrategyOptions())
    .AddTimeout(TimeSpan.FromSeconds(2))
    .Build();
```

</tab>
<tab title="Version 7 (Ancienne)">

```c#
// Plus verbeux, séparation entre synchrone et asynchrone
var policy = Policy
    .Handle<Exception>()
    .RetryAsync(3)
    .WrapAsync(Policy.TimeoutAsync(2));
```

</tab>
</tabs>

<note>
La version 8 unifie les appels synchrones et asynchrones. Vous n'avez plus besoin de vous demander s'il faut utiliser `Retry` ou `RetryAsync`.
</note>

**Exercice rapide 1 :**
Quel est le nom de la classe utilisée pour assembler plusieurs stratégies de résilience en Polly v8 ?

**Correction exercice 1** {collapsible='true'}
Il s'agit de la classe **ResiliencePipelineBuilder**.

---

### 5.2 Performance et intégration native {id="notion-5.2"}

Pourquoi est-ce important que Polly soit plus "léger" ?

**L'analogie du quotidien :**
Imaginez un gilet de sauvetage. S'il pèse 20 kg, il vous protège de la noyade mais il vous épuise aussi. S'il est
ultra-léger et gonflable, il vous protège tout autant sans vous ralentir. La version 8 de Polly est ce gilet
ultra-léger.

Polly v8 a été conçu pour :

1. **Zéro allocation** : Dans de nombreux cas, l'exécution d'une stratégie ne crée pas d'objets inutiles en mémoire (
   GC - Garbage Collector).
2. **Télémétrie native** : Il s'intègre avec `Microsoft.Extensions.Diagnostics`. Vous pouvez voir vos statistiques de
   retry ou de disjonction directement dans vos outils de monitoring sans code supplémentaire.

```c#
// Configuration recommandée pour la production
services.AddResiliencePipeline("default", builder =>
{
    builder.AddRetry(new() 
    { 
        MaxRetryAttempts = 3 
    });
});

// En arrière-plan, Polly v8 émet des métriques 
// que Prometheus ou Grafana peuvent lire.
```

<deflist>
<def title="Allocation mémoire">
Action de réserver de l'espace dans la RAM. Moins on alloue, plus l'application est rapide.
</def>
<def title="Télémétrie">
Mesure et transmission automatique de données depuis des sources distantes pour le suivi.
</def>
</deflist>

**Exercice rapide 2 :**
Quel avantage apporte la réduction des allocations mémoire dans une application à fort trafic ?

**Correction exercice 2** {collapsible='true'}
Cela réduit la pression sur le **Garbage Collector (GC)**, ce qui diminue les pauses de l'application et améliore les
temps de réponse globaux (latence).

---

### Exercice de synthèse de la partie 5



Vous devez créer une classe `ModernResilienceProvider` qui utilise la nouvelle API Polly v8. Cette classe doit exposer
un pipeline qui combine un **Timeout** de 2 secondes et un **Retry** de 2 tentatives.
Utilisez le `ResiliencePipelineBuilder` (non générique) pour rester polyvalent sur le type de retour.

#### Correction de l'exercice de synthèse {collapsible='true'}

```c#
using Polly;
using Polly.Retry;
using Polly.Timeout;

public class ModernResilienceProvider
{
    public ResiliencePipeline CreatePipeline()
    {
        // Construction moderne v8
        return new ResiliencePipelineBuilder()
            // 1. On ajoute un Timeout (le plus à l'extérieur)
            .AddTimeout(TimeSpan.FromSeconds(2))
            // 2. On ajoute un Retry
            .AddRetry(new RetryStrategyOptions
            {
                MaxRetryAttempts = 2,
                BackoffType = DelayBackoffType.Constant,
                Delay = TimeSpan.FromMilliseconds(500)
            })
            .Build();
    }

    public async Task ExecuteSafeAction()
    {
        var pipeline = CreatePipeline();

        await pipeline.ExecuteAsync(async token =>
        {
            // Simulation d'un travail qui respecte le CancellationToken
            await Task.Delay(100, token);
            Console.WriteLine("Action exécutée avec succès");
        });
    }
}
```

---

### Conclusion de la partie 5

La version 8 de Polly marque une étape majeure vers une performance de classe entreprise. En adoptant les
`ResiliencePipelines`, vous préparez vos applications .NET à être non seulement plus robustes, mais aussi plus économes
en ressources et plus faciles à surveiller en production.

Vous avez maintenant toutes les cartes en main pour concevoir des systèmes capables de résister aux tempêtes réseau et
aux défaillances de services tiers !

## TP : Mise en œuvre d'une architecture résiliente avec Polly

Ce TP a pour objectif de vous faire manipuler l'ensemble des concepts de résilience vus dans ce module au travers d'un
cas concret : un service de catalogue produit dépendant d'un service de tarification instable.

### Mise en situation

Vous travaillez sur une application de commerce électronique. Le service `Catalog` doit récupérer les prix en temps réel
auprès du service `Pricing`. Malheureusement, le service `Pricing` subit des micro-coupures réseau et des surcharges
fréquentes. Votre mission est de rendre le service `Catalog` "incassable".

```mermaid
graph TD
    Client[Client Web] --> Catalog[Catalog Service]
    subgraph "Infrastructure"
        Catalog -->|Appel HTTP| Polly{Polly Pipeline}
        Polly --> Pricing[Pricing Service Instable]
    end

    style Pricing fill: #f96, stroke: #333
    style Polly fill: #69f, stroke: #333
```

---

### Étape 1 : Préparation de l'environnement avec Docker {id="tp-step-1"}

Dans cette étape, nous allons simuler un service instable à l'aide d'un conteneur Docker.

<procedure>
<step title="Lancement du service instable">
Utilisez Multipass ou votre terminal local pour lancer un conteneur qui simulera une API instable. Nous utiliserons une image simple qui renvoie une erreur 500 de manière aléatoire.

```bash
docker run -d --name pricing-api -p 5000:80 \
  -e "FAILURE_RATE=0.5" \
  --restart always \
  kennethreitz/httpbin
```

*(Note : Pour les besoins du TP, nous utiliserons l'endpoint `/status/500` de httpbin pour simuler une erreur
délibérée).*
</step>
<step title="Création du projet C#">
Créez un nouveau projet Console .NET 8 et installez les packages nécessaires.

```bash
dotnet new console -n ResilientCatalog
cd ResilientCatalog
dotnet add package Polly
dotnet add package Polly.Extensions
```

</step>
</procedure>

---

### Étape 2 : Implémentation du Retry et du Backoff {id="tp-step-2"}

L'objectif est de ne pas échouer si le service `Pricing` rencontre une micro-coupure.

<procedure>
<step title="Configuration du Retry">
Créez une classe `PricingClient` qui contient un pipeline Polly. Ce pipeline doit tenter 3 réessais avec un délai exponentiel.
</step>
<step title="Code de base">
Implémentez la méthode `GetPriceAsync` qui simule l'appel HTTP.
</step>
</procedure>

**Énoncé intermédiaire :**
Le code doit afficher dans la console chaque tentative de réessai.

---

### Étape 3 : Ajout du Circuit Breaker et du Fallback {id="tp-step-3"}

Nous voulons maintenant éviter de saturer le service si celui-ci tombe complètement en panne et proposer un prix par
défaut (Fallback).

**Spécifications :**

- Si 2 erreurs consécutives surviennent, le circuit s'ouvre pendant 30 secondes.
- En cas d'échec total ou de circuit ouvert, le prix retourné doit être "99.99" (Prix de secours).

---

### Étape 4 : Assemblage final et Test {id="tp-step-4"}

Assemblez les politiques dans le bon ordre : Fallback -> Circuit Breaker -> Retry.

```mermaid
sequenceDiagram
    participant C as Catalog
    participant P as Polly Pipeline
    participant API as Pricing API
    C ->> P: Demande de prix
    P ->> API: Tentative 1
    API -->> P: Erreur 500
    Note over P: Attente (Retry)
    P ->> API: Tentative 2
    API -->> P: Erreur 500
    Note over P: Seuil atteint
    P -->> P: Ouverture Circuit
    P -->> C: Retour Fallback (99.99)
```

---

### Correction du TP {collapsible='true'}

Voici l'implémentation complète et documentée du service résilient.

```c#
using System.Net;
using Polly;
using Polly.CircuitBreaker;
using Polly.Fallback;
using Polly.Retry;

namespace ResilientCatalog;

// 1. Définition de la réponse
public record PriceResponse(double Amount, string Currency, bool IsFallback);

public class PricingClient
{
    private readonly ResiliencePipeline<PriceResponse> _pipeline;

    public PricingClient()
    {
        // 2. Configuration du Fallback (Plan B)
        var fallbackOptions = new FallbackStrategyOptions<PriceResponse>
        {
            ShouldHandle = new PredicateBuilder<PriceResponse>()
                .Handle<Exception>()
                .HandleResult(r => r == null),
            FallbackAction = args => 
            {
                Console.WriteLine("--- FALLBACK: Utilisation du prix par défaut ---");
                return Outcome.FromResultAsValue(new PriceResponse(99.99, "EUR", true));
            }
        };

        // 3. Configuration du Circuit Breaker
        var cbOptions = new CircuitBreakerStrategyOptions<PriceResponse>
        {
            ShouldHandle = new PredicateBuilder<PriceResponse>().Handle<Exception>(),
            MinimumThroughput = 2,
            BreakDuration = TimeSpan.FromSeconds(30),
            OnOpened = args => { 
                Console.WriteLine("!!! CIRCUIT OUVERT (Panne détectée) !!!"); 
                return default; 
            },
            OnClosed = args => { 
                Console.WriteLine(">>> CIRCUIT FERMÉ (Retour à la normale) <<<"); 
                return default; 
            }
        };

        // 4. Configuration du Retry
        var retryOptions = new RetryStrategyOptions<PriceResponse>
        {
            ShouldHandle = new PredicateBuilder<PriceResponse>().Handle<Exception>(),
            MaxRetryAttempts = 3,
            BackoffType = DelayBackoffType.Exponential,
            BaseDelay = TimeSpan.FromSeconds(1),
            OnRetry = args => {
                Console.WriteLine($"Tentative de réessai n°{args.AttemptNumber + 1}...");
                return default;
            }
        };

        // 5. Assemblage du Pipeline (L'ordre est crucial !)
        _pipeline = new ResiliencePipelineBuilder<PriceResponse>()
            .AddFallback(fallbackOptions)    // Extérieur
            .AddCircuitBreaker(cbOptions)    // Milieu
            .AddRetry(retryOptions)          // Intérieur
            .Build();
    }

    public async Task<PriceResponse> GetPriceAsync(int productId)
    {
        return await _pipeline.ExecuteAsync(async token =>
        {
            // Simulation d'un appel API qui échoue aléatoirement
            Random rand = new Random();
            int chance = rand.Next(1, 10);

            Console.WriteLine($"Appel API pour le produit {productId}...");
            
            if (chance > 3) // 70% de chance d'échec
            {
                throw new HttpRequestException("Erreur 500: Service Indisponible");
            }

            return new PriceResponse(25.50, "EUR", false);
        });
    }
}

// Programme Principal
public class Program 
{
    public static async Task Main()
    {
        var client = new PricingClient();
        
        for (int i = 0; i < 10; i++)
        {
            var price = await client.GetPriceAsync(101);
            Console.WriteLine($"Résultat: {price.Amount} {price.Currency} " +
                              $"(Fallback: {price.IsFallback})");
            Console.WriteLine("---------------------------------------------");
            await Task.Delay(500); // Petite pause entre les demandes
        }
    }
}
```

#### Explications de la correction :

1. **L'ordre des politiques :** Nous avons placé le `Fallback` tout en haut. Cela signifie que peu importe ce qui échoue
   en dessous (que ce soit une exception réseau ou un circuit ouvert), le Fallback capturera l'erreur pour renvoyer le
   prix par défaut de 99.99.
2. **Le Circuit Breaker :** Placé juste au-dessus du `Retry`, il surveille les échecs globaux. Si le Retry échoue 3
   fois, cela compte comme 1 échec pour le Circuit Breaker. Une fois le seuil atteint, il bloque les futurs appels,
   évitant de lancer des cycles de Retry inutiles.
3. **Le Retry :** C'est la couche la plus proche de l'appel réel. Il gère les fautes transitoires rapidement.
4. **IsFallback :** Notez l'ajout d'un booléen dans la réponse pour informer l'interface utilisateur que le prix affiché
   n'est pas le prix réel "en direct", ce qui est une bonne pratique d'UX (Expérience Utilisateur).

## Conclusion et auto-évaluation

Nous voici au terme de ce module consacré à Polly et à la conception d'applications résilientes. Vous avez franchi une
étape cruciale dans votre parcours de développeur : vous ne concevez plus seulement des applications qui "marchent",
mais des systèmes capables de survivre aux imprévus.

La maîtrise du **Retry**, du **Circuit Breaker** et du **Fallback** vous permet de construire des microservices
robustes, capables de s'auto-réparer ou de se protéger en cas de surcharge. Rappelez-vous que la résilience n'est pas un
luxe, mais une nécessité dans un monde où les dépendances réseaux sont omniprésentes. Continuez à appliquer le principe
du "Design for Failure" dans vos futurs projets pour garantir une haute disponibilité et une expérience utilisateur sans
faille.

---

### Auto-évaluation {id="evaluation-resilience"}

Testez vos connaissances sur la résilience avec Polly à travers ces questions. Prenez le temps de répondre avant de
consulter les corrections.

#### Questions à Choix Multiple (QCM)

1. Quel est l'objectif principal du mécanisme de "Jitter" dans une stratégie de Retry ?
    - A. Augmenter le nombre de tentatives de réessai.
    - B. Réduire la consommation mémoire de Polly.
    - C. Éviter que de nombreux clients ne réessayent tous exactement en même temps.
    - D. Déterminer si une erreur est fatale ou transitoire.

2. Dans quel état se trouve un Circuit Breaker lorsqu'il laisse passer une seule requête de test pour vérifier si le
   service est rétabli ?
    - A. Closed
    - B. Half-Open
    - C. Open
    - D. Testing

3. Quel est l'ordre recommandé pour empiler les politiques dans un Resilience Pipeline (de l'extérieur vers l'
   intérieur) ?
    - A. Retry -> Circuit Breaker -> Fallback
    - B. Circuit Breaker -> Retry -> Fallback
    - C. Fallback -> Retry -> Circuit Breaker
    - D. Fallback -> Circuit Breaker -> Retry

4. Que se passe-t-il techniquement lorsqu'un client appelle un service alors que le Circuit Breaker est dans l'état "
   Open" ?
    - A. La requête est mise en file d'attente jusqu'à la fermeture du circuit.
    - B. Polly lève immédiatement une `BrokenCircuitException` sans tenter l'appel.
    - C. Le système attend le timeout configuré avant de renvoyer une erreur.
    - D. L'appel est redirigé automatiquement vers un serveur de secours sans configuration supplémentaire.

5. Quelle nouveauté majeure apporte Polly v8 par rapport aux versions précédentes ?
    - A. L'obligation d'utiliser des bases de données SQL.
    - B. La suppression complète du pattern Fallback.
    - C. Une API unifiée utilisant le `ResiliencePipelineBuilder` et de meilleures performances.
    - D. La possibilité d'exécuter du code uniquement en mode synchrone.

#### Questions ouvertes

1. Expliquez la différence entre une erreur "transitoire" et une erreur "fatale", et donnez un exemple pour chaque.
2. Pourquoi est-il déconseillé de placer une politique de Retry à l'extérieur d'une politique de Circuit Breaker ?
3. À quoi sert le paramètre `MinimumThroughput` dans la configuration d'un Circuit Breaker ?

---

### Correction de l'auto-évaluation {collapsible="true"}

#### Réponses au QCM

1. **Réponse C** : Le Jitter ajoute un délai aléatoire pour éviter le phénomène de "Thundering Herd" (troupeau
   rugissant).
2. **Réponse B** : L'état **Half-Open** est l'état de transition où le système teste la santé du service distant.
3. **Réponse D** : **Fallback -> Circuit Breaker -> Retry**. Le Fallback doit être le plus à l'extérieur pour capturer
   toutes les erreurs finales.
4. **Réponse B** : Le but du circuit ouvert est de protéger le système en bloquant immédiatement (fail-fast) les appels
   inutiles.
5. **Réponse C** : Polly v8 a été réécrit pour être plus performant (moins d'allocations) et propose une syntaxe de
   pipeline plus cohérente.

#### Réponse à la question ouverte 1

Une erreur transitoire est un échec temporaire qui a de fortes chances de disparaître si l'on réessaie rapidement (ex:
une micro-coupure réseau ou un timeout léger). Une erreur fatale est un échec définitif qui ne sera pas résolu par un
réessai (ex: une erreur 404 "Not Found", une erreur de syntaxe SQL ou un problème d'authentification).

#### Réponse à la question ouverte 2

Si le Retry est à l'extérieur, il va tenter de relancer l'opération plusieurs fois. Si le Circuit Breaker (à
l'intérieur) est ouvert, chaque tentative de réessai sera bloquée individuellement. Cela consomme des ressources pour
rien. En mettant le Circuit Breaker à l'extérieur du Retry, on bloque la série de tentatives dès le départ si on sait
que le service est en panne.

#### Réponse à la question ouverte 3

Le `MinimumThroughput` définit le nombre minimal d'appels requis avant que le Circuit Breaker ne commence à calculer le
taux d'échec. Cela évite que le circuit ne s'ouvre de manière intempestive (par exemple, si le tout premier appel
échoue, le taux d'échec est de 100%, mais ce n'est pas statistiquement représentatif d'une panne majeure).

```c#
// Exemple d'utilisation
var options = new CircuitBreakerStrategyOptions
{
    // Attend d'avoir au moins 10 appels avant de prendre une décision
    MinimumThroughput = 10, 
    FailureRatio = 0.5, // Ouvre si 50% d'échecs
    BreakDuration = TimeSpan.FromSeconds(30)
};
```