## API - SCClient (Client)  

### Options (FJsonObject)
| Name | Type| Description |
| --- | --- | --- |
| Query | FJsonObject | A map of key-value pairs which will be used as query parameters for the initial HTTP handshake which will initiate the WebSocket connection. |
| Hostname | FString | Defaults to the current host (ready from the URL) |
| Secure | boolean | Defaults to false |
| Port | int32 | Defaults to 80 if !secure otherwise defaults to 443 |
| Path | FString | The URL which SocketCluster uses to make the initial handshake for the WebSocket. Defaults to '/socketcluster/'. |
| ProtocolVersion | int32 | Protocol for backwards compatibility. **1 = v14, 2 = v15+** defaults to 2 |
| AckTimeout | double | This is the timeout for getting a response to a SCClientSocket invoke action in milliseconds |
| AutoConnect | bool | Whether or not to automatically connect the socket as soon as it is created. Default is true. |
| AutoReconnect | bool | Whether or not to automatically reconnect the socket when it loses the connection. |
| AutoReconnectOptions | FJsonObject | Valid FJsonNumber properties are: InitialDelay (milliseconds), Randomness (milliseconds), Multiplier (decimal; default is 1.5) and MaxDelay (milliseconds). |
| PubSubBatchDuration | double | --- |
| ConnectTimeout | double | --- |
| PingTimeoutDisabled | bool | --- |
| TimestampRequests | bool | Whether or not to add a timestamp to the WebSocket handshake request. |
| TimestampParam | FString | The query parameter name to use to hold the timestamp. |
| AuthTokenName | FString |  The name of the JWT auth token (provided to the authEngine - By default this is the in memory storage variable name); defaults to 'socketcluster.authToken'. |
| RejectUnauthorized | RejectUnauthorized | --- |
| AutoSubscribeOnConnect | bool | --- |
| ChannelPrefix | FString | --- |

### AuthEngine (USCAuthEngine)
| Name | Type| Description |
| --- | --- | --- |
| AuthEngine | USCAuthEngine | A custom engine to use for storing and loading JWT auth tokens on the client side. |

### CodecEngine (USCCodecEngine)
| Name | Type| Description |
| --- | --- | --- |
| CodecEngine | USCCodecEngine |  Lets you set a custom codec engine. This allows you to specify how data gets encoded before being sent over the wire and how it gets decoded once it reaches the other side. |