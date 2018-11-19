# Network Architecture
The game instance is capable of acting either as a server or as a client.
## Packets
| Packet name    |  From  |   To    |
|----------------|--------|---------|
| CONNECTION_REQ | Client | Server  |
| CONNECTION_ACK | Server | Client  |
| SPAWN          | Client | Server  |
| ENTITY_CREATE  | Server | Clients |
| PHYSICS_SYNC   | Server | Clients |
| CONTROL_UPDATE | Client | Server  |

The client notifies the server of its existence by sending a `CONNECTION_REQ` packet. The server confirms the client's existence by sending a `CONNECTION_ACK` packet to the client. At this point, the client has _connected_ to the server, but the player entity has not yet been created. The client must request the creation of this entity by sending a `SPAWN` packet. When the player entity has been created, the server will notify every client of its existence by broadcasting an `ENTITY_CREATE` packet. In addition, the `ENTITY_CREATE` broadcast will happen for any entity created on the server side.
## Design
On the server and client side, almost every game packet that is received will be put into a queue called the command queue. This queue will be 