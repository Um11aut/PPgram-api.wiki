# API Usage
In this article you'll know how to login, authenticate, or register on PPgram, send messages and many more!

## Message type
For the simplicity and support of multiple programming languages, all of the message have a json type and encoded in `UTF-8`.

By default, when transferring the data through the TCP server, there are no prebuilt headers to get the needed data, how much is the size of the message. Because of that, I decided to make my own header!

This is the message type:
```
size=[]\n
{
   ...
}
```
Where `size=[]` is the size of the initial json message. 

Here is an message simple example in python:
```py
res = 'size=' + len(message) + '\\n' + message
```