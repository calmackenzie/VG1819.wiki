# DeckComponent
The component allows for deck mechanics.   
  
To use, supply DeckData and playerID to constructor.   
The DeckData is to provide cards for the pool to work with, and the player ID is to determine who the deck actually is for.  
  
The DeckComponent works mainly through events. 
The following list triggers the various effects as long as it holds the right playerID: 

- Draw_Card:   
Allows for the deck to draw cards from its pool. It then generates a Card_Drawn event. This also can generate Deck_Empty event if there are no cards left to draw from the deck.    
"count" (int): controls the number of cards to be drawn.  
  
- Peek_Card:   
Allows for the deck to peek at cards from its pool. It then generates a Card_Peeked evet.     
"count" (int): controls the number of cards to be peeked at.  
  
- Discard_Card:   
Allows for the deck to discard cards from its pool. It then generates a Card_Discarded. This also can generate Deck_Empty event if there are no cards left in the deck to discard.   
"count" (int): controls the number of cards to be discarded.  
  
- Add_Card:   
Allows for the deck to add a card to the top of its pool.    
"cardID" (int): the databank index of the card/unit.  
  
- Shuffle_Deck:   
Shuffles the card pool of the deck.  
   
With those above some generate events, which are listed below:   
   
- Card_Drawn:  
Shows what card has been drawn from the deck.   
"playerID" (int): who the card belongs to.   
"cardID" + index (int): the card/unit index from the databank of the ith card. ie. cardID0 for 1st, cardID1 for 2nd and so on.    
"placement" (int): is the offset position from the top card drawn. 0 being the first card on top, 1 being the next card underneath it.  
"count" (int): total count of drawn cards

- Card_Peeked:  
Shows what card has been peeked at from the deck.   
"playerID" (int): who the card belongs to.   
"cardID" + index (int): the card/unit index from the databank of the ith card. ie. cardID0 for 1st, cardID1 for 2nd and so on.    
"placement" (int): is the offset position from the top card peeked at. 0 being the first card on top, 1 being the next card underneath it.  
"count" (int): total count of peeked cards   
   
- Card_Discarded:  
Shows what card has been discarded from the deck.   
"playerID" (int): who the card belongs to.   
"cardID" + index (int): the card/unit index from the databank of the ith card. ie. cardID0 for 1st, cardID1 for 2nd and so on.    
"placement" (int): is the offset position from the top card discarded. 0 being the first card on top, 1 being the next card underneath it.  
"count" (int): total count of discarded cards   

- Deck_Empty:  
Shows that the deck is now empty, and that the previous events failed to actually complete.   
"playerID" (int): who the card belongs to.   