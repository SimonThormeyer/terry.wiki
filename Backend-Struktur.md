# Verwendete Tools:

| Funktion | Tools & Frameworks |
| --- | --- | 
| Container | Docker | 
| Docker-OS | python:3.7 | 
| Backend-Server | Flask | 
| Datenbank | MongoDB |
| Schema | (Flask-) Marshmallow | 
| allow cross domain requests | CORS |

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






<table>
<tr> 
<th> Methode </th> <th>Beschreibung</th> <th>Route</th> <th>Respond Body</th> <th>Respond 200</th> <th>Respond 400</th> <th>Request Body</th>
</tr>

<!-- 1.Row mini-Test -->
<tr>
<!-- Methode-->
<td>GET</td>
<!-- Beschreibung-->
<td>mini-Test </td>
<!-- Route-->
<td>/projects/test</td>
<!--Respond Body-->
<td>

```yaml
  {'Res': 'Test was successful!'}
```

</td>
<!--Respond 200-->
<td>JSON</td>
<!--Respond 400-->
<td>  </td>
<!--Request Body-->
<td>  </td>
</tr>

<!-- 2.Row mini-Test -->
<tr>
<!-- Methode-->
<td>GET</td>
<!-- Beschreibung-->
<td>mini-Test </td>
<!-- Route-->
<td>/projects/testfilldb</td>
<!--Respond Body-->
<td>

```yaml
  {'Res': 'DBTest was successful!'}
```

</td>
<!--Respond 200-->
<td>JSON</td>
<!--Respond 400-->
<td></td>
<!--Request Body-->
<td></td>
</tr>

<!-- 3.Row mini-Test -->
<tr>
<!-- Methode-->
<td>GET</td>
<!-- Beschreibung-->
<td>mini-Test </td>
<!-- Route-->
<td>/projects/testdb</td>
<!--Respond Body-->
<td>

```yaml
  {
  "_id": "2020-06-19T13:26:10.041093+02:00", 
  "_links": {
    "owner": "/projects/user/tuse2", 
    "self": "/projects/user/tuse2/project/testproject2"
  }, 
  "project_data": {
    ...
  }, 
  "project_name": "testproject2", 
  "timestamp": "19.06.2020, 13:26:10", 
  "user_ID": "tuse2"
}
```

</td>
<!--Respond 200-->
<td>JSON</td>
<!--Respond 400-->
<td></td>
<!--Request Body-->
<td></td>
</tr>


<!-- 3.Row Get_all_Projects -->
<tr>
<!-- Methode-->
<td>GET</td>
<!-- Beschreibung-->
<td>mini-Test </td>
<!-- Route-->
<td>/projects/all 
OPTIONAL 
/projects/all?offset=10
&limit=10</pre>
&contains="string"</pre>
</td>
<!--Respond Body-->
<td>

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
  "items_count": "4",
  "offset": "10",
  "limit": "10",
  "contains" : "String to filter the results",
  "first": "hyperlink to the first elements",
  "next": "hyperlink to the next 10 - will be reference to itself when amount is lower then the limit",
  "previous": "hyperlink to the previous 10 - will be reference to itself when amount is lower then the limit or its the first site"

}

```

</td>
<!--Respond 200-->
<td>JSON (can be empty list)</td>
<!--Respond 400-->
<td></td>
<!--Request Body-->
<td></td>
</tr>

<!-- 5.Row Get_all_Projects_from_one_user -->
<tr>
<!-- Methode-->
<td>GET</td>
<!-- Beschreibung-->
<td>Suchen nach Usern mit User ID </td>
<!-- Route-->
<td>/projects/user/<user_ID>/allprojects 
OPTIONAL 
/projects/all?offset=10
&limit=10
</td>
<!--Respond Body-->
<td>

```yaml
  {
  "_links": {
    "projects": "/projects/user/testuser4/allprojects", 
    "self": "/projects/user/testuser4"
  }, 
  "amount_of_projects": 2, 
  "items": [
    {
      "_links": {
        "owner": "/projects/user/testuser4", 
        "self": "/projects/user/testuser4/project/testproject2"
      }, 
      "project_data": {
        ...
      }, 
      "project_name": "testproject2", 
      "timestamp": "19.06.2020, 04:31:19", 
      "user_ID": "testuser4"
    }, 
    {
      "_links": {
        "owner": "/projects/user/testuser4", 
        "self": "/projects/user/testuser4/project/testproject1"
      }, 
      "project_data": {
        ...
      }, 
      "project_name": "testproject1", 
      "timestamp": "19.06.2020, 04:31:19", 
      "user_ID": "testuser4"
    }
  ], 
  "user_ID": "testuser4"
}

```

</td>
<!--Respond 200-->
<td>JSON (can be empty list)</td>
<!--Respond 400-->
<td></td>
<!--Request Body-->
<td></td>
</tr>


</table>