# This site explains everything you need to know and how to set up PowerBoard correctly
**Read all the steps carefully, otherwise the setup of this plugin might fail!! I know this is a lot of text, but if you want it to be proper configured, take some time and go trough this all.**
**I recommend reading all this once before you actually make changes**

_**Note: With `config.yml`, it is always meant the config from the PowerBoard plugin.**_

_**Note: You don't need to do the optional steps, however you will need to disable the module that you skip in the `config.yml`.**_

_**Note: If there are some errors, carefully check if there are any spaces that don't belong there. Compare it with the other lines. If there is only one space too much it will no longer work. This mainly happens if you copy-paste something.**_

_**Note: English is not my native language. There are probably a few typing/grammar issues. Sadly it isn't possible to make pull requests on wiki pages. So just write me in Discord or create an issue here on github and I'll correct it.**_

Wiki last updated: 03-19-2022 or v3.5.7

# Installation

1. Download the plugin (It is recommended to download it from SpigotMC or GitHub).
2. Upload the `PowerBoard.jar` to your Server (into the `plugins` folder). If there is no plugin folder in the root directory of your server, you have no server software that supports this plugin. It is recommended to use Spigot or PaperSpigot.
3. Restart your Server. To verify that the plugin works type the command `/plugins`.
4. Go to the newly generated "PowerBoard"-folder in your plugin directory (Path: `/plugins/PowerBoard`).
5. Now you should begin with the config.yml. To open it, it is recommended to use Notepad++ instead of the Windows editor. Download Notepad++ from here, the official site: [Download](https://notepad-plus-plus.org/downloads/)
6. Now, adapt the `config.yml` to your server. Every setting is explained directly in the config.

# Commands
- `/pb info` - Shows all infos about the plugin. (Permission: none)
- `/pb reload` or `/pb rl` - Reload all configs. (Permission: powerboard.reload)
- `/pb update` - Download the newest version. (Permission: powerboard.update)
- `/pb debug` - Toggle the debug. (Permission: powerboard.debug)

# Configure the ranks (optional)
1. Open the `config.yml`.
2. Go to the section "ranks".
3. First you should select your permission system. Set the permission system that is running on your server. If you have no permission system and want to use ranks, install one.
LuckPerms is a good one.

_Note: You only need to setup one of these! So select LuckPerms, API or none (none = any other perm system)_

## Permissions-System -> LuckPerms
Choose which one you want to use - LuckPerms with API (recommended) or without API:

#### LuckPerms with API
_Tip: Use the LuckPerms Web-Editor. Type "/lp editor" on your server or console and click on the link. To apply the changes, click save, and execute the command_

1. Enable 'luckperms-api' in your `config.yml`.
2. Create a group for every rank in LuckPerms. The group needs the following details to work: Group name; Weight; Display name; Prefix
3. Set the correct weight: The group with the highest weight will be the heighest listed in the tablist. _Note: The weight cannot be heigher than 9999_ 

    <details>
        <summary><h4>Example</h4></summary>
         <img src="https://user-images.githubusercontent.com/59659167/159126880-68917822-98c4-4dd7-af92-232cdf444a1e.jpg" alt="Screenshot1" width="40%" height="40%">
         <img src="https://user-images.githubusercontent.com/59659167/159126887-79aad5ea-4d2d-4d75-bf00-4ba251fd8134.jpg" alt="Screenshot2" width="80%" height="80%">
    </details>  

_Note: When the LP-API is enabled, all ranks configured in the `config.yml` will be ignored. The plugin now gets the rank infos from LuckPerms._
<br><br>

#### LuckPerms without API

1. Create a group for every rank.
2. Change the `permission: 'rank.rankname'` option to `permission: 'rankname'`. The rankname has to match the name of the group that you have created for this rank.

_Note: The ranks are sorted in the tablist like in the `config.yml`. For example if the owner rank is on top in the `config.yml` it will also be on top in the tablist._
<br><br><br><br>

## Permissions-System -> API (Not to confuse with LP API! - This is only for devs)
If you want to use only PowerBoard's API to set ranks, set this as your permissions system.

Note: The rank-API is not finished yet!

Instructions: [Click here](https://github.com/Xitee1/PowerBoard/wiki/How-to-use-the-API#ranks)
<br><br><br><br>

## Permissions-System -> None (any permission system)
If you don't have LuckPerms, set this as your permissions system.

1. Create a group for every rank in your perm system
2. Create the ranks in PowerBoard's `config.yml`
3. Give every group in your perm system the permission that you have set in PowerBoard's config for the rank
<br><br><br><br>

## Permissions-System -> PermissionsEx
PEX is no longer supported due to it beeing no longer available, outdated and only used by a very small percentage of PowerBoard users.

<br><br><br><br>
# Scoreboard (optional)
The scoreboards are located in `/plugins/PowerBoard/scoreboards`.
There is already a default scoreboard. You can edit it as you want. How to configure it is explained in the header of the `scoreboard.yml` file.
If you want, you can also use multiple scoreboards. How this works is explained [here](https://github.com/Xitee1/PowerBoard/wiki/Create-and-use-multiple-scoreboards).

<br><br><br><br>
# Tablist (optional)
1. Go to `/plugins/PowerBoard/`
2. Open the `tablist.yml` file.
3. Here you can configure the tablist and there is everything explained you need to know.

<br><br><br>
# And this is it!!
Just restart your server to apply all these things.
Please don't reload, it can cause bugs and slow down your server.