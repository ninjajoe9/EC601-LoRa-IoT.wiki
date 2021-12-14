### LoRaPins

## Class

Parameters: String Node

Atributes: 
`self` - currently LoRaPins only has one class attribute `self` which takes the name of the node as a string. (Future version of this parameter will include a .json file with the architecture of the entire mesh network and assign the `self` attribute to the local node)

## Functions

**recievePin() -** receives broadcasts from other nodes and updates the broadcasted value of a pin.

Parameters: None

Returns: an integer from a formatted string with the updated value of a pin as sent from another node 

**sendPins() -** takes the value of a pin and formats it into a string to broadcast to other nodes.

Parameters: int Pin, int pinVal

Returns: Broadcasts a formatted string to update the value of a pin to other nodes.

