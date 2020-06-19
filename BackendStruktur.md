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
| user_ID | String | 15 |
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
| **GET** | Alle Projekte von allen Usern | /projects/all | / | JSON (can be empty list) | / | <pre lang="json">{<br>  {"id": 10,"username": "alanpartridge","email": "alan@alan.com","password_hash": "$2a$10$uhUIUmVWVnrBWx9rrDWhS.CPCWCZsyqqa8./whhfzBZydX7yvahHS","password_salt": "$2a$10$uhUIUmVWVnrBWx9rrDWhS.","created_at": "2015-02-14T20:45:26.433Z","updated_at": "2015-02-14T20:45:26.540Z"}<br>}|
| **GET** | Suchen nach Usern mit **User ID** |user/<user_ID>/allprojects| / | JSON (can be empty list) | / |  / |
| **GET** | Suchen nach Projekten mit **User ID** |user/<user_ID>/allprojects| / | JSON (can be empty list) | / |  / |
| **GET** | Suchen nach Projekten mit **Projekt Name** | /projects/project/<project_name> | / | JSON (can be empty list) | / |  / |
| **GET** | Suchen nach Projekten mit **User ID** und **Projekt Name** | /projects/user/<user_ID>/project/<project_name> | / | JSON (can be empty list) | / |  / |
| **POST** | Einfügen in die DB mit **User ID** und **Projekt Name** | /projects/user/<user_ID>/project/<project_name> | project | JSON with ObjectID | JSON (Status with Error Message) |  / |
| **DELETE** <br/> (nur für Admins!) | Löschen von bestimmtem **Projekt** mit bestimmter **User ID** | /projects/remove/user/<user_ID>/project/<project_name> | / | / | / | / |

<br/> 





<table>
<tr> 
<th> Methode </th> <th>Beschreibung</th><th>Route</th><th>Body</th><th>Respond 200</th><th>Respond 400</th><th>Respond Body</th>
</tr>

<!-- 1.Row mini-Test -->
<tr>
<!-- Methode-->
<td><pre>**GET**</pre></td>
<!-- Beschreibung-->
<td><pre>mini-Test </pre></td>
<!-- Route-->
<td><pre>/projects/test</pre></td>
<!--Body-->
<td><pre>  </pre></td>
<!--Respond 200-->
<td><pre>JSON</pre></td>
<!--Respond 400-->
<td><pre>  </pre></td>
<!--Respond Body-->
<td><pre>

```yaml
  {'Res': 'Test was successful!'}
```

</pre></td>
</tr>

<!-- 2.Row mini-Test -->
<tr>
<!-- Methode-->
<td><pre>**GET**</pre></td>
<!-- Beschreibung-->
<td><pre>mini-Test </pre></td>
<!-- Route-->
<td><pre>/projects/test</pre></td>
<!--Body-->
<td><pre>  </pre></td>
<!--Respond 200-->
<td><pre>JSON</pre></td>
<!--Respond 400-->
<td><pre>  </pre></td>
<!--Respond Body-->
<td><pre>

```yaml
  {'Res': 'DBTest was successful!'}
```

</pre></td>
</tr>

<!-- 2.Row mini-Test -->
<tr>
<!-- Methode-->
<td><pre>**GET**</pre></td>
<!-- Beschreibung-->
<td><pre>mini-Test </pre></td>
<!-- Route-->
<td><pre>/projects/test</pre></td>
<!--Body-->
<td><pre>  </pre></td>
<!--Respond 200-->
<td><pre>JSON</pre></td>
<!--Respond 400-->
<td><pre>  </pre></td>
<!--Respond Body-->
<td><pre>

```yaml
  {
  "_id": "2020-06-19T13:26:10.041093+02:00", 
  "_links": {
    "owner": "/projects/user/tuse2", 
    "self": "/projects/user/tuse2/project/testproject2"
  }, 
  "project_data": {
    "events": [
      "time1", 
      "time2", 
      "time3"
    ], 
    "loop": "first", 
    "starttime": 30
  }, 
  "project_name": "testproject2", 
  "timestamp": "19.06.2020, 13:26:10", 
  "user_ID": "tuse2"
}
```

</pre></td>
</tr>

<!-- 3.Row mini-Test -->
<tr>
<!-- Methode-->
<td><pre>**GET**</pre></td>
<!-- Beschreibung-->
<td><pre>mini-Test </pre></td>
<!-- Route-->
<td><pre>/projects/test</pre></td>
<!--Body-->
<td><pre>  </pre></td>
<!--Respond 200-->
<td><pre>JSON</pre></td>
<!--Respond 400-->
<td><pre>  </pre></td>
<!--Respond Body-->
<td><pre>

```yaml
  {
  "items": [
    {
      "_id": "2020-06-19T04:31:19.068782+02:00", 
      "_links": {
        "owner": "/projects/user/testuser1", 
        "self": "/projects/user/testuser1/project/testproject1"
      }, 
      "project_data": {
        ...
      }, 
      "project_name": "testproject1", 
      "timestamp": "19.06.2020, 04:31:19", 
      "user_ID": "testuser1"
    }, 
    {
      "_id": "2020-06-19T04:31:19.129774+02:00", 
      "_links": {
        "owner": "/projects/user/testuser2", 
        "self": "/projects/user/testuser2/project/testproject1"
      }, 
      "project_data": {
        ...
      }, 
      "project_name": "testproject1", 
      "timestamp": "19.06.2020, 04:31:19", 
      "user_ID": "testuser2"
    }, 
    ...
  ]

}

```

</pre></td>
</tr>

<!-- 4.Row mini-Test -->
<tr>
<!-- Methode-->
<td><pre>**GET**</pre></td>
<!-- Beschreibung-->
<td><pre>mini-Test </pre></td>
<!-- Route-->
<td><pre>/projects/all</pre></td>
<!--Body-->
<td><pre>  </pre></td>
<!--Respond 200-->
<td><pre>JSON (can be empty list)</pre></td>
<!--Respond 400-->
<td><pre>  </pre></td>
<!--Respond Body-->
<td><pre>

```yaml
  {
  "items": [
    {
      "_id": "2020-06-19T04:31:19.068782+02:00", 
      "_links": {
        "owner": "/projects/user/testuser1", 
        "self": "/projects/user/testuser1/project/testproject1"
      }, 
      "project_data": {
        ...
      }, 
      "project_name": "testproject1", 
      "timestamp": "19.06.2020, 04:31:19", 
      "user_ID": "testuser1"
    }, 
    {
      "_id": "2020-06-19T04:31:19.129774+02:00", 
      "_links": {
        "owner": "/projects/user/testuser2", 
        "self": "/projects/user/testuser2/project/testproject1"
      }, 
      "project_data": {
        ...
      }, 
      "project_name": "testproject1", 
      "timestamp": "19.06.2020, 04:31:19", 
      "user_ID": "testuser2"
    }, 
    ...
  ],
  "amount_of_projects": "4",
  "offset": "10",
  "limit": "10",
  "contains" : "String to filter the "
  "first": "hyperlink to the first elements"
  "next": "hyperlink to the next 10 - will be reference to itself when amount is lower then the limit",
  "previous": "hyperlink to the previous 10 - will be reference to itself when amount is lower then the limit or its the first site"

}

```

</pre></td>
</tr>

</table>