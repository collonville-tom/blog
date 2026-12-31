# blog

Dépôt regroupant les codes sources, notebooks Jupyter, diagrammes, démonstrations techniques, présentations et articles publiés ou associés au blog :

* https://collonvillethomas.wordpress.com/

Notamment les articles disponibles dans l'onglet IA :

* https://collonvillethomas.wordpress.com/category/ia/

---

## Accès en ligne (GitHub Pages)

Les présentations (slides Reveal.js — `docs/slides/`) :

* https://collonville-tom.github.io/blog/slides/tc-asciidoctor-article/ascii-article.html
* https://collonville-tom.github.io/blog/slides/tc-asciidoctor-article-0.2.0/ascii-article.html
* https://collonville-tom.github.io/blog/slides/tc-que-faire-avec-un-neurone/quefaireavecunneurone.html
* https://collonville-tom.github.io/blog/slides/tc-que-faire-avec-un-neurone-0.2.0/quefaireavecunneurone.html
* https://collonville-tom.github.io/blog/slides/tc-raid-article-0.1.0/raid.html
* https://collonville-tom.github.io/blog/slides/tc-samhain-article-0.1.0/samhain.html
* https://collonville-tom.github.io/blog/slides/tc-clean-code-0.1.0/clean-code.html
* https://collonville-tom.github.io/blog/slides/M27-0.1.0/M27.html

Versions articles (sous-sites HTML — `docs/sites/`) :

* https://collonville-tom.github.io/blog/sites/asciidoc-article/ascii-article.html
* https://collonville-tom.github.io/blog/sites/tc-asciidoctor-article-0.2.0/ascii-article.html
* https://collonville-tom.github.io/blog/sites/tc-que-faire-avec-un-neurone-0.2.0/quefaireavecunneurone.html
* https://collonville-tom.github.io/blog/sites/tc-raid-article-0.1.0/raid.html
* https://collonville-tom.github.io/blog/sites/tc-samhain-article-0.1.0/samhain.html
* https://collonville-tom.github.io/blog/sites/tc-docker-swarm-article-0.1.0/docker-swarm.html
* https://collonville-tom.github.io/blog/sites/tc-networking-adressage-article-0.1.0/networking-adressage.html
* https://collonville-tom.github.io/blog/sites/tc-Network-VM-IaC-article-0.1.0/Network-VM-IaC.html
* https://collonville-tom.github.io/blog/sites/M27-0.1.0/M27.html

Micro-applications interactives (`docs/sites/`) :

* https://collonville-tom.github.io/blog/sites/offres-llm/interactive_visual.html

---

## Cartographie du dépôt

Le dépôt est organisé en dossiers autonomes par article, sujet technique ou expérimentation.

### 1. Articles, présentations Asciidoctor et publication (`docs/`)

Sources Asciidoctor construites via Maven (`org.tc.parent:tc-asciidoctor-html-parent` et `asciidoctor-maven-plugin`) et artefacts HTML publiés sur GitHub Pages.

| Dossier | Description | Technologies / Format |
| :--- | :--- | :--- |
| [Asciidoctor](./Asciidoctor) | Article et présentation d'introduction à Asciidoc(tor) (`v0.2.0`) | Asciidoctor, Maven |
| [cleancode](./cleancode) | Présentation sur le Clean Code avec feuille de style dédiée (`v0.1.0`) | Asciidoctor, Reveal.js, CSS, Maven |
| [docker-swarm](./docker-swarm) | Article sur l'orchestration avec Docker Swarm (`v0.1.0`) | Asciidoctor, Maven |
| [M27](./M27) | Conception et présentation d'architecture bancaire M27 (`v0.1.0`), diagrammes PlantUML, 3 thèmes (`architect-light`, `blueprint-dark`, `zen`) et Reveal.js via CDN | Asciidoctor (Slides, Site HTML, PDF), PlantUML, Maven |
| [network-vm-iac](./network-vm-iac) | Article sur le réseau, les VM et l'IaC avec Vagrant (`v0.1.0`) | Asciidoctor, Maven |
| [networking-adressage](./networking-adressage) | Article sur l'adressage réseau (`v0.1.0`) | Asciidoctor, Maven |
| [OSGI](./OSGI) | Ébauche d'article / présentation du framework OSGi (`0.1.0-SNAPSHOT`) | Asciidoctor, Maven |
| [QueFaireAvecUnNeurone](./QueFaireAvecUnNeurone) | Article et présentation *« Que faire avec un neurone ? »* (`v0.2.0`) | Asciidoctor, Reveal.js, Maven |
| [raid](./raid) | Article et présentation sur le montage RAID (`v0.1.0`) | Asciidoctor, Reveal.js, Maven |
| [samhain](./samhain) | Article et présentation sur Samhain (HIDS / intégrité système) (`v0.1.0`) | Asciidoctor, Reveal.js, Maven |
| [systemsAndModels](./systemsAndModels) | Présentation et article en cours *« Qu'est-ce qu'un modèle ? »* (systémique, abstraction, métamodèle, ontologie, mégamodèle) avec 3 thèmes (`architect-light`, `blueprint-dark`, `zen`) | Asciidoctor (Slides, Site HTML, PDF), Maven |
| [docs](./docs) | Artefacts statiques générés et micro-applications servis par GitHub Pages (`docs/slides/` et `docs/sites/`) | HTML, Reveal.js, CSS, JavaScript |

### 2. Intelligence Artificielle, Machine Learning & Mathématiques

Notebooks Jupyter, expérimentations et outils interactifs illustrant les fondamentaux mathématiques, le neuromimétisme, les algorithmes de Machine Learning et l'écosystème LLM.

| Dossier | Description | Technologies / Format |
| :--- | :--- | :--- |
| [Math-La-nature-des-donnees](./Math-La-nature-des-donnees) | Analyse statistique (histogrammes, boxplots, skewness/kurtosis, probabilités) et intégration/discrétisation | Jupyter, Python, Pandas, NumPy, Matplotlib |
| [simpson](./simpson) | Simulation et visualisation du paradoxe de Simpson | Jupyter, NumPy, Matplotlib |
| [IA-Neuromimetique-le-neurone](./IA-Neuromimetique-le-neurone) | Étude des fonctions d'activation d'un neurone artificiel | Jupyter, Python |
| [IA-Neuromimetique-la-regression-lineaire](./IA-Neuromimetique-la-regression-lineaire) | Implémentation Java d'un neurone pour la régression linéaire, exports CSV (MAE, dérivées) et analyse notebook | Java, Jupyter, CSV |
| [IA-Neuromimetique-la-classification-lineaire](./IA-Neuromimetique-la-classification-lineaire) | Classification linéaire par approche neuromimétique | Jupyter, Python |
| [IA-Neuromimetique-classification-sigmoide](./IA-Neuromimetique-classification-sigmoide) | Classification binaire avec fonction sigmoïde | Jupyter, Python |
| [IA-Equation-normale](./IA-Equation-normale) | Régression linéaire par résolution de l'équation normale | Jupyter, Python |
| [IA-RegLinSkleanAndCrossVal](./IA-RegLinSkleanAndCrossVal) | Régression linéaire et validation croisée avec Scikit-Learn | Jupyter, Scikit-Learn |
| [IA-Regression-non-lineaire-avec-Scikit-Learn](./IA-Regression-non-lineaire-avec-Scikit-Learn) | Régression non linéaire avec Scikit-Learn | Jupyter, Scikit-Learn |
| [IA-Classification SCV avec ScikitLearn](./IA-Classification%20SCV%20avec%20ScikitLearn) | Classification SVM / SVC sur le jeu de données Iris (`iris.data.txt`) | Jupyter, Scikit-Learn |
| [IA-Kernel-Trick](./IA-Kernel-Trick) | Démonstration de l'astuce du noyau (*Kernel Trick*) | Jupyter, Python, PivotTable.js |
| [Decision Tree](./Decision%20Tree) | Arbres de décision, calcul d'indice de Gini et surfaces de décision sur Iris | Jupyter, Scikit-Learn, Seaborn |
| [random-forest](./random-forest) | Loi des grands nombres, Bagging et Random Forest sur Iris | Jupyter, Scikit-Learn |
| [Mnist](./Mnist) | Classification multi-classes des chiffres manuscrits MNIST (`SGDClassifier`) | Jupyter, Scikit-Learn, SciPy |
| [docs/sites/offres-llm](./docs/sites/offres-llm) | Micro-application interactive de comparaison et de simulation d'offres LLM et harnais (`interactive_visual.html` — 12 forfaits, capacité hebdomadaire T1/T2/T3, coût mensuel TTC, marge de sécurité et limite 5 h) | HTML, CSS, JavaScript, Chart.js |

### 3. Java, Spring, Écosystème JVM & Design Patterns

Exemples de fonctionnalités Java par version, architectures Spring distribuées, gestion de schémas SGBD, outillage Maven et patterns en Groovy.

| Dossier | Description | Technologies / Format |
| :--- | :--- | :--- |
| [Java8-Streams](./Java8-Streams) | Manipulation de collections via l'API Streams Java 8 | Java 8 |
| [Java9](./Java9) | Système de modules (`module-info.java`) et Reactive Streams (`Publisher`, `Subscriber`, `Processor`, `Subscription`) | Java 9 |
| [java10](./java10) | Inférence de type (`var`) et collections/vues non modifiables avec tests JUnit 5 | Java 10, JUnit 5 |
| [Java16](./Java16) | Découverte et tests unitaires des `record` Java 16 | Java 16, Maven |
| [Java17](./Java17) | Classes scellées (`sealed` / `permits`) | Java 17, Maven |
| [faut-il-adopter-lombok](./faut-il-adopter-lombok) | Comparaison d'une entité Java standard face à son équivalent Lombok (`Livre` vs `LivreWithLombok`) | Java, Lombok, Maven |
| [spring-boot-rabbitmq](./spring-boot-rabbitmq) | Échange de messages client/serveur entre microservices Spring Boot via RabbitMQ | Spring Boot, RabbitMQ, Docker Compose, Maven |
| [spring-batch-clustering](./spring-batch-clustering) | Partitionnement et chunking distribués Spring Batch (architecture Manager / Workers + RabbitMQ) avec déploiement Docker Compose et Kubernetes (`k8s/`) | Spring Batch, Spring Boot, RabbitMQ, Docker, Kubernetes, Maven |
| [SGBD-Liquibase](./SGBD-Liquibase) | Migrations de schémas de bases de données avec changelogs Liquibase (profils H2 embarqué, H2 serveur, PostgreSQL) | Liquibase, Maven, H2, PostgreSQL |
| [tc-project-info-extractor-maven-plugin](./tc-project-info-extractor-maven-plugin) | Plugin Maven personnalisé (`ProjectExtractorMojo`) pour extraire des métadonnées projet en matrice de données, avec documentation APT (`srs`, `sdd`, `backlog`) | Java, Maven Plugin, APT |
| [Design Pattern Whiteboard](./Design%20Pattern%20Whiteboard) | Comparaison et implémentation des patrons Observer et Whiteboard | Groovy |
| [Ioc-Inversion-de-controle](./Ioc-Inversion-de-controle) | Illustration pédagogique de l'inversion de contrôle (IoC) | Groovy |

### 4. Python, Algorithmique & Multi-langages

Notebooks dédiés au langage Python, aux paradigmes de programmation et aux benchmarks algorithmiques comparés.

| Dossier | Description | Technologies / Format |
| :--- | :--- | :--- |
| [Python-Liste-Generateur](./Python-Liste-Generateur) | Structures de données, listes et générateurs en Python | Jupyter, Python |
| [Python-Les-classes](./Python-Les-classes) | Programmation orientée objet et classes en Python | Jupyter, Python |
| [Python-Decorateurs-et-Coroutines](./Python-Decorateurs-et-Coroutines) | Décorateurs et coroutines Python (`Decorateurs.ipynb`, `Coroutine.ipynb`) | Jupyter, Python |
| [FizzBuzz](./FizzBuzz) | Implémentation de FizzBuzz selon 4 paradigmes : structuré, fonctionnel, POO et réactif (RxPY) | Jupyter, Python, RxPY |
| [Algo-Tri](./Algo-Tri) | Implémentations et benchmarks d'algorithmes de tri en Python, Rust et Scala, avec analyse statistique notebook | Python, Rust (Cargo), Scala (sbt), Jupyter |

### 5. Data Engineering, Conteneurs, Réseau, Sécurité & Architecture

Labs Docker, pipelines de données temps réel et diagrammes d'architecture C4-PlantUML.

| Dossier | Description | Technologies / Format |
| :--- | :--- | :--- |
| [index-spark](./index-spark) | Stack data streaming complète : MongoDB (+ Mongo Express), Kafka (`fast-data-dev`, AKHQ, connecteurs Mongo Source/Sink) et Apache Spark (`spark-final.py`, notebooks PySpark) | Docker Compose, Apache Spark, Kafka, MongoDB, PySpark |
| [ReSTAndDocker](./ReSTAndDocker) | Deux microservices REST Python (`rest-people` et `rest-people-stat`) conteneurisés et orchestrés | Python, Docker, Docker Compose |
| [IpTables](./IpTables) | Environnement Docker de test de filtrage réseau `iptables` (`front`, `accept`, `reject`) | Docker, Docker Compose, `iptables` |
| [ldap](./ldap) | Annuaire OpenLDAP + interface phpLDAPadmin avec jeu de données LDIF et scripts d'injection/test | Docker Compose, OpenLDAP, LDIF, Shell |
| [datadog](./datadog) | Diagramme de contexte d'observabilité Datadog (infrastructures On-Premise et Cloud) | C4-PlantUML |
| [OAuth2-C4](./OAuth2-C4) | Série de 11 diagrammes détaillant OAuth2, UMA et CIBA (modes `ping`, `poll`, `push`) | C4-PlantUML, UML |

### 6. Modélisation & Métamodélisation (MDE)

Projets autour de l'ingénierie dirigée par les modèles (Eclipse Modeling Framework et prototype Python).

| Dossier | Description | Technologies / Format |
| :--- | :--- | :--- |
| [tc-emf-modeling](./tc-emf-modeling) | Suite complète de plugins Eclipse EMF/GMF pour un éditeur graphique d'automates finis (`FSM`, `FSM.edit`, `FSM.editor`, `FSM.diagram`, `FSM.tests`) | Java, Eclipse EMF / GMF, Ecore |
| [tc-meta-py](./tc-meta-py) | Prototype d'API REST Flask pour un framework de métamodélisation (niveau M2) avec Docker et collection Postman | Python, Flask, Docker Compose, Postman |

### 7. Électronique, IoT & Embarqué

Montages, schémas électroniques et sketches microcontrôleurs.

| Dossier | Description | Technologies / Format |
| :--- | :--- | :--- |
| [arduino](./arduino) | 9 projets Arduino : `blink` (avec schémas/PCB KiCad), afficheurs 7 segments (1 et 4 digits), écrans LCD et OLED, capteurs thermistance, DS18B20, KY-015 et BMP180 | Arduino (`.ino`), KiCad |
| [ESP](./ESP) | Programme de test pour module ESP8266 (`esp82-test.ino`) | Arduino / ESP8266 |

---

## Utilisation & génération locale

Chaque dossier étant indépendant, les prérequis dépendent du projet exploré :

* **Notebooks Jupyter (`IA-*`, `Python-*`, `Math-*`, `Decision Tree`, `random-forest`, `Mnist`, `FizzBuzz`, `simpson`)** : ouvrir avec `jupyter notebook` ou `jupyter lab` dans un environnement Python équipé de `numpy`, `pandas`, `matplotlib`, `scikit-learn` (et `rx` pour `FizzBuzz`).
* **Articles & présentations Asciidoctor (`Asciidoctor`, `cleancode`, `docker-swarm`, `M27`, `QueFaireAvecUnNeurone`, `raid`, `samhain`, `systemsAndModels`, etc.)** : construits avec Maven via le POM parent `org.tc.parent:tc-asciidoctor-html-parent` (par exemple `mvn clean process-resources` dans le dossier cible ; certains anciens modules précisent une compatibilité Java 8 dans leur `pom.xml`, et `M27` ainsi que `systemsAndModels` utilisent Reveal.js via CDN jsDelivr et supportent `-Dtc.theme=architect-light|blueprint-dark|zen`). Les sorties publiées sont copiées dans `docs/slides/` et `docs/sites/`.
* **Projets conteneurisés (`index-spark`, `spring-batch-clustering`, `spring-boot-rabbitmq`, `ReSTAndDocker`, `IpTables`, `ldap`, `tc-meta-py`)** : se placer dans le dossier correspondant et lancer `docker compose up` (ou consulter les scripts `.sh` et manifestes `k8s/` fournis).
* **Projets Java / Maven (`Java16`, `Java17`, `faut-il-adopter-lombok`, `SGBD-Liquibase`, `tc-project-info-extractor-maven-plugin`)** : compilation et tests via `mvn test` / `mvn package`.
* **Diagrammes (`OAuth2-C4`, `datadog`)** : fichiers `.puml` à rendre avec PlantUML (avec support des includes C4-PlantUML).
* **Micro-application HTML autonome (`docs/sites/offres-llm`)** : accessible en ligne via GitHub Pages ou localement en ouvrant `docs/sites/offres-llm/interactive_visual.html` dans un navigateur web (requiert un accès Internet pour charger Chart.js et `chartjs-plugin-datalabels` via CDN).
