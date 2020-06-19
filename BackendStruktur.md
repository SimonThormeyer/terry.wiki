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
**please scroll horizontal**
 
| Methode | Beschreibung | Route | Body | Respond 200 | Respond 400| Respond Body |
| :-: | --- | --- | :-: | :-: | :-: | :-: |
| **GET** | mini-Test | /projects/test | / | JSON | / | / |
| **GET** | mini-Test | /projects/testfilldb | / | JSON | / |  / |
| **GET** | mini-Test | /projects/testdb| / | JSON | / |  / |
| **GET** | Alle Projekte von allen Usern | /projects/all | / | JSON (can be empty list) | / | ```json  ```|
| **GET** | Suchen nach Usern mit **User ID** |user/<user_ID>/allprojects| / | JSON (can be empty list) | / |  / |
| **GET** | Suchen nach Projekten mit **User ID** |user/<user_ID>/allprojects| / | JSON (can be empty list) | / |  / |
| **GET** | Suchen nach Projekten mit **Projekt Name** | /projects/project/<project_name> | / | JSON (can be empty list) | / |  / |
| **GET** | Suchen nach Projekten mit **User ID** und **Projekt Name** | /projects/user/<user_ID>/project/<project_name> | / | JSON (can be empty list) | / |  / |
| **POST** | Einfügen in die DB mit **User ID** und **Projekt Name** | /projects/user/<user_ID>/project/<project_name> | project | JSON with ObjectID | JSON (Status with Error Message) |  / |
| **DELETE** <br/> (nur für Admins!) | Löschen von bestimmtem **Projekt** mit bestimmter **User ID** | /projects/remove/user/<user_ID>/project/<project_name> | / | / | / | / |

<br/> 





<table>
<tr>

<th>
Methode
</th>

<th>
Beschreibung
</th>
<th>
Route
</th>
<th>
Body
</th>
<th>
Respond 200
</th>
<th>
Respond 400
</th>
<th>
Respond Body
</th>

</tr>

<tr>

<td>
<pre>
<br/><br/><br/>200<br/><br/><br/><br/><br/>400<br/>
</pre>
</td>

<td>
<pre>
json
  {
    "id": 10,
    "username": "alanpartridge",
    "email": "alan@alan.com",
    "password_hash": "$2a$10$uhUIUmVWVnrBWx9rrDWhS.CPCWCZsyqqa8./whhfzBZydX7yvahHS",
    "password_salt": "$2a$10$uhUIUmVWVnrBWx9rrDWhS.",
    "created_at": "2015-02-14T20:45:26.433Z",
    "updated_at": "2015-02-14T20:45:26.540Z"
}
</pre>
</td>

</tr>
</table>