1. Login with Github  
`POST /auth/github?token={token}`  
_this will create or return an existing ChatHub user_  


2. Get organisation info *  
`GET /v1/orgs/{login}`  
_get info about an organisation, including the rooms_  

3. Get room info *  
`GET /v1/rooms/{uid}`  

4. Get user rooms *  
`GET /v1/rooms`  

5. Join a room *  
`POST /v1/rooms/{uid}/join`  

6. Leave a room * 
`POST /v1/rooms/{uid}/leave`  

7. Load latest messages from a room * 
`GET /v1/rooms/{uid}/messages?page={n}`  
_the message results are paginated_  

* These methods require a token for authentication. This token is the `backendAccessToken` returned by the endpoint #1