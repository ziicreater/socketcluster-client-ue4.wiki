## API - SocketCluster (Client)

This is the root standalone object for the SocketCluster client plugin - You can use it to create socket connections which you can use to interact with the server in real-time.

## Properties :

* version  
_The SC client version number._  

* clients  
_An TMap which holds all current SC clients/sockets.  _

## Methods:

* create

![screenshot](https://i.ibb.co/dWH8Y5Q/socketcluster-ue4.gif)

Here are some properties that you set on the create function :

| Name          | Type          |               |
| ------------- | ------------- | ------------- |
| Hostname      | FString       | Defaults to localhost.|
| Secure        | Boolean       | Defaults to false.|
| Port          | Integer       | Defaults to 80 if secure is false other wise defaults to 443. |
| Query         | SCJson Object | A map of key-value pairs which will be used as query parameters for the initial HTTP handshake which will initiate the WebSocket connection.|
| AckTimeout    | Float (milliseconds) | This is the timeout for getting a response to a SCSocket emit event (when a callback is provided).|
| AutoConnect | Boolean | Whether or not to automatically connect the socket as soon as it is created. Default is true.|
| AutoReconnect | Boolean | Whether or not to automatically reconnect the socket when it loses the connection.|
| ReconnectInitialDelay | Float (milliseconds) | Defaults to 10.0f |
| ReconnectRandomness| Float (milliseconds) | Defaults to 10.0f |
| ReconnectMultiplier| Float (milliseconds) | Defaults to 1.5 |
| ReconnectMaxDelay| Float (milliseconds) | Defaults to 60.0f |
| Multiplex| Boolean | Defaults to true; multiplexing allows you to reuse a socket instead of creating a second socket to the same address. |

* destroy  
_Completely destroys a socket. You just need to pass the SCClientSocket object which you want to destroy. This is the same as calling SCClientSocket->Destroy()._