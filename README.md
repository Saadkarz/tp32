<div align="center">

# 🚀 TP32 : Pipeline CI/CD avec Jenkins, SonarQube & Docker

<img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins"/>
<img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white" alt="SonarQube"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" alt="Spring Boot"/>
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
<img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white" alt="Maven"/>
<img src="https://img.shields.io/badge/ngrok-1F1E37?style=for-the-badge&logo=ngrok&logoColor=white" alt="ngrok"/>

<br/><br/>

**✨ Réalisé par : Saad Karzouz ✨**

*Master IASD - Année académique 2025/2026*

<br/>

```
╔═══════════════════════════════════════════════════════════════════════════╗
║                                                                           ║
║   🔄 Continuous Integration  ━━━━━━━━━▶  📊 Quality Analysis              ║
║                                                                           ║
║   📦 Containerization  ━━━━━━━━━━━━━━▶  🚀 Continuous Deployment          ║
║                                                                           ║
╚═══════════════════════════════════════════════════════════════════════════╝
```

</div>

---

## 📑 Table des Matières

<div align="center">

| 📌 Section | 📝 Description |
|:----------:|:---------------|
| [🎯 Objectifs](#-objectifs-pédagogiques) | Les compétences visées |
| [⚙️ Prérequis](#️-prérequis) | Outils et connaissances nécessaires |
| [🏗️ Architecture](#️-architecture-du-projet) | Vue d'ensemble du système |
| [📥 Étape 1](#-étape-1--récupération-du-projet) | Clonage du dépôt GitHub |
| [🔧 Étape 2](#-étape-2--installation-de-jenkins) | Configuration de Jenkins |
| [📊 Étape 3](#-étape-3--configuration-de-sonarqube) | Déploiement de SonarQube |
| [🌐 Étape 4](#-étape-4--exposition-via-ngrok) | Webhooks GitHub |
| [📋 Étape 5](#-étape-5--création-du-pipeline) | Job Pipeline Jenkins |
| [💻 Étape 6](#-étape-6--script-du-pipeline) | Code Groovy détaillé |
| [✅ Étape 7](#-étape-7--exécution-et-vérifications) | Tests et validations |
| [🔧 Dépannage](#-dépannage-rapide) | Solutions aux problèmes courants |

</div>

---

## 🎯 Objectifs Pédagogiques

<div align="center">

```
    ┌─────────────────────────────────────────────────────────────┐
    │                    🎓 COMPÉTENCES ACQUISES                   │
    ├─────────────────────────────────────────────────────────────┤
    │                                                              │
    │   🔹 Installer et configurer Jenkins (JDK, Maven, Scanner)  │
    │                                                              │
    │   🔹 Déployer SonarQube via Docker Compose                  │
    │                                                              │
    │   🔹 Créer des projets + tokens par microservice            │
    │                                                              │
    │   🔹 Exposer Jenkins avec Ngrok + Webhooks GitHub           │
    │                                                              │
    │   🔹 Écrire un pipeline multi-stages avec analyse qualité   │
    │                                                              │
    │   🔹 Automatiser le déploiement via Docker Compose          │
    │                                                              │
    └─────────────────────────────────────────────────────────────┘
```

</div>

---

## ⚙️ Prérequis

### 🛠️ Outils Requis

<div align="center">

| Outil | Version | Description | Installation |
|:-----:|:-------:|:------------|:------------:|
| ☕ **JDK** | 17+ | Runtime Java + `JAVA_HOME` | [Download](https://adoptium.net/) |
| 📦 **Maven** | 3.8+ | Gestion de build | [Download](https://maven.apache.org/) |
| 🔧 **Git** | Latest | Contrôle de version | [Download](https://git-scm.com/) |
| 🐳 **Docker** | Latest | Conteneurisation | [Download](https://docker.com/) |
| 🔵 **Jenkins** | LTS | Serveur CI/CD | [Download](https://jenkins.io/) |
| 📊 **SonarQube** | Latest | Analyse de code | Via Docker |
| 🌐 **ngrok** | Latest | Tunnel HTTP | [Download](https://ngrok.com/) |

</div>

### 📚 Connaissances Préalables

<div align="center">

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│     Git      │    │  Java/Maven  │    │   CI/CD      │
│   ─────────  │    │  ──────────  │    │  ─────────   │
│ • clone      │    │ • Spring Boot│    │ • Stages     │
│ • commit     │    │ • pom.xml    │    │ • Pipelines  │
│ • push       │    │ • mvn build  │    │ • Webhooks   │
│ • webhooks   │    │ • packages   │    │ • Triggers   │
└──────────────┘    └──────────────┘    └──────────────┘
```

</div>

> ⚠️ **Note** : Le pipeline utilise `bat` (Windows). Sur Linux, remplacer par `sh`.

---

## 🏗️ Architecture du Projet

### 🔄 Vue d'Ensemble des Microservices

<div align="center">

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                        🏛️  ARCHITECTURE MICROSERVICES                         ║
╠═══════════════════════════════════════════════════════════════════════════════╣
║                                                                               ║
║                              ┌─────────────────┐                              ║
║                              │   🌐 GATEWAY    │                              ║
║                              │    (API Gateway)│                              ║
║                              └────────┬────────┘                              ║
║                                       │                                       ║
║              ┌────────────────────────┼────────────────────────┐              ║
║              │                        │                        │              ║
║              ▼                        ▼                        ▼              ║
║    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐         ║
║    │   🚗 CAR        │    │   👤 CLIENT     │    │   📡 EUREKA    │         ║
║    │    Service      │    │    Service      │    │    Server      │         ║
║    │                 │    │                 │    │  (Discovery)   │         ║
║    └─────────────────┘    └─────────────────┘    └─────────────────┘         ║
║                                                                               ║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

</div>

### 🔄 Flux CI/CD Complet

<div align="center">

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                            🔄 FLUX CI/CD AUTOMATISÉ                             │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│   👨‍💻 Developer                                                                 │
│       │                                                                         │
│       │  git push                                                              │
│       ▼                                                                         │
│   ┌─────────┐        Webhook POST         ┌──────────────┐                     │
│   │ GitHub  │ ════════════════════════▶  │    ngrok     │                     │
│   └─────────┘                             └──────┬───────┘                     │
│                                                  │                             │
│                                                  ▼                             │
│                                          ┌─────────────┐                       │
│                                          │   Jenkins   │                       │
│                                          │   Pipeline  │                       │
│                                          └──────┬──────┘                       │
│                                                 │                              │
│           ┌────────────────┬────────────────────┼────────────────┐             │
│           │                │                    │                │             │
│           ▼                ▼                    ▼                ▼             │
│     ┌──────────┐    ┌──────────┐         ┌──────────┐     ┌──────────┐        │
│     │  Clone   │    │  Build   │         │ SonarQube│     │  Docker  │        │
│     │   Repo   │───▶│  Maven   │────────▶│ Analysis │────▶│ Compose  │        │
│     └──────────┘    └──────────┘         └──────────┘     └────┬─────┘        │
│                                                                │              │
│           ┌─────────────┬─────────────┬────────────────────────┘              │
│           │             │             │                                        │
│           ▼             ▼             ▼                                        │
│       🚗 Car       👤 Client     🌐 Gateway     📡 Eureka                     │
│                                                                                │
└─────────────────────────────────────────────────────────────────────────────────┘
```

</div>

### 📊 Fonctionnalités du Pipeline

<div align="center">

| Phase | Composant | Description |
|:-----:|:---------:|:------------|
| 🔄 **CI** | Maven + SonarQube | Compilation + Analyse qualité (bugs, vulnérabilités, code smells) |
| 📦 **CD** | Docker Compose | Déploiement automatique des conteneurs |
| ⚡ **Automation** | Webhook GitHub | Déclenchement à chaque push via ngrok |

</div>

---

## 📥 Étape 1 : Récupération du Projet

### 📋 Clonage du Dépôt

```bash
# Cloner le repository
git clone https://github.com/lachgar/jenkins2.git

# Naviguer dans le projet
cd jenkins2
```

> 📌 **Dépôt source** : `https://github.com/lachgar/jenkins2.git`

### 📁 Structure du Projet

<div align="center">

```
📦 jenkins2/
├── 🚗 car/                    # Microservice Voiture
│   ├── 📄 pom.xml
│   └── 📂 src/
├── 👤 client/                 # Microservice Client
│   ├── 📄 pom.xml
│   └── 📂 src/
├── 🌐 gateway/                # API Gateway
│   ├── 📄 pom.xml
│   └── 📂 src/
├── 📡 server_eureka/          # Serveur Discovery
│   ├── 📄 pom.xml
│   └── 📂 src/
└── 🐳 deploy/                 # Configuration Docker
    └── 📄 docker-compose.yml
```

</div>

> 💡 **Astuce** : Le dossier `deploy/` contient le Docker Compose utilisé par Jenkins pour le déploiement final.

---

## 🔧 Étape 2 : Installation de Jenkins

### 2.1 📥 Téléchargement et Installation

1. Télécharger depuis [jenkins.io](https://www.jenkins.io/download/)
2. Exécuter l'installateur Windows
3. Suivre l'assistant de configuration

### 2.2 🔐 Configuration du Service

<div align="center">

| Option | Choix Recommandé |
|:------:|:-----------------|
| Type de service | **LocalSystem** |
| Port | **8080** (ou autre si occupé) |
| JDK | `C:\Program Files\Java\jdk-17` |

</div>

> ⚠️ **Important** : Choisir **LocalSystem** évite les problèmes de permissions.

### 2.3 🔧 Configuration de Maven

1. **Administrer Jenkins** → **Tools**
2. Section **Maven installations**
3. Ajouter :

<div align="center">

| Paramètre | Valeur |
|:---------:|:-------|
| **Nom** | `maven` ⚠️ *Exactement ce nom !* |
| **Chemin** | `C:\Program Files\Apache\maven` |

</div>

> ⚠️ Le nom `maven` doit correspondre au script du pipeline : `tools { maven 'maven' }`

---

## 📊 Étape 3 : Configuration de SonarQube

### 3.1 📄 Docker Compose pour SonarQube

Créer le fichier `sonarqube-compose.yml` :

```yaml
version: '3.9'

services:
  # 📊 SonarQube Server
  sonarqube:
    image: sonarqube:latest
    container_name: sonarqube
    ports:
      - "9999:9000"
    environment:
      - SONARQUBE_JDBC_URL=jdbc:postgresql://sonarqube-db:5432/sonarqube
      - SONARQUBE_JDBC_USERNAME=sonar
      - SONARQUBE_JDBC_PASSWORD=sonar_pass
    depends_on:
      - sonarqube-db

  # 🗄️ PostgreSQL Database
  sonarqube-db:
    image: postgres:latest
    container_name: sonarqube-db
    environment:
      - POSTGRES_DB=sonarqube
      - POSTGRES_USER=sonar
      - POSTGRES_PASSWORD=sonar_pass
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### 3.2 🚀 Démarrage

```bash
# Lancer SonarQube
docker compose -f sonarqube-compose.yml up -d

# Vérifier les conteneurs
docker ps
```

### 3.3 🔑 Création des Projets et Tokens

<div align="center">

| Projet | Project Key | Display Name |
|:------:|:-----------:|:------------:|
| 🚗 Car | `car` | `car` |
| 👤 Client | `client` | `client` |

</div>

**Générer les tokens** : *My Account* → *Security* → *Generate Tokens*

### 3.4 🔗 Configuration dans Jenkins

**Administrer Jenkins** → **System** → **SonarQube servers** :

<div align="center">

| Nom | URL | Token |
|:---:|:---:|:-----:|
| `SonarQube-Car` | `http://localhost:9999` | *Token car* |
| `SonarQube-Client` | `http://localhost:9999` | *Token client* |

</div>

> ⚠️ Les noms doivent correspondre au pipeline : `withSonarQubeEnv('SonarQube-Car')`

---

## 🌐 Étape 4 : Exposition via ngrok

### 4.1 🔧 Configuration de ngrok

```bash
# Configurer l'authtoken
ngrok config add-authtoken <votre_token>

# Lancer le tunnel
ngrok http http://localhost:8080
```

### 4.2 🔗 URL Publique

<div align="center">

```
┌─────────────────────────────────────────────────────┐
│  🌐 URL Publique ngrok                             │
├─────────────────────────────────────────────────────┤
│                                                     │
│     https://xxxx.ngrok-free.app                    │
│                                                     │
│  ⚠️ Cette URL change à chaque redémarrage !        │
│                                                     │
└─────────────────────────────────────────────────────┘
```

</div>

### 4.3 📡 Configuration du Webhook GitHub

Dans **GitHub** → **Settings** → **Webhooks** → **Add webhook** :

<div align="center">

| Champ | Valeur |
|:-----:|:-------|
| **Payload URL** | `https://<URL_NGROK>/github-webhook/` |
| **Content type** | `application/json` |
| **Events** | `Just the push event` |

</div>

> 💡 **Vérification** : Onglet *Recent Deliveries* → Code **200** = Succès

---

## 📋 Étape 5 : Création du Pipeline

### 5.1 📝 Nouveau Job

1. **Tableau de bord** → **Nouveau Item**
2. Nom : `cicd-microservices`
3. Type : **Pipeline**

### 5.2 ⚡ Configuration du Trigger

<div align="center">

| Option | Valeur |
|:------:|:-------|
| ✅ **GitHub project** | URL du dépôt |
| ✅ **GitHub hook trigger for GITScm polling** | Activé |

</div>

---

## 💻 Étape 6 : Script du Pipeline

### 📝 Pipeline Groovy Complet

```groovy
pipeline {
    agent any

    tools {
        maven 'maven'
    }

    stages {

        // 📥 STAGE 1: Clonage du dépôt
        stage('🔄 Clone Repository') {
            steps {
                echo '📥 Clonage du dépôt GitHub...'
                git branch: 'main', url: 'https://github.com/lachgar/jenkins2.git'
            }
        }

        // 🔨 STAGE 2: Build parallèle + Analyse SonarQube
        stage('🔨 Build & 📊 SonarQube Analysis') {
            parallel {

                // 🚗 Car Service
                stage('🚗 Car Service') {
                    stages {
                        stage('Build Car') {
                            steps {
                                dir('car') {
                                    echo '🔨 Compilation du service Car...'
                                    script {
                                        bat 'mvn clean install -DskipTests'
                                    }
                                }
                            }
                        }
                        stage('Analyze Car') {
                            steps {
                                dir('car') {
                                    script {
                                        def mvn = tool 'maven';
                                        withSonarQubeEnv('SonarQube-Car') {
                                            bat "${mvn}\\bin\\mvn clean verify ^ " +
                                                "sonar:sonar ^ " +
                                                "-Dsonar.projectKey=car ^ " +
                                                "-Dsonar.projectName='car' ^ " +
                                                "-DskipTests"
                                        }
                                    }
                                }
                            }
                        }
                    }
                }

                // 👤 Client Service
                stage('👤 Client Service') {
                    stages {
                        stage('Build Client') {
                            steps {
                                dir('client') {
                                    echo '🔨 Compilation du service Client...'
                                    script {
                                        bat 'mvn clean install -DskipTests'
                                    }
                                }
                            }
                        }
                        stage('Analyze Client') {
                            steps {
                                dir('client') {
                                    script {
                                        def mvn = tool 'maven';
                                        withSonarQubeEnv('SonarQube-Client') {
                                            bat "${mvn}\\bin\\mvn clean verify ^ " +
                                                "sonar:sonar ^ " +
                                                "-Dsonar.projectKey=client ^ " +
                                                "-Dsonar.projectName='client' ^ " +
                                                "-DskipTests"
                                        }
                                    }
                                }
                            }
                        }
                    }
                }

                // 🌐 Gateway Service
                stage('🌐 Gateway Service') {
                    steps {
                        dir('gateway') {
                            echo '🔨 Compilation du Gateway...'
                            script {
                                bat 'mvn clean install -DskipTests'
                            }
                        }
                    }
                }

                // 📡 Eureka Server
                stage('📡 Eureka Server') {
                    steps {
                        dir('server_eureka') {
                            echo '🔨 Compilation du serveur Eureka...'
                            script {
                                bat 'mvn clean install -DskipTests'
                            }
                        }
                    }
                }
            }
        }

        // 🐳 STAGE 3: Déploiement Docker
        stage('🐳 Docker Compose Deploy') {
            steps {
                dir('deploy') {
                    echo '🚀 Déploiement des conteneurs Docker...'
                    script {
                        bat 'docker-compose up -d --build'
                    }
                }
            }
        }
    }

    // 📊 Post-actions
    post {
        success {
            echo '✅ Pipeline exécuté avec succès!'
        }
        failure {
            echo '❌ Le pipeline a échoué!'
        }
    }
}
```

### 📊 Explication des Éléments

<div align="center">

| Élément | Description |
|:-------:|:------------|
| `tools { maven 'maven' }` | Utilise l'installation Maven configurée |
| `parallel { ... }` | Exécution parallèle pour gain de temps |
| `withSonarQubeEnv()` | Injecte les credentials SonarQube |
| `docker-compose up -d --build` | Rebuild et déploiement des conteneurs |

</div>

---

## ✅ Étape 7 : Exécution et Vérifications

### 7.1 🚀 Lancement Manuel

1. Ouvrir le job dans Jenkins
2. Cliquer **Build Now**

### 7.2 ✅ Checklist de Validation

<div align="center">

| Vérification | Commande/Action | Résultat Attendu |
|:------------:|:----------------|:-----------------|
| 📋 **Console Jenkins** | Console Output | Tous les stages ✅ |
| 📊 **SonarQube** | `http://localhost:9999` | Analyses récentes visibles |
| 🐳 **Docker** | `docker ps` | Conteneurs running |
| 🔗 **Webhook** | Push sur GitHub | Build automatique |

</div>

### 7.3 🧪 Test du Webhook

```bash
# Modifier un fichier
echo "# Test webhook" >> README.md

# Commit et push
git add .
git commit -m "test: déclenchement webhook"
git push
```

**Résultat** : Jenkins démarre automatiquement un nouveau build !

---

## 🔧 Dépannage Rapide

<div align="center">

| 🔴 Problème | 🟢 Solution |
|:------------|:------------|
| Jenkins ne démarre pas | Port occupé → Changer le port |
| SonarQube inaccessible | Vérifier `docker ps` et port 9999 |
| Analyse SonarQube échoue | Vérifier le nom dans `withSonarQubeEnv()` |
| Webhook "failed" | URL ngrok changée → Mettre à jour |
| Docker Compose échoue | Vérifier les droits Docker |

</div>

---

## ✅ Checklist Finale

<div align="center">

```
╔═══════════════════════════════════════════════════════════════════╗
║                    ✅ CHECKLIST DE VALIDATION                      ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                    ║
║   ☐ Jenkins installé et accessible                                ║
║   ☐ JDK 17 configuré dans Jenkins                                 ║
║   ☐ Maven configuré avec le nom 'maven'                           ║
║   ☐ SonarQube déployé via Docker Compose                          ║
║   ☐ Projets 'car' et 'client' créés dans SonarQube               ║
║   ☐ Tokens générés et configurés dans Jenkins                     ║
║   ☐ ngrok tunnel actif                                            ║
║   ☐ Webhook GitHub configuré et fonctionnel                       ║
║   ☐ Job Pipeline créé avec le script complet                      ║
║   ☐ Build manuel réussi                                           ║
║   ☐ Déclenchement automatique via push testé                      ║
║                                                                    ║
╚═══════════════════════════════════════════════════════════════════╝
```

</div>

---

## 📚 Ressources

<div align="center">

| Ressource | Lien |
|:---------:|:----:|
| 📖 Documentation Jenkins | [jenkins.io/doc](https://www.jenkins.io/doc/) |
| 📖 Documentation SonarQube | [docs.sonarqube.org](https://docs.sonarqube.org/) |
| 📖 Documentation Docker | [docs.docker.com](https://docs.docker.com/) |
| 📖 Documentation ngrok | [ngrok.com/docs](https://ngrok.com/docs) |

</div>

---

<div align="center">

## 🎓 Conclusion

Ce TP nous a permis de maîtriser la mise en place d'un **pipeline CI/CD complet** intégrant :

| Composant | Rôle |
|:---------:|:-----|
| 🔵 **Jenkins** | Orchestration du pipeline |
| 📊 **SonarQube** | Analyse de qualité du code |
| 🐳 **Docker** | Conteneurisation des microservices |
| 🌐 **ngrok** | Exposition du webhook |
| 📡 **GitHub** | Déclenchement automatique |

<br/>

---

<br/>

**✨ Réalisé avec ❤️ par Saad Karzouz ✨**

*Master IASD - Année académique 2025/2026*

<br/>

<img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Status"/>
<img src="https://img.shields.io/badge/Grade-A+-brightgreen?style=for-the-badge" alt="Grade"/>

</div>
