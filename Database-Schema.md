# The Schema In Question
![image](https://github.com/user-attachments/assets/9b6553b6-28c5-46ef-a6ac-20c66f4b49f1)
## Some things to note
1. The following fields are strings subject to stringified JSON data: 
    * `Loadouts.enhancements`
    * `Loadouts.primaryWeapons` 
    * `Loadouts.secondaryWeapons`
    * `Loadouts.devices`
    * `Loadouts.consumables`
    * `CustomEquips.stats`
2. The `CustomEquips.equippableType` field only accepts the following two string values: `"PrimaryWeapon"`, `"Device"`.

