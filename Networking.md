# Networking
Classes involved:
* NetworkData 
  * Defines packet structures along with their serialize and deserialize functions.
  * New Packet structures should inherit from `Packet`, which always includes an `unsigned int packetType` and `int clientId`
* NetworkingServices
  * Wraps `WINSOCK` send and recv functions for use with the other classes
  * `send` and `recv` will return the total number of bytes sent if successful or an error value if not.
* ServerNetwork
  * Initializes a socket for itself using a default port
  * Accepts incoming connections and maps them to a client ID
  * Receive data from a specific client via their client ID
  * Send data to clients
* ServerGame
  * Setup ServerNetwork
  * Has update loop that uses ServerNetwork to accept new connections and receive data from clients
  * Filters incoming packets according to their packet type and handles them as needed
* ClientNetwork
  * Initializes a socket for itself, attempting to connect to the server via the passed IP address and the default port
  * Receives data from the server it has connected to
* ClientGame
  * Setup ClientNetwork
  * Has update loop that uses ClientNetwork to receive data from the server
  * Filters incoming packets according to their packet type and handles them as needed
  * Has various `send____Packet` functions that hide much of the process of sending packets for simplification
  * Has various methods that can perform game actions, like summoning a unit or moving a unit
  * Maintains a map of Unit indexes to `K_GameObjects` and a function to get an index via the GO


***

## Flow of Events for Networking

1. The first player, the Host, would initialize an instance of `ServerGame` and an instance of `ClientGame` which would connect to the server. If the initialization of `ClientGame` is successful, it sends an `INIT_CONNECTION` packet to the server and the server sends back their client ID.
2. The second player, the Client, would initialize an instance of `ClientGame`, passing in the IP address of the Host. If the initialization of `ClientGame` is successful, it sends an `INIT_CONNECTION` packet to the server and the server sends back their client ID.
3. From this point, any game actions that occur should immediately call the corresponding send packet function in `ClientGame` in order to mirror the action to the other player (Any actions with no corresponding send packet function will need one added in; feel free to add one in if one is needed immediately or ask @Ken).
   - E.g. After moving a unit, call `ClientGame::sendMovementPacket`, passing in the corresponding unit index, the X coordinate of the tile the unit moved to, and the Y coordinate of the tile the unit moved to.
4. The server should receive packets and filter them in `ServerGame::receiveFromClients`, then handle it appropriately (most likely just sending it off to all other clients).
5. The clients receiving the packets will filter them in the update loop, then call the corresponding action functions in `ClientGame` to perform that action if necessary. It is necessary to perform the action via `ClientGame` functions in the case that certain things need to be done, such as in the case of summoning a unit (see Caveats below).
   - E.g. If receiving a movement packet, call `ClientGame::moveUnit`, passing in the corresponding data from the packet in order to actually move the unit.

***

## Sending and Receiving Data
- [Sending Ability Data](https://github.com/calmackenzie/VG1819/wiki/Networking---Sending-Ability-Data)

The way you should go about sending and receiving data is by the send packet functions in `ClientGame`, the sendTo functions in ServerNetwork, and in the update loops in `ClientGame` or `ServerGame`.

If you must send a packet outside of these locations, then the most basic way to send data would be to create a `Packet`, fill it with data, serialize it into a `char` array, and then sending it via `NetworkServices::sendMessage`, passing in the `SOCKET` of the client or server you are sending to, the `char` buffer with the data serialized inside, and the size of the buffer (the sizeof the `Packet` being sent).

E.g. Sending init connection packet inside `ClientGame::setupNetwork`:
```
Packet packet;
packet.packetType = INIT_CONNECTION;

char packet_data[BASIC_PACKET_SIZE];
packet.serialize(packet_data);
NetworkServices::sendMessage(m_network->m_connectSocket, packet_data, BASIC_PACKET_SIZE);
```
Receiving is done a similar way, but with `NetworkServices::receiveMessage`

E.g. Simplified version of how `ClientGame` receives in its update loop:
```
char m_network_data[MAX_PACKET_SIZE]
NetworkServices::receiveMessage(m_connectSocket, m_network_data, MAX_PACKET_SIZE);
```

***

## Caveats
### Referencing the same `K_GameObject` between different clients
In order to reference the same unit `K_GameObject` between both players, `ClientGame` maintains a map of unit indexes to `K_GameObjects` which is updated every time a unit is summoned.

When a unit is summoned, the `K_GameObject` created is inserted into the map assigned to the unit index, which is then incremented (which is all done in `ClientGame::summonUnit` if we're networking). As this is a turn based game using TCP, the order of units summoned should be maintained, meaning the map of units should be identical between both players, allowing us to reference the same unit GO using only their unit index, with the help of a function to translate the index into the GO.
