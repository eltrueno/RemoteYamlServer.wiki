# RemoteYaml
This is a little wiki to understand how this works

## How it works?
**NOTE:** Cause it uses SSL sockets, all data are encrypted.
### Step by step 
1. The client connects to the server
2. The Server request the password to the client
3. The Client enter the password
4. The server validate (or not) the password and "say" the "decision" to the client
5. The client interprets the server decision, if the password was correct, can continuate
6. Server is now waiting for client requests

### How server interprets the client requests?
As i said before, if the login was successful, server will be waiting for the client requests, so, how requests work?
Firstly, step by step:

1. Client send a pre-request to the server, to confirm it is online basicly
2. Server send a confirmation to the client
3. The client send a JSON request
4. Server interprets the request
5. Server send if the request can be processed (or not)
5. Server send data requested to the client (in JSON)

Yeah, it uses json.

## Request Structure
Values:
* type: the type of the object requested
* file: file path key
* path: yml object path

Example:
```json
{
 "type": "STRING",
 "file": "\\file.yml",
 "path": "path.str"
}
```
## Protocol codes
To understand a bit more how work this, you need to know all codes used in pre-requests, login requests, etc... So here you have them.

| Code | Description |
| :-: | :-: |
| 10 | The server requests login to the client |
| 20 | The Client do a pre-request to the server |
| 30 | Successful login |
| 31 | The Server got the pre-request and is ready |
| 40 | login failed: incorrect password |
| 41 | login failed: already connected |
| 51 | Server request processation exception |



