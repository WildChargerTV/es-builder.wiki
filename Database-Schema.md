# The Schema In Question
![image](https://github.com/user-attachments/assets/b97b1ea0-5450-4e31-a9df-be8b60c96721)
## Some things to note
1. The following fields are strings subject to stringified JSON data: 
    * `Loadouts.primaryWeapons` 
    * `Loadouts.secondaryWeapons`
    * `Loadouts.devices`
    * `Loadouts.consumables`
    * `Loadouts.enhancements`
    * `CustomEquips.mods`
    * `CustomEquips.data`
2. The `CustomEquips.equippableType` field only accepts the following two string values: `"PrimaryWeapon"`, `"Device"`.

