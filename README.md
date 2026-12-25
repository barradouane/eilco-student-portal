# Portail étudiant EILCO

**React · Navigation mobile · Services universitaires**

Le portail réunit sur une même page les informations de l’école et les accès utilisés au quotidien. Un étudiant peut consulter les événements à venir, ouvrir son emploi du temps et retrouver ses supports de cours.

## Une page pour préparer sa journée

```mermaid
flowchart TD
    A["Accueil EILCO"] --> B["Vie du campus"]
    A --> C["Services universitaires"]
    B --> D["Actualités et événements"]
    B --> E["Agenda et dates importantes"]
    C --> F["Moodle et Nextcloud"]
    C --> G["Emploi du temps et absences"]
```

## Parcours étudiant

| Besoin | Composant |
| --- | --- |
| Consulter les annonces de l’école | [Actualités](src/components/Actualites.js) |
| Préparer sa semaine | [Agenda](src/components/Agenda.js) et [dates importantes](src/components/DatesImportantes.js) |
| Accéder à Moodle, Nextcloud ou au service des absences | [Barre de navigation](src/components/NavBar.js) |

## Architecture et accès

[App.js](src/App.js) charge la [page d’accueil](src/components/HomePage.js). Les liens du menu ouvrent les services universitaires dans le navigateur. Chaque service prend en charge sa propre connexion. Le portail React ne collecte ni mot de passe étudiant ni jeton de session universitaire.

## Démarrage local

```bash
git clone https://github.com/barradouane/eilco-student-portal.git
cd eilco-student-portal
npm ci
npm start
```

## Évolution envisagée

Un espace d’administration permettrait aux équipes pédagogiques de gérer les contacts, les étudiants et les publications depuis le portail.
