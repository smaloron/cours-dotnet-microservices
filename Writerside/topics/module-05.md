# API Gateway avec YARP

Imaginez que vous gérez un immense complexe hôtelier composé de plusieurs bâtiments spécialisés : un bâtiment pour les
chambres, un pour le spa, un pour les restaurants et un pour les activités sportives. Si chaque client devait trouver
lui-même le chemin vers chaque bâtiment, demander les clés à chaque entrée et vérifier les horaires d'ouverture
individuellement, le séjour deviendrait vite un cauchemar logistique.

C'est ici qu'intervient la réception centrale. Le client ne s'adresse qu'à un seul comptoir. Le réceptionniste vérifie
l'identité du client, lui remet un pass unique et le dirige vers le bon bâtiment. Si le spa est complet, il propose une
alternative. Si un bâtiment est en travaux, il redirige les clients en toute transparence.

En développement logiciel, c'est exactement le rôle d'une **API Gateway** (Passerelle d'Interface de Programmation).
Dans une architecture microservices, vos services sont comme ces bâtiments spécialisés. Sans passerelle, votre
application front-end (le client) doit connaître l'adresse de chaque service, gérer la sécurité pour chacun d'eux et
subir la complexité de leur déploiement.

Ce module est dédié à **YARP (Yet Another Reverse Proxy)**. Développé par Microsoft, YARP est une bibliothèque haute
performance qui vous permet de construire votre propre passerelle en C#. Contrairement à des solutions "boîte noire",
YARP s'intègre directement dans l'écosystème .NET, vous offrant une flexibilité totale pour router, sécuriser et
transformer le trafic de vos applications.

### Objectifs du module

Au terme de ce module vous serez capable de :

- Concevoir l'architecture d'une passerelle API pour un écosystème microservices.
- Configurer des routes et des clusters de serveurs de manière statique et dynamique.
- Manipuler les requêtes et les réponses HTTP à la volée grâce aux transformations.
- Implémenter des stratégies de répartition de charge (Load Balancing) pour garantir la disponibilité.
- Sécuriser vos microservices en centralisant l'authentification et les limites de débit (Rate Limiting).
- Superviser le trafic de votre infrastructure grâce aux outils d'observabilité.

## 1. Introduction et Architecture de YARP

Ce premier chapitre pose les bases de la compréhension des passerelles API. Nous allons découvrir pourquoi Microsoft a
ressenti le besoin de créer un nouvel outil et comment il se situe par rapport aux solutions existantes sur le marché.

### L'utilité de comprendre l'architecture de la passerelle

Avant de plonger dans le code, il est crucial de comprendre la topologie de votre réseau. Une passerelle mal configurée
peut devenir un goulot d'étranglement (bottleneck) ou un point de défaillance unique (Single Point of Failure).
Comprendre l'architecture de YARP vous permet de concevoir des systèmes robustes et évolutifs.

### Analogie : L'aiguilleur du ciel

Imaginez un aéroport international. Si chaque pilote devait appeler directement les autres avions pour savoir où
atterrir, le chaos serait immédiat. L'aiguilleur du ciel (la Gateway) centralise toutes les communications. Il connaît
la disponibilité des pistes (services), l'urgence des vols (priorisation) et s'assure que chaque avion (requête) arrive
à la bonne porte (destination) en toute sécurité.

---

### 1.1 Pourquoi YARP ?

#### Le problème historique

Pendant longtemps, les développeurs .NET utilisaient **Ocelot** pour leurs passerelles. Cependant, avec l'évolution de
.NET Core vers des performances extrêmes, Microsoft a eu besoin d'un outil capable de gérer des charges massives (comme
celles de Bing ou Microsoft 365) tout en étant facilement personnalisable en C#.

Comment intégrer une logique métier complexe dans un proxy sans apprendre le langage de configuration complexe de Nginx
ou de HAProxy ? C'est le défi auquel répond YARP.

#### Présentation de YARP

**YARP** signifie **Yet Another Reverse Proxy** (Encore un autre proxy inverse). C'est une bibliothèque logicielle, et
non un serveur autonome. Cela signifie que votre Gateway est un projet ASP.NET Core classique dans lequel vous installez
un package NuGet.

<deflist>
<def title="Reverse Proxy (Proxy Inverse)">
Un serveur qui se place devant des serveurs web et transmet les requêtes des clients à ces serveurs. Il est utilisé pour l'équilibrage de charge, la sécurité et l'accélération web.
</def>
<def title="NuGet">
Le gestionnaire de paquets officiel pour .NET, permettant de partager et de consommer du code réutilisable.
</def>
</deflist>

#### Comparaison des solutions

| Caractéristique  | YARP        | Ocelot        | Nginx / Kong      |
|------------------|-------------|---------------|-------------------|
| Langage          | C# / .NET   | C# / .NET     | C / Lua           |
| Performance      | Très Haute  | Moyenne       | Extrême           |
| Personnalisation | Via code C# | Configuration | Scripts / Plugins |
| Intégration      | Native .NET | Native .NET   | Infrastructure    |

#### Exemple : Création d'un projet Gateway de base

<procedure title="Initialisation d'une Gateway YARP">
<step>Créer un projet ASP.NET Core Vide (Empty).</step>
<step>Ajouter le package NuGet : <code>Yarp.ReverseProxy</code>.</step>
<step>Modifier le fichier <code>Program.cs</code> pour enregistrer les services.</step>
</procedure>

```c#
var builder = WebApplication.CreateBuilder(args);

// Ajouter les services YARP à partir de la configuration appsettings
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

var app = builder.Build();

// Mapper les routes de la passerelle
app.MapReverseProxy();

app.Run();
```

#### Exercice rapide 1

**Question :** Pourquoi préférer YARP à une solution comme Nginx si vous travaillez dans une équipe de développeurs
exclusivement C# ?

#### Correction exercice 1 {collapsible='true'}

L'utilisation de YARP permet à l'équipe de maintenir la passerelle avec le même langage (C#) et les mêmes outils (Visual
Studio, typage fort, tests unitaires) que leurs microservices. Il n'est pas nécessaire d'apprendre une syntaxe de
configuration tierce ou un nouveau langage de script, ce qui réduit la courbe d'apprentissage et facilite la
personnalisation via l'injection de dépendances.

---

### 1.2 Le rôle de la Gateway

#### Une histoire de point d'entrée

Imaginez une API de commerce électronique. Sans Gateway, votre application mobile doit gérer :

- L'URL du service `Catalogue` sur le port 5001.
- L'URL du service `Panier` sur le port 5002.
- L'URL du service `Paiement` sur le port 5003.

Si vous décidez de découper le service `Catalogue` en deux, vous cassez l'application mobile. La Gateway résout ce
problème en offrant une **abstraction**.

#### Architecture visuelle de la Gateway

```mermaid
graph TD
    subgraph Clients
        Mobile[App Mobile]
        Web[App Web]
    end

    subgraph "API Gateway (YARP)"
        Gateway[Passerelle Unique : Port 80/443]
    end

    subgraph "Microservices Interne"
        S1[Service Catalogue]
        S2[Service Panier]
        S3[Service Paiement]
    end

    Mobile --> Gateway
    Web --> Gateway
    Gateway -->|/catalog| S1
    Gateway -->|/cart| S2
    Gateway -->|/pay| S3
```

#### Avantages clés

1. **Sécurité Périmétrique** : On ne laisse passer que les requêtes autorisées au niveau de la Gateway.
2. **SSL Termination** : On gère les certificats HTTPS uniquement sur la Gateway, les échanges internes peuvent rester
   en HTTP pour plus de rapidité.
3. **Abstraction de la topologie** : Les services peuvent changer d'adresse ou de port sans que le client ne le sache.

---

### 1.3 Concepts Clés (Routes, Clusters, Destinations)

YARP fonctionne sur une architecture à trois niveaux. Pour comprendre comment une requête est traitée, il faut maîtriser
ces trois définitions.

#### Définition des concepts

<deflist>
<def title="Routes">
Définit la règle de correspondance. "Si l'URL commence par /api/v1/products, alors cette route est choisie".
</def>
<def title="Clusters">
Représente un groupe de services capables de répondre à une route. Un cluster contient une ou plusieurs destinations.
</def>
<def title="Destinations">
L'adresse réelle (IP ou nom d'hôte) d'une instance spécifique d'un microservice.
</def>
</deflist>

#### Exemple de configuration conceptuelle

```mermaid
graph TD
    R[Route: /api/orders/*] --> C[Cluster: OrdersServiceCluster]
    C --> D1[Dest: 10.0.0.5:8080]
    C --> D2[Dest: 10.0.0.6:8080]
```

#### Exemple de code (Configuration JSON)

Voici comment ces concepts se traduisent dans votre fichier `appsettings.json`.

```json
{
  "ReverseProxy": {
    "Routes": {
      "order_route": {
        "ClusterId": "orders_cluster",
        "Match": {
          "Path": "/api/orders/{**catch-all}"
        }
      }
    },
    "Clusters": {
      "orders_cluster": {
        "Destinations": {
          "instance_1": {
            "Address": "http://orders-service-01:80/"
          }
        }
      }
    }
  }
}
```

#### Exercice rapide 2

**Énoncé :** Dans la configuration ci-dessus, identifiez quel élément permet de faire le lien entre la requête entrante
et le groupe de serveurs.

#### Correction exercice 2 {collapsible='true'}

C'est le **ClusterId** (ici "orders_cluster"). Il est présent dans la définition de la route pour indiquer vers quel
cluster de serveurs la requête correspondante doit être envoyée.

---

### Exercice de synthèse du chapitre {id="exercice-de-synth-se-du-chapitre_1"}

**Objectif :** Concevoir la structure théorique d'une Gateway pour une plateforme de streaming.

**Contexte :**
Vous avez deux services :

1. Un service `Users` (Destinations : `http://srv-auth:5000`) accessible via l'URL `/accounts/*`.
2. Un service `Videos` (Destinations : `http://srv-video-1:7000` et `http://srv-video-2:7000`) accessible via l'URL
   `/watch/*`.

**Travail à faire :**
Rédigez le fichier de configuration `appsettings.json` correspondant pour YARP.

#### Correction exercice de synthèse {collapsible='true' id="correction-exercice-de-synth-se_1"}

```json
{
  "ReverseProxy": {
    "Routes": {
      "user_route": {
        "ClusterId": "users_cluster",
        "Match": {
          "Path": "/accounts/{**remainder}"
        }
      },
      "video_route": {
        "ClusterId": "videos_cluster",
        "Match": {
          "Path": "/watch/{**remainder}"
        }
      }
    },
    "Clusters": {
      "users_cluster": {
        "Destinations": {
          "auth_srv": {
            "Address": "http://srv-auth:5000/"
          }
        }
      },
      "videos_cluster": {
        "Destinations": {
          "video_node_1": {
            "Address": "http://srv-video-1:7000/"
          },
          "video_node_2": {
            "Address": "http://srv-video-2:7000/"
          }
        }
      }
    }
  }
}
```

---

### Conclusion

Nous avons découvert que YARP est une solution flexible et performante, parfaitement intégrée à l'écosystème .NET. En
utilisant les concepts de **Routes**, **Clusters** et **Destinations**, nous pouvons créer une couche d'abstraction
puissante entre nos clients et nos microservices. Dans le prochain chapitre, nous verrons comment affiner ce routage et
gérer des configurations plus complexes.

## 2. Configuration et Routage

Dans ce chapitre, nous allons apprendre à piloter YARP. La configuration est le cerveau de votre passerelle : c'est elle
qui décide quelle requête mérite d'être transmise et vers quel service elle doit être dirigée.

### L'importance d'une configuration flexible

Une passerelle figée est une passerelle fragile. Dans un environnement moderne (Cloud, Docker, Kubernetes), les services
apparaissent et disparaissent, leurs adresses changent, et les règles de sécurité évoluent. Savoir configurer YARP, que
ce soit de manière statique pour la simplicité ou dynamique pour l'agilité, est une compétence fondamentale.

### Analogie : Le système de tri postal

Imaginez un immense centre de tri de courrier.

- Le **Routage Statique** est comme les étagères fixes : "Tout ce qui est pour la ville A va dans le bac 1". C'est
  simple et efficace pour ce qui ne change jamais.
- Le **Routage Dynamique** est comme un système automatisé avec des scanners : il lit le code-barres, vérifie en temps
  réel dans une base de données si le destinataire a déménagé, et dirige le colis vers le bon tapis roulant.

---

### 2.1 Configuration Statique (appsettings.json)

#### L'histoire de la route précise

Au début, on se contente de dire : "Si l'URL contient /api, envoie tout là-bas". Mais que se passe-t-il si vous avez une
version mobile qui nécessite un format différent, ou si vous voulez limiter certaines routes aux requêtes `POST`
uniquement ?

#### Présentation de la notion

La configuration statique se base sur le fichier `appsettings.json`. YARP utilise un système de "Matching" (
correspondance) puissant.

<tabs>
<tab title="Correspondance par Chemin (Path)">
C'est la méthode la plus courante. On utilise des modèles de routes ASP.NET Core.

```json
"Match": {
  "Path": "/api/products/{id}"
}
```

</tab>
<tab title="Correspondance par En-tête (Headers)">
Vous pouvez router une requête selon la présence ou la valeur d'un Header HTTP (ex: `X-Api-Version`).

```json
"Match": {
  "Path": "/api/orders/{**catch-all}",
  "Headers": [
    {
      "Name": "X-Mobile-Client",
      "Values": ["True"],
      "Mode": "ExactHeader"
    }
  ]
}
```

</tab>
<tab title="Correspondance par Méthode">
Limiter une route aux requêtes `GET` ou `POST`.

```json
"Match": {
  "Path": "/api/admin/{**all}",
  "Methods": ["POST", "DELETE"]
}
```

</tab>
</tabs>

#### Documentation des critères de correspondance

- `Path` : Utilise la syntaxe standard de routage .NET. `{**catch-all}` capture tout le reste de l'URL.
- `Hosts` : Permet de router selon le nom de domaine (ex: `api.monsite.com` vs `admin.monsite.com`).
- `Methods` : Un tableau de chaînes (GET, POST, PUT, etc.).
- `Headers` : Permet de filtrer selon des métadonnées de la requête.

#### Exemple complet : Priorité des routes

YARP évalue les routes dans l'ordre de leur déclaration ou selon une propriété `Order`. Plus le chiffre est petit, plus
la priorité est haute.

#### Exercice rapide 3

**Énoncé :** Écrivez une règle de correspondance pour une route qui n'accepte que les requêtes `PUT` sur le chemin
`/api/update-profile`.

#### Correction exercice 3 {collapsible='true'}

```json
"update_profile_route": {
  "ClusterId": "user_service",
  "Match": {
    "Path": "/api/update-profile",
    "Methods": ["PUT"]
  }
}
```

---

### 2.2 Configuration Dynamique (C#)

#### Quand le fichier JSON ne suffit plus

Imaginez que vous gérez un système de "SaaS" (Software as a Service). Chaque fois qu'un nouveau client s'inscrit, il
reçoit son propre microservice avec une URL unique. Vous n'allez pas redémarrer votre Gateway pour modifier le fichier
`appsettings.json` manuellement à chaque fois !

#### Présentation de la notion

YARP permet de fournir la configuration via du code C# en implémentant l'interface `IProxyConfigProvider`. Cela permet
de charger les routes et les clusters depuis une base de données PostgreSQL ou un service de découverte (comme Consul).

#### Diagramme de fonctionnement dynamique

```mermaid
sequenceDiagram
    participant DB as Base de Données / API
    participant Provider as CustomProxyConfigProvider
    participant YARP as Moteur YARP

    YARP->>Provider: GetConfig()
    Provider->>DB: Récupérer les routes actives
    DB-->>Provider: Liste des routes et destinations
    Provider-->>YARP: Retourne IProxyConfig
    Note over YARP: Mise à jour du routage à chaud
```

#### Exemple de structure d'un Provider

```c#
public class MyDynamicProvider : IProxyConfigProvider
{
    // Cette méthode est appelée par YARP pour obtenir la config
    public IProxyConfig GetConfig()
    {
        var routes = new[] {
            new RouteConfig {
                RouteId = "dynamic_route",
                ClusterId = "dynamic_cluster",
                Match = new RouteMatch { Path = "/dynamic/{**catch-all}" }
            }
        };

        var clusters = new[] {
            new ClusterConfig {
                ClusterId = "dynamic_cluster",
                Destinations = new Dictionary<string, DestinationConfig> {
                    { "dest1", new DestinationConfig { 
                        Address = "https://localhost:10000" } 
                    }
                }
            }
        };

        return new MyProxyConfig(routes, clusters);
    }
}
```

#### Exercice rapide 4

**Question :** Quel est l'avantage principal d'utiliser `IProxyConfigProvider` par rapport au fichier
`appsettings.json` ?

#### Correction exercice 4 {collapsible='true'}

L'avantage principal est la capacité de mettre à jour la configuration du proxy en temps réel (à chaud) sans redémarrer
l'application, en allant chercher les données dans une source externe (base de données, API de service discovery, etc.).

---

### 2.3 Gestion des Multi-environnements

#### Passer du bac à sable au stade olympique

En développement, vos services tournent sur `localhost`. En production, ils tournent sur des adresses IP privées ou des
noms d'hôtes complexes dans un cluster Docker.

#### Présentation de la notion

ASP.NET Core possède un mécanisme natif pour gérer cela : les fichiers `appsettings.Development.json` et
`appsettings.Production.json`. YARP s'appuie sur cette fonctionnalité.

<tip>
Utilisez toujours des variables d'environnement pour surcharger les adresses des destinations lors du déploiement avec Docker.
</tip>

#### Exemple de surcharge par environnement

```json
// appsettings.Development.json
{
  "ReverseProxy": {
    "Clusters": {
      "catalog_cluster": {
        "Destinations": {
          "dev_instance": {
            "Address": "http://localhost:5001"
          }
        }
      }
    }
  }
}
```

---

### Exercice de synthèse du chapitre

**Objectif :** Créer une configuration de Gateway hybride.

**Scénario :**
Vous devez configurer une Gateway qui :

1. Redirige les requêtes `GET` de `/api/v1/inventory` vers `http://inventory-readonly:80`.
2. Redirige les requêtes `POST` de `/api/v1/inventory` vers `http://inventory-write:80`.
3. Toutes les autres requêtes vers `/api/v1/inventory` doivent recevoir une erreur (non géré par le proxy).

**Travail à faire :** Proposez la section `Routes` et `Clusters` du fichier JSON.

#### Correction exercice de synthèse {collapsible='true'}

```json
{
  "ReverseProxy": {
    "Routes": {
      "inventory_read": {
        "ClusterId": "cluster_read",
        "Match": {
          "Path": "/api/v1/inventory",
          "Methods": [
            "GET"
          ]
        }
      },
      "inventory_write": {
        "ClusterId": "cluster_write",
        "Match": {
          "Path": "/api/v1/inventory",
          "Methods": [
            "POST"
          ]
        }
      }
    },
    "Clusters": {
      "cluster_read": {
        "Destinations": {
          "srv1": {
            "Address": "http://inventory-readonly:80"
          }
        }
      },
      "cluster_write": {
        "Destinations": {
          "srv1": {
            "Address": "http://inventory-write:80"
          }
        }
      }
    }
  }
}
```

---

### Conclusion

La configuration est le socle de votre API Gateway. Qu'elle soit statique dans un fichier JSON ou dynamique via du code
C#, elle permet de définir précisément comment le trafic doit circuler. Nous avons maintenant une porte d'entrée
fonctionnelle, mais que se passe-t-il si nous voulons modifier la requête avant qu'elle n'atteigne le service ? C'est ce
que nous verrons dans le prochain chapitre sur les **Transformations**.

## 3. Transformations (Request & Response Manipulation)

Ce chapitre traite de l'art de modifier les messages HTTP pendant qu'ils transitent par la passerelle. La Gateway ne se
contente pas de "passer le plat", elle peut aussi changer la présentation, ajouter des épices ou retirer des ingrédients
indésirables.

### Pourquoi transformer les requêtes et les réponses ?

Dans un monde idéal, tous vos microservices parleraient exactement le même langage que vos clients. Dans la réalité, vos
services internes ont souvent des structures d'URL différentes, ou nécessitent des métadonnées (comme l'ID d'un
utilisateur) que le client ne possède pas. De même, pour des raisons de sécurité, vous ne voulez pas que vos services
internes révèlent trop d'informations techniques dans leurs réponses.

### Analogie : Le traducteur et le correcteur de protocole

Imaginez un diplomate français se rendant à une conférence internationale.

- À l'entrée (Request), un traducteur prend son discours et l'adapte au protocole de la conférence, en ajoutant les
  titres honorifiques nécessaires (Headers) et en simplifiant certaines tournures (Path rewrite).
- À la sortie (Response), le secrétariat relit le compte-rendu pour s'assurer qu'aucune information confidentielle sur
  les coulisses de l'ambassade n'a filtré (Header removal).

YARP est ce traducteur/correcteur infatigable.

---

### 3.1 Transformations de Requête (Path et Headers)

#### Le problème du préfixe

Souvent, pour router vers un service, vous utilisez un préfixe comme `/api/orders`. Cependant, le microservice "Orders"
à l'intérieur de votre réseau ne connaît pas ce préfixe, il s'attend à recevoir des requêtes directement sur `/v1/list`.

#### Présentation de la notion

YARP permet de manipuler le chemin (Path) et les en-têtes (Headers) de la requête avant qu'elle ne soit envoyée à la
destination.

<tabs>
<tab title="Manipulation de Path">
Vous pouvez supprimer ou ajouter des segments d'URL.

```json
"transforms": [
{"PathRemovePrefix": "/api/orders"},
{"PathPrefix": "/internal/v1" }
]
```

</tab>
<tab title="Injection de Headers">
Ajouter des informations pour le service de destination, comme un identifiant de corrélation pour le suivi des logs.

```json
"transforms": [
{
"RequestHeader": "X-Correlation-ID",
"Append": "{Guid.NewGuid()}"
}
]
```

</tab>
</tabs>

#### Documentation des transformations courantes

- `PathPrefix` : Ajoute une chaîne au début du chemin.
- `PathRemovePrefix` : Supprime une chaîne si elle est présente au début.
- `RequestHeader` : Définit, ajoute ou supprime un en-tête de requête.
- `X-Forwarded-For` : (Activé par défaut) Transmet l'adresse IP d'origine du client.

#### Exemple : Masquer la structure interne

Si le client appelle `GET /catalog/items/5`, YARP peut transformer cela en `GET /items/5` pour le microservice
Catalogue.

#### Exercice rapide 5

**Énoncé :** Configurez une transformation pour supprimer le préfixe `/gateway/v2` de l'URL entrante avant de passer la
requête au service.

#### Correction exercice 5 {collapsible='true'}

```json
"transforms": [
{"PathRemovePrefix": "/gateway/v2"}
]
```

---

### 3.2 Transformations de Réponse (Sécurité et Nettoyage)

#### L'indiscrétion des serveurs

Par défaut, de nombreux serveurs web ajoutent des en-têtes comme `Server: Kestrel` ou `X-Powered-By: ASP.NET`. Ces
informations sont des cadeaux pour des attaquants potentiels qui cherchent à connaître les failles de versions
spécifiques de vos technologies.

#### Présentation de la notion

La Gateway peut intercepter la réponse du microservice et la nettoyer avant qu'elle n'atteigne le client final.

```mermaid
sequenceDiagram
    participant S as Microservice
    participant G as Gateway (YARP)
    participant C as Client
    
    S->>G: HTTP 200 (Header: Server: Kestrel)
    Note over G: Transformation: Remove Header 'Server'
    G->>C: HTTP 200 (Header: vide)
```

#### Documentation des syntaxes de réponse

- `ResponseHeader` : Permet d'ajouter ou de modifier un en-tête de réponse (ex: ajouter une politique de sécurité
  `Content-Security-Policy`).
- `ResponseHeaderRemove` : Supprime un en-tête renvoyé par le service interne.

#### Exemple : Injecter des en-têtes de sécurité

Il est plus simple de configurer les règles CORS (Cross-Origin Resource Sharing) une seule fois sur la Gateway que sur
chaque microservice.

#### Exercice rapide 6

**Énoncé :** Écrivez une transformation de réponse pour supprimer l'en-tête technique `X-AspNet-Version`.

#### Correction exercice 6 {collapsible='true'}

```json
"transforms": [
{"ResponseHeaderRemove": "X-AspNet-Version"}
]
```

---

### 3.3 Transformations Personnalisées (C#)

#### Sortir des sentiers battus

Parfois, une simple règle JSON ne suffit pas. Par exemple, vous voulez extraire l'ID de l'utilisateur d'un jeton JWT et
le passer dans un en-tête spécifique `X-User-ID` au microservice.

#### Présentation de la notion

Puisque YARP est une bibliothèque .NET, vous pouvez écrire du code C# pour manipuler la requête.

<procedure title="Créer une transformation personnalisée">
<step>Accéder à l'objet <code>AddReverseProxy()</code> dans <code>Program.cs</code>.</step>
<step>Utiliser la méthode <code>AddTransforms</code>.</step>
<step>Accéder au contexte de la requête via <code>transformContext.HttpContext</code>.</step>
</procedure>

```c#
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"))
    .AddTransforms(builderContext =>
    {
        // Cette règle s'applique à toutes les routes
        builderContext.AddRequestTransform(transformContext =>
        {
            // Ajouter un header basé sur l'heure actuelle
            transformContext.ProxyRequest.Headers.Add(
                "X-Proxy-Timestamp", 
                DateTime.UtcNow.ToString("O")
            );
            return ValueTask.CompletedTask;
        });
    });
```

---

### Exercice de synthèse du chapitre

**Objectif :** Créer une passerelle "propre" et sécurisée.

**Contexte :**
Votre microservice interne s'attend à recevoir des requêtes sur `/internal/data`. Le client utilise `/api/data`. De
plus, le service interne renvoie un en-tête `Internal-Trace-ID` que vous devez absolument masquer au client.

**Travail à faire :** Rédigez la section `transforms` complète pour cette route.

#### Correction exercice de synthèse {collapsible='true'}

```json
"route_data": {
"ClusterId": "data_cluster",
"Match": {"Path": "/api/data/{**all}"},
"Metadata": {"Operation": "FetchData"},
"Transforms": [
{"PathRemovePrefix": "/api/data"},
{"PathPrefix": "/internal/data" },
{"ResponseHeaderRemove": "Internal-Trace-ID"},
{"ResponseHeader": "X-Gateway-Name", "Set": "MainGateway"}
]
}
```

---

### Conclusion

Les transformations font de YARP bien plus qu'un simple routeur : elles en font un véritable médiateur. En centralisant
la manipulation des requêtes et réponses, vous gardez vos microservices simples et focalisés sur leur métier. Prochaine
étape : assurer que notre Gateway puisse distribuer le travail entre plusieurs instances d'un même service avec le *
*Load Balancing**.

## 4. Load Balancing et Haute Disponibilité

Dans ce chapitre, nous allons transformer notre passerelle en un gestionnaire de trafic intelligent. Il ne suffit pas de
savoir où envoyer une requête, il faut savoir vers quelle instance de service l'envoyer pour optimiser les performances
et garantir que l'application reste en ligne même si un serveur tombe en panne.

### L'intérêt de la répartition de charge

Un service qui tourne sur une seule machine est un service vulnérable. Si cette machine sature ou redémarre, votre
application s'arrête. La solution consiste à multiplier les instances de vos services. Cependant, cela crée un nouveau
problème : comment choisir laquelle appeler ? C'est le rôle du **Load Balancing** (équilibrage de charge).

### Analogie : Les caisses d'un supermarché

Imaginez un supermarché un samedi après-midi.

- Si tous les clients vont à la caisse n°1, le système s'effondre alors que les autres caissiers ne font rien.
- Un gestionnaire de file d'attente (la Gateway) dirige les clients :
    - Soit un par un vers chaque caisse à tour de rôle (**Round Robin**).
    - Soit vers la caisse qui a la file la plus courte (**Least Requests**).
    - Soit il vérifie d'abord si un caissier n'est pas parti en pause (**Health Checks**).

---

### 4.1 Algorithmes de Load Balancing

#### Le problème du serveur surchargé

Si vous envoyez vos requêtes au hasard, vous risquez d'envoyer une requête lourde à un serveur qui est déjà en train d'
en traiter trois autres, pendant qu'un autre serveur est totalement inactif.

#### Présentation de la notion

YARP propose plusieurs stratégies pour distribuer les requêtes entre les destinations d'un cluster.

<deflist>
<def title="RoundRobin">
Distribue les requêtes de manière séquentielle (1, 2, 3, 1, 2, 3). C'est le mode par défaut, idéal si tous vos serveurs ont la même puissance.
</def>
<def title="LeastRequests">
Envoie la requête au serveur qui a le moins de requêtes HTTP en cours de traitement. Très efficace pour les tâches dont la durée varie.
</def>
<def title="PowerOfTwoChoices">
Choisit deux destinations au hasard et envoie la requête à celle qui est la moins chargée. C'est un excellent compromis entre performance et équité.
</def>
<def title="Random">
Choisit une destination au hasard. Simple, mais peut créer des déséquilibres temporaires.
</def>
</deflist>

#### Exemple de configuration

```json
{
  "ReverseProxy": {
    "Clusters": {
      "inventory_cluster": {
        "LoadBalancingPolicy": "LeastRequests",
        "Destinations": {
          "srv_a": {
            "Address": "http://10.0.0.10/"
          },
          "srv_b": {
            "Address": "http://10.0.0.11/"
          }
        }
      }
    }
  }
}
```

#### Exercice rapide 7

**Question :** Quel algorithme choisiriez-vous pour un cluster de serveurs où certains sont des machines virtuelles
puissantes et d'autres de petits conteneurs limités ? Pourquoi ?

#### Correction exercice 7 {collapsible='true'}

Le meilleur choix serait **LeastRequests**. Comme les capacités des serveurs diffèrent, RoundRobin risquerait de saturer
les petits conteneurs. LeastRequests garantit que les serveurs les plus lents (qui gardent les requêtes plus longtemps)
recevront moins de nouveau trafic.

---

### 4.2 Health Checks (Tests de santé)

#### Envoyer des requêtes dans le vide

Que se passe-t-il si le serveur `srv_a` subit une panne matérielle ? Sans test de santé, YARP continuera de lui envoyer
50% du trafic, et 50% de vos utilisateurs recevront une erreur.

#### Présentation de la notion

YARP peut vérifier l'état de santé de vos services de deux manières.

<tabs>
<tab title="Active Health Checks">
YARP envoie périodiquement une requête "témoin" (souvent sur `/health`) à chaque destination. Si le serveur ne répond pas 200 OK, il est marqué "Unhealthy" et retiré du pool.
</tab>
<tab title="Passive Health Checks">
YARP observe les requêtes réelles des utilisateurs. Si les appels vers une destination échouent de manière répétée (erreurs 5xx), YARP en déduit que le serveur est malade et l'isole.
</tab>
</tabs>

#### Diagramme de séquence Health Check

```mermaid
sequenceDiagram
    participant Client
    participant Y as YARP Gateway
    participant S1 as Service A
    participant S2 as Service B
    
    Y->>S1: 1. Test /health
    Y->>S2: 2. Test /health
    S1-->>Y: 3. Réponse 200 ✅
    S2--xY: 4. Timeout / Error ❌
    
    Note over Y: Marquer Service B<br/>comme Hors-ligne
    
    Client->>Y: 5. Requête
    Y->>S1: 6. Route uniquement vers Service A
    S1-->>Y: Réponse
    Y-->>Client: Réponse
```

#### Configuration des Active Health Checks

```json
"Clusters": {
"orders_cluster": {
"HealthCheck": {
"Active": {
"Enabled": true,
"Interval": "00:00:10",
"Timeout": "00:00:02",
"Policy": "ConsecutiveFailures",
"Path": "/api/health"
}
},
"Destinations": {
...
}
}
}
```

#### Exercice rapide 8

**Énoncé :** Dans la configuration ci-dessus, expliquez ce que signifient `Interval` et `Path`.

#### Correction exercice 8 {collapsible='true'}

- `Interval` : Définit la fréquence des tests (ici toutes les 10 secondes).
- `Path` : Définit l'URL que YARP doit appeler sur chaque service pour vérifier s'il est vivant.

---

### 4.3 Session Affinity (Sticky Sessions)

#### Le problème de la perte de mémoire

Imaginez un service où l'utilisateur se connecte et ses données temporaires sont stockées dans la mémoire du serveur A.
Si la requête suivante est envoyée au serveur B, l'utilisateur est déconnecté ou perd sa progression.

#### Présentation de la notion

La **Session Affinity** (ou affinité de session) garantit qu'un utilisateur spécifique est toujours renvoyé vers la même
instance de service pendant toute la durée de sa navigation.

<warning>
L'affinité de session nuit à la répartition parfaite de la charge. Ne l'utilisez que si vos microservices ne sont pas totalement "stateless" (sans état).
</warning>

#### Comment ça marche ?

YARP dépose un cookie ou lit un en-tête lors de la première réponse. Pour les requêtes suivantes, il utilise cette
information pour retrouver le serveur d'origine.

#### Exemple de configuration

```json
"Clusters": {
"app_cluster": {
"SessionAffinity": {
"Enabled": true,
"Policy": "Cookie",
"FailurePolicy": "Redistribute",
"AffinityKeyName": "MyGatewaySession"
},
"Destinations": {
...
}
}
}
```

---

### Exercice de synthèse du chapitre

**Objectif :** Configurer un cluster hautement disponible.

**Contexte :**
Vous avez 3 instances d'un service de paiement.

1. Vous voulez qu'elles reçoivent du trafic selon leur charge réelle.
2. Vous voulez que YARP vérifie toutes les 5 secondes si elles sont en vie via l'URL `/ping`.
3. Si une instance tombe, YARP doit immédiatement rediriger le trafic vers les autres.

**Travail à faire :** Rédigez la configuration du cluster.

#### Correction exercice de synthèse {collapsible='true'}

```json
"payment_cluster": {
"LoadBalancingPolicy": "LeastRequests",
"HealthCheck": {
"Active": {
"Enabled": true,
"Interval": "00:00:05",
"Policy": "ConsecutiveFailures",
"Path": "/ping"
}
},
"Destinations": {
"inst1": {
"Address": "http://pay-1:80"
},
"inst2": {"Address": "http://pay-2:80"},
"inst3": {
"Address": "http://pay-3:80"
}
}
}
```

---

### Conclusion

Le Load Balancing et les Health Checks transforment une simple passerelle en un système de haute disponibilité capable
d'auto-guérison. Votre infrastructure peut désormais absorber plus de trafic et résister aux pannes de serveurs
individuels. Mais attention : être disponible est une chose, être protégé contre les abus en est une autre. C'est ce que
nous allons voir dans le chapitre sur la **Protection**.

## 5. Protection : Rate Limiting et Timeout

Dans ce chapitre, nous allons apprendre à défendre notre infrastructure. Une API Gateway n'est pas seulement un panneau
de signalisation, c'est aussi un bouclier. Nous allons voir comment empêcher un client trop gourmand ou un service trop
lent de paralyser l'ensemble de votre système.

### L'utilité de protéger la Gateway

Sans protection, votre système est à la merci de deux dangers :

1. **L'abus (intentionnel ou non)** : Un script mal écrit qui appelle votre API 1000 fois par seconde peut saturer vos
   bases de données.
2. **La lenteur contagieuse** : Si un microservice met 30 secondes à répondre, la Gateway garde la connexion ouverte,
   consomme de la mémoire et finit par ne plus pouvoir accepter de nouvelles requêtes, même pour d'autres services
   sains.

### Analogie : Le videur de boîte de nuit

Imaginez un club très prisé.

- Le **Rate Limiting** est le videur qui dit : "Vous êtes déjà venu trois fois en dix minutes, attendez un peu avant de
  revenir". Cela évite que le bar soit submergé.
- Le **Timeout** est comme une règle qui stipule que si vous mettez plus de 5 minutes à commander votre boisson au
  comptoir, on vous demande poliment de libérer la place pour le client suivant. Cela garantit la fluidité de la file
  d'attente.

---

### 5.1 Rate Limiting (Limitation de débit)

#### Une avalanche de requêtes

Imaginez qu'un de vos partenaires commerciaux fasse une erreur dans sa boucle `while` et bombarde votre service de
commandes. Votre serveur s'écroule sous la charge. Comment dire "Stop" de manière automatique ?

#### Présentation de la notion

Le **Rate Limiting** consiste à définir un quota de requêtes autorisées sur une période donnée. YARP s'intègre au
middleware de limitation de débit natif de .NET.

<deflist>
<def title="Fixed Window (Fenêtre fixe)">
On autorise X requêtes par tranche de Y secondes. À la fin de la tranche, le compteur repart à zéro.
</def>
<def title="Sliding Window (Fenêtre glissante)">
Plus fluide, elle découpe la fenêtre en segments pour éviter les pics de trafic à la jointure des fenêtres fixes.
</def>
<def title="Token Bucket (Seau de jetons)">
Le système ajoute des jetons dans un seau à un rythme régulier. Chaque requête consomme un jeton. Si le seau est vide, on rejette la requête.
</def>
</deflist>

#### Configuration dans Program.cs

```c#
builder.Services.AddRateLimiter(options =>
{
    // Politique : 10 requêtes max toutes les 1 minute par utilisateur
    options.AddFixedWindowLimiter("strict_policy", opt =>
    {
        opt.Window = TimeSpan.FromMinutes(1);
        opt.PermitLimit = 10;
        opt.QueueLimit = 0; // Pas de file d'attente, rejet immédiat
    });
});
```

#### Application de la politique dans appsettings.json

```json
"Routes": {
"secure_route": {
"ClusterId": "backend_cluster",
"RateLimiterPolicy": "strict_policy",
"Match": {"Path": "/api/admin/{**all}"}
}
}
```

#### Exercice rapide 9

**Question :** Quel code d'état HTTP la Gateway renvoie-t-elle par défaut lorsqu'un client dépasse sa limite de débit ?

#### Correction exercice 9 {collapsible='true'}

La Gateway renvoie le code **429 Too Many Requests**. C'est le standard HTTP pour indiquer au client qu'il doit ralentir
ses appels.

---

### 5.2 Gestion des Timeouts (Délais d'attente)

#### Le service qui ne répond jamais

Un microservice interne peut "geler" à cause d'un interblocage (deadlock) en base de données. Si la Gateway attend
indéfiniment, elle gaspille des ressources précieuses.

#### Présentation de la notion

Le **Timeout** définit la durée maximale pendant laquelle la Gateway attend une réponse du service de destination avant
de couper la connexion et de renvoyer une erreur au client.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway (YARP)
    participant S as Service Lent
    
    C->>G: Requête HTTP
    G->>S: Transmet la requête
    Note over S: Travail très long...
    Note over G: Timer de 5s déclenché
    G-->>C: 504 Gateway Timeout (après 5s)
    Note over G: Connexion fermée pour libérer la RAM
```

#### Configuration du Timeout

Dans YARP, le timeout se configure principalement au niveau du cluster ou via le middleware standard de .NET.

```json
"Clusters": {
"unstable_cluster": {
"HttpRequest": {
"ActivityTimeout": "00:00:05"
},
"Destinations": {
...
}
}
}
```

#### Documentation du point de configuration

- `ActivityTimeout` : Le temps d'inactivité maximal autorisé lors de l'envoi de la requête ou de la réception de la
  réponse. Si aucune donnée ne circule durant ce laps de temps, la Gateway abandonne.

#### Exercice rapide 10

**Énoncé :** Vous avez un service de génération de rapports PDF qui prend souvent 15 secondes. Votre Gateway a un
timeout par défaut de 10 secondes. Que se passe-t-il et comment corriger cela ?

#### Correction exercice 10 {collapsible='true'}

Le client recevra une erreur `504 Gateway Timeout` avant que le PDF ne soit prêt. Pour corriger cela, il faut augmenter
la valeur de `ActivityTimeout` spécifiquement pour le cluster gérant les rapports, en la passant à `00:00:20` par
exemple.

---

### 5.3 Gestion des erreurs personnalisée

#### Transformer une erreur technique en message clair

Lorsqu'un service est indisponible (503) ou trop lent (504), renvoyer une page d'erreur blanche n'est pas professionnel.

#### Présentation de la notion

On peut intercepter les erreurs de proxy dans le pipeline ASP.NET Core pour renvoyer un objet JSON standardisé.

#### Exemple de code (Intercepteur)

```c#
app.Use(async (context, next) =>
{
    await next();

    // Vérifier si le proxy a rencontré une erreur
    var proxyFeature = context.GetReverseProxyFeature();
    if (proxyFeature?.ProxyError != null)
    {
        context.Response.StatusCode = 503;
        await context.Response.WriteAsJsonAsync(new {
            Message = "Le service est temporairement indisponible.",
            Error = proxyFeature.ProxyError.ToString()
        });
    }
});
```

---

### Exercice de synthèse du chapitre

**Objectif :** Créer une zone "VIP" et une zone "Public" avec des protections différentes.

**Contexte :**

1. Les routes `/api/public/*` doivent être limitées à 5 requêtes par minute.
2. Les routes `/api/vip/*` n'ont pas de limite de débit mais ont un timeout strict de 2 secondes car elles doivent être
   ultra-rapides.

**Travail à faire :** Proposez la configuration `Program.cs` pour le Rate Limiter et le `appsettings.json` pour les
routes et clusters.

#### Correction exercice de synthèse {collapsible='true'}

**Dans Program.cs :**

```c#
builder.Services.AddRateLimiter(options => {
    options.AddFixedWindowLimiter("public_limit", opt => {
        opt.Window = TimeSpan.FromMinutes(1);
        opt.PermitLimit = 5;
    });
});
```

**Dans appsettings.json :**

```json
{
  "ReverseProxy": {
    "Routes": {
      "public_route": {
        "ClusterId": "common_cluster",
        "RateLimiterPolicy": "public_limit",
        "Match": {
          "Path": "/api/public/{**all}"
        }
      },
      "vip_route": {
        "ClusterId": "fast_cluster",
        "Match": {
          "Path": "/api/vip/{**all}"
        }
      }
    },
    "Clusters": {
      "common_cluster": {
        "Destinations": {
          "d1": {
            "Address": "http://srv1"
          }
        }
      },
      "fast_cluster": {
        "HttpRequest": {
          "ActivityTimeout": "00:00:02"
        },
        "Destinations": {
          "d1": {
            "Address": "http://srv2"
          }
        }
      }
    }
  }
}
```

---

### Conclusion

En maîtrisant le Rate Limiting et les Timeouts, vous avez rendu votre infrastructure résiliente. Votre Gateway est
désormais capable de dire "non" pour protéger la survie globale du système. Cependant, une Gateway ne doit pas seulement
être robuste, elle doit aussi être sécurisée. Dans le prochain chapitre, nous aborderons la centralisation de
l'authentification.

## 6. Sécurité et Authentification

Ce chapitre aborde le rôle de "gardien" de votre Gateway. Nous allons voir comment centraliser la sécurité pour éviter
que chaque microservice n'ait à gérer lui-même la complexité de l'authentification et du chiffrement.

### Pourquoi centraliser la sécurité sur la Gateway ?

Si vous avez cinquante microservices, configurer le certificat SSL et la validation des jetons de connexion sur chacun
d'eux est une source d'erreurs monumentale. En centralisant ces tâches sur la Gateway, vous créez un périmètre de
sécurité robuste. Les services à l'intérieur du réseau peuvent alors se concentrer uniquement sur la logique métier,
sachant que toute requête qui leur parvient a déjà été "filtrée" et validée.

### Analogie : Le point de contrôle d'un aéroport

Imaginez un aéroport international.

- La **Terminaison TLS** est comme la clôture extérieure : tout le monde entre par une porte sécurisée.
- L'**Authentification (JWT)** est le contrôle des passeports à l'entrée de la zone internationale. Une fois le
  passeport vérifié, on vous remet une carte d'embarquement (un jeton validé).
- Le **CORS** est comme les panneaux d'accès : ils définissent quelles compagnies aériennes (origines) ont le droit
  d'utiliser quelles pistes (ressources).

Grâce à ce point de contrôle unique, les boutiques à l'intérieur de la zone (les microservices) n'ont pas besoin de
vérifier votre passeport à chaque fois que vous achetez un café.

---

### 6.1 Terminaison TLS et Validation JWT

#### L'histoire du messager de confiance

Normalement, un client envoie un jeton (Token) pour prouver qui il est. Si la Gateway se contente de passer ce jeton
sans le regarder, un pirate pourrait envoyer un faux jeton et saturer vos microservices internes avant même que l'erreur
ne soit détectée.

#### Présentation de la notion

La Gateway intercepte le trafic HTTPS, déchiffre les données (**TLS Termination**) et valide le jeton **JWT** (JSON Web
Token). Si le jeton est invalide, la requête est rejetée immédiatement (401 Unauthorized).

<note>
La terminaison TLS permet de décharger les microservices du calcul lourd lié au déchiffrement. Les échanges entre la Gateway et les services se font souvent via un réseau privé sécurisé en HTTP simple.
</note>

#### Flux d'authentification centralisé

```mermaid
sequenceDiagram
    participant C as Client (Web/Mobile)
    participant G as YARP Gateway
    participant S as Microservice
    
    C->>G: Requête + JWT (HTTPS)
    Note over G: Déchiffrement SSL
    Note over G: Validation du JWT
    alt Jeton Valide
        G->>S: Requête (HTTP interne)
        S-->>G: Réponse 200
        G-->>C: Réponse 200 (HTTPS)
    else Jeton Invalide
        G-->>C: 401 Unauthorized
    end
```

#### Configuration dans Program.cs

```c#
builder.Services.AddAuthentication("Bearer")
    .AddJwtBearer("Bearer", options =>
    {
        options.Authority = "https://identity-server.com";
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateAudience = false
        };
    });

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy => 
        policy.RequireRole("Admin"));
});
```

#### Application sur une Route (appsettings.json)

```json
"Routes": {
"admin_route": {
"ClusterId": "backend_cluster",
"AuthorizationPolicy": "AdminOnly",
"Match": {"Path": "/api/admin/{**all}"}
}
}
```

#### Exercice rapide 11

**Énoncé :** Quel est l'avantage pour la performance des microservices internes si la Gateway gère la terminaison TLS ?

#### Correction exercice 11 {collapsible='true'}

Le déchiffrement des données (SSL/TLS) est une opération coûteuse en ressources CPU. En effectuant cette tâche sur la
Gateway, on libère de la puissance de calcul sur les microservices, leur permettant de traiter les requêtes métier plus
rapidement.

---

### 6.2 Le pattern BFF (Backend For Frontend)

#### Le problème des jetons dans le navigateur

Stocker un jeton JWT dans le `localStorage` d'un navigateur est risqué (attaques XSS). Les navigateurs sont bien plus
sécurisés avec des **Cookies** protégés (`HttpOnly`, `Secure`, `SameSite`).

#### Présentation de la notion

Le pattern **BFF** utilise la Gateway pour transformer une session basée sur un cookie (côté client) en un jeton JWT (
côté services).

<procedure title="Fonctionnement du BFF avec YARP">
<step>Le client s'authentifie et reçoit un Cookie sécurisé de la Gateway.</step>
<step>À chaque requête, la Gateway reçoit le Cookie.</step>
<step>Une transformation personnalisée C# extrait les infos du cookie.</step>
<step>La Gateway génère ou récupère le JWT associé et l'ajoute dans le header <code>Authorization</code> avant d'appeler le microservice.</step>
</procedure>

#### Exercice rapide 12

**Question :** Dans un pattern BFF, le microservice interne voit-il le cookie du client ?

#### Correction exercice 12 {collapsible='true'}

Non. Dans un pattern BFF bien implémenté, la Gateway "consomme" le cookie et le remplace par un header d'autorisation (
souvent un jeton Bearer) avant de transmettre la requête au service interne.

---

### 6.3 Centralisation du CORS

#### Le cauchemar des origines croisées

Le **CORS** (Cross-Origin Resource Sharing) est une sécurité du navigateur qui empêche un site A d'appeler l'API du site
B sans autorisation. Configurer cela sur chaque microservice est extrêmement pénible.

#### Présentation de la notion

Vous pouvez définir une politique CORS globale sur la Gateway. C'est elle qui répondra aux navigateurs pour leur
dire : "Oui, le site `https://mon-app.com` est autorisé à m'appeler".

#### Exemple de configuration CORS

```c#
builder.Services.AddCors(options =>
{
    options.AddPolicy("DefaultCors", policy =>
    {
        policy.WithOrigins("https://my-front.com")
              .AllowAnyHeader()
              .AllowAnyMethod();
    });
});

// Dans le pipeline
app.UseCors();
```

#### Application dans la configuration YARP

```json
"Routes": {
"api_route": {
"ClusterId": "api_cluster",
"CorsPolicy": "DefaultCors",
"Match": {"Path": "/api/{**all}"}
}
}
```

---

### Exercice de synthèse du chapitre

**Objectif :** Sécuriser une route sensible.

**Contexte :**
Vous avez un service de comptabilité (`Accounting`).

1. Seuls les utilisateurs avec le rôle `Accountant` peuvent y accéder.
2. L'accès doit être protégé par une politique CORS nommée `AccountingWeb`.
3. La Gateway doit supprimer tout header `X-Internal-Secret` qui pourrait être envoyé par erreur par le client.

**Travail à faire :** Rédigez la configuration de la route.

#### Correction exercice de synthèse {collapsible='true'}

```json
"accounting_route": {
"ClusterId": "accounting_cluster",
"AuthorizationPolicy": "AccountantRolePolicy",
"CorsPolicy": "AccountingWeb",
"Match": {
"Path": "/accounting/{**all}"
},
"Transforms": [
{"RequestHeaderRemove": "X-Internal-Secret"}
]
}
```

---

### Conclusion {id="conclusion_1"}

La Gateway est le rempart de votre architecture. En centralisant l'authentification, le TLS et le CORS, vous simplifiez
énormément le développement de vos microservices et vous réduisez la surface d'attaque. Mais pour savoir si ce rempart
tient le coup, il faut pouvoir l'observer. C'est le sujet de notre dernier chapitre : l'**Observabilité**.

## 7. Observabilité et Tracing

Dans ce dernier chapitre, nous allons apprendre à rendre notre infrastructure "transparente". Une Gateway traite des
milliers de requêtes par minute ; sans les bons outils pour surveiller ce flux, diagnostiquer un problème devient une
mission impossible.

### L'utilité de l'observabilité

Dans une architecture distribuée, une requête utilisateur peut traverser la Gateway, puis un premier service, qui en
appelle un deuxième, qui lui-même interroge une base de données. Si l'utilisateur reçoit une erreur, comment savoir quel
maillon de la chaîne a cassé ? L'observabilité permet de ne plus deviner, mais de savoir.

### Analogie : La tour de contrôle et la boîte noire

Imaginez un réseau ferroviaire complexe.

- Les **Logs** sont comme le journal de bord de chaque aiguilleur : "14h02, le train A est passé vers la voie 3".
- Le **Tracing** est comme un traceur GPS sur un wagon : il permet de voir tout son trajet depuis la gare de départ
  jusqu'à l'arrivée, à travers tous les tunnels et aiguillages.
- Les **Metrics** sont le tableau de bord de la gare centrale : ils affichent la vitesse moyenne des trains, le nombre
  de passagers par heure et le taux de retard.

Grâce à ces outils, si un retard survient, on sait immédiatement si c'est dû à une panne moteur (le microservice) ou à
un aiguillage encombré (la Gateway).

---

### Logs structurés avec Serilog

#### Une botte de foin sans aiguille

Par défaut, les logs texte sont difficiles à lire : "Request started", "Request ended". Si vous avez 100 requêtes
simultanées, ces lignes s'entremêlent.

#### Présentation de la notion

Le **Logging Structuré** consiste à enregistrer les données sous forme de paires clé/valeur (souvent en JSON). Au lieu
d'un texte simple, on enregistre un objet contenant : l'ID de la route, l'adresse de destination, le temps de réponse et
le code de statut.

<tip>
Utilisez **Serilog** avec YARP pour capturer automatiquement les détails du proxy.
</tip>

#### Exemple de configuration Serilog

```c#
Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .WriteTo.File("logs/gateway-.txt", rollingInterval: RollingInterval.Day)
    .Enrich.FromLogContext()
    .CreateLogger();

builder.Host.UseSerilog();
```

#### Documentation des informations capturées par YARP

YARP expose des données via `IReverseProxyFeature`. Vous pouvez les extraire pour enrichir vos logs :

- `Route.RouteId` : Identifiant de la route empruntée.
- `Cluster.ClusterId` : Le groupe de serveurs visé.
- `ProxiedDestination.Address` : L'URL exacte du serveur final qui a répondu.

#### Exercice rapide 13

**Question :** Pourquoi est-il préférable d'utiliser le format JSON pour les logs en production ?

#### Correction exercice 13 {collapsible='true'}

Le format JSON permet aux outils d'analyse (comme la pile ELK ou Grafana Loki) d'indexer chaque champ. Cela permet de
faire des recherches précises, comme "Montre-moi toutes les requêtes qui ont pris plus de 2 secondes sur le cluster '
payment-service'".

---

### 7.1 Tracing Distribué avec OpenTelemetry

#### Le mystère de la requête perdue

Le client reçoit une erreur 500. La Gateway dit "J'ai transmis au service A". Le service A dit "J'ai eu une erreur".
Mais comment être sûr que c'est la même requête ?

#### Présentation de la notion

Le **Tracing Distribué** injecte un identifiant unique (le `TraceId`) dans les headers de la requête dès qu'elle arrive
sur la Gateway. Cet identifiant est transmis de service en service.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant S as Service A
    
    C->>G: GET /orders (TraceId: vide)
    Note over G: Génération TraceId: 8a3f...
    G->>S: GET /internal/orders (Header: Traceparent: 8a3f...)
    Note over S: Log: "Traitement commande (TraceId: 8a3f...)"
    S-->>G: 200 OK
    G-->>C: 200 OK
```

#### Mise en œuvre avec OpenTelemetry

```c#
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation() // Important pour YARP
        .AddZipkinExporter()); // Pour visualiser les traces
```

#### Exercice rapide 14

**Énoncé :** Quel en-tête HTTP standard est utilisé pour propager le TraceId entre les services ?

#### Correction exercice 14 {collapsible='true'}

Le standard W3C utilise l'en-tête **traceparent**. YARP le gère automatiquement s'il est configuré avec l'
instrumentation HttpClient.

---

### 7.2 Metrics et Tableaux de Bord

#### Prendre le pouls du système

Il est utile de savoir qu'un serveur est tombé, mais il est encore mieux de voir que le temps de réponse moyen augmente
progressivement *avant* que tout ne s'arrête.

#### Présentation de la notion {id="pr-sentation-de-la-notion_1"}

Les **Metrics** sont des compteurs ou des jauges numériques. YARP publie nativement des métriques via
`System.Diagnostics.Metrics`.

<deflist>
<def title="Requests Started">
Le nombre total de requêtes que la Gateway a commencé à traiter.
</def>
<def title="Active Requests">
Le nombre de requêtes actuellement "en vol" (en attente d'une réponse du service).
</def>
<def title="Proxy Errors">
Le nombre de fois où le proxy n'a pas pu contacter une destination.
</def>
</deflist>

#### Exemple : Visualisation

Ces données sont généralement envoyées vers **Prometheus** puis affichées dans **Grafana**.

```mermaid
graph LR
    Y[YARP Gateway] -->|Expose| M[Endpoint /metrics]
    P[Prometheus] -->|Scrape| M
    G[Grafana] -->|Query| P
    G -->|Display| D[Dashboard: Temps de réponse]
```

---

### Exercice de synthèse du chapitre

**Objectif :** Créer un middleware de log personnalisé pour YARP.

**Contexte :**
Vous voulez logger dans la console chaque requête qui passe par la Gateway, mais uniquement si elle se termine par une
erreur (statut > 399). Le log doit afficher l'ID de la route et l'URL de destination.

**Travail à faire :** Écrivez le code du middleware à placer dans `Program.cs`.

#### Correction exercice de synthèse {collapsible='true'}

```c#
app.Use(async (context, next) =>
{
    await next();

    if (context.Response.StatusCode >= 400)
    {
        var feature = context.GetReverseProxyFeature();
        var routeId = feature?.Route.RouteId ?? "Inconnu";
        var destAddr = feature?.ProxiedDestination?.Address ?? "Aucune";

        Console.WriteLine(
            $"[ERREUR PROXY] Route: {routeId} | " +
            $"Statut: {context.Response.StatusCode} | " +
            $"Destination: {destAddr}"
        );
    }
});
```

---

### Conclusion du chapitre

L'observabilité transforme votre Gateway d'une boîte noire mystérieuse en une source d'informations précieuses. En
combinant les logs structurés, le tracing distribué et les métriques, vous disposez de tous les outils nécessaires pour
maintenir votre architecture microservices en bonne santé et réagir rapidement au moindre incident.

## TP Final : Création d'une infrastructure résiliente pour "StreamIt"

Bienvenue dans ce TP de synthèse. Vous allez mettre en pratique l'ensemble des notions abordées pour construire la passerelle API d'une plateforme de streaming fictive nommée **StreamIt**.

### Objectif du TP

L'objectif est de mettre en place une Gateway YARP qui centralise l'accès à deux microservices, tout en assurant la répartition de charge, la sécurité et la transformation des données.

### Architecture à réaliser

```mermaid
graph TD
    Client[Client Web] -->|Port 5000| Gateway[YARP Gateway]

    subgraph "Infrastructure Docker"
        Gateway -->|Route: /api/movies| CatalogCluster[Cluster Catalogue]
        Gateway -->|Route: /api/orders| OrdersCluster[Cluster Commandes]

        CatalogCluster --> Cat1[Catalog Instance 1: Port 8081]
        CatalogCluster --> Cat2[Catalog Instance 2: Port 8082]
        OrdersCluster --> Ord1[Orders Instance: Port 9000]
    end
```

---

### Étape 1 : Préparation de l'environnement

Vous allez utiliser Docker pour simuler vos microservices sans avoir à créer trois projets d'API complets.

<procedure title="Lancement des services">
<step>Créez un dossier <code>StreamIt-TP</code>.</step>
<step>Créez un fichier <code>docker-compose.yml</code> pour lancer des conteneurs "mock" (simulés) qui répondent du JSON.</step>
</procedure>

```yaml
version: '3.8'
services:
  catalog-1:
    image: hashicorp/http-echo
    command: "-text='{\"service\":\"catalog\", \"instance\":1}'"
    ports: ["8081:5678"]
  catalog-2:
    image: hashicorp/http-echo
    command: "-text='{\"service\":\"catalog\", \"instance\":2}'"
    ports: ["8082:5678"]
  orders-service:
    image: hashicorp/http-echo
    command: "-text='{\"service\":\"orders\", \"status\":\"active\"}'"
    ports: ["9000:5678"]
```

---

### Étape 2 : Configuration du routage et des transformations

<procedure title="Configuration de base">
<step>Créez un nouveau projet ASP.NET Core Vide nommé <code>StreamIt.Gateway</code>.</step>
<step>Ajoutez le package <code>Yarp.ReverseProxy</code>.</step>
<step>Configurez les routes suivantes :
    <ul>
        <li><code>/api/movies/**</code> doit aller vers le cluster catalogue.</li>
        <li><code>/api/orders/**</code> doit aller vers le cluster commandes.</li>
    </ul>
</step>
<step>Ajoutez une transformation pour que le préfixe <code>/api</code> soit supprimé avant d'atteindre les services.</step>
</procedure>

---

### Étape 3 : Load Balancing et Health Checks

<procedure title="Optimisation du trafic">
<step>Configurez le cluster catalogue pour utiliser l'algorithme <code>RoundRobin</code> entre les deux instances.</step>
<step>Ajoutez un test de santé actif (Active Health Check) qui vérifie les services toutes les 10 secondes.</step>
</procedure>

---

### Étape 4 : Sécurité et Logique personnalisée

<procedure title="Protection du système">
<step>Implémentez une politique de Rate Limiting (limitation de débit) nommée <code>standard_limit</code> autorisant 5 requêtes toutes les 10 secondes pour la route des films.</step>
<step>En C#, créez une transformation personnalisée qui ajoute un en-tête <code>X-StreamIt-Proxy</code> avec la valeur <code>YARP-Gateway</code> à chaque requête sortante.</step>
</procedure>

---

### Correction du TP {collapsible='true'}

#### Fichier Program.cs

```c#
using Microsoft.AspNetCore.RateLimiting;
using System.Threading.RateLimiting;

var builder = WebApplication.CreateBuilder(args);

// 1. Configuration du Rate Limiter
builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("standard_limit", opt =>
    {
        opt.Window = TimeSpan.FromSeconds(10);
        opt.PermitLimit = 5; // 5 requêtes max
        opt.QueueLimit = 0;
    });
});

// 2. Ajout de YARP avec transformation personnalisée en C#
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"))
    .AddTransforms(builderContext =>
    {
        builderContext.AddRequestTransform(transformContext =>
        {
            // Ajout du header personnalisé
            transformContext.ProxyRequest.Headers.Add(
                "X-StreamIt-Proxy", "YARP-Gateway");
            return ValueTask.CompletedTask;
        });
    });

var app = builder.Build();

app.UseRateLimiter();
app.MapReverseProxy();

app.Run();
```

#### Fichier appsettings.json

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "ReverseProxy": {
    "Routes": {
      "movie_route": {
        "ClusterId": "catalog_cluster",
        "RateLimiterPolicy": "standard_limit",
        "Match": { "Path": "/api/movies/{**all}" },
        "Transforms": [ { "PathRemovePrefix": "/api" } ]
      },
      "order_route": {
        "ClusterId": "orders_cluster",
        "Match": { "Path": "/api/orders/{**all}" },
        "Transforms": [ { "PathRemovePrefix": "/api" } ]
      }
    },
    "Clusters": {
      "catalog_cluster": {
        "LoadBalancingPolicy": "RoundRobin",
        "HealthCheck": {
          "Active": {
            "Enabled": true,
            "Interval": "00:00:10",
            "Path": "/"
          }
        },
        "Destinations": {
          "inst1": { "Address": "http://localhost:8081/" },
          "inst2": { "Address": "http://localhost:8082/" }
        }
      },
      "orders_cluster": {
        "Destinations": {
          "inst1": { "Address": "http://localhost:9000/" }
        }
      }
    }
  }
}
```

#### Explication de la solution

1.  **Rate Limiter** : Nous avons défini une fenêtre fixe de 10 secondes. Si le client dépasse 5 requêtes, YARP renverra automatiquement un code 429.
2.  **Transformations** :
    - Dans le JSON, `PathRemovePrefix` permet de passer de `/api/movies/list` à `/movies/list`.
    - Dans le `Program.cs`, nous injectons un header métier pour tracer que la requête est bien passée par notre Gateway.
3.  **Load Balancing** : Le cluster catalogue possède deux adresses. YARP alternera entre elles grâce au mode `RoundRobin`.
4.  **Health Checks** : Si vous coupez l'un des conteneurs Docker, YARP le détectera en 10 secondes et cessera de lui envoyer du trafic.

## Conclusion et Auto-évaluation

Félicitations ! Vous venez de franchir une étape majeure dans la maîtrise des architectures distribuées. En apprenant à mettre en œuvre **YARP**, vous ne construisez pas seulement un simple tunnel pour vos données, vous érigez une véritable tour de contrôle capable de sécuriser, de fluidifier et de surveiller l'ensemble des échanges de votre écosystème microservices.

La capacité à isoler la complexité technique (authentification, répartition de charge, gestion des erreurs) au sein d'une passerelle API est l'une des compétences les plus recherchées chez un Concepteur Développeur d'Application. Vous disposez désormais des outils pour transformer un ensemble de services fragiles en une infrastructure robuste et évolutive.

### Schéma récapitulatif de l'architecture finale

```mermaid
graph TD
    User[Utilisateur Final] -->|HTTPS| YARP[API Gateway YARP]
    
    subgraph "Sécurité et Contrôle"
        YARP --> Auth[Validation JWT]
        YARP --> Rate[Rate Limiting]
        YARP --> Trans[Transformations]
    end
    
    subgraph "Gestion du Trafic"
        YARP --> LB{Load Balancer}
        LB -->|Service Sain| S1[Microservice A - Inst 1]
        LB -->|Service Sain| S2[Microservice A - Inst 2]
        LB -.->|Service Malade| S3[Microservice B]
    end
    
    subgraph "Observabilité"
        YARP --> Logs[Serilog / JSON]
        YARP --> Trace[OpenTelemetry]
    end
```

---

### Auto-évaluation

Ce questionnaire vous permet de vérifier votre compréhension des points clés du module. Prenez le temps d'y répondre sans consulter le support dans un premier temps.

#### Questions à choix multiple (QCM)

**1. Dans la terminologie YARP, qu'est-ce qu'un "Cluster" ?**
- A) Un groupe de routes partageant les mêmes en-têtes.
- B) Une règle de transformation de l'URL.
- C) Un groupe de destinations (instances de serveurs) logiquement identiques.
- D) L'identifiant unique d'une requête pour le traçage.

**2. Quelle transformation utiliseriez-vous pour transformer l'URL entrante `/gateway/orders` en `/orders` avant qu'elle n'atteigne le service interne ?**
- A) `PathPrefix`
- B) `PathSet`
- C) `RequestHeaderRemove`
- D) `PathRemovePrefix`

**3. Quel est l'avantage principal de l'algorithme de Load Balancing "LeastRequests" ?**
- A) Il choisit une destination au hasard pour éviter les calculs.
- B) Il dirige le trafic vers le serveur ayant le moins de requêtes en cours.
- C) Il garantit que l'utilisateur reste sur le même serveur.
- D) Il envoie les requêtes de manière séquentielle (1, 2, 3...).

**4. Qu'est-ce qu'un "Active Health Check" dans YARP ?**
- A) Une analyse des codes d'erreurs 500 sur les requêtes réelles des utilisateurs.
- B) Un test manuel effectué par l'administrateur système via la console.
- C) Une requête périodique envoyée par la Gateway vers un endpoint dédié du service.
- D) Une règle de limitation de débit basée sur l'utilisation du processeur.

**5. Où doit-on prioritairement configurer la terminaison TLS (SSL) dans une architecture microservices ?**
- A) Sur chaque microservice individuellement pour plus de sécurité.
- B) Uniquement sur la base de données.
- C) Sur la Gateway API pour centraliser la gestion des certificats.
- D) Dans le code JavaScript de l'application cliente.

#### Questions ouvertes

1.  Expliquez la différence entre le routage statique et le routage dynamique dans YARP.
2.  Quel est le rôle du pattern BFF (Backend For Frontend) et comment YARP facilite-t-il sa mise en œuvre ?
3.  Pourquoi est-il crucial d'implémenter des Timeouts sur une Gateway ?

---

### Correction de l'auto-évaluation {collapsible="true"}

#### Réponses au QCM

#### 1. Réponse C
Un Cluster représente le groupe de serveurs vers lequel la Gateway redirige les requêtes.

#### 2. Réponse D
`PathRemovePrefix` est conçu spécifiquement pour retirer la partie de l'URL utilisée par la Gateway pour le routage afin de ne transmettre que le chemin utile au service.

#### 3. Réponse B
Contrairement au RoundRobin, LeastRequests tient compte de la charge réelle des serveurs, ce qui est idéal pour les tâches de durée variable.

#### 4. Réponse C
Les Active Health Checks sont des sondes proactives envoyées par YARP indépendamment du trafic utilisateur.

#### 5. Réponse C
Centraliser le TLS sur la Gateway simplifie la maintenance et décharge les microservices des calculs de déchiffrement.

#### Réponses aux questions ouvertes

#### 1. Routage Statique vs Dynamique
Le routage statique utilise des fichiers de configuration (comme `appsettings.json`) chargés au démarrage, ce qui est simple pour des infrastructures fixes. Le routage dynamique utilise du code C# via `IProxyConfigProvider` pour charger les routes depuis une source externe (Base de données, API). Cela permet de modifier l'infrastructure en temps réel sans redémarrer la Gateway, offrant une agilité indispensable pour les environnements Cloud ou SaaS où les services changent fréquemment.

#### 2. Rôle du BFF
Le pattern BFF sert d'intermédiaire entre un client spécifique (ex: une application mobile) et les services internes. Son rôle est de simplifier l'authentification et de formater les données pour le client. YARP facilite cela car il permet d'injecter du code C# via des transformations personnalisées. On peut ainsi transformer un cookie de session sécurisé (côté client) en un jeton JWT Bearer (côté services internes) de manière totalement transparente pour les microservices.

#### 3. Importance des Timeouts
Les Timeouts sont vitaux pour éviter la saturation des ressources. Si un microservice interne cesse de répondre ou devient extrêmement lent, la Gateway pourrait garder des milliers de connexions ouvertes en attendant une réponse. Cela consomme de la mémoire et des threads, ce qui finit par paralyser la Gateway elle-même. Un timeout force la fermeture de la connexion après un délai défini, protégeant ainsi la Gateway et permettant de renvoyer une erreur claire (504) au client.

```c#
// Exemple de configuration d'un timeout strict en C#
new ClusterConfig
{
    ClusterId = "critical_service",
    HttpRequest = new ForwarderRequestConfig
    {
        ActivityTimeout = TimeSpan.FromSeconds(2)
    }
}
```