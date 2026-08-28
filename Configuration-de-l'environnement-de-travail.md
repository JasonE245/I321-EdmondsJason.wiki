# Configuration de l'environnement de travail

Cette page décrit l'installation et la configuration des logiciels nécessaires au bon fonctionnement du projet.

## Git SCM (2.51.0 ou ultérieure)

**Rôle :** Git est le système de contrôle de version (VCS) utilisé pour suivre l'historique des modifications du code source et collaborer via GitHub.

### Installation

Windows : télécharger l'installeur depuis [git-scm.com/download/win](https://git-scm.com/download/win) et suivre l'assistant (options par défaut).

Documentation officielle : [git-scm.com/doc](https://git-scm.com/doc)

Configurer l'identité Git après installation :

```
git config --global user.name "Jason Edmonds"
git config --global user.email "jason.edmonds@eduvaud.ch"
```

### Preuve d'installation

```
git --version
git version 2.55.0.windows.5
```

## WebStorm (2025.2 ou ultérieure)

**Rôle :** IDE JetBrains utilisé pour l'édition, le débogage et l'exécution du code JavaScript/TypeScript du projet.

### Installation

Télécharger depuis [jetbrains.com/webstorm/download](https://www.jetbrains.com/webstorm/download/?section=windows).

Licence étudiante gratuite via [jetbrains.com/community/education](https://www.jetbrains.com/community/education/) avec l'adresse e-mail CPNV.

### Preuve d'installation

Vérifié via Help → About dans WebStorm.

```
WebStorm 2026.2.1
Build #WS-262.9437.145, built on August 5, 2026
```

## Node.js (22.18.0 ou ultérieure)

**Rôle :** Environnement d'exécution JavaScript hors navigateur, utilisé pour exécuter les outils et scripts du projet.

### Installation

Télécharger l'installeur depuis [nodejs.org](https://nodejs.org/en/download) et suivre l'assistant.

Documentation officielle : [nodejs.org/en/docs](https://nodejs.org/en/docs)

### Preuve d'installation

```
node --version
v26.8.1
```

## npm (11.5.2 ou ultérieure)

**Rôle :** Gestionnaire de dépendances JavaScript, installé automatiquement avec Node.js.

### Installation

Inclus avec Node.js. Mise à jour possible avec :

```
npm install -g npm@latest
```

Documentation officielle : [docs.npmjs.com](https://docs.npmjs.com/)

### Preuve d'installation

```
npm --version
11.19.0
```

## Résumé des versions

| Logiciel | Version minimale | Version installée | Rôle |
|---|---|---|---|
| Git SCM | 2.51.0 | 2.55.0 | VCS |
| WebStorm | 2025.2 | 2026.2.1 | IDE |
| Node.js | 22.18.0 | v26.8.1 | Runtime JS |
| npm | 11.5.2 | 11.19.0 | Gestion de dépendances |
