IMEM Access protocol (over TCP / SSL) is a binary protocol exchanging serialized erlang binary terms. `erlang:term_to_binary/1` and `erlang:binary_to_term/1` function are used for marshaling and de-marshaling erlang terms to used as transport in this protocol.

#### IMEM Protocol packets
* IMEM-Request
* IMEM-Response

##### `IMEM-Request` PDU (encoded and send to a IMEM server by IMEM clients)
```erlang
% +-----------------+----------------------------------+
% | Length (32 bit) | Request Payload of size 'Length' |
% +-----------------+----------------------------------+
% 
% Request Payload : `{Module, Function, Arguments}`
<<Len:32,
  (term_to_binary({
      Reference :: any(),
      Module :: atom(),
      Function :: Atom(),
      Args :: [any()]
  }))/binary
>>
```
1. Function calls are wrapped in tuple `{Module, Function, Arguments}`
1. The MFA tuple is then serialized (`erlang:term_to_binary/1`) to binary
1. The length in bytes of the serialized MFA tuple binary is determined (`erlang:byte_size/1`)
1. The length (number of bytes) is then added as header of the "serialized MFA tuple binary" to construct `IMEM-Request` PDU and transmitted to server

##### `IMEM-Response` PDU (encoded vy IMEM server and send to IMEM clients)
```erlang
% +-----------------+-----------------------------------+
% | Length (32 bit) | Response Payload of size 'Length' |
% +-----------------+-----------------------------------+
% 
% Response Payload : _any erlang term_
<<Length:32, (term_to_binary(Resp :: any()))/binary>>
```
1. The Response erlang term is serialized (`erlang:term_to_binary/1`) to binary
1. The length in bytes of the serialized term binary is determined (`erlang:byte_size/1`)
1. The length (number of bytes) is then added as header of the "serialized term binary" to construct `IMEM-Response` PDU and transmitted to client

##### Streaming Server/client implementation notes
1. Binary data is read from TCP/SSL
1. Buffer until at least 4 + "length encoded in first 4 bytes (32 bit)" bytes are received
1. Strip off 4 bytes of length header and read rest of "length" bytes (PDU) from received bytes
1. Save trailing bytes into buffer
1. Convert (decode) the Binary PDU to erlang term (`erlang:binary_to_term/1`)

[NEXT : Authentication](https://github.com/K2InformaticsGmbH/imem/wiki/Authentication)