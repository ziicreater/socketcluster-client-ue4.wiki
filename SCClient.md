## API - SCClient (Client)  

| Name | Type| Description |
| --- | --- | --- |
| Query | FJsonObject | A map of key-value pairs which will be used as query parameters for the initial HTTP handshake which will initiate the WebSocket connection. |
| Hostname | FString | Defaults to the current host (ready from the URL) |
| Secure | boolean | Defaults to false |
| Port | int32 | Defaults to 80 if !secure otherwise defaults to 443 |
| Path | FString | The URL which SocketCluster uses to make the initial handshake for the WebSocket. Defaults to '/socketcluster/'. |
| ProtocolVersion | int32 | --- |
| AckTimeout | Float | --- |
| AutoConnect | bool | --- |
| AutoReconnect | bool | --- |
| AutoReconnectOptions | FJsonObject | --- |
| PubSubBatchDuration | Float| --- |
| ConnectTimeout | Float | --- |
| PingTimeoutDisabled | bool | --- |
| TimestampRequests | bool | --- |
| TimestampParam | FString | --- |
| AuthTokenName | FString | --- |
| RejectUnauthorized | RejectUnauthorized | --- |
| AutoSubscribeOnConnect | bool | --- |
| ChannelPrefix | FString | --- |