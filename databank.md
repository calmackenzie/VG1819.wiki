# Data bank
The data bank will store all the basic information that the game needs and allow easy access to them.  
For now it just simply loads everything, a future goal post is optimising it to only load what's needed.  

## How to use
To use the databank methods, just include "kibble/databank/databank.hpp"  
That include will open up a couple of methods you can use under the kibble namespace   
   
UnitData* getUnitFromId(int): returns a single unit based on the id index.   
vector<UnitData*> getUnitsFromListOfIds(vector<int>): returns a list of units based on a list of indices.   
  
It is important to note that for the two unit data retrieving functions the indices passed as parameters are all based on how they're loaded from the gameunitlist.txt file. The order within decides which unit gets which data, with the first line being index 0, and nth line being index n-1. Do note that if a list of unit is loaded at line m, each subsequent kth element is n-1-l, where l is the number of elements in the list loaded at index m. This is all internally handled because internally the game will be dealing with units through their indices based on their data rather than passing around the data itself.   
  
AbilityDescription* getAbilityFromName(string): returns the ability with the name passed.   
vector<int> getUnitIdsThatHaveAbilityOfName(const std::string& p_name): returns the list of units that have ability with the passed name.   
vector<int> getUnitIdsThatHaveTag(const std::string& p_tag): returns the list of units that have the certain tag passed.  

