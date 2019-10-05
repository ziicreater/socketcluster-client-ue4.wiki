Client events can be created with the On function, and the name of the event.

![Screenshot](https://i.ibb.co/MBXqP0L/socketcluster-client-event-self.png)

## Event
_The name of the event.  
All events are listed below. You can also find the list in the [official documentation](https://socketcluster.io/#!/docs/api-scsocket-client)._


**'error'**  
>This gets triggered when an error occurs on this socket. Argument is the error object.

**'connect'**  
>Emitted whenever the socket connects to the server (includes reconnections).

**'disconnect'** 
>Happens when this socket becomes disconnected from the server.

**'connectAbort'**
>Triggers when a new connection is aborted for whatever reason - This could be caused by a failure during the connection phase or it may be triggered intentionally by calling socket.disconnect() while the socket is connecting.

**'close'** 
>Triggers when a socket is disconnected or the connection is aborted - This is a catch-all event for both 'disconnect' and 'connectAbort'.

**'connecting'**
>Triggers whenever the socket initiates a connection to the server - This includes reconnects. In order capture the very first 'connecting' event, you will need to set the initial autoConnect option to false when you create the socket with create() function - You will need to register the handler before you call connect() function.

![Screenshot](https://i.ibb.co/FgdLhdm/socketcluster-client-event-connecting.png)

**'raw'**
>This gets triggered whenever the server socket on the other side calls socket.send(...).

**'kickOut'** 
>Occurs when this socket is kicked out of a particular channel by the backend. Arguments are (message, channelName).

**'subscribe'** 
>When the subscription succeeds.

**'subscribeFail'**
>Happens when the subscription fails. The first argument passed to the handler will be the error which caused the subscription to fail.

**'unsubscribe'** 
>When the socket becomes unsubscribed from a channel.

**'authStateChange'**
>Triggers whenever the client's authState changes between socket.AUTHENTICATED and socket.UNAUTHENTICATED states. The handler will receive as an argument an object which has at least two properties: oldState and newState. If newState is 'authenticated', the argument to the handler will also have an additional signedAuthToken property which will be the base64 signed JWT auth token as a string and an authToken property which will represent the token as a plain Object.

**'subscribeRequest'**
>Triggers whenever a pub/sub channel's state transitions between 'pending', 'subscribed' and 'unsubscribed' states. The handler will receive as an argument an object which has three properties: channel, oldState and newState.

**'subscribeRequest'**
>Emits the channel name when a `subscribe` action is invoked by the client.

**'authenticate'** 
>Triggers whenever the client is successfully authenticated by the server - The data argument passed along with this event is the base64 signed JWT auth token as a string.

**'deauthenticate'** 
>Triggers whenever the client becomes unauthenticated.

**'message'**
>All data that arrives on this socket is emitted through this event as a string.

## Handler
_The name of the function that gets called when the event is triggered._

The function needs to have a single parameter of the type SCJsonValue. There you can receive any data that has been sent by the event.

![Screenshot](https://i.ibb.co/CBPwFyg/socketcluster-client-event-function.png)

**OnConnect Function**

![Screenshot](https://i.ibb.co/Nnk6DJY/socketcluster-client-event-onconnect.png)

## Handler Target
_The location of the function.  
If the function is in the same blueprint where you call the On function, then you don't have to specify a location, because the handler target defaults to self._

## Removing

Client events can be removed with the Off function, and the name of the event.

![Screenshot](https://i.ibb.co/R2K0T9n/socketcluster-client-event-off.png)
