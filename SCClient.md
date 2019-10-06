## API - SocketCluster (Client)

This is the root standalone object for the SocketCluster client plugin - You can use it to create socket connections which you can use to interact with the server in real-time.

## Properties :

* version  
  
_The SC client version number._  

Blueprints :  
![screenshot](https://i.ibb.co/yqqhY0M/socketcluster-version.png)

C++ :   

* clients 
   
_An TMap which holds all current SC clients/sockets._

![screenshot](https://i.ibb.co/92n41ZJ/socketcluster-clients.png)

## Methods:

* create  
  
Creates and returns a new socket connection to the specified host.

![screenshot](https://i.ibb.co/dWH8Y5Q/socketcluster-ue4.gif)

Here are some properties that you set on the create function :

| Name          | Type          |               |
| ------------- | ------------- | ------------- |
| Hostname      | FString       | Defaults to localhost.|
| Secure        | Boolean       | Defaults to false.|
| Port          | Integer       | Defaults to 80 if secure is false other wise defaults to 443. |
| Path          | FString       | The URL which SC uses to make the initial handshake for the WebSocket. Defaults to '/socketcluster/'. |
| ProtocolVersion | Enum | Protocol version for compatibility with ASyngular, Defaults to SocketCluster |
| Query         | SCJson Object | A map of key-value pairs which will be used as query parameters for the initial HTTP handshake which will initiate the WebSocket connection.|
| AckTimeout    | Float (milliseconds) | This is the timeout for getting a response to a SCSocket emit event (when a callback is provided).|
| ConnectTimeout | Float | The time it takes before the connect time out event gets called.  |
| PingTimeoutDisabled | Boolean | Disables the ping time out timer. |
| AutoConnect | Boolean | Whether or not to automatically connect the socket as soon as it is created. Default is true.|
| AutoReconnect | Boolean | Whether or not to automatically reconnect the socket when it loses the connection.|
| ReconnectInitialDelay | Float (milliseconds) | Defaults to 10.0f |
| ReconnectRandomness| Float (milliseconds) | Defaults to 10.0f |
| ReconnectMultiplier| Float (milliseconds) | Defaults to 1.5 |
| ReconnectMaxDelay| Float (milliseconds) | Defaults to 60.0f |
| Multiplex | Boolean | Defaults to true; multiplexing allows you to reuse a socket instead of creating a second socket to the same address. |
| PubSubBatchDuration | Float| Defaults to 0.0f (0 milliseconds); this property affects channel subscription batching; it determines the period in milliseconds for batching multiple subscription requests together. It only affects channels that have the batch option set to true. A value of 0.0f means that all subscribe or unsubscribe requests which were made within the same call stack will be batched together. |
| TimestampRequests | Boolean | Whether or not to add a timestamp to the WebSocket handshake request. |
| TimestampParam | FString | The query parameter name to use to hold the timestamp. |
| AuthEngine | USCAuthEngine | A custom engine to use for storing and loading JWT auth tokens on the client side. |
| AuthTokenName | FString |  The name of the JWT auth token (provided to the authEngine - By default this is the key name); defaults to 'socketCluster.authToken'. |
| RejectUnauthorized | Boolean | Set this to false during debugging - Otherwise client connection will fail when using self-signed certificates. |
| AutoSubscribeOnConnect| Boolean | This is true by default. If you set this to false, then the socket will not automatically try to subscribe to pending subscriptions on connect - Instead, you will have to manually invoke the ProcessPendingSubscriptions function from inside the 'connect' event handler on the client side. |
| CodecEngine | USCCodecEngine | Lets you set a custom codec engine. This allows you to specify how data gets encoded before being sent over the wire and how it gets decoded once it reaches the other side. |
| ChannelPrefix | FString | Global default channel prefix. |
* destroy 
   
_Completely destroys a socket. You just need to pass the SCClientSocket object which you want to destroy. This is the same as calling SCClientSocket->Destroy()._  

![screenshot](https://i.ibb.co/25rcw7L/socketcluster-destroy.png)
