# Network Architecture
The game instance is capable of acting either as a server or as a client.
## Client
The client notifies the server of its existence by sending a `CONNECTION_REQ` packet. The server confirms the client's existence by sending a `CONNECTION_ACK` packet to the client.