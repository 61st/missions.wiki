![](https://github.com/61st/missions/blob/main/data/blackbanner.png)


There is an easy to edit mission framework that works in conjunction with the custom mod, the purpose of the framework is to provide the ability to vary the loadouts and the ORBAT from mission to mission quickly, this was not included in the mod to avoid not having to reupload the mod to steam for every new mission.


The only files that need or should be edited to customize a mission are in the config folder:
![](https://github.com/61st/missions/blob/main/data/wiki/2024-06-04_10-59-14.jpg?raw=true)

* `Config_admins.hpp` = list of steam ids used to access server admin and debug functions
* `Config_groups.hpp` = ORBAT configuration 
* `Config_loadouts.hpp` = vehicles and supply crate inventories 
* `Config_pylons.hpp` = vehicle ammo and pylons customization 
* `Config_roles.hpp` = links to each role, and common arsenal 
* `Config_welcome.hpp` = what the banner says on loading
* `Squad Folders`, each squad role configs should be groups into folders for easy management.

