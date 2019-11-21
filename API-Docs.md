## NOTE RESOURCE API

Offline scenario serverless offline api running on
http://localhost:3000

#### CREATE NOTE
url : http://localhost:3000/notes  
method: POST  
headers: Content-Type : application/json  
body:
```json
{
 "content" : "sample content",
 "attachment" : null
}
```

response(200):
```json
{
    "status": 200,
    "message": "Successfully created a new note",
    "data": {
        "userId": "offlineContext_cognitoIdentityId",
        "noteId": "<nodeId>",
        "content": "sample content",
        "attachment": null,
        "createdAt": "<timestamp>"
    }
}
```

response(400):  
```json
{
    "status": 400,
    "message": "Invalid parameters"
}
```
-------------------------------

#### READ NOTE
url : http://localhost:3000/notes/{noteId}  
method: GET  

response(200):
```json
{
    "status": 200,
    "message": "Successfully fetch a note",
    "data": {
        "createdAt": "<timestamp>",
        "noteId": "<noteId>",
        "attachment": null,
        "userId": "offlineContext_cognitoIdentityId",
        "content": "sample content"
    }
}
```
------------------------------

#### UPDATE NOTE
url : http://localhost:3000/notes/{noteId}  
method: PUT  
headers: Content-Type : application/json  
body:
```json
{
 "content" : "sample content updated",
 "attachment" : null
}
```

response(200):
```json
{
    "status": 200,
    "message": "Successfully update the note",
    "data": {
        "createdAt": "<timestamp>",
        "noteId": "<noteId>",
        "attachment": null,
        "userId": "offlineContext_cognitoIdentityId",
        "content": "sample content update"
    }
}
```

response(400):  
```json
{
    "status": 400,
    "message": "Invalid parameters"
}
```
-------------------------------

#### DELETE NOTE
url : http://localhost:3000/notes/{noteId}   
method: DELETE  

response(200):
```json
{
    "status": 200,
    "message": "Successfully deleted a note"
}
```

-------------------------------

