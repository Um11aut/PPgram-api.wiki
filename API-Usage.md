# API Usage
In this article you'll know how to login, authenticate, or register on PPgram, send messages and many more!

## Message type
### Sending
For the sake of simplicity and support of multiple programming languages, all of the message are in json and are encoded in `UTF-8`.

By default, when transferring the data through the TCP server, there are no prebuilt headers, so there is no way to get the size of the message, consequently, if we have no size of the message, the server cannot know where exactly the message ends. 

I don't want to get deep into the details, but I decided to make my own protocol!

This is the message type:
```
size=[]\n
{
   ...
}
```
Where `size=[]` is the size of the initial json message. 

Here is a simple message example in python:
```py
res = 'size=' + len(message) + '\\n' + message
```
### Receiving
For receiving the message, you just need to listen for the `PPgram` incoming data!

The type of the message response is:
```json
{
    "ok": true
    ...
}
```
It's guaranteed that the response message contains the identifier, if the request was completed or not. 

## Authentication
If you want to be able to use `PPgram`, you need to be authenticated to our server.

The whole authentication system is based on `session_id`, which is the id of the session that is bound to the user account.

When you are connected to the server, the first message that the server awaits from you is the authentication message, which is the message that validates your ownership of the account(if not present, then create it).

**After the authentication process you are able to access `PPgram` with all of it's functionality!**

### Register
If you want to be registered in the `PPgram`, this is the message that is needed to be sent:
```json
{
    "method": "register",
    "name": "Pepuk Gay",
    "username": "@pepukgay",
    "password_hash": "ay8UWAvHs5Wi7WLG24pKgg=="
}
```
The password is encrypted in `AES256` in `GCM` Mode. The secret is transferred with `TLS` over a network.

The result message:
```json
{
    "ok": true,
    "session_id": "Zgc9XKYOgBIk4+p1WRlJNg=="
}
```
The `session_id` is encoded with the same secret as the password. 

### Login
Similar to Register:
```json
{
    "method": "login",
    "username": "@pepukgay",
    "password_hash": "ay8UWAvHs5Wi7WLG24pKgg=="
}
```
The password is encrypted in `AES256` in `GCM` Mode. The secret is transferred with `TLS` over a network.

The result message:
```json
{
    "ok": true,
    "session_id": "Zgc9XKYOgBIk4+p1WRlJNg=="
}
```
The `session_id` is encoded with the same secret as the password. 

### Authentication
If the `session_id` was already given, you are able to authenticate with that.
```json
{
    "method": "login",
    "user_id": "38213-fdsfs-bg-qww",
    "session_id": "Zgc9XKYOgBIk4+p1WRlJNg=="
}
```
The `session_id` is encoded with the same secret as the password. 

The response message is:
```json
{
    "ok": "true"
}
```