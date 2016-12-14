# RemoteYamlServer
This is a little wiki to understand how this works

## How it works?
### Step by step 
1. Client connect to the server
2. Server request pass to the client
3. Client enter pass
4. Server validate (or not) pass and "tell" the "decision" to the client
5. Client interprets the server decision, if pass was correct, can continuate
6. Server is waiting for client requests

### How server interprets the client requests?
As i said before, if the login was successful, server will be waiting for client requests, so, how requests work?
Firstly, step by step:

1. Client send a prerequest to the server, to confirm it is online basicly
2. Server send a confirmation to the client
3. Client send JSON request
4. Server interprets the request
5. Server send data requested to the client (in JSON)

Yeah, it uses json.

## Protocol codes
To understand a bit more how work this, you need to know all codes used in prerequests, login requests, etc... So here you have them.

| Code | Description |
| :-: | :-: |
| 10 | Server requests login to the client |
| 20 | Client do a prerequest to the server |
| 30 | Login suscesfully |
| 31 | Server get the prerequest and is ready |
| 40 | login failed: incorrect pass |
| 41 | login failed: already connected |



