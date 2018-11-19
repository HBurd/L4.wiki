# Network Architecture
The game instance is capable of acting either as a server or as a client.
## Packets
| Packet name    | From   | To      | Implemented |
|----------------|--------|---------|-------------|
| CONNECTION_REQ | Client | Server  | yes         |
| CONNECTION_ACK | Server | Client  | yes         |
| SPAWN          | Client | Server  | no          |
| ENTITY_CREATE  | Server | Clients | no          |
| PHYSICS_SYNC   | Server | Clients | no          |
| CONTROL_UPDATE | Client | Server  | no          |

The client notifies the server of its existence by sending a `CONNECTION_REQ` packet. The server confirms the client's existence by sending a `CONNECTION_ACK` packet to the client. At this point, the client has _connected_ to the server, but the player entity has not yet been created. The client must request the creation of this entity by sending a `SPAWN` packet. When the player entity has been created, the server will notify every client of its existence by broadcasting an `ENTITY_CREATE` packet. In addition, the `ENTITY_CREATE` broadcast will happen for any entity created on the server side.
## Design
On the server and client side, almost every game packet that is received will be put into a queue called the command queue. This will be processed and emptied once per frame.