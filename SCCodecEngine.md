## API - SCCodecEngine (Client)

The SCCodecEngine Encodes/Decodes Data.

Using the SCCodecEngine you can encode and decode data send over the wire.

The default CodecEngine ([SCFormatter](https://github.com/ziicreater/socketcluster-client-ue4/blob/master/SocketCluster/Source/SCCodecEngine/Private/SCFormatter.cpp))

``` cpp
/**
* Encode Data
*
* @param Data		Data to Encode
*
* @return		Returns encoded data in FString format.
*/
virtual FString Encode(TSharedPtr<FJsonValue> Data);
```

``` cpp
/**
* Decode Data
*
* @param Data		Data to Decode
*
* @return		Returns Decoded data in JsonValue format.
*/
virtual TSharedPtr<FJsonValue> Decode(FString Data);
```