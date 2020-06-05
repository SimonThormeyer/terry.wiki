# Verwendete Tools:

| Funktion | Tools & Frameworks | Anmerkungen |
| --- | --- | :-: |
| Datenbank | MongoDB | [Python & MongoDB](https://www.w3schools.com/python/python_mongodb_getstarted.asp) |
| Container | Docker | / |
| JS-Server | Node.js | / |
| Backend-Server | Flask | / |
| Tests | Unit-Tests mit Github Actions | / |
| Speicherung | Tonejs/Midi | [to JSON](http://tonejs.github.io/Midi/) | 

<br/>

## MongoDB
| Field | Type | Limit |
| --- | --- | :-: |
| user_ID | String | 5 |
| project_name | String | 255 |
| project | JSON | / |

**User can not have projects with duplicate _project_name_!**

<br/>


## Routing
| Methode | Beschreibung | Route | Body |
| :-: | --- | --- | :-: |
| **GET** | mini-Test | /projects/test | / |
| **GET** | Alle Projekte von allen Usern | /projects/all | / |
| **GET** | Suchen nach Projekten mit **User ID** | /projects/user/<user_ID> | / |
| **GET** | Suchen nach Projekten mit **Projekt Name** | /projects/project/<project_name> | / |
| **GET** | Suchen nach Projekten mit **User ID** und **Projekt Name** | /projects/user/<user_ID>/project/<project_name> | / |
| **POST** | Einfügen in die DB mit **User ID** und **Projekt Name** | /projects/user/<user_ID>/project/<project_name> | project |
| **DELETE** <br/> (nur für Admins!) | Löschen von bestimmtem **Projekt** mit bestimmter **User ID** | /projects/remove/user/<user_ID>/project/<project_name> | / |

<br/> 

**Achtung!** Routen werden evtl. noch angepasst! 
