# L'Auberge et le Consulat

*[English version](https://github.com/samy623/Inn-Consulate-Showcase)*

Projet de session du cours GLO-4002, Qualité et métriques du logiciel (Université Laval, automne 2026), réalisé en équipe de 9.

> Le code source appartient au cours et reste privé. Ce dépôt présente l'architecture, les pratiques de l'équipe et ma contribution.

## Le système

Deux serveurs Java qui modélisent une auberge entre les dimensions :

- **L'Auberge** gère le garde-manger, les chambres et les séjours, les repas du soir, le personnel et le quart de nuit. À la fin de chaque nuit, elle scelle son journal et le transmet au Consulat.
- **Le Consulat** reçoit les journaux de nuit, tient les audiences et fait embarquer les voyageurs vers leur dimension, voie par voie.

Les deux services ne communiquent que par `POST /night-logs`. Un frontend React consomme les deux API.

```mermaid
flowchart LR
  W[Frontend React] --> I
  W --> C
  subgraph I[Auberge, port 9091]
    IR[REST Jersey] --> IA[Application] --> ID[Domaine]
    IA --> II[Infrastructure : mémoire ou SQLite]
  end
  subgraph C[Consulat, port 9092]
    CR[REST Jersey] --> CA[Application] --> CD[Domaine]
    CA --> CI[Infrastructure : mémoire ou SQLite]
  end
  II -- POST /night-logs --> CR
```

## Architecture hexagonale

Chaque module suit les mêmes couches :

- `domain` : agrégats, objets valeur et règles d'affaires, sans dépendance technique.
- `application` : services qui chargent, délèguent au domaine et sauvegardent.
- `infrastructure` : dépôts en mémoire ou SQLite, et transmission du journal.
- `interfaces/rest` : ressources Jersey, DTO, assembleurs et gestion des exceptions.

La persistance se choisit au démarrage (`-Dpersistence=memory` ou `sqlite`), et les trois services démarrent ensemble avec Docker Compose.

## Pratiques de l'équipe

- Développement piloté par les tests avec JUnit et Mockito ; un test vérifie un seul comportement.
- Formatage (Spotless, google-java-format) et Checkstyle vérifiés à chaque build : le build échoue au moindre écart.
- Travail par merge requests, chacune relue par au moins un coéquipier.
- Code écrit en français dans le langage du domaine.

## Ma contribution

- Création du service **Consulat** : paramètres, services de domaine, premières stories.
- **Réservation de chambre privative** de bout en bout : règles du domaine (une chambre entièrement libre, tarif quadruplé), persistance SQLite, champ `privateRoom` de `POST /stays` et case à cocher dans le formulaire React.
- **Correctifs du Consulat** après la revue du correcteur : objets valeur `Montant` et `Audience` au lieu de types primitifs, inversion des dépendances pour l'orchestrateur, réponses 400 au lieu de 500 pour les entrées invalides.
- **Refactoring de la persistance** : les agrégats se reconstruisent par leur constructeur et se décrivent eux-mêmes au dépôt, sans état réservé à la persistance.

## Technologies

Java 25, Maven, Jersey (JAX-RS), SQLite, JUnit, Mockito, JaCoCo, Checkstyle, Spotless, React, Docker Compose, GitLab.

---

**English summary.** Course project for GLO-4002 (Software quality and metrics, Université Laval, fall 2026), team of 9. Two Java REST services in hexagonal architecture that exchange a nightly log, with in-memory or SQLite persistence, a React front end and Docker Compose. I built the Consulate service, delivered private-room booking end to end and led the persistence refactoring. Test-driven with JUnit and Mockito. Source code stays private.

Samy Mouchrek · [Portfolio](https://samy623.github.io) · [LinkedIn](https://www.linkedin.com/in/samymouchrek/)
