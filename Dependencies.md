
## Dependencies
* [linden_inventory](https://github.com/thelindat/linden_inventory) by Linden
* [ESX Legacy](https://github.com/esx-framework/esx-legacy) by the ESX Team
* [PolyZone](https://github.com/mkafrin/PolyZone) by mkafrin

### Notes on Dependencies 
* Linden's inventory is a soft dependency. You can remove its dependency by removing the exports being used, and replace them with a loop that will check the base ESX Inventory. A snippet for this is provided below (untested).
* ESX Legacy is the only version supported. If you are using another version, it is on you to make it compatible. If you are unable to do this, then this resource is probably not for you. 