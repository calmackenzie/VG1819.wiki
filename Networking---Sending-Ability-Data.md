When an ability is used through AbilityManager::useAbility, if we're networking, then the ability information is passed to ClientGame, deconstructed into primitive data, and sent across the network. The receiving ClientGame reconstructs the primitive data back into the ability data format and calls the ability effect directly.

## Background on Abilities
AbilityManager creates and stores a reference to every ability. 

To use an ability, you need the name of the ability as a string and an AbilityInfoPackage (which holds all the data about how the ability will be used), which are then passed as parameters to AbilityManager::useAbility.

AbilityManager::useAbility uses AbilityManager::findAbility using the name string, which returns the reference to the ability, and calls the ability's effect() function.

AbilityInfoPackage has:
```
unit::Unit * m_source;              // The unit that used the ability
std::vector<unit::Unit*> m_targets; // List of units affected by the ability
std::unordered_map<std::string, int> m_intValue; // Map of int values that may be needed for the ability,
                                    // For example, m_intValue[POWER] might hold the how much damage an ability will deal or heal
		
std::vector<std::pair<int, int>> m_targetTilesPos;    // List of tiles targeted by the ability
std::vector<kitten::K_GameObject*> m_targetTilesGO;

int m_sourceClientId;    // Client ID of the player who used the ability
```

## Sending the Ability Data
When an ability is used via AbilityManager::useAbility, if the method detects we are networking, it will call ClientGame::sendAbilityPacket using the passed in string name and AbilityInfoPackage before calling the effect() function of the ability being used.

ClientGame::sendAbilityPacket will create an AbilityPacket and store all the data from the AbilityInfoPackage and the ability string name in it. AbilityPacket::addTargetUnits, AbilityPacket::addIntValues, and AbilityPacket::addTargetTiles deconstruct the vector and map data from the AbilityInfoPackage into primitive data that can be used to send over the network.

Due to varying amounts of data that could be in the vectors and maps, we don't have a constant size to be used to initialize the char buffer we use to serialize the data into. Thus, AbilityPacket has a getSize() function which calculates the size of the currently stored data and returns it; we use this to dynamically allocate memory to a char* buffer. After the data is sent over the network, this buffer is deleted via `delete[]`

## Receiving the Ability Data
When ClientGame receives an AbilityPacket, it passes the packet through to ClientGame::useAbility.

ClientGame::useAbility extracts the data from the packet and creates a new AbilityInfoPackage with the data. There are getters in AbilityPacket that will reconstruct the vectors and maps and return them for the AbilityInfoPackage. ClientGame also has ClientGame::getUnitGameObject that is used to return a reference for a specific unit given an index for the unit from the ClientGame tracked units ( [See how to reference the same unit object between clients from the Networking page](https://github.com/calmackenzie/VG1819/wiki/Networking#referencing-the-same-k_gameobject-between-different-clients) ).

## AbilityPacket
AbilityPacket holds the following data:
```
int m_packetType;
int m_clientId;

int m_sourceUnit;
int m_abilityNameLength;
std::string m_abilityName;

int m_numTargetUnits;    // Keep track of how many target units in order to update the size
std::vector<int> m_targets;
std::vector<unit::Unit*> m_targetObj;

int m_numIntValues;    // Keep track of how many entries in order to update the size
std::unordered_map<std::string, int> m_intValue;    // The map data already holds primitive data

int m_numTargetTiles;    // Keep track of how many target tiles in order to update the size
std::vector<std::pair<int, int>> m_targetTiles;
std::vector<kitten::K_GameObject*> m_targetTilesGO;

int m_sumKeysLength;    // The total length of all the keys from the intValues maps
int m_totalBytes;   // The total size of the AbilityPacket
```

The addTargetUnits, addIntValues, and addTargetTiles functions do the following:
- addTargetUnits
    - Store the number of target units
    - Create a copy of the target units vector but using int values to reference the units instead, using ClientGame::getUnitGameObjectIndex to get the proper index of the unit ( [See how to reference the same unit object between clients from the Networking page](https://github.com/calmackenzie/VG1819/wiki/Networking#referencing-the-same-k_gameobject-between-different-clients) )
- addIntValues
    - Store the number of values in the map
    - Calculate and store the total length of all the keys in the map
- addTargetTiles
    - Store the number of tiles in the vector
    - Create a copy of the target tiles vector but using a vector of pairs as coordinates to reference the tiles

### Serializing/Deserializing 
The serializing and deserializing functions make use of the readInt/writeInt and readChar/writeChar functions. These read and write functions pack a single primitive into the Buffer.

So we simply call a read/write function for each primitive we want to pack into the buffer.

When it comes to reading/writing the vectors and maps, we use a map to loop through and read/write each primitive in the vector and map.

Serializing the map of strings to values requires a bit more work: 
- For each entry in the map, we first get string of the key and the length of the key. We first write the length of the key to the buffer, then we write each character of the key to the buffer, and finally after we've written all the characters of the key, we write the value associated with the key to the buffer.

It's important that the length of the key is written first, so when we deserialize, we can first read the length of the key, then we know how many times we have to readChar to get the full key and finally readInt to get the value associated with the key. 