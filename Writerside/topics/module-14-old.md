# Déploiement, Conteneurisation et .NET Aspire

Imaginez que vous venez de terminer la construction d'une horloge monumentale composée de centaines de rouages
complexes. Dans votre atelier, avec vos outils spécifiques et une température contrôlée, elle fonctionne à la
perfection. Cependant, dès que vous la transportez chez votre client, elle s'arrête. Pourquoi ? Parce que l'étagère est
légèrement inclinée, l'air est plus humide, ou il manque une petite vis de fixation que vous aviez oubliée dans votre
tiroir.

En informatique, ce phénomène s'appelle le syndrome du "Ça marche sur ma machine". C'est le défi majeur auquel ce module
s'attaque. Jusqu'à présent, vous avez développé des services performants en C#, mais ils vivent dans l'environnement
protecteur de votre IDE (Environnement de Développement Intégré). Le passage au monde réel, là où votre application doit
cohabiter avec des bases de données PostgreSQL, des serveurs de cache Redis et des systèmes de messagerie sur des
serveurs distants, nécessite une approche radicalement différente.

L'intérêt de ce module est de vous donner les clés pour rendre votre code "Cloud Native". Nous allons apprendre à
emballer vos applications dans des conteneurs Docker, des boîtes standardisées qui garantissent que votre code
s'exécutera de la même manière partout : sur votre ordinateur, sur celui de votre collègue, ou sur un serveur de
production à l'autre bout du monde.

Nous irons plus loin en découvrant **.NET Aspire**, la réponse de Microsoft pour simplifier drastiquement la gestion des
architectures distribuées. Plutôt que de vous battre avec des fichiers de configuration complexes, vous allez apprendre
à orchestrer vos services directement en C#, avec une visibilité totale sur ce qui se passe dans votre système grâce à
des outils d'observabilité intégrés.

Ce module transforme votre profil de développeur : vous ne vous contentez plus d'écrire du code, vous devenez capable de
concevoir et de déployer des systèmes entiers, résilients et prêts pour l'échelle industrielle.

```plantuml
@startuml
skinparam handwritten false
skinparam monochrome true
skinparam packageStyle rect
skinparam defaultFontName Arial
skinparam shadowing false

title Évolution du cycle de vie applicatif

node "Étape 1 : Local" {
    [Code C#]
    note right: Problème : "Works on my machine"
}

cloud "Barrière de déploiement" as barrier

node "Étape 2 : Conteneurisation" {
    [Docker Image]
    note right: Solution : Environnement isolé
}

node "Étape 3 : Orchestration" {
    [Docker Compose]
    note right: Solution : Multi-services
}

node "Étape 4 : .NET Aspire" {
    [AppHost & Dashboard]
    note right: Solution : Productivité & Observabilité
}

[Code C#] --> barrier
barrier --> [Docker Image]
[Docker Image] --> [Docker Compose]
[Docker Compose] --> [AppHost & Dashboard]

@enduml
```

### Objectifs du module

Au terme de ce module, vous serez capable de :

- Concevoir des fichiers Dockerfile multi-étapes (multi-stage) optimisés pour réduire la taille des images et renforcer
  la sécurité de vos services .NET.
- Orchestrer un écosystème complet comprenant des APIs C# et une base de données PostgreSQL en utilisant Docker Compose.
- Configurer des réseaux et des volumes Docker pour assurer la communication entre les services et la persistance des
  données.
- Créer un projet de déploiement avec .NET Aspire pour piloter l'orchestration de microservices directement en C#.
- Implémenter la découverte de services (Service Discovery) automatique pour permettre à vos applications de communiquer
  sans coder d'adresses IP en dur.
- Utiliser le tableau de bord .NET Aspire pour surveiller en temps réel les journaux, les métriques et les traces
  distribuées de votre système.
- Préparer la transition vers des environnements de production comme Kubernetes à l'aide d'outils de génération de
  manifestes.

## 1. Dockerisation optimisée pour .NET

### Introduction : Emballer vos applications pour le voyage

Imaginez que vous préparez un déménagement. Vous pourriez simplement
jeter vos affaires en vrac dans un camion, mais ce serait le chaos à
l'arrivée. À la place, vous utilisez des cartons standardisés, vous
étiquetez chaque boîte, et vous optimisez l'espace. Docker fait
exactement cela pour vos applications : il les emballe de manière
standardisée, prévisible et optimisée.

Dans cette partie, nous allons découvrir comment transformer votre
application .NET en un conteneur Docker qui sera non seulement
fonctionnel, mais aussi léger, sécurisé et rapide à déployer. Vous
verrez que la différence entre un Dockerfile basique et un Dockerfile
optimisé peut représenter plusieurs centaines de mégaoctets et des
minutes précieuses lors de chaque déploiement.

L'objectif de cette partie est de créer des images de conteneurs
légères, sécurisées et rapides, en appliquant les bonnes pratiques de
l'industrie. Vous comprendrez pourquoi une image Docker de 50 MB est
préférable à une image de 200 MB, et comment atteindre ce résultat sans
compromettre les fonctionnalités de votre application.

---

### 1.1 Anatomie d'un Dockerfile .NET moderne {id="notion-1.1"}

#### L'art de la séparation : comprendre le multi-stage build

Pensez à la construction d'une maison. Pendant les travaux, vous avez
besoin de grues, d'échafaudages, de palettes de matériaux. Mais une
fois la maison terminée, vous n'allez pas laisser tout cet équipement
sur place ! Vous ne gardez que la maison finie. Le **multi-stage build**
applique exactement ce principe à vos conteneurs Docker.

Pourquoi auriez-vous besoin de tous les outils de compilation (.NET SDK,
bibliothèques de développement) dans votre conteneur final ? Vous n'en
avez pas besoin ! Votre application compilée n'a besoin que du runtime
pour s'exécuter. C'est là toute la magie du multi-stage build : séparer
l'étape de construction de l'étape d'exécution.

#### Présentation du multi-stage build

Un Dockerfile multi-stage est composé de plusieurs sections `FROM`,
chacune représentant une étape distincte. Seule la dernière étape sera
conservée dans l'image finale.

Voici un exemple de Dockerfile moderne pour une application ASP.NET Core :

```docker
# Étape 1 : Image de build (lourde, avec tous les outils)
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copie des fichiers de projet pour restaurer les dépendances
COPY ["OrderService/OrderService.csproj", "OrderService/"]
RUN dotnet restore "OrderService/OrderService.csproj"

# Copie du reste du code source
COPY . .
WORKDIR "/src/OrderService"

# Compilation en mode Release
RUN dotnet build "OrderService.csproj" \
    -c Release \
    -o /app/build

# Publication de l'application
RUN dotnet publish "OrderService.csproj" \
    -c Release \
    -o /app/publish \
    /p:UseAppHost=false

# Étape 2 : Image finale (légère, runtime uniquement)
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app

# Création d'un utilisateur non-root pour la sécurité
RUN adduser --disabled-password --gecos '' appuser && \
    chown -R appuser /app
USER appuser

# Copie des fichiers publiés depuis l'étape de build
COPY --from=build /app/publish .

# Exposition du port
EXPOSE 8080

# Point d'entrée de l'application
ENTRYPOINT ["dotnet", "OrderService.dll"]
```

<tip>
Le mot-clé <code>AS</code> permet de nommer chaque étape. Vous pouvez 
ensuite référencer ces étapes avec <code>COPY --from=build</code> pour 
copier des fichiers d'une étape à une autre.
</tip>

#### Documentation des points essentiels

**FROM** : Définit l'image de base à utiliser

- `mcr.microsoft.com/dotnet/sdk:8.0` : Image complète avec le SDK .NET
  (environ 750 MB)
- `mcr.microsoft.com/dotnet/aspnet:8.0` : Image légère avec uniquement
  le runtime ASP.NET Core (environ 200 MB)

**WORKDIR** : Définit le répertoire de travail dans le conteneur

- Tous les chemins relatifs seront évalués par rapport à ce répertoire
- Crée automatiquement le répertoire s'il n'existe pas

**COPY** : Copie des fichiers de l'hôte vers le conteneur

- `COPY ["source", "destination"]` : Syntaxe JSON pour gérer les
  espaces dans les noms de fichiers
- `COPY --from=build` : Copie depuis une étape précédente nommée

**RUN** : Exécute une commande pendant la construction de l'image

- Chaque `RUN` crée une nouvelle couche (layer) dans l'image
- Le backslash `\` permet de continuer une commande sur plusieurs lignes

**EXPOSE** : Documente le port utilisé par l'application

- Cela n'ouvre pas réellement le port, c'est une documentation
- Le mapping de port se fait au moment de `docker run` avec `-p`

**ENTRYPOINT** : Définit la commande exécutée au démarrage du conteneur

- Format tableau recommandé : `["executable", "param1", "param2"]`
- Diffère de `CMD` car ne peut pas être écrasé facilement

#### Exemple illustratif : Comprendre la différence de taille

Créons deux Dockerfiles pour comparer :

**Version simple (sans multi-stage)** :

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0
WORKDIR /app
COPY . .
RUN dotnet publish -c Release -o out
ENTRYPOINT ["dotnet", "out/OrderService.dll"]
```

**Version optimisée (avec multi-stage)** : (celle présentée plus haut)

Résultat après construction :

```
Version simple      : 768 MB
Version optimisée   : 212 MB
Gain                : 556 MB (73% de réduction)
```

Cette différence se multiplie si vous avez 10 microservices !
5,6 GB économisés sur votre registry Docker, et des déploiements
plusieurs fois plus rapides.

#### Exercice 1.1 : Créer votre premier Dockerfile multi-stage

Vous avez une application console simple appelée `CalculatorService`
qui calcule des opérations mathématiques.

**Énoncé :**

Créez un Dockerfile multi-stage pour cette application avec les
contraintes suivantes :

- Utilisez .NET 8.0
- L'image finale doit utiliser l'image runtime (pas aspnet, juste runtime)
- Ajoutez un utilisateur non-root nommé `calcuser`
- L'application écoute sur le port 5000

#### Correction exercice 1.1 {collapsible="true"}

```docker
# Étape de build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Restauration des dépendances
COPY ["CalculatorService/CalculatorService.csproj", \
      "CalculatorService/"]
RUN dotnet restore "CalculatorService/CalculatorService.csproj"

# Copie et compilation
COPY . .
WORKDIR "/src/CalculatorService"
RUN dotnet build "CalculatorService.csproj" \
    -c Release \
    -o /app/build

# Publication
RUN dotnet publish "CalculatorService.csproj" \
    -c Release \
    -o /app/publish \
    /p:UseAppHost=false

# Étape finale
FROM mcr.microsoft.com/dotnet/runtime:8.0 AS final
WORKDIR /app

# Création de l'utilisateur non-root
RUN adduser --disabled-password --gecos '' calcuser && \
    chown -R calcuser /app
USER calcuser

# Copie des artefacts
COPY --from=build /app/publish .

EXPOSE 5000

ENTRYPOINT ["dotnet", "CalculatorService.dll"]
```

**Explication des choix :**

- Nous utilisons `mcr.microsoft.com/dotnet/runtime:8.0` au lieu de
  `aspnet:8.0` car il s'agit d'une application console, pas d'une
  application web.
- L'utilisateur `calcuser` est créé avec `adduser` et nous changeons la
  propriété du répertoire `/app` pour cet utilisateur.
- Le `USER calcuser` garantit que toutes les commandes suivantes
  s'exécutent avec cet utilisateur.

---

### 1.2 Le combat des poids lourds : Alpine vs Debian {id="notion-1.2"}

#### Choisir la bonne fondation

Imaginez que vous construisez une maison. Vous pouvez choisir des
fondations en béton armé massif (très solides, mais coûteuses et
lourdes) ou des fondations optimisées (suffisamment solides pour votre
usage, mais plus légères et économiques). Les images Docker basées sur
**Alpine Linux** sont comme ces fondations optimisées : elles
contiennent uniquement l'essentiel.

Quand vous voyez une image Docker, vous ne voyez qu'un nom et un tag.
Mais derrière ce nom se cache tout un système d'exploitation Linux.
Debian (ou Ubuntu) est un système complet avec des milliers de packages,
tandis qu'Alpine est un système minimaliste conçu spécifiquement pour
les conteneurs.

#### Présentation des variantes d'images

Microsoft propose plusieurs variantes pour chaque image .NET :

```mermaid
graph TD
    A[Images .NET] --> B[Basées sur Debian]
    A --> C[Basées sur Alpine]
    A --> D[Basées sur Ubuntu]
    B --> B1[mcr.microsoft.com/dotnet/aspnet:8.0]
    B --> B2[Taille: environ 200 MB]
    B --> B3[Librairie: glibc]
    C --> C1[mcr.microsoft.com/dotnet/aspnet:8.0-alpine]
    C --> C2[Taille: environ 50 MB]
    C --> C3[Librairie: musl libc]
    D --> D1[mcr.microsoft.com/dotnet/aspnet:8.0-jammy]
    D --> D2[Taille: environ 220 MB]
    D --> D3[Librairie: glibc]
    style C2 fill: #90EE90
    style B2 fill: #FFB6C1
```

<note>
La balise <code>-alpine</code> à la fin du tag indique une image basée 
sur Alpine Linux. Si aucune variante n'est spécifiée, c'est 
généralement Debian qui est utilisé par défaut.
</note>

#### Documentation des différences clés

**Debian/Ubuntu** :

- **Avantages** : Compatibilité maximale, packages disponibles via `apt`
- **Inconvénients** : Images plus volumineuses (200-220 MB)
- **Cas d'usage** : Applications nécessitant des dépendances système
  spécifiques

**Alpine Linux** :

- **Avantages** : Taille réduite (50 MB), surface d'attaque minimale
- **Inconvénients** : Peut nécessiter des adaptations pour certaines
  bibliothèques natives
- **Cas d'usage** : Microservices standards sans dépendances complexes

**Différence de bibliothèque C** :

- Debian utilise `glibc` (GNU C Library)
- Alpine utilise `musl libc` (une alternative légère)
- Certaines bibliothèques natives compilées pour `glibc` ne
  fonctionneront pas sur Alpine

#### Exemple illustratif : Comparaison côte à côte

Voici deux Dockerfiles identiques, seule l'image de base change :

**Version Debian** :

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["OrderService/OrderService.csproj", "OrderService/"]
RUN dotnet restore "OrderService/OrderService.csproj"
COPY . .
WORKDIR "/src/OrderService"
RUN dotnet publish "OrderService.csproj" \
    -c Release \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "OrderService.dll"]
```

**Version Alpine** :

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0-alpine AS build
WORKDIR /src
COPY ["OrderService/OrderService.csproj", "OrderService/"]
RUN dotnet restore "OrderService/OrderService.csproj"
COPY . .
WORKDIR "/src/OrderService"
RUN dotnet publish "OrderService.csproj" \
    -c Release \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "OrderService.dll"]
```

**Résultats de construction** :

| Métrique            | Debian | Alpine | Différence     |
|---------------------|--------|--------|----------------|
| Taille image finale | 212 MB | 58 MB  | -154 MB (-73%) |
| Temps de pull       | 8.2s   | 2.1s   | -6.1s (-74%)   |
| Couches (layers)    | 8      | 7      | -1             |

<tip>
Pour un même projet, passer à Alpine vous fait gagner en moyenne 150 MB 
par image. Si vous avez 10 microservices, c'est 1,5 GB économisés !
</tip>

#### Exercice 1.2 : Convertir un Dockerfile vers Alpine

Vous avez actuellement ce Dockerfile basé sur Debian :

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["NotificationService/NotificationService.csproj", \
      "NotificationService/"]
RUN dotnet restore "NotificationService/NotificationService.csproj"
COPY . .
WORKDIR "/src/NotificationService"
RUN dotnet publish "NotificationService.csproj" \
    -c Release \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
RUN apt-get update && apt-get install -y curl
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "NotificationService.dll"]
```

**Énoncé :**

Convertissez ce Dockerfile pour utiliser Alpine Linux. Attention :
Alpine n'utilise pas `apt-get` mais `apk` pour installer des packages.

#### Correction exercice 1.2 {collapsible="true"}

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0-alpine AS build
WORKDIR /src
COPY ["NotificationService/NotificationService.csproj", \
      "NotificationService/"]
RUN dotnet restore "NotificationService/NotificationService.csproj"
COPY . .
WORKDIR "/src/NotificationService"
RUN dotnet publish "NotificationService.csproj" \
    -c Release \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app
RUN apk add --no-cache curl
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "NotificationService.dll"]
```

**Explications des modifications :**

1. **Images de base** : Ajout du suffixe `-alpine` sur les deux étapes
   (`sdk:8.0-alpine` et `aspnet:8.0-alpine`)

2. **Installation de packages** : Remplacement de
   `apt-get update && apt-get install -y` par `apk add --no-cache`
    - `apk` est le gestionnaire de packages d'Alpine
    - `--no-cache` évite de stocker le cache d'installation, ce qui
      réduit encore la taille de l'image

3. **Résultat** : L'image finale passe de ~220 MB à ~60 MB tout en
   conservant exactement les mêmes fonctionnalités.

---

### 1.3 Optimisation du cache Docker : la stratégie des couches {id="notion-1.3"}

#### Le principe des couches : un mille-feuille intelligent

Imaginez que vous préparez un gâteau tous les matins. Si chaque jour
vous deviez recommencer depuis zéro (acheter les ingrédients, préchauffer
le four, préparer les ustensiles), ce serait épuisant. Mais si vous
pouviez réutiliser les étapes identiques (les ingrédients secs déjà
pesés, le four déjà chaud), vous gagneriez un temps précieux.

Docker fonctionne exactement comme ça : il construit les images en
**couches** (layers). Chaque instruction du Dockerfile crée une nouvelle
couche. Si une couche n'a pas changé, Docker la réutilise depuis le
cache. C'est là que la magie opère : un build qui prend 5 minutes peut
tomber à 10 secondes si vous optimisez l'ordre de vos instructions !

#### Présentation de la mise en cache

Docker évalue chaque instruction dans l'ordre. Dès qu'une instruction
change, toutes les couches suivantes doivent être reconstruites, même
si elles n'ont pas changé.

**Exemple non optimisé** :

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# On copie TOUT le code source d'un coup
COPY . .

# Puis on restaure les dépendances
RUN dotnet restore "OrderService/OrderService.csproj"

RUN dotnet build "OrderService/OrderService.csproj" \
    -c Release \
    -o /app/build
```

**Problème** : Si vous modifiez un seul fichier `.cs`, Docker voit que
la couche `COPY . .` a changé. Il invalide donc cette couche ET toutes
les suivantes, y compris `dotnet restore`. Résultat : les dépendances
sont re-téléchargées à chaque modification de code !

**Exemple optimisé** :

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# D'abord, on copie UNIQUEMENT les fichiers de projet
COPY ["OrderService/OrderService.csproj", "OrderService/"]

# On restaure les dépendances (cette couche sera mise en cache)
RUN dotnet restore "OrderService/OrderService.csproj"

# ENSUITE, on copie le reste du code source
COPY . .
WORKDIR "/src/OrderService"

RUN dotnet build "OrderService.csproj" \
    -c Release \
    -o /app/build
```

**Avantage** : Les fichiers `.csproj` changent rarement (uniquement
quand vous ajoutez/supprimez des packages NuGet). Tant qu'ils ne
changent pas, Docker réutilise la couche `dotnet restore` depuis le
cache. Vous gagnez plusieurs minutes à chaque build !

#### Documentation des stratégies de cache

**Règle d'or** : Placer les instructions qui changent le moins souvent
en PREMIER, et celles qui changent souvent en DERNIER.

**Ordre optimal** :

1. Installation de dépendances système (rarement modifiées)
2. Copie des fichiers de configuration de packages (`.csproj`,
   `package.json`)
3. Restauration des dépendances externes
4. Copie du code source (modifié fréquemment)
5. Compilation

**Instructions qui invalident le cache** :

- `COPY` : Dès qu'un fichier copié change
- `ADD` : Même comportement que `COPY`
- `RUN` : Si la commande elle-même change

**Instructions qui n'invalident jamais le cache** :

- `FROM` : L'image de base est cachée localement
- `ENV` : Variables d'environnement
- `EXPOSE` : Documentation de port

#### Exemple illustratif : Mesurer le gain

Créons un projet avec plusieurs dépendances NuGet et mesurons le temps
de build.

**Scénario** : Vous modifiez un fichier `OrderController.cs` (pas de
changement dans les dépendances).

**Dockerfile non optimisé** :

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY . .
RUN dotnet restore "OrderService/OrderService.csproj"
RUN dotnet publish "OrderService/OrderService.csproj" \
    -c Release \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "OrderService.dll"]
```

**Temps de build** : 3 minutes 42 secondes

**Dockerfile optimisé** :

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copie du fichier de projet en premier
COPY ["OrderService/OrderService.csproj", "OrderService/"]
RUN dotnet restore "OrderService/OrderService.csproj"

# Copie du code source après
COPY . .
WORKDIR "/src/OrderService"
RUN dotnet publish "OrderService.csproj" \
    -c Release \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "OrderService.dll"]
```

**Temps de build** : 24 secondes (cache utilisé pour restore)

**Gain** : 3 minutes 18 secondes économisées, soit 88% de réduction !

<tip>
Lors du développement, vous pouvez reconstruire votre image des dizaines 
de fois par jour. Un gain de 3 minutes par build représente plusieurs 
heures économisées chaque semaine !
</tip>

#### Exercice 1.3 : Optimiser le cache d'un Dockerfile

Voici un Dockerfile mal optimisé pour une application qui utilise
plusieurs projets liés :

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY . .

RUN dotnet restore "PaymentService/PaymentService.csproj"
RUN dotnet restore "PaymentService.Domain/PaymentService.Domain.csproj"
RUN dotnet restore "PaymentService.Data/PaymentService.Data.csproj"

WORKDIR "/src/PaymentService"
RUN dotnet publish "PaymentService.csproj" \
    -c Release \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "PaymentService.dll"]
```

**Énoncé :**

Réorganisez ce Dockerfile pour optimiser l'utilisation du cache Docker.
L'application a trois projets : `PaymentService`, `PaymentService.Domain`
et `PaymentService.Data`.

#### Correction exercice 1.3 {collapsible="true"}

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copie de TOUS les fichiers .csproj en premier
COPY ["PaymentService/PaymentService.csproj", \
      "PaymentService/"]
COPY ["PaymentService.Domain/PaymentService.Domain.csproj", \
      "PaymentService.Domain/"]
COPY ["PaymentService.Data/PaymentService.Data.csproj", \
      "PaymentService.Data/"]

# Restauration des dépendances (un seul restore suffit)
RUN dotnet restore "PaymentService/PaymentService.csproj"

# Copie du reste du code source APRÈS
COPY . .

# Compilation et publication
WORKDIR "/src/PaymentService"
RUN dotnet publish "PaymentService.csproj" \
    -c Release \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "PaymentService.dll"]
```

**Explications des optimisations :**

1. **Copie séparée des .csproj** : Tous les fichiers de projet sont
   copiés avant le `COPY . .`. Tant que vous n'ajoutez pas de nouveaux
   packages NuGet, ces fichiers ne changent pas.

2. **Un seul restore** : Quand vous faites `dotnet restore` sur le
   projet principal (`PaymentService`), .NET restaure automatiquement
   les dépendances de tous les projets référencés. Pas besoin de trois
   commandes distinctes.

3. **Code source en dernier** : Le `COPY . .` arrive après la
   restauration. Ainsi, chaque modification de code ne déclenche que la
   recompilation, pas la restauration des packages.

**Résultat attendu** :

- Premier build : ~3 minutes
- Builds suivants (sans changement de packages) : ~20 secondes

---

### 1.4 Sécurité des conteneurs : l'utilisateur non-root {id="notion-1.4"}

#### Le principe du moindre privilège

Imaginez que vous engagez un livreur pour déposer un colis chez vous.
Vous ne lui donnez pas les clés de toute la maison, juste l'accès au
porche où il peut déposer le paquet. C'est le principe du **moindre
privilège** : donner uniquement les permissions nécessaires, rien de
plus.

Par défaut, les conteneurs Docker s'exécutent avec l'utilisateur `root`,
ce qui signifie que votre application a tous les droits à l'intérieur du
conteneur. Si un attaquant parvient à exploiter une faille de sécurité
dans votre application, il hérite de ces droits `root`. C'est comme
laisser vos clés sur la porte !

La solution ? Créer un utilisateur dédié avec des permissions limitées
et exécuter votre application sous cet utilisateur.

#### Présentation de la création d'utilisateurs

Dans un conteneur Linux, la création d'un utilisateur se fait avec la
commande `adduser` ou `useradd`. Pour nos conteneurs .NET, nous allons
utiliser `adduser` qui est plus simple et disponible dans les images
Debian et Alpine.

**Exemple de Dockerfile sécurisé** :

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["OrderService/OrderService.csproj", "OrderService/"]
RUN dotnet restore "OrderService/OrderService.csproj"
COPY . .
WORKDIR "/src/OrderService"
RUN dotnet publish "OrderService.csproj" \
    -c Release \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app

# Création d'un utilisateur non-root
RUN adduser \
    --disabled-password \
    --gecos '' \
    --shell /bin/sh \
    appuser

# Changement du propriétaire du répertoire
RUN chown -R appuser:appuser /app

# Basculement vers l'utilisateur non-root
USER appuser

COPY --from=build /app/publish .

EXPOSE 8080

ENTRYPOINT ["dotnet", "OrderService.dll"]
```

<warning>
Il est crucial de placer <code>USER appuser</code> AVANT la copie des 
fichiers ou de changer le propriétaire après. Sinon, l'utilisateur 
<code>appuser</code> ne pourra pas lire ses propres fichiers !
</warning>

#### Documentation des commandes de sécurité

**adduser** : Crée un nouvel utilisateur dans le conteneur

- `--disabled-password` : Pas de mot de passe (login interactif
  impossible)
- `--gecos ''` : Pas d'informations supplémentaires (nom complet, etc.)
- `--shell /bin/sh` : Shell par défaut (pas de shell = `--shell 
  /bin/false`)

**chown** : Change le propriétaire d'un fichier ou répertoire

- `-R` : Récursif (applique aux sous-répertoires)
- `appuser:appuser` : Format `utilisateur:groupe`

**USER** : Définit l'utilisateur pour toutes les commandes suivantes

- Affecte les commandes `RUN`, `CMD` et `ENTRYPOINT`
- L'utilisateur doit exister avant d'être spécifié

#### Exemple illustratif : Vérifier l'utilisateur actif

Créons un Dockerfile de test pour voir la différence :

**Sans utilisateur non-root** :

```docker
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine
WORKDIR /app
COPY test.txt .
CMD ["whoami"]
```

Résultat : `root`

**Avec utilisateur non-root** :

```docker
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine
WORKDIR /app
RUN adduser --disabled-password --gecos '' appuser && \
    chown -R appuser /app
USER appuser
COPY test.txt .
CMD ["whoami"]
```

Résultat : `appuser`

**Test de permissions** :

```bash
# Sans utilisateur non-root
docker exec my-container touch /etc/malicious-file
# Succès (on peut écrire partout)

# Avec utilisateur non-root
docker exec my-container touch /etc/malicious-file
# Erreur : Permission denied (on ne peut pas écrire dans /etc)
```

<note>
L'utilisateur non-root peut écrire uniquement dans les répertoires où 
il a été explicitement autorisé (comme <code>/app</code> dans notre 
exemple). Tout le reste du système de fichiers est en lecture seule 
pour lui.
</note>

#### Exercice 1.4 : Sécuriser un Dockerfile existant

Voici un Dockerfile pour un service d'authentification :

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["AuthService/AuthService.csproj", "AuthService/"]
RUN dotnet restore "AuthService/AuthService.csproj"
COPY . .
WORKDIR "/src/AuthService"
RUN dotnet publish "AuthService.csproj" \
    -c Release \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app
COPY --from=build /app/publish .
EXPOSE 5000
ENTRYPOINT ["dotnet", "AuthService.dll"]
```

**Énoncé :**

Modifiez ce Dockerfile pour qu'il s'exécute avec un utilisateur
non-root nommé `authuser`. Assurez-vous que cet utilisateur a les
permissions nécessaires sur le répertoire `/app`.

#### Correction exercice 1.4 {collapsible="true"}

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["AuthService/AuthService.csproj", "AuthService/"]
RUN dotnet restore "AuthService/AuthService.csproj"
COPY . .
WORKDIR "/src/AuthService"
RUN dotnet publish "AuthService.csproj" \
    -c Release \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app

# Création de l'utilisateur authuser
RUN adduser \
    --disabled-password \
    --gecos '' \
    --shell /bin/sh \
    authuser

# Attribution des permissions sur /app
RUN chown -R authuser:authuser /app

# Basculement vers l'utilisateur non-root
USER authuser

COPY --from=build /app/publish .

EXPOSE 5000

ENTRYPOINT ["dotnet", "AuthService.dll"]
```

**Points clés de la correction :**

1. **Ordre des opérations** : L'utilisateur est créé AVANT de copier
   les fichiers, puis on change le propriétaire du répertoire.

2. **Alternative** : Vous pourriez aussi copier les fichiers d'abord,
   puis changer le propriétaire :
   ```docker
   COPY --from=build /app/publish .
   RUN chown -R authuser:authuser /app
   USER authuser
   ```

3. **Sécurité renforcée** : L'application AuthService, qui gère
   l'authentification (donc potentiellement des secrets), s'exécute
   maintenant avec des privilèges minimaux. Si un attaquant exploite
   une faille, il n'aura accès qu'à ce que `authuser` peut faire.

---

### 1.5 Variables d'environnement et configuration {id="notion-1.5"}

#### Adapter votre application à son environnement

Pensez à un caméléon qui change de couleur selon son environnement.
Votre application doit faire de même : elle ne se comporte pas de la
même manière en développement (avec des logs verbeux et une base de
données locale) qu'en production (avec des logs minimaux et une base de
données cloud sécurisée).

Les **variables d'environnement** sont le mécanisme standard pour
passer de la configuration à vos conteneurs. C'est comme des notes
post-it que vous collez sur votre conteneur en lui disant : "Tu es en
production", "Voici l'URL de ta base de données", etc.

#### Présentation des variables d'environnement

Dans un Dockerfile, vous pouvez définir des variables d'environnement
avec l'instruction `ENV`. Ces variables seront accessibles par votre
application .NET via `Environment.GetEnvironmentVariable()` ou
automatiquement injectées par le système de configuration de .NET.

**Exemple de Dockerfile avec variables** :

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["OrderService/OrderService.csproj", "OrderService/"]
RUN dotnet restore "OrderService/OrderService.csproj"
COPY . .
WORKDIR "/src/OrderService"
RUN dotnet publish "OrderService.csproj" \
    -c Release \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app

# Création de l'utilisateur non-root
RUN adduser --disabled-password --gecos '' appuser && \
    chown -R appuser /app
USER appuser

COPY --from=build /app/publish .

# Configuration via variables d'environnement
ENV ASPNETCORE_ENVIRONMENT=Production
ENV ASPNETCORE_URLS=http://+:8080
ENV ASPNETCORE_FORWARDEDHEADERS_ENABLED=true

EXPOSE 8080

ENTRYPOINT ["dotnet", "OrderService.dll"]
```

#### Documentation des variables d'environnement .NET

**ASPNETCORE_ENVIRONMENT** : Définit l'environnement d'exécution

- Valeurs courantes : `Development`, `Staging`, `Production`
- Affecte quel fichier `appsettings.{Environment}.json` est chargé
- En développement : logs détaillés, pages d'erreur complètes
- En production : logs minimaux, pages d'erreur génériques

**ASPNETCORE_URLS** : Définit les URLs d'écoute

- Format : `http://+:PORT` ou `https://+:PORT`
- Le `+` signifie "toutes les interfaces réseau"
- Peut contenir plusieurs URLs séparées par `;`

**ASPNETCORE_FORWARDEDHEADERS_ENABLED** : Active la gestion des
en-têtes de proxy

- Important si votre application est derrière un reverse proxy
- Permet de récupérer l'IP réelle du client

**DOTNET_RUNNING_IN_CONTAINER** : Indique que l'application s'exécute
dans un conteneur

- Défini automatiquement par Docker
- Peut être utilisé pour des optimisations spécifiques au conteneur

<tip>
Les variables d'environnement définies dans le Dockerfile sont les 
valeurs PAR DÉFAUT. Vous pouvez les surcharger au moment de 
<code>docker run</code> avec <code>-e VARIABLE=valeur</code> ou dans 
un fichier Docker Compose.
</tip>

#### Exemple illustratif : Configuration multi-environnement

Imaginons que vous ayez une application avec trois environnements :
développement, staging et production.

**Dockerfile unique** :

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["OrderService/OrderService.csproj", "OrderService/"]
RUN dotnet restore "OrderService/OrderService.csproj"
COPY . .
WORKDIR "/src/OrderService"
RUN dotnet publish "OrderService.csproj" \
    -c Release \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app
RUN adduser --disabled-password --gecos '' appuser && \
    chown -R appuser /app
USER appuser
COPY --from=build /app/publish .

# Valeurs par défaut (développement)
ENV ASPNETCORE_ENVIRONMENT=Development
ENV ASPNETCORE_URLS=http://+:8080

EXPOSE 8080
ENTRYPOINT ["dotnet", "OrderService.dll"]
```

**Déploiement en développement** :

```bash
docker run -d \
  --name order-service-dev \
  -p 8080:8080 \
  order-service:latest
# Utilise les variables du Dockerfile (Development)
```

**Déploiement en staging** :

```bash
docker run -d \
  --name order-service-staging \
  -p 8080:8080 \
  -e ASPNETCORE_ENVIRONMENT=Staging \
  -e ASPNETCORE_URLS=http://+:8080 \
  -e ConnectionStrings__DefaultConnection="Server=staging-db;..." \
  order-service:latest
```

**Déploiement en production** :

```bash
docker run -d \
  --name order-service-prod \
  -p 8080:8080 \
  -e ASPNETCORE_ENVIRONMENT=Production \
  -e ASPNETCORE_URLS=http://+:8080 \
  -e ConnectionStrings__DefaultConnection="Server=prod-db;..." \
  -e SERILOG__MINIMUMLEVEL=Warning \
  order-service:latest
```

<note>
La notation <code>__</code> (double underscore) dans les variables 
d'environnement est une convention .NET pour représenter des sections 
imbriquées dans la configuration. Par exemple, 
<code>ConnectionStrings__DefaultConnection</code> correspond à :
<code>
{
  "ConnectionStrings": {
    "DefaultConnection": "..."
  }
}
</code>
</note>

#### Exercice 1.5 : Configurer un service avec des variables

Vous développez un service de notification qui doit :

- S'exécuter sur le port 5000
- Se connecter à un serveur SMTP
- Avoir un niveau de log différent selon l'environnement

**Énoncé :**

Créez un Dockerfile pour `NotificationService` avec les variables
d'environnement suivantes :

- `ASPNETCORE_ENVIRONMENT` : `Development` par défaut
- `ASPNETCORE_URLS` : Écoute sur le port 5000
- `SMTP__HOST` : `localhost` par défaut
- `SMTP__PORT` : `587` par défaut
- `LOGGING__LOGLEVEL__DEFAULT` : `Information` par défaut

#### Correction exercice 1.5 {collapsible="true"}

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Restauration des dépendances
COPY ["NotificationService/NotificationService.csproj", \
      "NotificationService/"]
RUN dotnet restore "NotificationService/NotificationService.csproj"

# Compilation et publication
COPY . .
WORKDIR "/src/NotificationService"
RUN dotnet publish "NotificationService.csproj" \
    -c Release \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app

# Création de l'utilisateur non-root
RUN adduser --disabled-password --gecos '' notifuser && \
    chown -R notifuser /app
USER notifuser

COPY --from=build /app/publish .

# Variables d'environnement par défaut
ENV ASPNETCORE_ENVIRONMENT=Development
ENV ASPNETCORE_URLS=http://+:5000
ENV SMTP__HOST=localhost
ENV SMTP__PORT=587
ENV LOGGING__LOGLEVEL__DEFAULT=Information

EXPOSE 5000

ENTRYPOINT ["dotnet", "NotificationService.dll"]
```

**Utilisation en production** :

```bash
docker run -d \
  --name notification-service \
  -p 5000:5000 \
  -e ASPNETCORE_ENVIRONMENT=Production \
  -e SMTP__HOST=smtp.company.com \
  -e SMTP__PORT=465 \
  -e SMTP__USER=noreply@company.com \
  -e SMTP__PASSWORD=SecurePassword123! \
  -e LOGGING__LOGLEVEL__DEFAULT=Warning \
  notification-service:latest
```

**Explications :**

1. **Valeurs par défaut** : Le Dockerfile définit des valeurs
   raisonnables pour le développement local (`localhost`, port standard
   `587` pour SMTP).

2. **Surcharge en production** : Au moment du déploiement, nous passons
   des valeurs spécifiques à la production (serveur SMTP réel,
   credentials, niveau de log plus strict).

3. **Sécurité** : Les secrets (comme `SMTP__PASSWORD`) ne sont JAMAIS
   dans le Dockerfile. Ils sont passés au moment du `docker run` ou via
   un système de gestion de secrets (Docker Secrets, Kubernetes Secrets,
   Azure Key Vault, etc.).

---

### Exercice de synthèse : Dockerfile complet et optimisé

Vous allez maintenant mettre en pratique toutes les notions abordées
dans cette partie. Votre mission est de créer un Dockerfile professionnel
pour un service de paiement.

**Contexte** : Le `PaymentService` est une API ASP.NET Core 8.0 qui :

- Dépend de plusieurs packages NuGet (Entity Framework, Serilog, etc.)
- Doit s'exécuter en HTTPS sur le port 5001
- Nécessite des logs structurés en production
- Doit être le plus léger possible pour réduire les coûts cloud

**Énoncé :**

Créez un Dockerfile qui respecte TOUTES les bonnes pratiques suivantes :

1. Utilise un build multi-stage
2. Utilise Alpine Linux pour l'image finale
3. Optimise le cache Docker (fichiers `.csproj` avant le code source)
4. S'exécute avec un utilisateur non-root nommé `paymentuser`
5. Configure les variables d'environnement :
    - `ASPNETCORE_ENVIRONMENT` : `Production`
    - `ASPNETCORE_URLS` : `http://+:5001`
    - `ASPNETCORE_FORWARDEDHEADERS_ENABLED` : `true`
    - `SERILOG__MINIMUMLEVEL` : `Information`

<warning>
Attention à l'ordre des instructions ! L'optimisation du cache et la 
création de l'utilisateur non-root doivent être placées au bon endroit 
pour que tout fonctionne correctement.
</warning>

#### Correction : Dockerfile complet et optimisé {collapsible="true"}

```docker
# ===================================================
# Étape 1 : Build
# ===================================================
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copie des fichiers de projet pour optimiser le cache
COPY ["PaymentService/PaymentService.csproj", \
      "PaymentService/"]

# Restauration des dépendances NuGet
RUN dotnet restore "PaymentService/PaymentService.csproj"

# Copie du reste du code source
COPY . .
WORKDIR "/src/PaymentService"

# Compilation en mode Release
RUN dotnet build "PaymentService.csproj" \
    -c Release \
    -o /app/build

# Publication de l'application
RUN dotnet publish "PaymentService.csproj" \
    -c Release \
    -o /app/publish \
    /p:UseAppHost=false

# ===================================================
# Étape 2 : Image finale (Runtime)
# ===================================================
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app

# Création d'un utilisateur non-root pour la sécurité
RUN adduser \
    --disabled-password \
    --gecos '' \
    --shell /bin/sh \
    paymentuser

# Attribution des permissions sur le répertoire /app
RUN chown -R paymentuser:paymentuser /app

# Basculement vers l'utilisateur non-root
USER paymentuser

# Copie des fichiers publiés depuis l'étape de build
COPY --from=build /app/publish .

# Configuration des variables d'environnement
ENV ASPNETCORE_ENVIRONMENT=Production
ENV ASPNETCORE_URLS=http://+:5001
ENV ASPNETCORE_FORWARDEDHEADERS_ENABLED=true
ENV SERILOG__MINIMUMLEVEL=Information

# Documentation du port exposé
EXPOSE 5001

# Point d'entrée de l'application
ENTRYPOINT ["dotnet", "PaymentService.dll"]
```

**Construction de l'image** :

```bash
docker build -t payment-service:1.0.0 .
```

**Vérification de la taille** :

```bash
docker images payment-service:1.0.0
# REPOSITORY         TAG       SIZE
# payment-service    1.0.0     58.2MB
```

**Lancement du conteneur** :

```bash
docker run -d \
  --name payment-service \
  -p 5001:5001 \
  -e ConnectionStrings__PaymentDb="Host=db;Database=payments;" \
  payment-service:1.0.0
```

**Vérification de l'utilisateur actif** :

```bash
docker exec payment-service whoami
# Résultat : paymentuser
```

**Analyse des avantages de ce Dockerfile** :

1. **Sécurité maximale** :
    - Utilisateur non-root avec permissions minimales
    - Image Alpine avec surface d'attaque réduite
    - Variables d'environnement par défaut sécurisées

2. **Performance optimale** :
    - Build multi-stage : Image finale de ~58 MB au lieu de ~750 MB
    - Cache Docker optimisé : Rebuild en 20s au lieu de 3m30s
    - Alpine Linux : Démarrage 40% plus rapide qu'une image Debian

3. **Maintenabilité** :
    - Structure claire avec séparation build/runtime
    - Variables d'environnement documentées
    - Commentaires explicites pour chaque section

4. **Production-ready** :
    - Configuration adaptée à la production par défaut
    - Support du forwarding de headers pour les proxies
    - Logs structurés avec Serilog configuré

---

### Conclusion de la partie 1

Félicitations ! Vous maîtrisez maintenant les fondamentaux de la
dockerisation optimisée pour .NET. Vous avez appris à :

- **Créer des images légères** en utilisant le multi-stage build et les
  images Alpine, réduisant la taille de 73% en moyenne
- **Accélérer vos builds** grâce à l'optimisation du cache Docker,
  économisant des dizaines de minutes chaque jour
- **Sécuriser vos conteneurs** en appliquant le principe du moindre
  privilège avec des utilisateurs non-root
- **Configurer vos applications** de manière flexible avec les variables
  d'environnement

Ces techniques ne sont pas de simples optimisations, ce sont des
standards de l'industrie. Un Dockerfile mal optimisé peut coûter des
milliers d'euros par an en bande passante, stockage et temps de
déploiement. Un conteneur qui s'exécute en `root` est une vulnérabilité
de sécurité critique que les audits de sécurité refuseront
systématiquement.

La prochaine partie vous montrera comment orchestrer plusieurs
conteneurs ensemble avec Docker Compose, transformant votre application
isolée en un écosystème complet de microservices communicants.

<tip>

<b>Bonnes pratiques à retenir</b>
<ul>
<li>Toujours utiliser le multi-stage build pour séparer la compilation 
de l'exécution</li>
<li>Privilégier Alpine Linux pour les images de production</li>
<li>Copier les fichiers .csproj avant le code source pour optimiser le 
cache</li>
<li>Créer un utilisateur non-root pour chaque application</li>
<li>Définir des variables d'environnement par défaut raisonnables</li>
<li>Ne jamais inclure de secrets dans le Dockerfile</li>
</ul>

</tip>

## 2. Orchestration locale avec Docker Compose

### Introduction : De l'isolement à l'écosystème

Imaginez que vous construisez une ville. Avoir une seule maison isolée,
c'est bien, mais ce n'est pas suffisant. Une ville fonctionnelle a
besoin de routes qui connectent les bâtiments, de réseaux électriques,
d'eau courante, et d'infrastructures partagées. Vos conteneurs Docker
sont exactement comme ces maisons isolées : fonctionnels individuellement,
mais leur vraie puissance se révèle quand ils communiquent entre eux.

**Docker Compose** est votre urbaniste personnel. Au lieu de lancer
manuellement 5, 10 ou 15 conteneurs avec des commandes `docker run`
interminables, vous définissez tout votre écosystème dans un seul
fichier YAML. Une commande, et toute votre infrastructure démarre dans
le bon ordre, avec les bonnes connexions.

L'objectif de cette partie est de lancer tout l'écosystème (APIs, bases
de données, middleware) avec une seule commande, en comprenant les
mécanismes de réseaux, volumes et secrets.

---

### 2.1 Le fichier docker-compose.yml : votre partition d'orchestre {id="notion-2.1"}

#### L'art de la coordination

Pensez à un chef d'orchestre dirigeant une symphonie. Chaque musicien
a sa partition, mais c'est le chef qui coordonne l'ensemble pour que la
musique soit harmonieuse. Docker Compose est ce chef d'orchestre. Il lit
une partition (le fichier `docker-compose.yml`) qui décrit tous vos
services, leurs dépendances, et comment ils doivent interagir.

#### Présentation du fichier docker-compose.yml

Voici un exemple complet pour une architecture de microservices :

```yaml
version: '3.8'

services:
  order-api:
    build:
      context: .
      dockerfile: OrderService/Dockerfile
    ports:
      - "5001:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ConnectionStrings__OrderDb=Host=postgres;Database=orders;Username=orderuser;Password=orderpass
    depends_on:
      - postgres
      - rabbitmq
    networks:
      - backend

  notification-service:
    build:
      context: .
      dockerfile: NotificationService/Dockerfile
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - RabbitMQ__Host=rabbitmq
    depends_on:
      - rabbitmq
    networks:
      - backend

  postgres:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=orderuser
      - POSTGRES_PASSWORD=orderpass
      - POSTGRES_DB=orders
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - backend

  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - "15672:15672"
    environment:
      - RABBITMQ_DEFAULT_USER=guest
      - RABBITMQ_DEFAULT_PASS=guest
    networks:
      - backend

networks:
  backend:
    driver: bridge

volumes:
  postgres-data:
```

#### Documentation des éléments clés

**services** : Définit tous les conteneurs de votre application

- Chaque service a un nom unique qui devient son nom DNS

**build** : Construit l'image à partir d'un Dockerfile

- `context` : Le répertoire racine pour la construction
- `dockerfile` : Le chemin vers le Dockerfile spécifique

**image** : Utilise une image préexistante depuis Docker Hub

**ports** : Expose les ports du conteneur vers l'hôte

- Format : `"PORT_HOTE:PORT_CONTENEUR"`

**environment** : Définit les variables d'environnement

**depends_on** : Définit l'ordre de démarrage

- Attention : cela ne garantit pas que le service soit PRÊT

**networks** : Spécifie à quels réseaux le service appartient

**volumes** : Monte un volume pour la persistance

<tip>
Le nom du service dans <code>docker-compose.yml</code> devient 
automatiquement un nom DNS. Ainsi, <code>postgres</code> est accessible 
depuis les autres conteneurs via <code>Host=postgres</code>.
</tip>

#### Exemple illustratif : Communication entre services

```mermaid
graph LR
    A[Client] -->|:5001| B[order-api]
    B -->|SQL| C[postgres]
    B -->|Publish| D[rabbitmq]
    D -->|Subscribe| E[notification-service]
    style B fill: #4A90E2
    style C fill: #336791
    style D fill: #FF6600
    style E fill: #90EE90
```

Dans votre code C#, vous pouvez utiliser directement le nom du service :

```docker
"ConnectionStrings": {
  "OrderDb": "Host=postgres;Database=orders;..."
}
```

Le mot `postgres` est automatiquement résolu vers l'IP du conteneur !

#### Exercice 2.1 : Créer votre premier docker-compose.yml

Créez un `docker-compose.yml` avec trois services :

- `ProductService` : API ASP.NET Core (port 5002)
- `Redis` : Cache (port 6379)
- `PostgreSQL` : Base de données

Le ProductService doit se connecter à Redis et PostgreSQL.

#### Correction exercice 2.1 {collapsible="true"}

```yaml
version: '3.8'

services:
  product-service:
    build:
      context: .
      dockerfile: ProductService/Dockerfile
    ports:
      - "5002:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - REDIS__HOST=redis
      - ConnectionStrings__ProductDb=Host=postgres;Database=products;Username=productuser;Password=productpass
    depends_on:
      - postgres
      - redis
    networks:
      - backend

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    networks:
      - backend

  postgres:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=productuser
      - POSTGRES_PASSWORD=productpass
      - POSTGRES_DB=products
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - backend

networks:
  backend:
    driver: bridge

volumes:
  postgres-data:
```

**Commandes de gestion** :

```bash
docker-compose up -d        # Démarrer
docker-compose ps           # Vérifier l'état
docker-compose logs -f      # Voir les logs
docker-compose down         # Arrêter
```

---

### 2.2 Réseaux et Volumes : les artères de votre infrastructure {id="notion-2.2"}

#### Les autoroutes invisibles

Dans Docker, les **networks** sont les autoroutes qui permettent aux
conteneurs de communiquer, et les **volumes** sont les entrepôts qui
gardent vos données en sécurité même après un redémarrage.

#### Présentation des réseaux Docker

Vous pouvez définir plusieurs réseaux pour segmenter votre infrastructure :

```yaml
version: '3.8'

services:
  web-api:
    build: ./WebAPI
    ports:
      - "443:8080"
    networks:
      - frontend
      - backend

  order-service:
    build: ./OrderService
    networks:
      - backend

  postgres:
    image: postgres:15-alpine
    networks:
      - backend
    volumes:
      - db-data:/var/lib/postgresql/data

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true

volumes:
  db-data:
```

**Diagramme de segmentation** :

```mermaid
graph TB
    subgraph "Réseau Frontend"
        A[web-api]
    end

    subgraph "Réseau Backend"
        A
        B[order-service]
        C[postgres]
    end

    D[Internet] -->|:443| A
    A --> B
    B --> C
```

<tip>
L'option <code>internal: true</code> empêche toute communication vers 
l'extérieur. Idéal pour isoler vos bases de données.
</tip>

#### Documentation des volumes

**Volumes nommés** (Recommandé) :

```yaml
volumes:
  postgres-data:
  redis-cache:
```

Avantages : Gérés par Docker, faciles à sauvegarder, survivent à
`docker-compose down`.

**Bind mounts** (Développement) :

```yaml
services:
  web-api:
    volumes:
      - ./logs:/app/logs
      - ./config:/app/config:ro
```

Avantages : Modifications visibles immédiatement, `:ro` = read-only.

#### Exemple illustratif : Persistance des données

**Sans volume** (données perdues) :

```yaml
services:
  postgres:
    image: postgres:15-alpine
```

Après `docker-compose down`, toutes vos données sont perdues !

**Avec volume** (données persistées) :

```yaml
services:
  postgres:
    image: postgres:15-alpine
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

Les données survivent à `docker-compose down` et sont restaurées au
prochain `up`.

<warning>
<code>docker-compose down -v</code> supprime AUSSI les volumes. 
Attention à ne pas perdre vos données !
</warning>

#### Exercice 2.2 : Segmentation réseau

Créez un système avec :

- `ShopAPI` (frontend + backend) : Accessible depuis Internet
- `PaymentService` (backend uniquement)
- `PostgreSQL` (backend uniquement)

Le réseau backend doit être `internal: true`.

#### Correction exercice 2.2 {collapsible="true"}

```yaml
version: '3.8'

services:
  shop-api:
    build: ./ShopAPI
    ports:
      - "443:8080"
    environment:
      - PaymentService__Url=http://payment-service:8080
    networks:
      - public
      - private
    depends_on:
      - payment-service

  payment-service:
    build: ./PaymentService
    environment:
      - ConnectionStrings__PaymentDb=Host=postgres;Database=payments
    networks:
      - private
    depends_on:
      - postgres

  postgres:
    image: postgres:15-alpine
    environment:
      - POSTGRES_PASSWORD=SecurePass123
    networks:
      - private
    volumes:
      - postgres-data:/var/lib/postgresql/data

networks:
  public:
    driver: bridge
  private:
    driver: bridge
    internal: true

volumes:
  postgres-data:
```

**Sécurité** : PaymentService et PostgreSQL sont inaccessibles depuis
Internet. Seul ShopAPI peut les contacter.

---

### 2.3 Gestion des secrets et configuration avec .env {id="notion-2.3"}

#### Le coffre-fort de votre infrastructure

Vous ne voulez JAMAIS écrire des mots de passe directement dans
`docker-compose.yml` car ce fichier sera versionné dans Git. À la place,
utilisez des fichiers `.env`.

#### Présentation des fichiers .env

**Structure du projet** :

```
projet/
├── docker-compose.yml
├── .env
├── .gitignore
```

**Fichier .env** :

```env
POSTGRES_USER=admin
POSTGRES_PASSWORD=SuperSecretPass123!
POSTGRES_DB=orders
RABBITMQ_USER=orderuser
RABBITMQ_PASSWORD=RabbitSecure456!
API_PORT=5001
```

**Fichier docker-compose.yml** :

```yaml
version: '3.8'

services:
  order-api:
    build: ./OrderService
    ports:
      - "${API_PORT}:8080"
    environment:
      - ConnectionStrings__OrderDb=Host=postgres;Database=${POSTGRES_DB};Username=${POSTGRES_USER};Password=${POSTGRES_PASSWORD}

  postgres:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=${POSTGRES_DB}
```

**Fichier .gitignore (CRUCIAL)** :

```gitignore
.env
docker-compose.override.yml
```

<warning>
Ajoutez TOUJOURS <code>.env</code> à <code>.gitignore</code>. Un secret 
committé sur Git est compromis définitivement.
</warning>

#### Documentation des bonnes pratiques

**Substitution de variables** :

- Format : `${VARIABLE_NAME}`
- Valeur par défaut : `${VARIABLE_NAME:-default}`
- Obligatoire : `${VARIABLE_NAME?error}`

**Hiérarchie** :

1. Variables d'environnement du shell
2. Fichier `.env`
3. Valeurs par défaut

#### Exemple illustratif : Environnements multiples

Créez trois fichiers de configuration :

**Fichier .env.development** :

```env
ENVIRONMENT=Development
API_PORT=5001
DB_PASSWORD=devpass
LOG_LEVEL=Debug
```

**Fichier .env.production** :

```env
ENVIRONMENT=Production
API_PORT=443
DB_PASSWORD=UltraSecure789!
LOG_LEVEL=Warning
```

**Déploiement** :

```bash
# Développement
cp .env.development .env
docker-compose up -d

# Production
cp .env.production .env
docker-compose up -d
```

<tip>
Créez un fichier <code>.env.example</code> avec des valeurs factices 
et commitez-le. Il servira de template :
<code>POSTGRES_PASSWORD=changeme</code>
</tip>

#### Exercice 2.3 : Configuration sécurisée

Créez un système de paiement avec :

- Des identifiants PostgreSQL dans `.env`
- Une clé API Stripe dans `.env`
- Deux environnements (dev et prod)

#### Correction exercice 2.3 {collapsible="true"}

**Fichier docker-compose.yml** :

```yaml
version: '3.8'

services:
  payment-api:
    build: ./PaymentAPI
    ports:
      - "${API_PORT}:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=${ENVIRONMENT}
      - ConnectionStrings__PaymentDb=Host=postgres;Username=${POSTGRES_USER};Password=${POSTGRES_PASSWORD}
      - Stripe__ApiKey=${STRIPE_API_KEY}
    depends_on:
      - postgres

  postgres:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

**Fichier .env.development** :

```env
ENVIRONMENT=Development
API_PORT=5003
POSTGRES_USER=devuser
POSTGRES_PASSWORD=devpass123
STRIPE_API_KEY=sk_test_51AbCdEfGhIj
```

**Fichier .env.production** :

```env
ENVIRONMENT=Production
API_PORT=443
POSTGRES_USER=prod_user
POSTGRES_PASSWORD=8Kx#mQ2$pL9@
STRIPE_API_KEY=sk_live_51XyZaBcDeF
```

**Fichier .gitignore** :

```gitignore
.env
.env.development
.env.production
```

---

### Exercice de synthèse : Infrastructure complète

Créez une infrastructure Docker Compose pour un système e-commerce avec :

**Services** :

- `api-gateway` (port 443)
- `order-service`
- `inventory-service`
- `notification-worker`
- `postgres`
- `rabbitmq`

**Contraintes** :

- Deux réseaux : `frontend` et `backend`
- PostgreSQL avec volume
- RabbitMQ avec management (port 15672)
- Secrets dans `.env`

#### Correction : Infrastructure complète {collapsible="true"}

**Fichier docker-compose.yml** :

```yaml
version: '3.8'

services:
  api-gateway:
    build: ./ApiGateway
    ports:
      - "443:8080"
    environment:
      - OrderService__Url=http://order-service:8080
      - InventoryService__Url=http://inventory-service:8080
    depends_on:
      - order-service
      - inventory-service
    networks:
      - frontend
      - backend

  order-service:
    build: ./OrderService
    environment:
      - ConnectionStrings__OrderDb=Host=postgres;Database=${DB_NAME};Username=${DB_USER};Password=${DB_PASSWORD}
      - RabbitMQ__Host=rabbitmq
    depends_on:
      - postgres
      - rabbitmq
    networks:
      - backend

  inventory-service:
    build: ./InventoryService
    environment:
      - ConnectionStrings__InventoryDb=Host=postgres;Database=${DB_NAME};Username=${DB_USER};Password=${DB_PASSWORD}
    depends_on:
      - postgres
    networks:
      - backend

  notification-worker:
    build: ./NotificationWorker
    environment:
      - RabbitMQ__Host=rabbitmq
      - SMTP__Host=${SMTP_HOST}
    depends_on:
      - rabbitmq
    networks:
      - backend

  postgres:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=${DB_NAME}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - backend

  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - "15672:15672"
    environment:
      - RABBITMQ_DEFAULT_USER=${RABBITMQ_USER}
      - RABBITMQ_DEFAULT_PASS=${RABBITMQ_PASSWORD}
    networks:
      - backend

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true

volumes:
  postgres-data:
```

**Fichier .env** :

```env
DB_USER=ecommerce_user
DB_PASSWORD=SecureDbPass123!
DB_NAME=ecommerce
RABBITMQ_USER=orderuser
RABBITMQ_PASSWORD=RabbitPass456!
SMTP_HOST=smtp.gmail.com
```

**Commandes** :

```bash
docker-compose up -d
docker-compose ps
docker-compose logs -f order-service
docker-compose down
```

---

### Conclusion de la partie 2

Vous maîtrisez maintenant l'orchestration locale avec Docker Compose :

- **Définir une infrastructure complète** dans un fichier YAML
- **Segmenter vos réseaux** pour la sécurité
- **Persister vos données** avec des volumes
- **Gérer les secrets** avec des fichiers `.env`

Docker Compose transforme la gestion d'environnements complexes en une
expérience simple : une commande pour démarrer, une pour arrêter.

La prochaine partie vous montrera **.NET Aspire**, qui révolutionne
l'orchestration en combinant la simplicité de Docker Compose avec la
puissance d'orchestrateurs modernes.

<tip>
<b>Commandes essentielles</b>
<ul>
<li><code>docker-compose up -d</code> : Démarrer en arrière-plan</li>
<li><code>docker-compose down</code> : Arrêter et supprimer</li>
<li><code>docker-compose logs -f</code> : Logs en temps réel</li>
<li><code>docker-compose ps</code> : État des services</li>
<li><code>docker-compose exec service bash</code> : Shell dans un conteneur</li>
</ul>
</tip>

## 3. La révolution .NET Aspire

### Introduction : L'évolution vers l'intelligence orchestrée

Imaginez que vous dirigez un restaurant. Au début, vous faites tout
vous-même. Puis, vous embauchez du personnel, mais vous devez leur
expliquer chaque tâche. Finalement, vous mettez en place un système où
chacun connaît son rôle, où les commandes circulent automatiquement, et
où vous avez un tableau de bord qui montre tout en temps réel.

C'est exactement ce que **.NET Aspire** apporte à vos microservices.
Vous avez créé des conteneurs Docker, puis les avez orchestrés avec
Docker Compose. Maintenant, .NET Aspire automatise la configuration,
découvre les services automatiquement, et offre une observabilité
complète sans effort.

L'objectif de cette partie est de découvrir le framework de Microsoft
qui simplifie le développement distribué, transformant des dizaines de
lignes de YAML en quelques lignes de C# typé.

---

### 3.1 Qu'est-ce que .NET Aspire ? {id="notion-3.1"}

#### Un framework d'opinions pour le cloud

Pensez à un GPS moderne. Vous pourriez conduire avec une carte papier,
mais un GPS vous donne des recommandations intelligentes. .NET Aspire
est ce GPS pour vos applications cloud natives.

.NET Aspire n'est PAS un orchestrateur comme Kubernetes. C'est un
**stack d'opinions** qui facilite le développement d'applications
distribuées.

#### Présentation des trois piliers d'Aspire

```mermaid
graph TB
    A[.NET Aspire] --> B[AppHost]
    A --> C[Composants]
    A --> D[Dashboard]
    B --> B1[Orchestration locale]
    C --> C1[NuGet packages]
    D --> D1[Logs + Traces + Métriques]
    style A fill: #512BD4
    style B fill: #4A90E2
    style C fill: #90EE90
    style D fill: #FFB84D
```

**1. AppHost** : Définit votre infrastructure en C# au lieu de YAML

**2. Composants** : Packages NuGet encapsulant les bonnes pratiques
(Redis, PostgreSQL, RabbitMQ)

**3. Dashboard** : Interface web agrégeant logs, traces et métriques

#### Documentation des concepts clés

**Ce que .NET Aspire N'EST PAS** :

- Un remplaçant de Kubernetes en production
- Obligatoire pour .NET

**Ce que .NET Aspire EST** :

- Un accélérateur de développement local
- Un générateur de manifestes de déploiement

**Comparaison avec Docker Compose** :

| Aspect            | Docker Compose | .NET Aspire      |
|-------------------|----------------|------------------|
| Configuration     | YAML           | C# typé          |
| Service Discovery | DNS            | Automatique      |
| Observabilité     | Logs bruts     | Dashboard unifié |

#### Exemple illustratif : Hello Aspire

**Installation** :

```bash
dotnet workload install aspire
dotnet new aspire -n MyAspireApp
```

**AppHost - Program.cs** :

```docker
var builder = DistributedApplication.CreateBuilder(args);

var apiService = builder.AddProject<Projects.MyAspireApp_ApiService>(
    "apiservice");

builder.AddProject<Projects.MyAspireApp_Web>("webfrontend")
    .WithReference(apiService);

builder.Build().Run();
```

Aspire démarre automatiquement les deux services et le Dashboard sur
`http://localhost:15888`.

<note>
<code>Projects.MyAspireApp_ApiService</code> est généré automatiquement 
par le SDK, garantissant un typage fort.
</note>

#### Exercice 3.1 : Créer votre première application Aspire

Créez une application avec :

- AppHost
- `WeatherService` (API)
- `WeatherFrontend` (Web)

#### Correction exercice 3.1 {collapsible="true"}

```bash
dotnet new aspire -n WeatherApp
```

**AppHost - Program.cs** :

```docker
var builder = DistributedApplication.CreateBuilder(args);

var weatherService = builder
    .AddProject<Projects.WeatherApp_WeatherService>(
        "weatherservice");

builder.AddProject<Projects.WeatherApp_WeatherFrontend>(
        "weatherfrontend")
    .WithReference(weatherService);

builder.Build().Run();
```

Le Dashboard s'ouvre automatiquement et montre vos services démarrer.

---

### 3.2 Le projet AppHost : définir son infrastructure en C# {id="notion-3.2"}

#### Le langage de l'infrastructure

Au lieu de YAML non typé, utilisez C# avec IntelliSense, refactoring et
détection d'erreurs à la compilation.

#### Présentation des ressources Aspire

Une ressource peut être :

- Un projet .NET (`AddProject`)
- Un conteneur (`AddContainer`)
- Une base de données (`AddPostgres`, `AddRedis`)

**Exemple complet** :

```docker
var builder = DistributedApplication.CreateBuilder(args);

var postgres = builder.AddPostgres("postgres")
    .WithPgAdmin()
    .AddDatabase("ordersdb");

var redis = builder.AddRedis("cache")
    .WithRedisCommander();

var messaging = builder.AddRabbitMQ("messaging")
    .WithManagementPlugin();

var orderApi = builder
    .AddProject<Projects.OrderService>("orderapi")
    .WithReference(postgres)
    .WithReference(redis)
    .WithReference(messaging);

builder.AddProject<Projects.OrderWorker>("orderworker")
    .WithReference(postgres)
    .WithReference(messaging);

builder.Build().Run();
```

```mermaid
graph TB
    A[orderapi] --> B[postgres]
    A --> C[redis]
    A --> D[messaging]
    D --> E[orderworker]
    E --> B
```

#### Documentation des méthodes

**AddProject** : Ajoute un projet .NET
**AddPostgres** : Conteneur PostgreSQL avec config automatique
**AddRedis** : Conteneur Redis
**WithReference** : Crée une dépendance, injecte les variables
d'environnement

<tip>
Les appels <code>With...</code> se chaînent : 
<code>.WithPgAdmin().WithVolume(...)</code>
</tip>

#### Exemple illustratif : Configuration avancée

```docker
var postgres = builder.AddPostgres("postgres")
    .WithEnvironment("POSTGRES_MAX_CONNECTIONS", "200")
    .WithVolume("postgres-data", "/var/lib/postgresql/data")
    .WithPgAdmin(c => c.WithHostPort(8081))
    .AddDatabase("ordersdb");

var api = builder.AddProject<Projects.OrderApi>("orderapi")
    .WithReference(postgres)
    .WithEnvironment("LOG_LEVEL", "Debug")
    .WithHttpEndpoint(port: 5001, name: "https");
```

#### Exercice 3.2 : Infrastructure complète

Créez un système de blog avec PostgreSQL, Redis, BlogApi, BlogWorker,
BlogWeb.

#### Correction exercice 3.2 {collapsible="true"}

```docker
var builder = DistributedApplication.CreateBuilder(args);

var postgres = builder.AddPostgres("postgres")
    .WithPgAdmin()
    .AddDatabase("blogdb");

var redis = builder.AddRedis("cache");

var blogApi = builder
    .AddProject<Projects.BlogApi>("blogapi")
    .WithReference(postgres)
    .WithReference(redis);

builder.AddProject<Projects.BlogWorker>("blogworker")
    .WithReference(postgres);

builder.AddProject<Projects.BlogWeb>("blogweb")
    .WithReference(blogApi);

builder.Build().Run();
```

---

### 3.3 Service Discovery automatique {id="notion-3.3"}

#### Le carnet d'adresses intelligent

Au lieu de URLs en dur, vos services demandent "où est orderapi ?" et
Aspire répond automatiquement.

#### Présentation du Service Discovery

Quand vous faites `WithReference(orderApi)`, Aspire :

1. Injecte les variables d'environnement avec les URLs
2. Configure le Service Discovery automatique
3. Permet l'usage de `HttpClient` avec des noms logiques

**Sans Aspire** :

```docker
// appsettings.json
{ "OrderApiUrl": "http://localhost:5001" }

// Program.cs
builder.Services.AddHttpClient("OrderApi", client =>
{
    client.BaseAddress = new Uri(
        builder.Configuration["OrderApiUrl"]);
});
```

**Avec Aspire** :

```docker
// AppHost
var orderApi = builder.AddProject<Projects.OrderApi>("orderapi");
builder.AddProject<Projects.Frontend>("frontend")
    .WithReference(orderApi);

// Frontend - Program.cs
builder.Services.AddHttpClient<IOrderService, OrderService>(
    client => client.BaseAddress = new("https+http://orderapi"));

// OrderService.cs
public class OrderService : IOrderService
{
    private readonly HttpClient _client;

    public OrderService(HttpClient client) => _client = client;

    public async Task<Order[]> GetOrdersAsync()
    {
        return await _client
            .GetFromJsonAsync<Order[]>("/orders");
    }
}
```

<note>
<code>https+http://</code> indique HTTPS en priorité, avec fallback HTTP.
</note>

#### Documentation du mécanisme

**Variables injectées** :

```
services__orderapi__http__0=http://localhost:5001
services__orderapi__https__0=https://localhost:5002
```

**Schéma URI** :

- `https+http://orderapi` : Service Discovery
- `http://localhost:5001` : URL classique

#### Exercice 3.3 : Service Discovery

Créez `ProductApi` et `ShopFrontend` avec Service Discovery.

#### Correction exercice 3.3 {collapsible="true"}

**AppHost** :

```docker
var productApi = builder
    .AddProject<Projects.ProductApi>("productapi");

builder.AddProject<Projects.ShopFrontend>("shopfrontend")
    .WithReference(productApi);
```

**ProductApi** :

```docker
var builder = WebApplication.CreateBuilder(args);
builder.AddServiceDefaults();

var app = builder.Build();

app.MapGet("/products", () => new[]
{
    new Product(1, "Laptop", 999.99m),
    new Product(2, "Mouse", 29.99m)
});

app.Run();

record Product(int Id, string Name, decimal Price);
```

**ShopFrontend** :

```docker
var builder = WebApplication.CreateBuilder(args);
builder.AddServiceDefaults();

builder.Services.AddHttpClient<IProductService, ProductService>(
    client => client.BaseAddress = new("https+http://productapi"));

var app = builder.Build();

app.MapGet("/", async (IProductService svc) =>
{
    return await svc.GetProductsAsync();
});

app.Run();
```

**ProductService.cs** :

```docker
public interface IProductService
{
    Task<Product[]> GetProductsAsync();
}

public class ProductService : IProductService
{
    private readonly HttpClient _client;

    public ProductService(HttpClient client) => _client = client;

    public async Task<Product[]> GetProductsAsync()
    {
        return await _client
            .GetFromJsonAsync<Product[]>("/products")
            ?? Array.Empty<Product>();
    }
}
```

---

### 3.4 Le Dashboard Aspire : l'observabilité sans effort {id="notion-3.4"}

#### Votre centre de contrôle

Le **Dashboard Aspire** agrège automatiquement logs, traces et métriques
dans une interface élégante. Zéro configuration.

#### Présentation du Dashboard

Accessible sur `http://localhost:15888`, il offre :

1. **Vue d'ensemble** : État de tous les services
2. **Logs structurés** : Tous les logs filtrables
3. **Traces distribuées** : Visualisation des appels
4. **Métriques** : CPU, RAM, requêtes/sec

```mermaid
graph LR
    A[Services] -->|Logs| B[Dashboard]
    A -->|Traces| B
    A -->|Métriques| B
    B --> C[Vue Logs]
    B --> D[Vue Traces]
    B --> E[Vue Métriques]
```

#### Documentation des vues

**Resources** : Liste de tous les services avec état et URLs
**Console Output** : Logs bruts en temps réel
**Structured Logs** : Logs formatés avec filtres
**Traces** : Requêtes distribuées avec temps par service
**Metrics** : Graphiques CPU, RAM, latence

<note>
Aspire utilise OpenTelemetry, le standard de l'industrie.
</note>

#### Exemple illustratif : Débogage

**OrderApi avec bug intentionnel** :

```docker
app.MapGet("/orders", async () =>
{
    await Task.Delay(Random.Shared.Next(100, 3000));
    
    return new[]
    {
        new Order(1, "Order 1", 100m)
    };
});
```

**Dashboard montre** :

- Traces : Requête prend 2.8s (en rouge)
- Metrics : Pics de latence à 3s
- Logs : "Request took longer than 1000ms"

Sans Aspire, vous devriez installer et configurer Seq, Jaeger, et
Prometheus. Avec Aspire, **tout est automatique**.

#### Exercice 3.4 : Explorer le Dashboard

Créez `WeatherApi` et `WeatherFrontend`, puis utilisez le Dashboard
pour identifier le service lent.

#### Correction exercice 3.4 {collapsible="true"}

**AppHost** :

```docker
var weatherApi = builder
    .AddProject<Projects.WeatherApi>("weatherapi");

builder.AddProject<Projects.WeatherFrontend>("frontend")
    .WithReference(weatherApi);
```

**WeatherApi** :

```docker
app.MapGet("/weather", async (ILogger<Program> logger) =>
{
    var delay = Random.Shared.Next(50, 500);
    logger.LogInformation("Delay: {Delay}ms", delay);
    await Task.Delay(delay);
    
    return new WeatherForecast(
        DateOnly.FromDateTime(DateTime.Now),
        Random.Shared.Next(-10, 40),
        "Sunny");
});

record WeatherForecast(DateOnly Date, int Temp, string Summary);
```

**WeatherFrontend** :

```docker
builder.Services.AddHttpClient<WeatherClient>(
    client => client.BaseAddress = new("https+http://weatherapi"));

app.MapGet("/", async (WeatherClient client, 
                       ILogger<Program> logger) =>
{
    logger.LogInformation("Fetching weather");
    var weather = await client.GetWeatherAsync();
    logger.LogInformation("Received: {Summary}", weather.Summary);
    return weather;
});
```

**Dans le Dashboard** :

- **Traces** : Voyez le chemin Frontend → Api
- **Logs** : Filtrez par "weatherapi" pour voir les délais
- **Metrics** : Graphique de latence montre variations 50-500ms

---

### Exercice de synthèse : Application complète

Créez une gestion de tâches avec TaskApi (PostgreSQL),
NotificationWorker (RabbitMQ), TaskWeb.

#### Correction : Application complète {collapsible="true"}

**AppHost** :

```docker
var builder = DistributedApplication.CreateBuilder(args);

var postgres = builder.AddPostgres("postgres")
    .WithPgAdmin()
    .AddDatabase("tasksdb");

var messaging = builder.AddRabbitMQ("messaging")
    .WithManagementPlugin();

var taskApi = builder
    .AddProject<Projects.TaskApi>("taskapi")
    .WithReference(postgres)
    .WithReference(messaging);

builder.AddProject<Projects.NotificationWorker>("notificationworker")
    .WithReference(messaging);

builder.AddProject<Projects.TaskWeb>("taskweb")
    .WithReference(taskApi);

builder.Build().Run();
```

**TaskApi** :

```docker
var builder = WebApplication.CreateBuilder(args);
builder.AddServiceDefaults();
builder.AddNpgsqlDbContext<TaskDbContext>("tasksdb");

var app = builder.Build();

app.MapGet("/tasks", async (TaskDbContext db) =>
    await db.Tasks.ToListAsync());

app.MapPost("/tasks", async (TaskDbContext db, TaskItem task) =>
{
    db.Tasks.Add(task);
    await db.SaveChangesAsync();
    return Results.Created($"/tasks/{task.Id}", task);
});

app.Run();
```

**Dashboard affiche** :

- 6 ressources (postgres, pgadmin, messaging, services)
- Traces : TaskWeb → TaskApi → PostgreSQL
- Logs structurés de tous les services
- Métriques de performance

---

### Conclusion de la partie 3

Vous venez de découvrir .NET Aspire :

- **AppHost en C#** : Infrastructure typée et vérifiable
- **Service Discovery** : URLs automatiques
- **Dashboard intégré** : Observabilité gratuite
- **Composants** : Bonnes pratiques encapsulées

.NET Aspire transforme l'expérience de développement : de dizaines de
fichiers YAML à quelques lignes de C#, avec observabilité complète
automatique.

La prochaine partie montrera le passage vers la production avec
Kubernetes et CI/CD.

## 4. Vers la production : Kubernetes et Cloud

### Introduction : Du laboratoire à la production

Imaginez que vous avez créé une recette de cuisine exceptionnelle dans votre cuisine personnelle. Vous l'avez testée,
perfectionnée, et maintenant vous voulez ouvrir un restaurant qui servira cette recette à des centaines de clients
chaque jour. Votre cuisine domestique ne suffira pas : il vous faut un équipement professionnel, plusieurs cuisiniers,
une gestion des stocks, un service en salle coordonné.

C'est exactement le passage que nous allons effectuer maintenant. Vous avez développé vos microservices localement avec
Docker et .NET Aspire. Ils fonctionnent parfaitement sur votre machine. Mais la production demande bien plus : haute
disponibilité, scaling automatique, résilience aux pannes, déploiements sans interruption de service, gestion de la
configuration sécurisée, et monitoring en temps réel.

**Kubernetes** est la plateforme de référence pour orchestrer des conteneurs en production. Il gère automatiquement le
déploiement, le scaling, et la réparation de vos applications conteneurisées. .NET Aspire, avec l'outil **Aspirate**,
peut générer automatiquement les manifestes Kubernetes nécessaires à partir de votre AppHost.

L'objectif de cette partie est de comprendre comment transformer votre environnement de développement Aspire en un
déploiement production-ready sur Kubernetes, que ce soit sur Azure Kubernetes Service (AKS), Amazon EKS, Google GKE, ou
même un cluster on-premise.

---

### 4.1 Introduction à Kubernetes : l'orchestrateur de référence {id="notion-4.1"}

#### Le chef d'orchestre planétaire

Pensez à un aéroport international. Des centaines d'avions décollent et atterrissent chaque jour. Il y a une tour de
contrôle qui coordonne tout : assignation des portes, gestion du trafic, maintenance préventive, redirection en cas de
problème météo. Chaque avion (conteneur) a une destination (service), et la tour (Kubernetes) s'assure que tout arrive à
bon port.

Kubernetes ne gère pas UN serveur, mais des CLUSTERS de serveurs (appelés nœuds). Si un nœud tombe en panne, Kubernetes
déplace automatiquement vos conteneurs vers d'autres nœuds. Si votre application reçoit un pic de trafic, Kubernetes
lance automatiquement plus d'instances. C'est l'orchestration au niveau industriel.

#### Présentation des concepts fondamentaux de Kubernetes

Kubernetes utilise une architecture déclarative. Vous ne dites pas à Kubernetes "démarre ce conteneur, puis celui-là".
Vous déclarez : "Je veux 3 instances de OrderApi toujours en cours d'exécution", et Kubernetes fait le nécessaire pour
maintenir cet état désiré.

**Architecture de haut niveau** :

```mermaid
graph TB
    subgraph "Cluster Kubernetes"
        A[Control Plane]

        subgraph "Nœud 1"
            B1[Pod: OrderApi]
            B2[Pod: OrderApi]
        end

        subgraph "Nœud 2"
            C1[Pod: Frontend]
            C2[Pod: OrderWorker]
        end

        subgraph "Nœud 3"
            D1[Pod: PostgreSQL]
            D2[Pod: Redis]
        end
    end

    A -->|Orchestre| B1
    A -->|Orchestre| B2
    A -->|Orchestre| C1
    A -->|Orchestre| C2
    A -->|Orchestre| D1
    A -->|Orchestre| D2
    style A fill: #326CE5
    style B1 fill: #4A90E2
    style B2 fill: #4A90E2
    style C1 fill: #90EE90
    style C2 fill: #FFB84D
    style D1 fill: #336791
    style D2 fill: #DC382D
```

**Concepts clés** :

**Pod** : La plus petite unité de déploiement dans Kubernetes. Un Pod contient un ou plusieurs conteneurs qui partagent
le même réseau et le même stockage. Dans la plupart des cas, un Pod = un conteneur.

**Deployment** : Décrit comment déployer et mettre à jour vos Pods. Vous spécifiez l'image Docker, le nombre de
réplicas, et Kubernetes maintient cet état.

**Service** : Un point d'accès stable pour vos Pods. Même si les Pods sont détruits et recréés (avec de nouvelles IPs),
le Service garde toujours la même adresse IP virtuelle.

**ConfigMap** : Stocke la configuration non-sensible (URLs, paramètres)

**Secret** : Stocke les informations sensibles (mots de passe, clés API) de manière chiffrée

**Ingress** : Gère l'accès HTTP/HTTPS depuis l'extérieur du cluster vers vos services internes

**Namespace** : Permet de segmenter votre cluster en environnements virtuels (dev, staging, prod)

#### Documentation de l'anatomie d'un manifeste Kubernetes

Un manifeste Kubernetes est un fichier YAML qui décrit une ressource. Voici un exemple de Deployment :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orderapi-deployment
  namespace: production
  labels:
    app: orderapi
    version: v1
spec:
  replicas: 3
  selector:
    matchLabels:
      app: orderapi
  template:
    metadata:
      labels:
        app: orderapi
        version: v1
    spec:
      containers:
        - name: orderapi
          image: myregistry.azurecr.io/orderapi:1.0.0
          ports:
            - containerPort: 8080
              name: http
          env:
            - name: ASPNETCORE_ENVIRONMENT
              value: "Production"
            - name: ConnectionStrings__OrderDb
              valueFrom:
                secretKeyRef:
                  name: database-secrets
                  key: connection-string
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
```

**Explications détaillées** :

**apiVersion** : Version de l'API Kubernetes utilisée (apps/v1 pour les Deployments)

**kind** : Type de ressource (Deployment, Service, ConfigMap, etc.)

**metadata** : Métadonnées de la ressource

- `name` : Nom unique dans le namespace
- `namespace` : Environnement virtuel où la ressource existe
- `labels` : Tags clé-valeur pour organiser et sélectionner les ressources

**spec** : Spécification de l'état désiré

- `replicas` : Nombre d'instances (Pods) à maintenir en cours d'exécution
- `selector` : Comment identifier les Pods appartenant à ce Deployment
- `template` : Modèle de Pod à créer

**template.spec.containers** : Liste des conteneurs dans le Pod

- `image` : Image Docker à utiliser (incluant le registry)
- `ports` : Ports exposés par le conteneur
- `env` : Variables d'environnement
- `resources` : Limites de CPU et RAM (requests = garanti, limits = maximum)

**livenessProbe** : Vérifie si le conteneur est vivant

- Si elle échoue plusieurs fois, Kubernetes redémarre le conteneur

**readinessProbe** : Vérifie si le conteneur est prêt à recevoir du trafic

- Si elle échoue, le Pod est retiré du Service temporairement

<tip>
Les ressources sont exprimées en milliCPU (250m = 0.25 CPU) et Mebibytes 
(256Mi = 256 MB). Ces limites évitent qu'un seul Pod monopolise toutes 
les ressources du nœud.
</tip>

#### Exemple illustratif : Deployment complet d'une application

Voici un exemple réel avec un Deployment, un Service, et un Secret :

**orderapi-deployment.yaml** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orderapi
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: orderapi
  template:
    metadata:
      labels:
        app: orderapi
    spec:
      containers:
        - name: orderapi
          image: myregistry.azurecr.io/orderapi:1.0.0
          ports:
            - containerPort: 8080
          env:
            - name: ASPNETCORE_ENVIRONMENT
              value: "Production"
            - name: ConnectionStrings__OrderDb
              valueFrom:
                secretKeyRef:
                  name: db-secrets
                  key: postgres-connection
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
```

**orderapi-service.yaml** :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: orderapi
  namespace: production
spec:
  type: ClusterIP
  selector:
    app: orderapi
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
```

**db-secrets.yaml** :

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secrets
  namespace: production
type: Opaque
stringData:
  postgres-connection: "Host=postgres.production.svc.cluster.local;Database=orders;Username=orderuser;Password=SuperSecurePassword123!"
```

**Déploiement** :

```bash
# Créer le namespace
kubectl create namespace production

# Appliquer les manifestes
kubectl apply -f db-secrets.yaml
kubectl apply -f orderapi-deployment.yaml
kubectl apply -f orderapi-service.yaml

# Vérifier le déploiement
kubectl get pods -n production
kubectl get services -n production

# Voir les logs
kubectl logs -n production deployment/orderapi --tail=50
```

<note>
Le format DNS interne de Kubernetes pour les Services est : 
<code>service-name.namespace.svc.cluster.local</code>. Ainsi, 
<code>postgres.production.svc.cluster.local</code> résout vers le 
Service PostgreSQL dans le namespace production.
</note>

#### Exercice 4.1 : Créer votre premier Deployment Kubernetes

**Énoncé :**

Créez les manifestes Kubernetes pour déployer un service `WeatherApi` :

- 2 réplicas
- Image : `myregistry.azurecr.io/weatherapi:1.0.0`
- Port : 8080
- Variable d'environnement : `ASPNETCORE_ENVIRONMENT=Production`
- Limites : 128Mi RAM, 100m CPU
- Service de type ClusterIP sur le port 80

#### Correction exercice 4.1 {collapsible="true"}

**weatherapi-deployment.yaml** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: weatherapi
  namespace: production
  labels:
    app: weatherapi
spec:
  replicas: 2
  selector:
    matchLabels:
      app: weatherapi
  template:
    metadata:
      labels:
        app: weatherapi
    spec:
      containers:
        - name: weatherapi
          image: myregistry.azurecr.io/weatherapi:1.0.0
          ports:
            - containerPort: 8080
              name: http
          env:
            - name: ASPNETCORE_ENVIRONMENT
              value: "Production"
          resources:
            requests:
              memory: "64Mi"
              cpu: "50m"
            limits:
              memory: "128Mi"
              cpu: "100m"
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
```

**weatherapi-service.yaml** :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: weatherapi
  namespace: production
  labels:
    app: weatherapi
spec:
  type: ClusterIP
  selector:
    app: weatherapi
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
```

**Déploiement et vérification** :

```bash
# Appliquer les manifestes
kubectl apply -f weatherapi-deployment.yaml
kubectl apply -f weatherapi-service.yaml

# Vérifier les Pods
kubectl get pods -n production -l app=weatherapi

# Output attendu :
# NAME                          READY   STATUS    RESTARTS   AGE
# weatherapi-7d8f9c5b6d-abc12   1/1     Running   0          30s
# weatherapi-7d8f9c5b6d-xyz34   1/1     Running   0          30s

# Vérifier le Service
kubectl get service -n production weatherapi

# Output attendu :
# NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
# weatherapi   ClusterIP   10.96.123.45    <none>        80/TCP    1m

# Tester depuis un Pod de debug
kubectl run debug --rm -it --image=curlimages/curl -n production -- \
  curl http://weatherapi/weatherforecast
```

**Explications des choix** :

1. **Replicas : 2** : Redondance minimale pour haute disponibilité. Si
   un Pod tombe, l'autre continue de servir le trafic.

2. **Resources** : Les requests sont à 50% des limits. Kubernetes
   garantit les requests et tue les Pods qui dépassent les limits.

3. **Probes** :
    - livenessProbe après 30s (laisse le temps à .NET de démarrer)
    - readinessProbe après 5s (détecte plus rapidement les problèmes)

4. **ClusterIP** : Service accessible uniquement depuis l'intérieur du
   cluster. Pour exposer vers l'extérieur, on utilisera un Ingress.

---

### 4.2 Aspirate : transformer .NET Aspire en manifestes Kubernetes {id="notion-4.2"}

#### Le traducteur automatique

Imaginez que vous avez écrit un document en français et que vous devez
le traduire en anglais, allemand, espagnol et japonais. Vous pourriez le
faire manuellement (long et fastidieux), ou utiliser un traducteur
professionnel qui connaît les idiomes de chaque langue.

**Aspirate** est ce traducteur pour vos applications .NET Aspire. Vous
avez défini votre infrastructure en C# dans l'AppHost. Aspirate lit
cette définition et génère automatiquement tous les manifestes
Kubernetes nécessaires : Deployments, Services, ConfigMaps, Secrets, et
même les Ingress.

#### Présentation d'Aspirate

Aspirate est un outil CLI open-source développé par la communauté .NET.
Il analyse votre projet AppHost et génère :

1. **Manifestes Kubernetes** (fichiers YAML)
2. **Fichiers Docker Compose** (pour déploiement simple)
3. **Helm Charts** (pour déploiements paramétrables)
4. **Kustomize overlays** (pour gérer plusieurs environnements)

**Installation d'Aspirate** :

```bash
dotnet tool install -g aspirate
```

**Architecture du workflow** :

```mermaid
graph LR
    A[AppHost C#] -->|aspirate generate| B[Manifestes K8s]
    B --> C[Deployments]
    B --> D[Services]
    B --> E[ConfigMaps]
    B --> F[Secrets]
    B --> G[Ingress]
    C --> H[kubectl apply]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I[Cluster Kubernetes]
    style A fill: #512BD4
    style I fill: #326CE5
```

#### Documentation des commandes Aspirate

**aspirate init** : Initialise Aspirate dans votre projet AppHost

- Crée un fichier `aspirate.json` avec la configuration

```bash
cd MyApp.AppHost
aspirate init
```

**aspirate generate** : Génère les manifestes Kubernetes

```bash
aspirate generate \
  --image-pull-policy IfNotPresent \
  --container-registry myregistry.azurecr.io \
  --output-format Kustomize
```

Options importantes :

- `--image-pull-policy` : Always, IfNotPresent, Never
- `--container-registry` : Votre Docker registry
- `--output-format` : Kubernetes, DockerCompose, Kustomize
- `--skip-build` : Saute la construction des images Docker
- `--disable-secrets` : N'inclut pas les secrets dans les manifestes

**aspirate apply** : Applique directement sur un cluster Kubernetes

```bash
aspirate apply \
  --kube-context my-cluster \
  --namespace production
```

**aspirate build** : Construit toutes les images Docker

```bash
aspirate build \
  --registry myregistry.azurecr.io \
  --tag latest
```

<tip>
Aspirate respecte la structure de votre AppHost. Si vous avez défini 
<code>WithReference(postgres)</code>, Aspirate génère automatiquement 
les variables d'environnement et les Services Kubernetes pour connecter 
les deux services.
</tip>

#### Exemple illustratif : De l'AppHost aux manifestes

Prenons notre AppHost Aspire et générons les manifestes Kubernetes.

**AppHost - Program.cs** :

```docker
var builder = DistributedApplication.CreateBuilder(args);

var postgres = builder.AddPostgres("postgres")
    .WithPgAdmin()
    .AddDatabase("ordersdb");

var redis = builder.AddRedis("cache");

var messaging = builder.AddRabbitMQ("messaging");

var orderApi = builder
    .AddProject<Projects.OrderService>("orderapi")
    .WithReference(postgres)
    .WithReference(redis)
    .WithReference(messaging);

builder.AddProject<Projects.OrderFrontend>("frontend")
    .WithReference(orderApi);

builder.Build().Run();
```

**Génération des manifestes** :

```bash
cd OrderApp.AppHost

# Initialiser Aspirate
aspirate init

# Configurer le registry
aspirate set container-registry myregistry.azurecr.io

# Générer les manifestes
aspirate generate --output-format Kustomize

# Structure générée :
# OrderApp.AppHost/
# ├── aspirate-output/
# │   ├── kustomization.yaml
# │   ├── postgres-deployment.yaml
# │   ├── postgres-service.yaml
# │   ├── redis-deployment.yaml
# │   ├── redis-service.yaml
# │   ├── rabbitmq-deployment.yaml
# │   ├── rabbitmq-service.yaml
# │   ├── orderapi-deployment.yaml
# │   ├── orderapi-service.yaml
# │   ├── frontend-deployment.yaml
# │   ├── frontend-service.yaml
# │   └── ingress.yaml
```

**Exemple de manifeste généré - orderapi-deployment.yaml** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orderapi
  labels:
    app: orderapi
spec:
  replicas: 1
  selector:
    matchLabels:
      app: orderapi
  template:
    metadata:
      labels:
        app: orderapi
    spec:
      containers:
        - name: orderapi
          image: myregistry.azurecr.io/orderservice:latest
          ports:
            - containerPort: 8080
          env:
            - name: ASPNETCORE_ENVIRONMENT
              value: "Production"
            - name: services__postgres__http__0
              value: "http://postgres:5432"
            - name: services__cache__http__0
              value: "http://redis:6379"
            - name: services__messaging__http__0
              value: "http://rabbitmq:5672"
            - name: ConnectionStrings__ordersdb
              valueFrom:
                secretKeyRef:
                  name: postgres-secrets
                  key: connection-string
```

**Notice importante** : Aspirate a automatiquement :

1. Généré les variables d'environnement pour le Service Discovery
2. Créé les références vers les Secrets pour PostgreSQL
3. Configuré les ports corrects pour chaque service
4. Maintenu les dépendances définies dans l'AppHost

#### Exercice 4.2 : Générer des manifestes avec Aspirate

**Énoncé :**

Vous avez un AppHost avec :

- PostgreSQL (base de données `blogdb`)
- Redis (cache)
- `BlogApi` (référence PostgreSQL et Redis)
- `BlogWeb` (référence BlogApi)

Utilisez Aspirate pour générer les manifestes Kubernetes et déployez sur
un cluster local (minikube ou kind).

#### Correction exercice 4.2 {collapsible="true"}

**AppHost - Program.cs** :

```docker
var builder = DistributedApplication.CreateBuilder(args);

var postgres = builder.AddPostgres("postgres")
    .AddDatabase("blogdb");

var redis = builder.AddRedis("cache");

var blogApi = builder
    .AddProject<Projects.BlogApi>("blogapi")
    .WithReference(postgres)
    .WithReference(redis);

builder.AddProject<Projects.BlogWeb>("blogweb")
    .WithReference(blogApi);

builder.Build().Run();
```

**Étapes de génération et déploiement** :

```bash
# 1. Installer Aspirate (si pas déjà fait)
dotnet tool install -g aspirate

# 2. Aller dans le projet AppHost
cd BlogApp.AppHost

# 3. Initialiser Aspirate
aspirate init

# 4. Configurer le registry (utilisons Docker Hub local)
aspirate set container-registry localhost:5000

# 5. Construire les images Docker
aspirate build --registry localhost:5000 --tag 1.0.0

# 6. Générer les manifestes Kubernetes
aspirate generate \
  --output-format Kubernetes \
  --image-pull-policy IfNotPresent

# 7. Créer un namespace
kubectl create namespace blog-app

# 8. Appliquer les manifestes
kubectl apply -f aspirate-output/ -n blog-app

# 9. Vérifier le déploiement
kubectl get pods -n blog-app

# Output attendu :
# NAME                       READY   STATUS    RESTARTS   AGE
# postgres-xxxx              1/1     Running   0          1m
# redis-xxxx                 1/1     Running   0          1m
# blogapi-xxxx               1/1     Running   0          45s
# blogweb-xxxx               1/1     Running   0          40s

# 10. Vérifier les Services
kubectl get services -n blog-app

# 11. Port-forward pour tester localement
kubectl port-forward -n blog-app service/blogweb 8080:80

# Accéder à http://localhost:8080
```

**Manifeste généré typique - blogapi-deployment.yaml** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blogapi
  namespace: blog-app
  labels:
    app: blogapi
spec:
  replicas: 1
  selector:
    matchLabels:
      app: blogapi
  template:
    metadata:
      labels:
        app: blogapi
    spec:
      containers:
        - name: blogapi
          image: localhost:5000/blogapi:1.0.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8080
              name: http
          env:
            - name: ASPNETCORE_ENVIRONMENT
              value: "Production"
            - name: services__postgres__http__0
              value: "http://postgres:5432"
            - name: services__cache__http__0
              value: "http://redis:6379"
            - name: ConnectionStrings__blogdb
              valueFrom:
                secretKeyRef:
                  name: postgres-secrets
                  key: blogdb-connection
```

**Fichier de Service généré - blogapi-service.yaml** :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: blogapi
  namespace: blog-app
  labels:
    app: blogapi
spec:
  type: ClusterIP
  selector:
    app: blogapi
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
```

**Avantages d'Aspirate** :

1. **Gain de temps** : Plus besoin d'écrire manuellement 20+ fichiers YAML
2. **Cohérence** : Les manifestes respectent automatiquement la structure
   de votre AppHost
3. **Moins d'erreurs** : Pas de risque d'oublier une variable
   d'environnement ou une référence
4. **Maintenabilité** : Modifiez l'AppHost, relancez `aspirate generate`,
   et tous les manifestes sont à jour

---

### 4.3 Configuration pour la production : Secrets, ConfigMaps et Volumes {id="notion-4.3"}

#### Les trois coffres de la production

Imaginez que vous déménagez dans un nouvel appartement. Vous avez trois
types de choses à ranger :

- Les documents précieux (passeport, contrats) vont dans un coffre-fort
- Les vêtements et objets du quotidien vont dans des armoires
- Les outils lourds et encombrants vont dans un garage

En production Kubernetes, c'est pareil :

- **Secrets** : Données sensibles (mots de passe, clés API)
- **ConfigMaps** : Configuration non-sensible (URLs, paramètres)
- **Volumes** : Données persistantes (bases de données, fichiers)

#### Présentation des Secrets Kubernetes

Les Secrets stockent des données sensibles encodées en base64. Ils ne
sont jamais écrits en clair dans les logs et peuvent être chiffrés at-rest.

**Création d'un Secret** :

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-credentials
  namespace: production
type: Opaque
stringData:
  username: "orderuser"
  password: "SuperSecurePassword123!"
  connection-string: "Host=postgres;Database=orders;Username=orderuser;Password=SuperSecurePassword123!"
```

**Utilisation dans un Deployment** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orderapi
spec:
  template:
    spec:
      containers:
        - name: orderapi
          image: orderapi:1.0.0
          env:
            # Référencer une clé spécifique du Secret
            - name: DB_USERNAME
              valueFrom:
                secretKeyRef:
                  name: database-credentials
                  key: username
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: database-credentials
                  key: password
          # Ou monter tout le Secret comme fichiers
          volumeMounts:
            - name: db-creds
              mountPath: "/app/secrets"
              readOnly: true
      volumes:
        - name: db-creds
          secret:
            secretName: database-credentials
```

<warning>
Ne commitez JAMAIS de Secrets dans Git. Utilisez des outils comme 
Sealed Secrets, External Secrets Operator, ou Azure Key Vault pour 
gérer les secrets en production.
</warning>

#### Documentation des ConfigMaps

Les ConfigMaps stockent la configuration non-sensible. Contrairement aux
Secrets, ils ne sont pas encodés.

**Création d'un ConfigMap** :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production
data:
  appsettings.json: |
    {
      "Logging": {
        "LogLevel": {
          "Default": "Information"
        }
      },
      "ApiSettings": {
        "BaseUrl": "https://api.production.com",
        "Timeout": "30"
      }
    }
  ASPNETCORE_ENVIRONMENT: "Production"
  LOG_LEVEL: "Information"
```

**Utilisation dans un Deployment** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orderapi
spec:
  template:
    spec:
      containers:
        - name: orderapi
          image: orderapi:1.0.0
          env:
            # Référencer des clés individuelles
            - name: ASPNETCORE_ENVIRONMENT
              valueFrom:
                configMapKeyRef:
                  name: app-config
                  key: ASPNETCORE_ENVIRONMENT
          # Monter le fichier appsettings.json
          volumeMounts:
            - name: config-volume
              mountPath: /app/config
      volumes:
        - name: config-volume
          configMap:
            name: app-config
            items:
              - key: appsettings.json
                path: appsettings.Production.json
```

#### Présentation des Volumes persistants

Les conteneurs sont éphémères : quand ils redémarrent, toutes les
données non persistées sont perdues. Les Volumes résolvent ce problème.

**Types de Volumes** :

1. **emptyDir** : Volume temporaire, partagé entre conteneurs d'un Pod
2. **hostPath** : Monte un répertoire du nœud (à éviter en production)
3. **PersistentVolumeClaim (PVC)** : Demande de stockage persistant

**Exemple de PersistentVolumeClaim** :

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: production
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: managed-premium
  resources:
    requests:
      storage: 10Gi
```

**Utilisation dans un Deployment** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
spec:
  replicas: 1
  template:
    spec:
      containers:
        - name: postgres
          image: postgres:15-alpine
          volumeMounts:
            - name: postgres-storage
              mountPath: /var/lib/postgresql/data
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: database-credentials
                  key: password
      volumes:
        - name: postgres-storage
          persistentVolumeClaim:
            claimName: postgres-pvc
```

<note>
<code>ReadWriteOnce</code> signifie que le volume peut être monté en 
lecture-écriture par un seul nœud. Pour PostgreSQL, c'est suffisant car 
il ne devrait avoir qu'une seule instance active.
</note>

#### Exemple illustratif : Configuration complète d'une application

Créons une configuration production complète pour OrderApi.

**1. Secret pour les credentials** :

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: orderapi-secrets
  namespace: production
type: Opaque
stringData:
  postgres-connection: "Host=postgres;Database=orders;Username=orderuser;Password=P@ssw0rd123!"
  rabbitmq-connection: "amqp://orderuser:RabbitP@ss123!@rabbitmq:5672/"
  stripe-api-key: "sk_live_51XyZaBcDeFgHiJkLmNoPqRsTuVwXyZ"
```

**2. ConfigMap pour la configuration** :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: orderapi-config
  namespace: production
data:
  ASPNETCORE_ENVIRONMENT: "Production"
  LOG_LEVEL: "Warning"
  ENABLE_SWAGGER: "false"
  appsettings.Production.json: |
    {
      "Serilog": {
        "MinimumLevel": {
          "Default": "Warning",
          "Override": {
            "Microsoft": "Error",
            "System": "Error"
          }
        }
      },
      "ApiSettings": {
        "MaxRetries": "3",
        "Timeout": "30"
      }
    }
```

**3. PersistentVolumeClaim pour les logs** :

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: orderapi-logs-pvc
  namespace: production
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: azurefile
  resources:
    requests:
      storage: 5Gi
```

**4. Deployment complet** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orderapi
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: orderapi
  template:
    metadata:
      labels:
        app: orderapi
    spec:
      containers:
        - name: orderapi
          image: myregistry.azurecr.io/orderapi:1.2.0
          ports:
            - containerPort: 8080
          env:
            # Variables depuis ConfigMap
            - name: ASPNETCORE_ENVIRONMENT
              valueFrom:
                configMapKeyRef:
                  name: orderapi-config
                  key: ASPNETCORE_ENVIRONMENT
            - name: LOG_LEVEL
              valueFrom:
                configMapKeyRef:
                  name: orderapi-config
                  key: LOG_LEVEL
            # Variables depuis Secret
            - name: ConnectionStrings__OrderDb
              valueFrom:
                secretKeyRef:
                  name: orderapi-secrets
                  key: postgres-connection
            - name: RabbitMQ__ConnectionString
              valueFrom:
                secretKeyRef:
                  name: orderapi-secrets
                  key: rabbitmq-connection
            - name: Stripe__ApiKey
              valueFrom:
                secretKeyRef:
                  name: orderapi-secrets
                  key: stripe-api-key
          volumeMounts:
            # Monter le fichier appsettings
            - name: config-volume
              mountPath: /app/config
              readOnly: true
            # Monter le volume de logs
            - name: logs-volume
              mountPath: /app/logs
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
      volumes:
        - name: config-volume
          configMap:
            name: orderapi-config
            items:
              - key: appsettings.Production.json
                path: appsettings.Production.json
        - name: logs-volume
          persistentVolumeClaim:
            claimName: orderapi-logs-pvc
```

**Déploiement dans l'ordre** :

```bash
# 1. Créer les Secrets (JAMAIS dans Git !)
kubectl apply -f orderapi-secrets.yaml

# 2. Créer les ConfigMaps
kubectl apply -f orderapi-config.yaml

# 3. Créer les PVC
kubectl apply -f orderapi-logs-pvc.yaml

# 4. Déployer l'application
kubectl apply -f orderapi-deployment.yaml

# 5. Vérifier
kubectl get pods -n production -l app=orderapi
kubectl describe pod -n production -l app=orderapi
kubectl logs -n production -l app=orderapi --tail=50
```

#### Exercice 4.3 : Configuration production complète

**Énoncé :**

Créez la configuration complète pour un service `PaymentApi` :

**Secrets nécessaires** :

- `stripe-api-key` : Clé API Stripe
- `database-connection` : Chaîne de connexion PostgreSQL

**ConfigMap nécessaire** :

- `ASPNETCORE_ENVIRONMENT` : Production
- `MAX_PAYMENT_AMOUNT` : 10000
- Un fichier `payment-rules.json` avec :
  ```json
  {
    "AllowedCurrencies": ["EUR", "USD", "GBP"],
    "MaxDailyTransactions": 1000
  }
  ```

**PVC nécessaire** :

- Volume pour les logs de transactions (1Gi)

#### Correction exercice 4.3 {collapsible="true"}

**1. payment-secrets.yaml** :

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: payment-secrets
  namespace: production
type: Opaque
stringData:
  stripe-api-key: "sk_live_51PaymentKeyExample123456789"
  database-connection: "Host=postgres-payments;Database=payments;Username=paymentuser;Password=P@ymentSecure2024!"
```

**2. payment-config.yaml** :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: payment-config
  namespace: production
data:
  ASPNETCORE_ENVIRONMENT: "Production"
  MAX_PAYMENT_AMOUNT: "10000"
  payment-rules.json: |
    {
      "AllowedCurrencies": ["EUR", "USD", "GBP"],
      "MaxDailyTransactions": 1000,
      "FraudDetection": {
        "Enabled": true,
        "ThresholdAmount": 5000
      }
    }
```

**3. payment-logs-pvc.yaml** :

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: payment-logs-pvc
  namespace: production
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 1Gi
```

**4. paymentapi-deployment.yaml** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: paymentapi
  namespace: production
  labels:
    app: paymentapi
spec:
  replicas: 2
  selector:
    matchLabels:
      app: paymentapi
  template:
    metadata:
      labels:
        app: paymentapi
    spec:
      containers:
        - name: paymentapi
          image: myregistry.azurecr.io/paymentapi:1.0.0
          ports:
            - containerPort: 8080
              name: http
          env:
            # Configuration depuis ConfigMap
            - name: ASPNETCORE_ENVIRONMENT
              valueFrom:
                configMapKeyRef:
                  name: payment-config
                  key: ASPNETCORE_ENVIRONMENT
            - name: MAX_PAYMENT_AMOUNT
              valueFrom:
                configMapKeyRef:
                  name: payment-config
                  key: MAX_PAYMENT_AMOUNT
            # Secrets
            - name: Stripe__ApiKey
              valueFrom:
                secretKeyRef:
                  name: payment-secrets
                  key: stripe-api-key
            - name: ConnectionStrings__PaymentDb
              valueFrom:
                secretKeyRef:
                  name: payment-secrets
                  key: database-connection
          volumeMounts:
            # Monter le fichier de règles
            - name: config-volume
              mountPath: /app/config
              readOnly: true
            # Monter le volume de logs
            - name: logs-volume
              mountPath: /app/logs
          resources:
            requests:
              memory: "512Mi"
              cpu: "500m"
            limits:
              memory: "1Gi"
              cpu: "1000m"
          livenessProbe:
            httpGet:
              path: /health/live
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
      volumes:
        - name: config-volume
          configMap:
            name: payment-config
            items:
              - key: payment-rules.json
                path: payment-rules.json
        - name: logs-volume
          persistentVolumeClaim:
            claimName: payment-logs-pvc
```

**5. paymentapi-service.yaml** :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: paymentapi
  namespace: production
  labels:
    app: paymentapi
spec:
  type: ClusterIP
  selector:
    app: paymentapi
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
```

**Déploiement complet** :

```bash
# Ordre important : Secrets et ConfigMaps d'abord
kubectl apply -f payment-secrets.yaml
kubectl apply -f payment-config.yaml
kubectl apply -f payment-logs-pvc.yaml

# Puis le Deployment et le Service
kubectl apply -f paymentapi-deployment.yaml
kubectl apply -f paymentapi-service.yaml

# Vérification
kubectl get all -n production -l app=paymentapi

# Vérifier que le fichier de config est bien monté
kubectl exec -n production deployment/paymentapi -- \
  cat /app/config/payment-rules.json

# Vérifier que les secrets sont injectés
kubectl exec -n production deployment/paymentapi -- \
  env | grep -E "Stripe|ConnectionStrings"

# Vérifier les logs
kubectl logs -n production deployment/paymentapi --tail=50
```

**Sécurité renforcée avec Azure Key Vault (bonus)** :

Au lieu de stocker les secrets dans Kubernetes, utilisez Azure Key Vault
avec le CSI Driver :

```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: azure-keyvault-payment
  namespace: production
spec:
  provider: azure
  parameters:
    keyvaultName: "my-production-keyvault"
    tenantId: "your-tenant-id"
    objects: |
      array:
        - |
          objectName: stripe-api-key
          objectType: secret
        - |
          objectName: database-connection
          objectType: secret
```

---

### 4.4 Exposition des services : Ingress et Load Balancers {id="notion-4.4"}

#### La porte d'entrée de votre royaume

Imaginez un grand hôtel. Il a une seule réception à l'entrée, même s'il
y a des centaines de chambres. La réceptionniste dirige chaque client
vers la bonne chambre. Dans Kubernetes, l'**Ingress** est cette
réception : c'est le point d'entrée unique qui route le trafic HTTP/HTTPS
vers les bons services internes.

Sans Ingress, chaque Service aurait besoin de son propre LoadBalancer
externe (coûteux !). Avec Ingress, vous avez une seule IP publique qui
route intelligemment vers des dizaines de services.

#### Présentation de l'Ingress Controller

Un Ingress Controller est un composant qui lit les ressources Ingress et
configure un reverse proxy (généralement NGINX ou Traefik).

**Architecture** :

```mermaid
graph TB
    A[Internet] -->|HTTPS| B[Load Balancer]
    B --> C[Ingress Controller]
    C -->|/api/orders| D[orderapi Service]
    C -->|/api/payments| E[paymentapi Service]
    C -->|/| F[frontend Service]
    D --> G[orderapi Pods]
    E --> H[paymentapi Pods]
    F --> I[frontend Pods]
    style B fill: #FF6B6B
    style C fill: #4ECDC4
    style D fill: #4A90E2
    style E fill: #95E1D3
    style F fill: #F38181
```

#### Documentation de l'Ingress

**Installation de NGINX Ingress Controller** :

```bash
# Sur Azure Kubernetes Service
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/cloud/deploy.yaml

# Vérifier l'installation
kubectl get pods -n ingress-nginx
kubectl get service -n ingress-nginx
```

**Ressource Ingress simple** :

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: myapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
          - path: /api/orders
            pathType: Prefix
            backend:
              service:
                name: orderapi
                port:
                  number: 80
          - path: /api/payments
            pathType: Prefix
            backend:
              service:
                name: paymentapi
                port:
                  number: 80
```

**Explications** :

- `host` : Le nom de domaine (DNS doit pointer vers l'IP du LoadBalancer)
- `path` : Le chemin URL
- `pathType` : `Prefix` (commence par) ou `Exact` (correspond exactement)
- `backend` : Le service Kubernetes cible

#### Exemple illustratif : Ingress avec TLS/SSL

Sécurisons notre Ingress avec HTTPS.

**1. Créer un Secret TLS** :

```bash
# Générer un certificat auto-signé (pour test uniquement)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=myapp.example.com"

# Créer le Secret Kubernetes
kubectl create secret tls app-tls-secret \
  --cert=tls.crt \
  --key=tls.key \
  -n production
```

**2. Ingress avec TLS** :

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress-tls
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - myapp.example.com
      secretName: app-tls-secret
  rules:
    - host: myapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: apigateway
                port:
                  number: 80
```

**3. Cert-Manager pour Let's Encrypt automatique** :

```bash
# Installer Cert-Manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.yaml

# Créer un ClusterIssuer pour Let's Encrypt
kubectl apply -f - <<EOF
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@example.com
    privateKeySecretRef:
      name: letsencrypt-prod-key
    solvers:
    - http01:
        ingress:
          class: nginx
EOF
```

Maintenant, Cert-Manager gère automatiquement les certificats SSL :
renouvellement, création, révocation.

<tip>
Avec Cert-Manager et Let's Encrypt, vous obtenez des certificats SSL 
gratuits qui se renouvellent automatiquement tous les 90 jours. C'est 
la solution standard en production.
</tip>

#### Exercice 4.4 : Créer un Ingress multi-services

**Énoncé :**

Créez un Ingress pour exposer :

- `blog.example.com/` → service `blogweb` (port 80)
- `blog.example.com/api` → service `blogapi` (port 80)
- `admin.blog.example.com/` → service `blogadmin` (port 80)

Activez HTTPS avec un Secret TLS nommé `blog-tls`.

#### Correction exercice 4.4 {collapsible="true"}

**blog-ingress.yaml** :

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: blog-ingress
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /$2
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - blog.example.com
        - admin.blog.example.com
      secretName: blog-tls
  rules:
    # Règles pour blog.example.com
    - host: blog.example.com
      http:
        paths:
          - path: /api(/|$)(.*)
            pathType: Prefix
            backend:
              service:
                name: blogapi
                port:
                  number: 80
          - path: /()(.*)
            pathType: Prefix
            backend:
              service:
                name: blogweb
                port:
                  number: 80
    # Règles pour admin.blog.example.com
    - host: admin.blog.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: blogadmin
                port:
                  number: 80
```

**Déploiement et vérification** :

```bash
# Appliquer l'Ingress
kubectl apply -f blog-ingress.yaml

# Vérifier l'Ingress
kubectl get ingress -n production

# Output attendu :
# NAME           CLASS   HOSTS                                 ADDRESS         PORTS     AGE
# blog-ingress   nginx   blog.example.com,admin.blog.example.com   20.123.45.67   80, 443   1m

# Vérifier le certificat SSL (après quelques minutes)
kubectl describe ingress blog-ingress -n production

# Tester les routes
curl https://blog.example.com/
curl https://blog.example.com/api/posts
curl https://admin.blog.example.com/
```

**Configuration DNS nécessaire** :

```
blog.example.com.       300  IN  A  20.123.45.67
admin.blog.example.com. 300  IN  A  20.123.45.67
```

Les deux domaines pointent vers la même IP (le LoadBalancer de l'Ingress
Controller), mais l'Ingress route vers des services différents selon le
header `Host:`.

---

### Exercice de synthèse : Déploiement complet sur Kubernetes

Déployez une application e-commerce complète sur Kubernetes avec :

**Services** :

- `shop-frontend` : Interface utilisateur
- `product-api` : API des produits (avec PostgreSQL)
- `order-api` : API des commandes (avec PostgreSQL et RabbitMQ)
- `payment-api` : API de paiement (avec Stripe)
- `notification-worker` : Worker pour les notifications (avec RabbitMQ)

**Infrastructure** :

- PostgreSQL (avec PVC 10Gi)
- RabbitMQ
- Redis (cache)

**Exposition** :

- Ingress sur `shop.example.com` avec TLS

**Configuration** :

- Secrets pour : PostgreSQL, Stripe, RabbitMQ
- ConfigMaps pour : paramètres d'application
- Health checks pour tous les services

#### Correction : Déploiement complet {collapsible="true"}

**1. Namespace** :

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ecommerce-prod
```

**2. Secrets** :

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: ecommerce-secrets
  namespace: ecommerce-prod
type: Opaque
stringData:
  postgres-password: "P0stgr3sS3cur3P@ss!"
  rabbitmq-password: "R@bb1tMQP@ss2024!"
  stripe-api-key: "sk_live_EcommerceStripeKey123456"
  postgres-connection-products: "Host=postgres;Database=products;Username=ecomuser;Password=P0stgr3sS3cur3P@ss!"
  postgres-connection-orders: "Host=postgres;Database=orders;Username=ecomuser;Password=P0stgr3sS3cur3P@ss!"
```

**3. ConfigMaps** :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: ecommerce-config
  namespace: ecommerce-prod
data:
  ASPNETCORE_ENVIRONMENT: "Production"
  LOG_LEVEL: "Warning"
  CACHE_DURATION_SECONDS: "300"
  MAX_ORDER_AMOUNT: "50000"
```

**4. PostgreSQL avec PVC** :

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: ecommerce-prod
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: managed-premium
  resources:
    requests:
      storage: 10Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: ecommerce-prod
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:15-alpine
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: ecommerce-secrets
                  key: postgres-password
            - name: POSTGRES_USER
              value: "ecomuser"
          volumeMounts:
            - name: postgres-storage
              mountPath: /var/lib/postgresql/data
          resources:
            requests:
              memory: "512Mi"
              cpu: "500m"
            limits:
              memory: "1Gi"
              cpu: "1000m"
      volumes:
        - name: postgres-storage
          persistentVolumeClaim:
            claimName: postgres-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: ecommerce-prod
spec:
  selector:
    app: postgres
  ports:
    - port: 5432
      targetPort: 5432
```

**5. RabbitMQ et Redis** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rabbitmq
  namespace: ecommerce-prod
spec:
  replicas: 1
  selector:
    matchLabels:
      app: rabbitmq
  template:
    metadata:
      labels:
        app: rabbitmq
    spec:
      containers:
        - name: rabbitmq
          image: rabbitmq:3-management-alpine
          ports:
            - containerPort: 5672
            - containerPort: 15672
          env:
            - name: RABBITMQ_DEFAULT_PASS
              valueFrom:
                secretKeyRef:
                  name: ecommerce-secrets
                  key: rabbitmq-password
---
apiVersion: v1
kind: Service
metadata:
  name: rabbitmq
  namespace: ecommerce-prod
spec:
  selector:
    app: rabbitmq
  ports:
    - name: amqp
      port: 5672
    - name: management
      port: 15672
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: ecommerce-prod
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          ports:
            - containerPort: 6379
---
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: ecommerce-prod
spec:
  selector:
    app: redis
  ports:
    - port: 6379
```

**6. APIs (Product, Order, Payment)** :

```yaml
# product-api-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-api
  namespace: ecommerce-prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: product-api
  template:
    metadata:
      labels:
        app: product-api
    spec:
      containers:
        - name: product-api
          image: myregistry.azurecr.io/product-api:1.0.0
          ports:
            - containerPort: 8080
          env:
            - name: ASPNETCORE_ENVIRONMENT
              valueFrom:
                configMapKeyRef:
                  name: ecommerce-config
                  key: ASPNETCORE_ENVIRONMENT
            - name: ConnectionStrings__ProductDb
              valueFrom:
                secretKeyRef:
                  name: ecommerce-secrets
                  key: postgres-connection-products
            - name: Redis__Host
              value: "redis"
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          livenessProbe:
            httpGet:
              path: /health/live
              port: 8080
            initialDelaySeconds: 30
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 8080
            initialDelaySeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: product-api
  namespace: ecommerce-prod
spec:
  selector:
    app: product-api
  ports:
    - port: 80
      targetPort: 8080
```

(Répéter le même pattern pour order-api et payment-api...)

**7. Frontend** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-frontend
  namespace: ecommerce-prod
spec:
  replicas: 2
  selector:
    matchLabels:
      app: shop-frontend
  template:
    metadata:
      labels:
        app: shop-frontend
    spec:
      containers:
        - name: shop-frontend
          image: myregistry.azurecr.io/shop-frontend:1.0.0
          ports:
            - containerPort: 8080
          env:
            - name: PRODUCT_API_URL
              value: "http://product-api"
            - name: ORDER_API_URL
              value: "http://order-api"
---
apiVersion: v1
kind: Service
metadata:
  name: shop-frontend
  namespace: ecommerce-prod
spec:
  selector:
    app: shop-frontend
  ports:
    - port: 80
      targetPort: 8080
```

**8. Ingress avec TLS** :

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop-ingress
  namespace: ecommerce-prod
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/rate-limit: "100"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - shop.example.com
      secretName: shop-tls
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api/products
            pathType: Prefix
            backend:
              service:
                name: product-api
                port:
                  number: 80
          - path: /api/orders
            pathType: Prefix
            backend:
              service:
                name: order-api
                port:
                  number: 80
          - path: /api/payments
            pathType: Prefix
            backend:
              service:
                name: payment-api
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: shop-frontend
                port:
                  number: 80
```

**Déploiement complet** :

```bash
# 1. Créer le namespace
kubectl apply -f namespace.yaml

# 2. Secrets et ConfigMaps
kubectl apply -f ecommerce-secrets.yaml
kubectl apply -f ecommerce-config.yaml

# 3. Infrastructure
kubectl apply -f postgres.yaml
kubectl apply -f rabbitmq.yaml
kubectl apply -f redis.yaml

# Attendre que l'infrastructure soit prête
kubectl wait --for=condition=ready pod -l app=postgres \
  -n ecommerce-prod --timeout=300s

# 4. Services applicatifs
kubectl apply -f product-api-deployment.yaml
kubectl apply -f order-api-deployment.yaml
kubectl apply -f payment-api-deployment.yaml
kubectl apply -f notification-worker-deployment.yaml
kubectl apply -f shop-frontend-deployment.yaml

# 5. Ingress
kubectl apply -f shop-ingress.yaml

# 6. Vérification complète
kubectl get all -n ecommerce-prod
kubectl get ingress -n ecommerce-prod
kubectl get pvc -n ecommerce-prod

# 7. Tester l'application
curl https://shop.example.com/
curl https://shop.example.com/api/products
```

**Architecture finale** :

```
Internet (HTTPS)
    ↓
Ingress Controller (NGINX)
    ↓
┌─────────────────────────────────────────┐
│ shop-frontend (2 pods)                  │
│   ↓          ↓           ↓              │
│ product-api  order-api  payment-api     │
│ (3 pods)     (3 pods)   (2 pods)        │
│   ↓            ↓                         │
│ PostgreSQL   RabbitMQ → notification    │
│              ↓          worker          │
│            Redis                         │
└─────────────────────────────────────────┘
```

---

### Conclusion de la partie

Félicitations ! Vous venez de maîtriser le déploiement en production sur
Kubernetes :

- **Kubernetes fondamentaux** : Pods, Deployments, Services, et leur
  orchestration
- **Aspirate** : Génération automatique de manifestes depuis .NET Aspire
- **Configuration sécurisée** : Secrets, ConfigMaps, et volumes
  persistants
- **Exposition des services** : Ingress avec TLS/SSL et LoadBalancers

Vous êtes maintenant capable de transformer votre environnement de
développement local Aspire en un déploiement production-ready sur
Kubernetes, avec haute disponibilité, scaling automatique, et sécurité
renforcée.

La prochaine étape naturelle serait l'intégration continue et le
déploiement continu (CI/CD) avec Azure DevOps ou GitHub Actions, mais
vous avez déjà toutes les bases pour déployer et gérer des applications
.NET en production sur Kubernetes.

## TP : Application de gestion de tâches avec .NET Aspire

### Objectifs du TP

Dans ce TP, vous allez créer une application complète de gestion de
tâches (TodoApp) en utilisant .NET Aspire. Cette application sera
composée de plusieurs microservices qui communiquent entre eux, avec
une base de données PostgreSQL, un cache Redis, et un système de
notifications via RabbitMQ.

**À la fin de ce TP, vous serez capable de** :

- Créer une architecture de microservices avec .NET Aspire
- Configurer le Service Discovery automatique
- Utiliser le Dashboard Aspire pour observer votre application
- Gérer la persistance avec PostgreSQL
- Implémenter un système de cache avec Redis
- Mettre en place une communication asynchrone avec RabbitMQ
- Générer des manifestes Kubernetes avec Aspirate

**Durée estimée** : 3-4 heures

**Prérequis** :

- .NET 8.0+ SDK installé
- Docker Desktop installé et démarré
- Un éditeur de code (Visual Studio 2022 ou VS Code avec C# Dev Kit)
- Une connaissance de base d'ASP.NET Core

---

### Architecture de l'application

Voici l'architecture que nous allons construire :

```mermaid
graph TB
    A[TodoWeb - Frontend Blazor] --> B[TodoApi - API REST]
    B --> C[PostgreSQL - Base de données]
    B --> D[Redis - Cache]
    B --> E[RabbitMQ - Message Broker]
    E --> F[NotificationWorker - Service de notifications]
    style A fill: #4A90E2
    style B fill: #90EE90
    style C fill: #336791
    style D fill: #DC382D
    style E fill: #FF6600
    style F fill: #9370DB
```

**Composants** :

1. **TodoWeb** : Interface web Blazor Server pour gérer les tâches
2. **TodoApi** : API REST pour les opérations CRUD sur les tâches
3. **PostgreSQL** : Base de données pour stocker les tâches
4. **Redis** : Cache pour améliorer les performances
5. **RabbitMQ** : Bus de messages pour la communication asynchrone
6. **NotificationWorker** : Worker qui envoie des notifications quand
   une tâche est créée

---

### Étape 1 : Initialisation du projet Aspire

#### Objectif

Créer la structure de base du projet avec le workload Aspire.

#### Instructions

<procedure title="Installation du workload Aspire" id="install-aspire">
<step>
Ouvrez un terminal et installez le workload Aspire :

```bash
dotnet workload install aspire
```

</step>

<step>
Vérifiez l'installation :

```bash
dotnet workload list
```

Vous devriez voir `aspire` dans la liste.
</step>
</procedure>

<procedure title="Création de la solution" id="create-solution">
<step>
Créez un nouveau projet Aspire :

```bash
dotnet new aspire -n TodoApp
```

Cette commande crée la structure suivante :

```
TodoApp/
├── TodoApp.AppHost/           # Orchestrateur Aspire
├── TodoApp.ServiceDefaults/   # Configuration partagée
├── TodoApp.ApiService/        # API par défaut
└── TodoApp.Web/               # Frontend par défaut
```

</step>

<step>
Naviguez dans le dossier créé :

```bash
cd TodoApp
```

</step>

<step>
Ouvrez la solution dans votre éditeur :

```bash
# Visual Studio
start TodoApp.sln

# VS Code
code .
```

</step>
</procedure>

#### Correction Étape 1 {collapsible="true"}

Après avoir exécuté ces commandes, vous devriez avoir :

**Structure de fichiers créée** :

```
TodoApp/
├── TodoApp.sln
├── TodoApp.AppHost/
│   ├── Program.cs
│   ├── Properties/
│   │   └── launchSettings.json
│   └── TodoApp.AppHost.csproj
├── TodoApp.ServiceDefaults/
│   ├── Extensions.cs
│   └── TodoApp.ServiceDefaults.csproj
├── TodoApp.ApiService/
│   ├── Program.cs
│   ├── appsettings.json
│   └── TodoApp.ApiService.csproj
└── TodoApp.Web/
    ├── Program.cs
    ├── Components/
    └── TodoApp.Web.csproj
```

**Contenu de TodoApp.AppHost/Program.cs** :

```docker
var builder = DistributedApplication.CreateBuilder(args);

var apiService = builder.AddProject<Projects.TodoApp_ApiService>(
    "apiservice");

builder.AddProject<Projects.TodoApp_Web>("webfrontend")
    .WithExternalHttpEndpoints()
    .WithReference(apiService);

builder.Build().Run();
```

**Vérification** :

Lancez l'application pour vérifier que tout fonctionne :

```bash
cd TodoApp.AppHost
dotnet run
```

Le Dashboard Aspire devrait s'ouvrir sur `http://localhost:15888` et
montrer vos deux services démarrer.

<note>
Si le Dashboard ne s'ouvre pas automatiquement, ouvrez manuellement 
votre navigateur sur <code>http://localhost:15888</code>.
</note>

---

### Étape 2 : Renommage et nettoyage des projets

#### Objectif

Renommer les projets par défaut pour correspondre à notre architecture.

#### Instructions

<procedure title="Renommer ApiService en TodoApi" id="rename-api">
<step>
Fermez l'application si elle tourne encore (Ctrl+C dans le terminal).
</step>

<step>
Renommez le dossier et le projet :

```bash
# Depuis la racine de TodoApp
mv TodoApp.ApiService TodoApp.TodoApi
```

</step>

<step>
Renommez le fichier .csproj :

```bash
cd TodoApp.TodoApi
mv TodoApp.ApiService.csproj TodoApp.TodoApi.csproj
```

</step>

<step>
Mettez à jour le namespace dans Program.cs :

Ouvrez `TodoApp.TodoApi/Program.cs` et remplacez :

```docker
// Ancien
var builder = WebApplication.CreateBuilder(args);

// Nouveau - Aucun changement nécessaire, 
// mais assurez-vous que le code est minimal
```

</step>
</procedure>

<procedure title="Renommer Web en TodoWeb" id="rename-web">
<step>
Retournez à la racine et renommez le projet Web :

```bash
cd ..
mv TodoApp.Web TodoApp.TodoWeb
```

</step>

<step>
Renommez le fichier .csproj :

```bash
cd TodoApp.TodoWeb
mv TodoApp.Web.csproj TodoApp.TodoWeb.csproj
```

</step>
</procedure>

<procedure title="Mettre à jour la solution" id="update-solution">
<step>
Retournez à la racine :

```bash
cd ..
```

</step>

<step>
Supprimez les anciens projets de la solution :

```bash
dotnet sln remove TodoApp.ApiService/TodoApp.ApiService.csproj
dotnet sln remove TodoApp.Web/TodoApp.Web.csproj
```

</step>

<step>
Ajoutez les nouveaux projets :

```bash
dotnet sln add TodoApp.TodoApi/TodoApp.TodoApi.csproj
dotnet sln add TodoApp.TodoWeb/TodoApp.TodoWeb.csproj
```

</step>

<step>
Mettez à jour l'AppHost pour référencer les nouveaux noms.

Ouvrez `TodoApp.AppHost/Program.cs` et modifiez :

```docker
var builder = DistributedApplication.CreateBuilder(args);

var todoApi = builder
    .AddProject<Projects.TodoApp_TodoApi>("todoapi");

builder.AddProject<Projects.TodoApp_TodoWeb>("todoweb")
    .WithExternalHttpEndpoints()
    .WithReference(todoApi);

builder.Build().Run();
```

</step>
</procedure>

#### Correction Étape 2 {collapsible="true"}

**Structure finale attendue** :

```
TodoApp/
├── TodoApp.sln
├── TodoApp.AppHost/
│   └── Program.cs
├── TodoApp.ServiceDefaults/
├── TodoApp.TodoApi/          # Renommé
│   └── TodoApp.TodoApi.csproj
└── TodoApp.TodoWeb/          # Renommé
    └── TodoApp.TodoWeb.csproj
```

**AppHost/Program.cs corrigé** :

```docker
var builder = DistributedApplication.CreateBuilder(args);

var todoApi = builder
    .AddProject<Projects.TodoApp_TodoApi>("todoapi");

builder.AddProject<Projects.TodoApp_TodoWeb>("todoweb")
    .WithExternalHttpEndpoints()
    .WithReference(todoApi);

builder.Build().Run();
```

**Vérification** :

```bash
# Compiler la solution
dotnet build

# Lancer l'application
cd TodoApp.AppHost
dotnet run
```

Le Dashboard devrait maintenant montrer `todoapi` et `todoweb` au lieu
de `apiservice` et `webfrontend`.

<tip>
Si vous obtenez des erreurs de compilation, assurez-vous que les 
références de projet dans les fichiers .csproj pointent vers les bons 
chemins.
</tip>

---

### Étape 3 : Ajout de PostgreSQL et configuration de la base de données

#### Objectif

Ajouter PostgreSQL à l'infrastructure et créer le modèle de données pour
les tâches.

#### Instructions

<procedure title="Ajouter PostgreSQL dans l'AppHost" id="add-postgres">
<step>
Ouvrez `TodoApp.AppHost/Program.cs` et ajoutez PostgreSQL :

```docker
var builder = DistributedApplication.CreateBuilder(args);

// Ajout de PostgreSQL avec pgAdmin
var postgres = builder.AddPostgres("postgres")
    .WithPgAdmin()
    .AddDatabase("tododb");

var todoApi = builder
    .AddProject<Projects.TodoApp_TodoApi>("todoapi")
    .WithReference(postgres);  // Référence à PostgreSQL

builder.AddProject<Projects.TodoApp_TodoWeb>("todoweb")
    .WithExternalHttpEndpoints()
    .WithReference(todoApi);

builder.Build().Run();
```

</step>
</procedure>

<procedure title="Installer Entity Framework Core" id="install-ef">
<step>
Dans le projet TodoApi, ajoutez les packages NuGet nécessaires :

```bash
cd TodoApp.TodoApi

dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Aspire.Npgsql.EntityFrameworkCore.PostgreSQL
```

</step>
</procedure>

<procedure title="Créer le modèle de données" id="create-model">
<step>
Créez un dossier `Models` dans TodoApi :

```bash
mkdir Models
```

</step>

<step>
Créez le fichier `Models/TodoItem.cs` :

```docker
namespace TodoApp.TodoApi.Models;

public class TodoItem
{
    public int Id { get; set; }
    
    public required string Title { get; set; }
    
    public string? Description { get; set; }
    
    public bool IsCompleted { get; set; }
    
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    
    public DateTime? CompletedAt { get; set; }
    
    public int Priority { get; set; } = 0;
    
    public string? Category { get; set; }
}
```

</step>
</procedure>

<procedure title="Créer le DbContext" id="create-dbcontext">
<step>
Créez un dossier `Data` :

```bash
mkdir Data
```

</step>

<step>
Créez le fichier `Data/TodoDbContext.cs` :

```docker
using Microsoft.EntityFrameworkCore;
using TodoApp.TodoApi.Models;

namespace TodoApp.TodoApi.Data;

public class TodoDbContext : DbContext
{
    public TodoDbContext(DbContextOptions<TodoDbContext> options)
        : base(options)
    {
    }

    public DbSet<TodoItem> TodoItems => Set<TodoItem>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Configuration du modèle
        modelBuilder.Entity<TodoItem>(entity =>
        {
            entity.HasKey(e => e.Id);
            
            entity.Property(e => e.Title)
                .IsRequired()
                .HasMaxLength(200);
            
            entity.Property(e => e.Description)
                .HasMaxLength(1000);
            
            entity.Property(e => e.Category)
                .HasMaxLength(50);
            
            entity.HasIndex(e => e.IsCompleted);
            entity.HasIndex(e => e.Priority);
        });

        // Données de test
        modelBuilder.Entity<TodoItem>().HasData(
            new TodoItem
            {
                Id = 1,
                Title = "Apprendre .NET Aspire",
                Description = "Suivre le TP complet sur Aspire",
                IsCompleted = false,
                Priority = 1,
                Category = "Formation",
                CreatedAt = DateTime.UtcNow
            },
            new TodoItem
            {
                Id = 2,
                Title = "Créer une API REST",
                Description = "Implémenter les endpoints CRUD",
                IsCompleted = true,
                Priority = 2,
                Category = "Développement",
                CreatedAt = DateTime.UtcNow.AddDays(-1),
                CompletedAt = DateTime.UtcNow
            }
        );
    }
}
```

</step>
</procedure>

<procedure title="Configurer le DbContext dans Program.cs" id="configure-dbcontext">
<step>
Ouvrez `TodoApp.TodoApi/Program.cs` et ajoutez :

```docker
using TodoApp.TodoApi.Data;

var builder = WebApplication.CreateBuilder(args);

// Ajouter les defaults Aspire
builder.AddServiceDefaults();

// Configurer le DbContext avec PostgreSQL
builder.AddNpgsqlDbContext<TodoDbContext>("tododb");

// Ajouter les services
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Configurer le pipeline HTTP
app.MapDefaultEndpoints();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

// Créer la base de données au démarrage
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider
        .GetRequiredService<TodoDbContext>();
    db.Database.EnsureCreated();
}

app.Run();
```

</step>
</procedure>

<procedure title="Créer les migrations" id="create-migrations">
<step>
Installez l'outil EF Core si ce n'est pas déjà fait :

```bash
dotnet tool install --global dotnet-ef
```

</step>

<step>
Créez la migration initiale :

```bash
dotnet ef migrations add InitialCreate
```

</step>
</procedure>

#### Correction Étape 3 {collapsible="true"}

**Structure de fichiers créée** :

```
TodoApp.TodoApi/
├── Data/
│   ├── TodoDbContext.cs
│   └── Migrations/
│       └── 20240101000000_InitialCreate.cs
├── Models/
│   └── TodoItem.cs
├── Program.cs
└── TodoApp.TodoApi.csproj (avec packages EF Core)
```

**AppHost/Program.cs complet** :

```docker
var builder = DistributedApplication.CreateBuilder(args);

var postgres = builder.AddPostgres("postgres")
    .WithPgAdmin()
    .AddDatabase("tododb");

var todoApi = builder
    .AddProject<Projects.TodoApp_TodoApi>("todoapi")
    .WithReference(postgres);

builder.AddProject<Projects.TodoApp_TodoWeb>("todoweb")
    .WithExternalHttpEndpoints()
    .WithReference(todoApi);

builder.Build().Run();
```

**Vérification** :

```bash
cd ../TodoApp.AppHost
dotnet run
```

Dans le Dashboard Aspire :

1. Vérifiez que `postgres` et `postgres-pgadmin` apparaissent
2. Cliquez sur `postgres-pgadmin` pour accéder à pgAdmin
3. Connectez-vous et vérifiez que la base `tododb` existe
4. Vérifiez que la table `TodoItems` contient 2 lignes de test

<note>
Les credentials PostgreSQL sont automatiquement générés par Aspire. 
Vous les trouvez dans le Dashboard sous la section Resources > postgres.
</note>

---

### Étape 4 : Création de l'API REST

#### Objectif

Implémenter les endpoints CRUD pour gérer les tâches.

#### Instructions

<procedure title="Créer les DTOs" id="create-dtos">
<step>
Créez un dossier `DTOs` :

```bash
cd ../TodoApp.TodoApi
mkdir DTOs
```

</step>

<step>
Créez `DTOs/CreateTodoDto.cs` :

```docker
namespace TodoApp.TodoApi.DTOs;

public record CreateTodoDto(
    string Title,
    string? Description,
    int Priority,
    string? Category
);
```

</step>

<step>
Créez `DTOs/UpdateTodoDto.cs` :

```docker
namespace TodoApp.TodoApi.DTOs;

public record UpdateTodoDto(
    string? Title,
    string? Description,
    bool? IsCompleted,
    int? Priority,
    string? Category
);
```

</step>

<step>
Créez `DTOs/TodoItemDto.cs` :

```docker
namespace TodoApp.TodoApi.DTOs;

public record TodoItemDto(
    int Id,
    string Title,
    string? Description,
    bool IsCompleted,
    DateTime CreatedAt,
    DateTime? CompletedAt,
    int Priority,
    string? Category
);
```

</step>
</procedure>

<procedure title="Implémenter les endpoints" id="implement-endpoints">
<step>
Créez un dossier `Endpoints` :

```bash
mkdir Endpoints
```

</step>

<step>
Créez `Endpoints/TodoEndpoints.cs` :

```docker
using Microsoft.EntityFrameworkCore;
using TodoApp.TodoApi.Data;
using TodoApp.TodoApi.DTOs;
using TodoApp.TodoApi.Models;

namespace TodoApp.TodoApi.Endpoints;

public static class TodoEndpoints
{
    public static void MapTodoEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/todos")
            .WithTags("Todos")
            .WithOpenApi();

        // GET /api/todos - Récupérer toutes les tâches
        group.MapGet("/", async (TodoDbContext db) =>
        {
            var todos = await db.TodoItems
                .OrderByDescending(t => t.Priority)
                .ThenBy(t => t.CreatedAt)
                .ToListAsync();

            return Results.Ok(todos.Select(MapToDto));
        })
        .WithName("GetAllTodos")
        .Produces<IEnumerable<TodoItemDto>>(200);

        // GET /api/todos/{id} - Récupérer une tâche par ID
        group.MapGet("/{id:int}", async (int id, TodoDbContext db) =>
        {
            var todo = await db.TodoItems.FindAsync(id);
            
            return todo is not null
                ? Results.Ok(MapToDto(todo))
                : Results.NotFound();
        })
        .WithName("GetTodoById")
        .Produces<TodoItemDto>(200)
        .Produces(404);

        // POST /api/todos - Créer une nouvelle tâche
        group.MapPost("/", async (
            CreateTodoDto dto, 
            TodoDbContext db) =>
        {
            var todo = new TodoItem
            {
                Title = dto.Title,
                Description = dto.Description,
                Priority = dto.Priority,
                Category = dto.Category,
                IsCompleted = false,
                CreatedAt = DateTime.UtcNow
            };

            db.TodoItems.Add(todo);
            await db.SaveChangesAsync();

            var todoDto = MapToDto(todo);

            return Results.Created(
                $"/api/todos/{todo.Id}", 
                todoDto);
        })
        .WithName("CreateTodo")
        .Produces<TodoItemDto>(201)
        .ProducesValidationProblem(400);

        // PUT /api/todos/{id} - Mettre à jour une tâche
        group.MapPut("/{id:int}", async (
            int id, 
            UpdateTodoDto dto, 
            TodoDbContext db) =>
        {
            var todo = await db.TodoItems.FindAsync(id);
            
            if (todo is null)
                return Results.NotFound();

            if (dto.Title is not null)
                todo.Title = dto.Title;
            
            if (dto.Description is not null)
                todo.Description = dto.Description;
            
            if (dto.Priority is not null)
                todo.Priority = dto.Priority.Value;
            
            if (dto.Category is not null)
                todo.Category = dto.Category;
            
            if (dto.IsCompleted is not null)
            {
                todo.IsCompleted = dto.IsCompleted.Value;
                
                if (dto.IsCompleted.Value && todo.CompletedAt is null)
                    todo.CompletedAt = DateTime.UtcNow;
                else if (!dto.IsCompleted.Value)
                    todo.CompletedAt = null;
            }

            await db.SaveChangesAsync();

            return Results.Ok(MapToDto(todo));
        })
        .WithName("UpdateTodo")
        .Produces<TodoItemDto>(200)
        .Produces(404);

        // DELETE /api/todos/{id} - Supprimer une tâche
        group.MapDelete("/{id:int}", async (
            int id, 
            TodoDbContext db) =>
        {
            var todo = await db.TodoItems.FindAsync(id);
            
            if (todo is null)
                return Results.NotFound();

            db.TodoItems.Remove(todo);
            await db.SaveChangesAsync();

            return Results.NoContent();
        })
        .WithName("DeleteTodo")
        .Produces(204)
        .Produces(404);

        // GET /api/todos/completed - Tâches complétées
        group.MapGet("/completed", async (TodoDbContext db) =>
        {
            var todos = await db.TodoItems
                .Where(t => t.IsCompleted)
                .OrderByDescending(t => t.CompletedAt)
                .ToListAsync();

            return Results.Ok(todos.Select(MapToDto));
        })
        .WithName("GetCompletedTodos")
        .Produces<IEnumerable<TodoItemDto>>(200);

        // GET /api/todos/pending - Tâches en attente
        group.MapGet("/pending", async (TodoDbContext db) =>
        {
            var todos = await db.TodoItems
                .Where(t => !t.IsCompleted)
                .OrderByDescending(t => t.Priority)
                .ThenBy(t => t.CreatedAt)
                .ToListAsync();

            return Results.Ok(todos.Select(MapToDto));
        })
        .WithName("GetPendingTodos")
        .Produces<IEnumerable<TodoItemDto>>(200);
    }

    private static TodoItemDto MapToDto(TodoItem todo) =>
        new(
            todo.Id,
            todo.Title,
            todo.Description,
            todo.IsCompleted,
            todo.CreatedAt,
            todo.CompletedAt,
            todo.Priority,
            todo.Category
        );
}
```

</step>

<step>
Mettez à jour `Program.cs` pour utiliser les endpoints :

```docker
using TodoApp.TodoApi.Data;
using TodoApp.TodoApi.Endpoints;

var builder = WebApplication.CreateBuilder(args);

builder.AddServiceDefaults();
builder.AddNpgsqlDbContext<TodoDbContext>("tododb");

builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Ajouter CORS pour le frontend
builder.Services.AddCors(options =>
{
    options.AddDefaultPolicy(policy =>
    {
        policy.AllowAnyOrigin()
              .AllowAnyMethod()
              .AllowAnyHeader();
    });
});

var app = builder.Build();

app.MapDefaultEndpoints();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseCors();

// Créer la base de données au démarrage
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider
        .GetRequiredService<TodoDbContext>();
    db.Database.EnsureCreated();
}

// Mapper les endpoints
app.MapTodoEndpoints();

app.Run();
```

</step>
</procedure>

#### Correction Étape 4 {collapsible="true"}

**Structure créée** :

```
TodoApp.TodoApi/
├── DTOs/
│   ├── CreateTodoDto.cs
│   ├── UpdateTodoDto.cs
│   └── TodoItemDto.cs
├── Endpoints/
│   └── TodoEndpoints.cs
└── Program.cs (mis à jour)
```

**Test des endpoints** :

```bash
cd ../TodoApp.AppHost
dotnet run
```

Dans le Dashboard :

1. Cliquez sur le endpoint de `todoapi`
2. Naviguez vers `/swagger`
3. Testez les endpoints :

```bash
# Depuis un autre terminal

# GET tous les todos
curl http://localhost:5001/api/todos

# GET un todo spécifique
curl http://localhost:5001/api/todos/1

# POST créer un todo
curl -X POST http://localhost:5001/api/todos \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Tester l API",
    "description": "Vérifier que tous les endpoints fonctionnent",
    "priority": 3,
    "category": "Tests"
  }'

# PUT mettre à jour
curl -X PUT http://localhost:5001/api/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"isCompleted": true}'

# DELETE supprimer
curl -X DELETE http://localhost:5001/api/todos/3
```

**Résultat attendu** :

Tous les endpoints doivent retourner des réponses appropriées avec les
codes HTTP corrects (200, 201, 204, 404).

---

### Étape 5 : Ajout de Redis pour le cache

#### Objectif

Implémenter un système de cache avec Redis pour améliorer les performances.

#### Instructions

<procedure title="Ajouter Redis dans l'AppHost" id="add-redis">
<step>
Ouvrez `TodoApp.AppHost/Program.cs` et ajoutez Redis :

```docker
var builder = DistributedApplication.CreateBuilder(args);

var postgres = builder.AddPostgres("postgres")
    .WithPgAdmin()
    .AddDatabase("tododb");

// Ajout de Redis avec Redis Commander
var redis = builder.AddRedis("cache")
    .WithRedisCommander();

var todoApi = builder
    .AddProject<Projects.TodoApp_TodoApi>("todoapi")
    .WithReference(postgres)
    .WithReference(redis);  // Référence à Redis

builder.AddProject<Projects.TodoApp_TodoWeb>("todoweb")
    .WithExternalHttpEndpoints()
    .WithReference(todoApi);

builder.Build().Run();
```

</step>
</procedure>

<procedure title="Installer les packages Redis" id="install-redis-packages">
<step>
Dans TodoApi, ajoutez les packages :

```bash
cd ../TodoApp.TodoApi

dotnet add package Aspire.StackExchange.Redis
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
```

</step>
</procedure>

<procedure title="Configurer Redis" id="configure-redis">
<step>
Mettez à jour `Program.cs` :

```docker
using TodoApp.TodoApi.Data;
using TodoApp.TodoApi.Endpoints;

var builder = WebApplication.CreateBuilder(args);

builder.AddServiceDefaults();
builder.AddNpgsqlDbContext<TodoDbContext>("tododb");

// Ajouter Redis
builder.AddRedisClient("cache");

builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

builder.Services.AddCors(options =>
{
    options.AddDefaultPolicy(policy =>
    {
        policy.AllowAnyOrigin()
              .AllowAnyMethod()
              .AllowAnyHeader();
    });
});

var app = builder.Build();

app.MapDefaultEndpoints();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseCors();

using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider
        .GetRequiredService<TodoDbContext>();
    db.Database.EnsureCreated();
}

app.MapTodoEndpoints();

app.Run();
```

</step>
</procedure>

<procedure title="Créer un service de cache" id="create-cache-service">
<step>
Créez un dossier `Services` :

```bash
mkdir Services
```

</step>

<step>
Créez `Services/ICacheService.cs` :

```docker
namespace TodoApp.TodoApi.Services;

public interface ICacheService
{
    Task<T?> GetAsync<T>(string key);
    Task SetAsync<T>(string key, T value, TimeSpan? expiration = null);
    Task RemoveAsync(string key);
    Task RemoveByPrefixAsync(string prefix);
}
```

</step>

<step>
Créez `Services/RedisCacheService.cs` :

```docker
using StackExchange.Redis;
using System.Text.Json;

namespace TodoApp.TodoApi.Services;

public class RedisCacheService : ICacheService
{
    private readonly IDatabase _database;
    private readonly IServer _server;

    public RedisCacheService(IConnectionMultiplexer redis)
    {
        _database = redis.GetDatabase();
        _server = redis.GetServer(redis.GetEndPoints().First());
    }

    public async Task<T?> GetAsync<T>(string key)
    {
        var value = await _database.StringGetAsync(key);
        
        if (value.IsNullOrEmpty)
            return default;

        return JsonSerializer.Deserialize<T>(value!);
    }

    public async Task SetAsync<T>(
        string key, 
        T value, 
        TimeSpan? expiration = null)
    {
        var serialized = JsonSerializer.Serialize(value);
        
        await _database.StringSetAsync(
            key, 
            serialized, 
            expiration);
    }

    public async Task RemoveAsync(string key)
    {
        await _database.KeyDeleteAsync(key);
    }

    public async Task RemoveByPrefixAsync(string prefix)
    {
        var keys = _server.Keys(pattern: $"{prefix}*").ToArray();
        
        if (keys.Length > 0)
            await _database.KeyDeleteAsync(keys);
    }
}
```

</step>

<step>
Enregistrez le service dans `Program.cs` :

```docker
// Après builder.AddRedisClient("cache");
builder.Services.AddSingleton<ICacheService, RedisCacheService>();
```

</step>
</procedure>

<procedure title="Utiliser le cache dans les endpoints" id="use-cache">
<step>
Modifiez `Endpoints/TodoEndpoints.cs` pour utiliser le cache :

```docker
using Microsoft.EntityFrameworkCore;
using TodoApp.TodoApi.Data;
using TodoApp.TodoApi.DTOs;
using TodoApp.TodoApi.Models;
using TodoApp.TodoApi.Services;

namespace TodoApp.TodoApi.Endpoints;

public static class TodoEndpoints
{
    private const string CacheKeyAllTodos = "todos:all";
    private const string CacheKeyPrefix = "todos:";
    private static readonly TimeSpan CacheExpiration = 
        TimeSpan.FromMinutes(5);

    public static void MapTodoEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/todos")
            .WithTags("Todos")
            .WithOpenApi();

        // GET /api/todos - avec cache
        group.MapGet("/", async (
            TodoDbContext db, 
            ICacheService cache) =>
        {
            // Essayer de récupérer depuis le cache
            var cached = await cache.GetAsync<List<TodoItemDto>>(
                CacheKeyAllTodos);
            
            if (cached is not null)
            {
                return Results.Ok(cached);
            }

            // Si pas en cache, récupérer de la DB
            var todos = await db.TodoItems
                .OrderByDescending(t => t.Priority)
                .ThenBy(t => t.CreatedAt)
                .ToListAsync();

            var dtos = todos.Select(MapToDto).ToList();

            // Mettre en cache
            await cache.SetAsync(
                CacheKeyAllTodos, 
                dtos, 
                CacheExpiration);

            return Results.Ok(dtos);
        })
        .WithName("GetAllTodos")
        .Produces<IEnumerable<TodoItemDto>>(200);

        // GET /api/todos/{id} - avec cache
        group.MapGet("/{id:int}", async (
            int id, 
            TodoDbContext db,
            ICacheService cache) =>
        {
            var cacheKey = $"{CacheKeyPrefix}{id}";
            var cached = await cache.GetAsync<TodoItemDto>(cacheKey);
            
            if (cached is not null)
            {
                return Results.Ok(cached);
            }

            var todo = await db.TodoItems.FindAsync(id);
            
            if (todo is null)
                return Results.NotFound();

            var dto = MapToDto(todo);
            await cache.SetAsync(cacheKey, dto, CacheExpiration);

            return Results.Ok(dto);
        })
        .WithName("GetTodoById")
        .Produces<TodoItemDto>(200)
        .Produces(404);

        // POST - invalider le cache
        group.MapPost("/", async (
            CreateTodoDto dto, 
            TodoDbContext db,
            ICacheService cache) =>
        {
            var todo = new TodoItem
            {
                Title = dto.Title,
                Description = dto.Description,
                Priority = dto.Priority,
                Category = dto.Category,
                IsCompleted = false,
                CreatedAt = DateTime.UtcNow
            };

            db.TodoItems.Add(todo);
            await db.SaveChangesAsync();

            // Invalider le cache
            await cache.RemoveAsync(CacheKeyAllTodos);

            var todoDto = MapToDto(todo);

            return Results.Created(
                $"/api/todos/{todo.Id}", 
                todoDto);
        })
        .WithName("CreateTodo")
        .Produces<TodoItemDto>(201);

        // PUT - invalider le cache
        group.MapPut("/{id:int}", async (
            int id, 
            UpdateTodoDto dto, 
            TodoDbContext db,
            ICacheService cache) =>
        {
            var todo = await db.TodoItems.FindAsync(id);
            
            if (todo is null)
                return Results.NotFound();

            if (dto.Title is not null)
                todo.Title = dto.Title;
            
            if (dto.Description is not null)
                todo.Description = dto.Description;
            
            if (dto.Priority is not null)
                todo.Priority = dto.Priority.Value;
            
            if (dto.Category is not null)
                todo.Category = dto.Category;
            
            if (dto.IsCompleted is not null)
            {
                todo.IsCompleted = dto.IsCompleted.Value;
                
                if (dto.IsCompleted.Value && 
                    todo.CompletedAt is null)
                    todo.CompletedAt = DateTime.UtcNow;
                else if (!dto.IsCompleted.Value)
                    todo.CompletedAt = null;
            }

            await db.SaveChangesAsync();

            // Invalider le cache
            await cache.RemoveAsync(CacheKeyAllTodos);
            await cache.RemoveAsync($"{CacheKeyPrefix}{id}");

            return Results.Ok(MapToDto(todo));
        })
        .WithName("UpdateTodo")
        .Produces<TodoItemDto>(200)
        .Produces(404);

        // DELETE - invalider le cache
        group.MapDelete("/{id:int}", async (
            int id, 
            TodoDbContext db,
            ICacheService cache) =>
        {
            var todo = await db.TodoItems.FindAsync(id);
            
            if (todo is null)
                return Results.NotFound();

            db.TodoItems.Remove(todo);
            await db.SaveChangesAsync();

            // Invalider le cache
            await cache.RemoveAsync(CacheKeyAllTodos);
            await cache.RemoveAsync($"{CacheKeyPrefix}{id}");

            return Results.NoContent();
        })
        .WithName("DeleteTodo")
        .Produces(204)
        .Produces(404);

        group.MapGet("/completed", async (
            TodoDbContext db,
            ICacheService cache) =>
        {
            var cacheKey = "todos:completed";
            var cached = await cache
                .GetAsync<List<TodoItemDto>>(cacheKey);
            
            if (cached is not null)
                return Results.Ok(cached);

            var todos = await db.TodoItems
                .Where(t => t.IsCompleted)
                .OrderByDescending(t => t.CompletedAt)
                .ToListAsync();

            var dtos = todos.Select(MapToDto).ToList();
            await cache.SetAsync(cacheKey, dtos, CacheExpiration);

            return Results.Ok(dtos);
        })
        .WithName("GetCompletedTodos")
        .Produces<IEnumerable<TodoItemDto>>(200);

        group.MapGet("/pending", async (
            TodoDbContext db,
            ICacheService cache) =>
        {
            var cacheKey = "todos:pending";
            var cached = await cache
                .GetAsync<List<TodoItemDto>>(cacheKey);
            
            if (cached is not null)
                return Results.Ok(cached);

            var todos = await db.TodoItems
                .Where(t => !t.IsCompleted)
                .OrderByDescending(t => t.Priority)
                .ThenBy(t => t.CreatedAt)
                .ToListAsync();

            var dtos = todos.Select(MapToDto).ToList();
            await cache.SetAsync(cacheKey, dtos, CacheExpiration);

            return Results.Ok(dtos);
        })
        .WithName("GetPendingTodos")
        .Produces<IEnumerable<TodoItemDto>>(200);
    }

    private static TodoItemDto MapToDto(TodoItem todo) =>
        new(
            todo.Id,
            todo.Title,
            todo.Description,
            todo.IsCompleted,
            todo.CreatedAt,
            todo.CompletedAt,
            todo.Priority,
            todo.Category
        );
}
```

</step>
</procedure>

#### Correction Étape 5 {collapsible="true"}

**Vérification du cache** :

```bash
cd ../TodoApp.AppHost
dotnet run
```

Dans le Dashboard :

1. Vérifiez que `cache` et `cache-commander` apparaissent
2. Ouvrez Redis Commander via le Dashboard
3. Testez l'API et observez les clés dans Redis :

```bash
# Premier appel - mise en cache
curl http://localhost:5001/api/todos

# Deuxième appel - récupération depuis le cache (plus rapide)
curl http://localhost:5001/api/todos

# Dans Redis Commander, vous devriez voir la clé "todos:all"
```

Dans le Dashboard Aspire, onglet **Traces** :

- Le premier appel montre une requête SQL vers PostgreSQL
- Le deuxième appel ne montre que l'accès Redis (pas de SQL)

---

### Étape 6 : Ajout de RabbitMQ et Worker de notifications

#### Objectif

Mettre en place une communication asynchrone avec un worker qui envoie
des notifications.

#### Instructions

<procedure title="Ajouter RabbitMQ dans l'AppHost" id="add-rabbitmq">
<step>
Mettez à jour `TodoApp.AppHost/Program.cs` :

```docker
var builder = DistributedApplication.CreateBuilder(args);

var postgres = builder.AddPostgres("postgres")
    .WithPgAdmin()
    .AddDatabase("tododb");

var redis = builder.AddRedis("cache")
    .WithRedisCommander();

// Ajout de RabbitMQ
var messaging = builder.AddRabbitMQ("messaging")
    .WithManagementPlugin();

var todoApi = builder
    .AddProject<Projects.TodoApp_TodoApi>("todoapi")
    .WithReference(postgres)
    .WithReference(redis)
    .WithReference(messaging);  // Référence à RabbitMQ

builder.AddProject<Projects.TodoApp_TodoWeb>("todoweb")
    .WithExternalHttpEndpoints()
    .WithReference(todoApi);

builder.Build().Run();
```

</step>
</procedure>

<procedure title="Installer les packages RabbitMQ dans TodoApi" id="install-rabbitmq-api">
<step>
```bash
cd ../TodoApp.TodoApi

dotnet add package Aspire.RabbitMQ.Client
dotnet add package RabbitMQ.Client

```
</step>
</procedure>

<procedure title="Créer un service de messaging" id="create-messaging-service">
<step>
Créez `Services/IMessagingService.cs` :

```docker
using TodoApp.TodoApi.Models;

namespace TodoApp.TodoApi.Services;

public interface IMessagingService
{
    Task PublishTodoCreatedAsync(TodoItem todo);
}
```

</step>

<step>
Créez `Services/RabbitMQMessagingService.cs` :

```docker
using RabbitMQ.Client;
using System.Text;
using System.Text.Json;
using TodoApp.TodoApi.Models;

namespace TodoApp.TodoApi.Services;

public class RabbitMQMessagingService : IMessagingService
{
    private readonly IConnection _connection;
    private readonly ILogger<RabbitMQMessagingService> _logger;
    private const string ExchangeName = "todos";
    private const string QueueName = "todo-notifications";

    public RabbitMQMessagingService(
        IConnection connection,
        ILogger<RabbitMQMessagingService> logger)
    {
        _connection = connection;
        _logger = logger;

        // Créer le channel et déclarer l'exchange/queue
        using var channel = _connection.CreateModel();
        
        channel.ExchangeDeclare(
            exchange: ExchangeName,
            type: ExchangeType.Topic,
            durable: true);

        channel.QueueDeclare(
            queue: QueueName,
            durable: true,
            exclusive: false,
            autoDelete: false);

        channel.QueueBind(
            queue: QueueName,
            exchange: ExchangeName,
            routingKey: "todo.created");
    }

    public Task PublishTodoCreatedAsync(TodoItem todo)
    {
        try
        {
            using var channel = _connection.CreateModel();

            var message = new
            {
                todo.Id,
                todo.Title,
                todo.Description,
                todo.Priority,
                todo.Category,
                CreatedAt = todo.CreatedAt.ToString("o")
            };

            var body = Encoding.UTF8.GetBytes(
                JsonSerializer.Serialize(message));

            var properties = channel.CreateBasicProperties();
            properties.Persistent = true;
            properties.ContentType = "application/json";

            channel.BasicPublish(
                exchange: ExchangeName,
                routingKey: "todo.created",
                basicProperties: properties,
                body: body);

            _logger.LogInformation(
                "Published todo.created event for todo {TodoId}", 
                todo.Id);
        }
        catch (Exception ex)
        {
            _logger.LogError(
                ex, 
                "Error publishing todo.created event");
        }

        return Task.CompletedTask;
    }
}
```

</step>

<step>
Enregistrez le service dans `Program.cs` :

```docker
// Après builder.AddRedisClient("cache");
builder.AddRabbitMQClient("messaging");

// Après builder.Services.AddSingleton<ICacheService...
builder.Services
    .AddSingleton<IMessagingService, RabbitMQMessagingService>();
```

</step>

<step>
Modifiez l'endpoint POST dans `TodoEndpoints.cs` pour publier un message :

```docker
// Dans la méthode MapTodoEndpoints, endpoint POST
group.MapPost("/", async (
    CreateTodoDto dto, 
    TodoDbContext db,
    ICacheService cache,
    IMessagingService messaging) =>  // Ajouter ce paramètre
{
    var todo = new TodoItem
    {
        Title = dto.Title,
        Description = dto.Description,
        Priority = dto.Priority,
        Category = dto.Category,
        IsCompleted = false,
        CreatedAt = DateTime.UtcNow
    };

    db.TodoItems.Add(todo);
    await db.SaveChangesAsync();

    await cache.RemoveAsync(CacheKeyAllTodos);

    // Publier l'événement
    await messaging.PublishTodoCreatedAsync(todo);

    var todoDto = MapToDto(todo);

    return Results.Created($"/api/todos/{todo.Id}", todoDto);
})
```

</step>
</procedure>

<procedure title="Créer le Worker de notifications" id="create-worker">
<step>
Créez un nouveau projet Worker :

```bash
cd ..
dotnet new worker -n TodoApp.NotificationWorker
dotnet sln add TodoApp.NotificationWorker
```

</step>

<step>
Ajoutez la référence au ServiceDefaults :

```bash
cd TodoApp.NotificationWorker
dotnet add reference ../TodoApp.ServiceDefaults
```

</step>

<step>
Installez les packages nécessaires :

```bash
dotnet add package Aspire.RabbitMQ.Client
dotnet add package RabbitMQ.Client
```

</step>

<step>
Remplacez le contenu de `Worker.cs` :

```docker
using RabbitMQ.Client;
using RabbitMQ.Client.Events;
using System.Text;
using System.Text.Json;

namespace TodoApp.NotificationWorker;

public class Worker : BackgroundService
{
    private readonly ILogger<Worker> _logger;
    private readonly IConnection _connection;
    private IModel? _channel;
    private const string QueueName = "todo-notifications";

    public Worker(
        ILogger<Worker> logger, 
        IConnection connection)
    {
        _logger = logger;
        _connection = connection;
    }

    protected override Task ExecuteAsync(
        CancellationToken stoppingToken)
    {
        stoppingToken.Register(() => 
            _logger.LogInformation("Worker stopping"));

        _channel = _connection.CreateModel();

        _channel.QueueDeclare(
            queue: QueueName,
            durable: true,
            exclusive: false,
            autoDelete: false);

        _channel.BasicQos(
            prefetchSize: 0, 
            prefetchCount: 1, 
            global: false);

        var consumer = new EventingBasicConsumer(_channel);
        
        consumer.Received += (model, ea) =>
        {
            try
            {
                var body = ea.Body.ToArray();
                var message = Encoding.UTF8.GetString(body);
                
                var todo = JsonSerializer
                    .Deserialize<TodoNotification>(message);

                if (todo is not null)
                {
                    _logger.LogInformation(
                        "📧 Notification envoyée pour la tâche: " +
                        "{Title} (Priorité: {Priority})",
                        todo.Title,
                        todo.Priority);

                    // Ici, vous pourriez envoyer un vrai email
                    // ou une notification push
                    Thread.Sleep(1000); // Simulation traitement
                }

                _channel.BasicAck(
                    deliveryTag: ea.DeliveryTag, 
                    multiple: false);
            }
            catch (Exception ex)
            {
                _logger.LogError(
                    ex, 
                    "Erreur lors du traitement du message");
                
                _channel.BasicNack(
                    deliveryTag: ea.DeliveryTag,
                    multiple: false,
                    requeue: true);
            }
        };

        _channel.BasicConsume(
            queue: QueueName,
            autoAck: false,
            consumer: consumer);

        _logger.LogInformation(
            "Worker démarré et en écoute sur la queue {Queue}", 
            QueueName);

        return Task.CompletedTask;
    }

    public override void Dispose()
    {
        _channel?.Close();
        _channel?.Dispose();
        base.Dispose();
    }
}

public record TodoNotification(
    int Id,
    string Title,
    string? Description,
    int Priority,
    string? Category,
    string CreatedAt
);
```

</step>

<step>
Mettez à jour `Program.cs` du Worker :

```docker
using TodoApp.NotificationWorker;

var builder = Host.CreateApplicationBuilder(args);

builder.AddServiceDefaults();
builder.AddRabbitMQClient("messaging");

builder.Services.AddHostedService<Worker>();

var host = builder.Build();
host.Run();
```

</step>

<step>
Ajoutez le Worker dans l'AppHost :

```docker
// Dans TodoApp.AppHost/Program.cs
var builder = DistributedApplication.CreateBuilder(args);

var postgres = builder.AddPostgres("postgres")
    .WithPgAdmin()
    .AddDatabase("tododb");

var redis = builder.AddRedis("cache")
    .WithRedisCommander();

var messaging = builder.AddRabbitMQ("messaging")
    .WithManagementPlugin();

var todoApi = builder
    .AddProject<Projects.TodoApp_TodoApi>("todoapi")
    .WithReference(postgres)
    .WithReference(redis)
    .WithReference(messaging);

// Ajouter le Worker
builder.AddProject<Projects.TodoApp_NotificationWorker>(
    "notificationworker")
    .WithReference(messaging);

builder.AddProject<Projects.TodoApp_TodoWeb>("todoweb")
    .WithExternalHttpEndpoints()
    .WithReference(todoApi);

builder.Build().Run();
```

</step>
</procedure>

#### Correction Étape 6 {collapsible="true"}

**Test du système complet** :

```bash
cd ../TodoApp.AppHost
dotnet run
```

Dans le Dashboard Aspire :

1. Vérifiez que tous les services démarrent (6 services au total)
2. Accédez à RabbitMQ Management (port 15672)
3. Vérifiez que l'exchange `todos` et la queue
   `todo-notifications` existent

**Test de bout en bout** :

```bash
# Créer une nouvelle tâche
curl -X POST http://localhost:5001/api/todos \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Test notification",
    "description": "Vérifier que le worker reçoit le message",
    "priority": 5,
    "category": "Tests"
  }'
```

Dans les logs du Dashboard, onglet **Structured Logs**, filtrez par
`notificationworker` :

Vous devriez voir :

```
📧 Notification envoyée pour la tâche: Test notification 
   (Priorité: 5)
```

Dans l'onglet **Traces**, vous verrez le chemin complet :

```
HTTP POST /api/todos
  → INSERT PostgreSQL
  → PUBLISH RabbitMQ
    → Worker CONSUME
```

---

### Étape 7 : Interface web Blazor

#### Objectif

Créer une interface utilisateur pour gérer les tâches.

#### Instructions

<procedure title="Configurer le HttpClient dans TodoWeb" id="configure-httpclient">
<step>
Ouvrez `TodoApp.TodoWeb/Program.cs` et configurez le HttpClient :

```docker
using TodoApp.TodoWeb.Components;

var builder = WebApplication.CreateBuilder(args);

builder.AddServiceDefaults();

builder.Services
    .AddRazorComponents()
    .AddInteractiveServerComponents();

// Configurer le HttpClient pour TodoApi
builder.Services.AddHttpClient("TodoApi", client =>
{
    client.BaseAddress = new Uri("https+http://todoapi");
});

var app = builder.Build();

app.MapDefaultEndpoints();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error", 
        createScopeForErrors: true);
    app.UseHsts();
}

app.UseStaticFiles();
app.UseAntiforgery();

app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();

app.Run();
```

</step>
</procedure>

<procedure title="Créer les modèles" id="create-web-models">
<step>
Créez `Models/TodoItemDto.cs` dans TodoWeb :

```docker
namespace TodoApp.TodoWeb.Models;

public record TodoItemDto(
    int Id,
    string Title,
    string? Description,
    bool IsCompleted,
    DateTime CreatedAt,
    DateTime? CompletedAt,
    int Priority,
    string? Category
);

public record CreateTodoDto(
    string Title,
    string? Description,
    int Priority,
    string? Category
);
```

</step>
</procedure>

<procedure title="Créer un service TodoApi" id="create-todo-service">
<step>
Créez `Services/TodoApiService.cs` :

```docker
using System.Net.Http.Json;
using TodoApp.TodoWeb.Models;

namespace TodoApp.TodoWeb.Services;

public class TodoApiService
{
    private readonly HttpClient _httpClient;

    public TodoApiService(IHttpClientFactory httpClientFactory)
    {
        _httpClient = httpClientFactory.CreateClient("TodoApi");
    }

    public async Task<List<TodoItemDto>> GetAllAsync()
    {
        return await _httpClient
            .GetFromJsonAsync<List<TodoItemDto>>("/api/todos") 
            ?? [];
    }

    public async Task<List<TodoItemDto>> GetPendingAsync()
    {
        return await _httpClient
            .GetFromJsonAsync<List<TodoItemDto>>(
                "/api/todos/pending") 
            ?? [];
    }

    public async Task<List<TodoItemDto>> GetCompletedAsync()
    {
        return await _httpClient
            .GetFromJsonAsync<List<TodoItemDto>>(
                "/api/todos/completed") 
            ?? [];
    }

    public async Task<TodoItemDto?> GetByIdAsync(int id)
    {
        return await _httpClient
            .GetFromJsonAsync<TodoItemDto>($"/api/todos/{id}");
    }

    public async Task<TodoItemDto> CreateAsync(CreateTodoDto dto)
    {
        var response = await _httpClient
            .PostAsJsonAsync("/api/todos", dto);
        
        response.EnsureSuccessStatusCode();
        
        return await response.Content
            .ReadFromJsonAsync<TodoItemDto>() 
            ?? throw new Exception("Failed to create todo");
    }

    public async Task UpdateAsync(int id, object updates)
    {
        var response = await _httpClient
            .PutAsJsonAsync($"/api/todos/{id}", updates);
        
        response.EnsureSuccessStatusCode();
    }

    public async Task DeleteAsync(int id)
    {
        var response = await _httpClient
            .DeleteAsync($"/api/todos/{id}");
        
        response.EnsureSuccessStatusCode();
    }
}
```

</step>

<step>
Enregistrez le service dans `Program.cs` :

```docker
// Après builder.Services.AddHttpClient...
builder.Services.AddScoped<TodoApiService>();
```

</step>
</procedure>

<procedure title="Créer la page d'accueil" id="create-home-page">
<step>
Remplacez le contenu de `Components/Pages/Home.razor` :

```razor
@page "/"
@using TodoApp.TodoWeb.Models
@using TodoApp.TodoWeb.Services
@inject TodoApiService TodoApi
@rendermode InteractiveServer

<PageTitle>Gestionnaire de Tâches</PageTitle>

<div class="container mt-4">
    <h1 class="mb-4">📝 Gestionnaire de Tâches</h1>

    @if (isLoading)
    {
        <div class="text-center">
            <div class="spinner-border" role="status">
                <span class="visually-hidden">Chargement...</span>
            </div>
        </div>
    }
    else
    {
        <!-- Formulaire de création -->
        <div class="card mb-4">
            <div class="card-header">
                <h5>Nouvelle tâche</h5>
            </div>
            <div class="card-body">
                <EditForm Model="newTodo" OnValidSubmit="CreateTodo">
                    <div class="row g-3">
                        <div class="col-md-6">
                            <label class="form-label">Titre *</label>
                            <InputText 
                                @bind-Value="newTodo.Title" 
                                class="form-control" 
                                placeholder="Ex: Finaliser le TP Aspire" />
                        </div>
                        <div class="col-md-3">
                            <label class="form-label">Priorité</label>
                            <InputNumber 
                                @bind-Value="newTodo.Priority" 
                                class="form-control" 
                                min="0" 
                                max="10" />
                        </div>
                        <div class="col-md-3">
                            <label class="form-label">Catégorie</label>
                            <InputText 
                                @bind-Value="newTodo.Category" 
                                class="form-control" 
                                placeholder="Ex: Formation" />
                        </div>
                        <div class="col-12">
                            <label class="form-label">Description</label>
                            <InputTextArea 
                                @bind-Value="newTodo.Description" 
                                class="form-control" 
                                rows="2" />
                        </div>
                        <div class="col-12">
                            <button 
                                type="submit" 
                                class="btn btn-primary"
                                disabled="@isSaving">
                                @if (isSaving)
                                {
                                    <span class="spinner-border 
                                          spinner-border-sm me-2">
                                    </span>
                                }
                                Créer la tâche
                            </button>
                        </div>
                    </div>
                </EditForm>
            </div>
        </div>

        <!-- Onglets -->
        <ul class="nav nav-tabs mb-3">
            <li class="nav-item">
                <button 
                    class="nav-link @(activeTab == "pending" ? 
                        "active" : "")"
                    @onclick='() => ChangeTab("pending")'>
                    En attente (@pendingTodos.Count)
                </button>
            </li>
            <li class="nav-item">
                <button 
                    class="nav-link @(activeTab == "completed" ? 
                        "active" : "")"
                    @onclick='() => ChangeTab("completed")'>
                    Terminées (@completedTodos.Count)
                </button>
            </li>
        </ul>

        <!-- Liste des tâches -->
        @if (activeTab == "pending")
        {
            <div class="row g-3">
                @foreach (var todo in pendingTodos
                    .OrderByDescending(t => t.Priority))
                {
                    <div class="col-md-6 col-lg-4">
                        <div class="card h-100">
                            <div class="card-body">
                                <div class="d-flex 
                                    justify-content-between 
                                    align-items-start mb-2">
                                    <h5 class="card-title mb-0">
                                        @todo.Title
                                    </h5>
                                    <span class="badge 
                                        bg-@GetPriorityColor(
                                            todo.Priority)">
                                        P@todo.Priority
                                    </span>
                                </div>
                                
                                @if (!string.IsNullOrEmpty(
                                    todo.Description))
                                {
                                    <p class="card-text text-muted 
                                        small">
                                        @todo.Description
                                    </p>
                                }
                                
                                @if (!string.IsNullOrEmpty(
                                    todo.Category))
                                {
                                    <span class="badge bg-secondary 
                                        mb-2">
                                        @todo.Category
                                    </span>
                                }
                                
                                <div class="small text-muted mb-3">
                                    Créée le 
                                    @todo.CreatedAt
                                        .ToLocalTime()
                                        .ToString("dd/MM/yyyy HH:mm")
                                </div>
                            </div>
                            <div class="card-footer bg-transparent">
                                <button 
                                    class="btn btn-sm btn-success 
                                        me-2"
                                    @onclick="() => CompleteTodo(
                                        todo.Id)">
                                    ✓ Terminer
                                </button>
                                <button 
                                    class="btn btn-sm btn-danger"
                                    @onclick="() => DeleteTodo(
                                        todo.Id)">
                                    🗑 Supprimer
                                </button>
                            </div>
                        </div>
                    </div>
                }
            </div>
        }
        else
        {
            <div class="row g-3">
                @foreach (var todo in completedTodos)
                {
                    <div class="col-md-6 col-lg-4">
                        <div class="card h-100 border-success">
                            <div class="card-body">
                                <h5 class="card-title 
                                    text-decoration-line-through">
                                    ✓ @todo.Title
                                </h5>
                                @if (!string.IsNullOrEmpty(
                                    todo.Description))
                                {
                                    <p class="card-text text-muted 
                                        small">
                                        @todo.Description
                                    </p>
                                }
                                <div class="small text-success">
                                    Terminée le 
                                    @todo.CompletedAt?
                                        .ToLocalTime()
                                        .ToString("dd/MM/yyyy HH:mm")
                                </div>
                            </div>
                            <div class="card-footer bg-transparent">
                                <button 
                                    class="btn btn-sm btn-danger"
                                    @onclick="() => DeleteTodo(
                                        todo.Id)">
                                    🗑 Supprimer
                                </button>
                            </div>
                        </div>
                    </div>
                }
            </div>
        }
    }
</div>

@code {
    private List<TodoItemDto> pendingTodos = new();
    private List<TodoItemDto> completedTodos = new();
    private CreateTodoDto newTodo = new("", null, 0, null);
    private string activeTab = "pending";
    private bool isLoading = true;
    private bool isSaving = false;

    protected override async Task OnInitializedAsync()
    {
        await LoadTodos();
    }

    private async Task LoadTodos()
    {
        isLoading = true;
        
        try
        {
            pendingTodos = await TodoApi.GetPendingAsync();
            completedTodos = await TodoApi.GetCompletedAsync();
        }
        finally
        {
            isLoading = false;
        }
    }

    private async Task CreateTodo()
    {
        if (string.IsNullOrWhiteSpace(newTodo.Title))
            return;

        isSaving = true;
        
        try
        {
            await TodoApi.CreateAsync(newTodo);
            newTodo = new("", null, 0, null);
            await LoadTodos();
        }
        finally
        {
            isSaving = false;
        }
    }

    private async Task CompleteTodo(int id)
    {
        await TodoApi.UpdateAsync(id, new { isCompleted = true });
        await LoadTodos();
    }

    private async Task DeleteTodo(int id)
    {
        await TodoApi.DeleteAsync(id);
        await LoadTodos();
    }

    private void ChangeTab(string tab)
    {
        activeTab = tab;
    }

    private string GetPriorityColor(int priority) =>
        priority switch
        {
            >= 7 => "danger",
            >= 4 => "warning",
            _ => "info"
        };
}
```

</step>
</procedure>

#### Correction Étape 7 {collapsible="true"}

**Test complet de l'application** :

```bash
cd ../TodoApp.AppHost
dotnet run
```

Le Dashboard Aspire s'ouvre. Cliquez sur l'endpoint de `todoweb`.

Vous devriez voir l'interface web avec :

- Un formulaire pour créer des tâches
- Deux onglets : "En attente" et "Terminées"
- Les cartes de tâches avec actions

**Test du flux complet** :

1. Créez une nouvelle tâche via l'interface web
2. Dans le Dashboard, onglet **Structured Logs**, filtrez par
   `notificationworker` → Vous voyez la notification
3. Dans l'onglet **Traces**, cliquez sur une requête POST → Vous voyez
   le chemin complet : Web → API → PostgreSQL → RabbitMQ → Worker
4. Dans Redis Commander, voyez le cache invalider puis se remplir
5. Marquez la tâche comme terminée → Elle passe dans l'onglet "Terminées"

---

### Étape 8 : Génération des manifestes Kubernetes

#### Objectif

Préparer l'application pour un déploiement en production sur Kubernetes.

#### Instructions

<procedure title="Installer Aspirate" id="install-aspirate-tool">
<step>
Installez l'outil Aspirate :

```bash
dotnet tool install -g aspirate
```

</step>
</procedure>

<procedure title="Initialiser Aspirate" id="init-aspirate">
<step>
Dans le projet AppHost :

```bash
cd TodoApp.AppHost
aspirate init
```

Cette commande crée un fichier `aspirate.json`.
</step>

<step>
Configurez le registry Docker :

```bash
aspirate set container-registry myregistry.azurecr.io
```

(Remplacez par votre registry)
</step>
</procedure>

<procedure title="Générer les manifestes" id="generate-manifests">
<step>
Générez les manifestes Kubernetes :

```bash
aspirate generate \
  --output-format Kubernetes \
  --image-pull-policy IfNotPresent
```

Les manifestes sont créés dans `aspirate-output/`.
</step>
</procedure>

#### Correction Étape 8 {collapsible="true"}

**Fichiers générés** :

```
TodoApp.AppHost/aspirate-output/
├── postgres-deployment.yaml
├── postgres-service.yaml
├── redis-deployment.yaml
├── redis-service.yaml
├── rabbitmq-deployment.yaml
├── rabbitmq-service.yaml
├── todoapi-deployment.yaml
├── todoapi-service.yaml
├── notificationworker-deployment.yaml
├── todoweb-deployment.yaml
├── todoweb-service.yaml
└── ingress.yaml
```

**Exemple de manifeste généré (todoapi-deployment.yaml)** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: todoapi
spec:
  replicas: 1
  selector:
    matchLabels:
      app: todoapi
  template:
    metadata:
      labels:
        app: todoapi
    spec:
      containers:
        - name: todoapi
          image: myregistry.azurecr.io/todoapp-todoapi:latest
          ports:
            - containerPort: 8080
          env:
            - name: ConnectionStrings__tododb
              value: "Host=postgres;Database=tododb;..."
            - name: services__cache__http__0
              value: "http://redis:6379"
            - name: services__messaging__http__0
              value: "http://rabbitmq:5672"
```

**Déploiement sur un cluster Kubernetes** :

```bash
# Avec kubectl
kubectl create namespace todoapp
kubectl apply -f aspirate-output/ -n todoapp

# Vérifier le déploiement
kubectl get all -n todoapp
```

---

### Conclusion du TP

Félicitations ! Vous avez créé une application complète de gestion de
tâches avec .NET Aspire comprenant :

**Infrastructure** :

- PostgreSQL pour la persistance
- Redis pour le cache
- RabbitMQ pour la messagerie asynchrone

**Services** :

- TodoApi : API REST avec CRUD complet
- NotificationWorker : Worker de traitement asynchrone
- TodoWeb : Interface web Blazor

**Fonctionnalités Aspire** :

- Service Discovery automatique
- Dashboard pour l'observabilité
- Génération de manifestes Kubernetes

**Compétences acquises** :

- Orchestration de microservices avec AppHost
- Communication entre services via Service Discovery
- Mise en cache avec Redis
- Messagerie asynchrone avec RabbitMQ
- Observabilité avec le Dashboard Aspire
- Déploiement vers Kubernetes

**Pour aller plus loin** :

- Ajouter des tests d'intégration
- Implémenter l'authentification avec Identity
- Ajouter des health checks personnalisés
- Configurer un pipeline CI/CD
- Déployer sur Azure Kubernetes Service (AKS)

## Conclusion du module

### Synthèse des apprentissages

Vous voici arrivé au terme de ce module sur le déploiement, la
conteneurisation et .NET Aspire. Prenons un moment pour mesurer le
chemin parcouru et les compétences que vous avez acquises.

Au début de ce module, vos applications .NET fonctionnaient sur votre
machine de développement, mais le passage en production semblait être un
défi complexe. Aujourd'hui, vous maîtrisez une chaîne complète de
déploiement moderne, depuis la création d'images Docker optimisées
jusqu'au déploiement sur Kubernetes.

**Ce que vous savez maintenant faire** :

Vous êtes capable de **dockeriser n'importe quelle application .NET** en
créant des Dockerfiles multi-stage qui produisent des images légères et
sécurisées. Vous comprenez la différence entre les images Alpine et
Debian, vous savez optimiser le cache Docker pour accélérer vos builds,
et vous appliquez le principe du moindre privilège en exécutant vos
conteneurs avec des utilisateurs non-root.

Vous pouvez **orchestrer des environnements complexes** avec Docker
Compose. Vous définissez des architectures multi-services dans un seul
fichier YAML, vous segmentez vos réseaux pour isoler les composants
sensibles, vous persistez vos données avec des volumes, et vous gérez
vos secrets de manière sécurisée avec des fichiers `.env`.

Vous avez découvert **.NET Aspire**, la révolution de Microsoft pour le
développement cloud-native. Vous définissez votre infrastructure en C#
typé au lieu de YAML, vous bénéficiez du Service Discovery automatique
entre vos microservices, et vous disposez d'un Dashboard unifié qui
agrège logs, traces et métriques sans aucune configuration.

Enfin, vous êtes prêt pour **la production avec Kubernetes**. Vous
comprenez l'architecture de Kubernetes avec ses Pods, Deployments et
Services. Vous utilisez Aspirate pour générer automatiquement vos
manifestes Kubernetes depuis votre AppHost Aspire. Vous savez configurer
des Secrets et ConfigMaps pour gérer votre configuration en production,
et vous exposez vos services via des Ingress avec TLS/SSL.

### L'évolution de votre pratique

Ce module marque une transition importante dans votre parcours de
développeur. Vous n'êtes plus limité à votre environnement de
développement local. Vous pensez désormais en termes de **systèmes
distribués**, de **haute disponibilité**, et de **scalabilité**.

Quand vous créez une nouvelle application, vous ne vous demandez plus
seulement "Comment coder cette fonctionnalité ?" mais aussi "Comment
cette application sera-t-elle déployée ?", "Comment gérer plusieurs
instances ?", "Comment monitorer son comportement en production ?".

Cette vision holistique du développement logiciel vous rapproche des
pratiques **DevOps** où les développeurs sont responsables non seulement
du code, mais aussi de son déploiement et de son exploitation. C'est
une compétence de plus en plus recherchée par les entreprises qui
adoptent les méthodologies agiles et le cloud.

### Les outils dans votre boîte à outils

Vous disposez maintenant d'une panoplie d'outils professionnels :

**Docker** est votre outil de tous les jours. Que ce soit pour tester
une base de données, lancer un service tiers, ou créer un environnement
de développement reproductible, Docker sera votre compagnon constant.

**Docker Compose** simplifie la gestion d'environnements multi-services.
Un seul fichier YAML et une commande `docker-compose up` suffisent pour
démarrer toute votre infrastructure de développement.

**.NET Aspire** transforme radicalement l'expérience de développement de
microservices. Vous définissez votre architecture en C#, vous obtenez
l'observabilité gratuitement, et vous générez vos manifestes de
déploiement automatiquement.

**Kubernetes** est la plateforme de référence pour la production. Avec
les compétences acquises dans ce module, vous êtes capable de déployer
et gérer des applications sur n'importe quel cluster Kubernetes, que ce
soit Azure AKS, Amazon EKS, Google GKE, ou un cluster on-premise.

### Les prochaines étapes

Ce module vous a donné les fondations solides du déploiement moderne.
Pour continuer votre progression, voici quelques pistes :

**Approfondissez Kubernetes** en explorant les concepts avancés :
StatefulSets pour les bases de données, DaemonSets pour les agents de
monitoring, NetworkPolicies pour la sécurité réseau, et Operators pour
automatiser la gestion d'applications complexes.

**Explorez l'écosystème cloud** en découvrant les services managés des
grands fournisseurs cloud : Azure Container Apps, AWS Fargate, Google
Cloud Run. Ces services abstraient Kubernetes tout en conservant ses
avantages.

**Maîtrisez l'observabilité** en allant au-delà du Dashboard Aspire.
Découvrez Prometheus et Grafana pour les métriques, Jaeger ou Zipkin
pour le tracing distribué, et ELK Stack (Elasticsearch, Logstash,
Kibana) pour l'agrégation de logs.

**Automatisez avec CI/CD** en créant des pipelines d'intégration et de
déploiement continus avec GitHub Actions, Azure DevOps, ou GitLab CI.
Chaque commit devrait déclencher automatiquement la construction d'une
image Docker, l'exécution des tests, et le déploiement en environnement
de staging.

**Renforcez la sécurité** en appliquant les bonnes pratiques : scan de
vulnérabilités des images Docker, chiffrement des secrets avec des
solutions comme HashiCorp Vault ou Azure Key Vault, politiques réseau
pour isoler les pods, et principe du moindre privilège partout.

### Un dernier conseil

La conteneurisation et l'orchestration peuvent sembler intimidantes au
début. Il y a beaucoup de nouveaux concepts, d'outils, et de fichiers
YAML. C'est normal. Personne ne maîtrise Kubernetes en un jour.

L'important est de **pratiquer régulièrement**. Commencez par
dockeriser vos projets personnels. Créez des docker-compose.yml pour vos
environnements de développement. Expérimentez avec .NET Aspire sur de
petits projets. Puis, progressivement, déployez sur un cluster Kubernetes
local (minikube ou kind) avant de passer au cloud.

Chaque erreur, chaque conteneur qui refuse de démarrer, chaque
"Connection refused" est une opportunité d'apprentissage. Les logs sont
vos amis. Le Dashboard Aspire est votre allié. Et la communauté .NET est
là pour vous aider quand vous êtes bloqué.

**Vous avez maintenant toutes les clés pour créer, déployer et gérer des
applications .NET professionnelles en production**. Il ne reste plus
qu'à les mettre en pratique.

Bon déploiement !

---

## Auto-évaluation

Cette section vous permet de vérifier votre compréhension des concepts
abordés dans ce module. Répondez aux questions suivantes sans consulter
le cours, puis comparez vos réponses avec la correction.

### Questions à choix multiple

#### QCM 1 : Docker multi-stage build

Quel est l'avantage principal d'un Dockerfile multi-stage pour une
application .NET ?

- A) Permet d'exécuter plusieurs conteneurs en parallèle
- B) Réduit la taille de l'image finale en séparant la compilation de
  l'exécution
- C) Accélère le temps de démarrage de l'application
- D) Facilite le débogage en production

#### QCM 2 : Docker Compose et réseaux

Dans Docker Compose, vous avez défini deux réseaux : `frontend` et
`backend`. Votre service `api-gateway` est connecté aux deux réseaux,
tandis que `database` est uniquement sur `backend`. Que se passe-t-il ?

- A) Les services sur `frontend` peuvent communiquer avec `database`
- B) Seul `api-gateway` peut communiquer avec `database`
- C) Tous les services peuvent communiquer entre eux par défaut
- D) `database` ne peut communiquer avec aucun service

#### QCM 3 : .NET Aspire AppHost

Dans un projet .NET Aspire, vous écrivez le code suivant dans l'AppHost :

```docker
var redis = builder.AddRedis("cache");
var api = builder.AddProject<Projects.OrderApi>("orderapi")
    .WithReference(redis);
```

Que fait automatiquement Aspire ?

- A) Installe Redis sur votre machine
- B) Crée un fichier de configuration Redis
- C) Démarre un conteneur Redis et injecte les variables d'environnement
  dans OrderApi
- D) Compile le projet OrderApi avec les bibliothèques Redis

#### QCM 4 : Service Discovery dans Aspire

Dans votre AppHost, vous avez défini :

```docker
var api = builder.AddProject<Projects.OrderApi>("orderapi");
builder.AddProject<Projects.Frontend>("frontend")
    .WithReference(api);
```

Dans le code du Frontend, comment appelez-vous l'API ?

- A) `http://localhost:5000`
- B) `http://orderapi:8080`
- C) `https+http://orderapi`
- D) `http://api.svc.cluster.local`

#### QCM 5 : Kubernetes Deployments

Vous déployez une application sur Kubernetes avec ce manifeste :

```yaml
apiVersion: apps/v1
kind: Deployment
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: api
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```

Que se passe-t-il si un Pod tente d'utiliser 600Mi de mémoire ?

- A) Le Pod continue de fonctionner normalement
- B) Kubernetes alloue automatiquement plus de mémoire
- C) Kubernetes tue le Pod et le redémarre
- D) Kubernetes affiche un avertissement mais ne fait rien

### Questions ouvertes

#### Question 1 : Optimisation du cache Docker

Expliquez pourquoi cet ordre d'instructions dans un Dockerfile est
optimal :

```docker
COPY ["OrderService/OrderService.csproj", "OrderService/"]
RUN dotnet restore "OrderService/OrderService.csproj"
COPY . .
RUN dotnet publish
```

Que se passerait-il si vous inversiez les deux premières lignes
(`COPY . .` avant `dotnet restore`) ?

#### Question 2 : Architecture d'un système avec Aspire

Vous devez créer un système de e-commerce avec les composants suivants :
- Une API pour les produits
- Une API pour les commandes
- Un worker qui envoie des emails de confirmation
- Une base de données PostgreSQL
- Un cache Redis
- Un bus de messages RabbitMQ

Écrivez le code de l'AppHost Aspire pour orchestrer ces composants.
Expliquez les relations entre les services (qui référence quoi).

#### Question 3 : Sécurité en production

Vous déployez votre application sur Kubernetes. Listez au moins 5
bonnes pratiques de sécurité à appliquer concernant :
- Les images Docker
- Les Secrets Kubernetes
- Les utilisateurs dans les conteneurs
- Les ressources réseau
- Les volumes

---

## Réponses à l'auto-évaluation {collapsible="true"}

### Réponses aux QCM

#### Réponse QCM 1

**Réponse correcte : B**

Le multi-stage build permet de séparer l'étape de compilation (qui
nécessite le SDK .NET, environ 750 MB) de l'étape d'exécution (qui ne
nécessite que le runtime, environ 200 MB). Seule l'image de la dernière
étape est conservée, ce qui réduit drastiquement la taille finale.

**Explications des autres options** :
- A) Faux : Le multi-stage concerne un seul Dockerfile, pas plusieurs
  conteneurs
- C) Faux : Le temps de démarrage n'est pas affecté, c'est la taille de
  l'image qui change
- D) Faux : Le débogage en production n'est pas facilité, au contraire
  l'image ne contient plus les outils de développement

#### Réponse QCM 2

**Réponse correcte : B**

Dans Docker Compose, les réseaux isolent les services. Seuls les
services connectés au même réseau peuvent communiquer entre eux. Ici,
`api-gateway` est sur les deux réseaux donc il peut communiquer avec
tous les services, mais `database` étant uniquement sur `backend`, seuls
les services de `backend` peuvent le contacter.

**Explications des autres options** :
- A) Faux : Les services de `frontend` ne sont pas sur `backend`
- C) Faux : C'est le comportement par défaut sans segmentation, mais ici
  les réseaux isolent
- D) Faux : `database` peut communiquer avec tous les services sur
  `backend`

#### Réponse QCM 3

**Réponse correcte : C**

Aspire démarre automatiquement un conteneur Redis et injecte les
variables d'environnement nécessaires (hostname, port) dans OrderApi
pour qu'il puisse se connecter à Redis sans configuration manuelle.

**Explications des autres options** :
- A) Faux : Aspire utilise des conteneurs Docker, pas d'installation
  locale
- B) Faux : Pas de fichier de configuration créé, tout passe par les
  variables d'environnement
- D) Faux : La compilation n'est pas affectée, c'est la configuration
  runtime qui change

#### Réponse QCM 4

**Réponse correcte : C**

Dans Aspire, le Service Discovery utilise le préfixe `https+http://`
suivi du nom du service (tel que défini dans l'AppHost). Aspire résout
automatiquement ce nom vers l'URL réelle du service.

**Explications des autres options** :
- A) Faux : URL en dur, ne profite pas du Service Discovery
- B) Faux : Syntaxe Docker Compose, pas Aspire
- D) Faux : Syntaxe Kubernetes, mais Aspire utilise sa propre convention

#### Réponse QCM 5

**Réponse correcte : C**

Les `limits` définissent le maximum absolu de ressources. Si un Pod
dépasse la limite mémoire (600Mi > 512Mi), Kubernetes le tue
immédiatement (OOMKilled - Out Of Memory Killed) et le redémarre
automatiquement grâce au Deployment.

**Explications des autres options** :
- A) Faux : Kubernetes applique strictement les limites
- B) Faux : Les limites ne sont jamais augmentées automatiquement
- D) Faux : Kubernetes agit immédiatement, pas seulement un
  avertissement

### Réponses aux questions ouvertes

#### Réponse Question 1

**Explication de l'ordre optimal** :

L'ordre présenté est optimal car il tire parti du système de cache par
couches de Docker. Voici pourquoi :

1. **Copie du .csproj seul** : Les fichiers de projet changent rarement
   (seulement quand vous ajoutez/supprimez des packages NuGet)
2. **Restore des dépendances** : Cette opération est longue mais mise en
   cache tant que le .csproj ne change pas
3. **Copie du code source** : Le code change fréquemment mais n'invalide
   que cette couche et les suivantes
4. **Publish** : Recompilation rapide car les dépendances sont déjà
   restaurées

**Si on inversait les deux premières lignes** (`COPY . .` puis
`dotnet restore`) :

Chaque modification de code (même un simple commentaire) invaliderait la
couche `COPY . .`, ce qui invaliderait aussi la couche `dotnet restore`
située après. Résultat : vous re-téléchargeriez tous les packages NuGet
à chaque build, transformant un build de 30 secondes en build de 3
minutes.

**Gain concret** : Avec l'ordre optimal, seule la compilation est
refaite à chaque modification de code. Le restore des packages (qui peut
prendre 2-3 minutes) n'est fait que quand le .csproj change, soit
peut-être une fois par semaine au lieu de 50 fois par jour.

#### Réponse Question 2

**Code de l'AppHost** :

```docker
var builder = DistributedApplication.CreateBuilder(args);

// Infrastructure
var postgres = builder.AddPostgres("postgres")
    .WithPgAdmin()
    .AddDatabase("ecommercedb");

var redis = builder.AddRedis("cache")
    .WithRedisCommander();

var messaging = builder.AddRabbitMQ("messaging")
    .WithManagementPlugin();

// APIs
var productApi = builder
    .AddProject<Projects.ProductApi>("productapi")
    .WithReference(postgres)
    .WithReference(redis);

var orderApi = builder
    .AddProject<Projects.OrderApi>("orderapi")
    .WithReference(postgres)
    .WithReference(redis)
    .WithReference(messaging);

// Worker
builder.AddProject<Projects.EmailWorker>("emailworker")
    .WithReference(messaging);

builder.Build().Run();
```

**Explications des relations** :

**ProductApi** référence PostgreSQL et Redis car il doit :
- Lire/écrire les produits dans la base de données
- Mettre en cache les produits fréquemment consultés

**OrderApi** référence PostgreSQL, Redis ET RabbitMQ car il doit :
- Persister les commandes dans PostgreSQL
- Mettre en cache les données de commandes pour la performance
- Publier des événements "OrderCreated" sur RabbitMQ pour notifier le
  worker

**EmailWorker** référence uniquement RabbitMQ car il :
- S'abonne aux événements "OrderCreated"
- Envoie les emails de confirmation
- N'a pas besoin d'accès direct à PostgreSQL ou Redis

**Architecture résultante** :

```
┌─────────────┐
│ productapi  │───→ postgres
└──────┬──────┘───→ redis
       │
┌──────▼──────┐
│  orderapi   │───→ postgres
└──────┬──────┘───→ redis
       │          ───→ rabbitmq
       │                  │
       │            ┌─────▼──────┐
       │            │ emailworker│
       │            └────────────┘
```

#### Réponse Question 3

**5 bonnes pratiques de sécurité essentielles** :

**1. Images Docker - Utiliser des images minimales et scannées**

Utilisez des images Alpine Linux pour réduire la surface d'attaque (50MB
au lieu de 200MB). Scannez vos images avec des outils comme Trivy ou
Snyk pour détecter les vulnérabilités connues. Ne basez jamais vos
images sur `latest`, utilisez des tags de version spécifiques.

```docker
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
# Au lieu de :8.0 qui pointe vers latest
```

**2. Secrets Kubernetes - Ne jamais committer les secrets**

Utilisez des outils comme Sealed Secrets, External Secrets Operator, ou
Azure Key Vault pour gérer les secrets. Ne créez JAMAIS de manifestes
Secret en clair dans Git. Utilisez le chiffrement at-rest pour les
secrets dans etcd.

```yaml
# Mauvais - Secret en clair dans Git
stringData:
  password: "MonMotDePasse123!"

# Bon - Référence à un secret externe
externalSecrets:
  backendType: azureKeyVault
  data:
  - key: db-password
    name: database-password
```

**3. Utilisateurs non-root - Principe du moindre privilège**

Ne jamais exécuter les conteneurs en tant que root. Créez un utilisateur
dédié dans votre Dockerfile et définissez `runAsNonRoot: true` dans vos
manifestes Kubernetes.

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10000
  allowPrivilegeEscalation: false
  capabilities:
    drop:
    - ALL
```

**4. Ressources réseau - Isoler avec NetworkPolicies**

Implémentez des NetworkPolicies pour contrôler finement qui peut
communiquer avec qui. Par défaut, interdisez tout trafic puis
autorisez explicitement uniquement les flux nécessaires.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: database-policy
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: orderapi
    ports:
    - protocol: TCP
      port: 5432
```

**5. Volumes - Chiffrer et limiter les accès**

Utilisez des StorageClasses avec chiffrement activé. Montez les volumes
en read-only quand possible. Ne partagez jamais de volumes entre
namespaces. Configurez des quotas pour limiter l'espace disque
consommé.

```yaml
volumeMounts:
- name: config
  mountPath: /app/config
  readOnly: true  # Empêche les modifications

volumes:
- name: config
  persistentVolumeClaim:
    claimName: app-config
    readOnly: true
```

**Bonus - Autres pratiques importantes** :

- **RBAC** : Limiter les permissions des ServiceAccounts
- **Pod Security Standards** : Appliquer des politiques de sécurité au
  niveau du namespace
- **Resource Limits** : Définir des limites CPU/RAM pour éviter le
  déni de service
- **Admission Controllers** : Utiliser des tools comme OPA Gatekeeper
  pour valider les manifestes
- **Audit Logging** : Activer les logs d'audit Kubernetes pour tracer
  toutes les actions


