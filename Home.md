# Installation
**Read all the steps carefully, otherwise the setup of this plugin might fail!! I know this is a lot of text, but if you want it to be proper configured, take some time and go trough this all.**
**I recommend reading all this once before you actually made these change to the configs.**

_**Note: With `config.yml`, it is always meant the config from the PowerBoard plugin.**_

_**Note: You don't need to do the optional steps, however you will need to disable the module that you skip in the `config.yml`.**_

_**Note: If there are some errors, carefully check if there are any spaces that don't belong there. Compare it with the other lines. If there is only one space too much it will no longer work. This mainly happens if you copy-paste something.**_

_**Note: English is not my native language. There are probably a few typing/grammar issues. Sadly it isn't possible to make pull requests on wiki pages. So just write me over discord and I'll correct it.**_

# Setup

1. Download the Plugin (It is recommended to download it from SpigotMC or GitHub).
2. Upload the `PowerBoard.jar` to your Server (into the `plugins` folder). If there is no plugin folder in the root directory of your server, you have no server software that supports plugin. It is recommended to use Spigot or PaperSpigot.
3. Restart your Server. To verify that the plugin works type the command `/plugins`.
4. Go to the new generated "PowerBoard"-folder in your plugin directory (Path: `/plugins/PowerBoard`).
5. Now you should begin with the config.yml. To open it, it is recommended to use Notepad++ instead of the Windows editor. Download Notepad++ from here, the official site: [Download](https://notepad-plus-plus.org/downloads/)
6. Now, adapt the `config.yml` to your server. Every setting is explained directly in the config.

# Commands
- `/pb info` - Shows all infos about the plugin. (Permission: none)
- `/pb reload` or `/pb rl` - Reload all configs. (Permission: scoreboard.reload)
- `/pb update` - Download the newest version. (Permission: scoreboard.update)
- `/pb debug` - Toggle the debug. (Permission: scoreboard.debug)

Important: I will soon change the "scoreboard." permission to "powerboard."

# Configure the ranks (optional)
1. Open the `config.yml`.
2. Go to the section "ranks".
3. First you should select your permission system. Set the permission system that is running on your server. If you have no permission system and want to use ranks, install one.
LuckPerms is a good one.

You only need to setup one of these! So select LuckPerms, PermisionsEx or none (none = any other perm system):

## LuckPerms
Choose which one you want to use - LuckPerms with API (recommended) or without API:

### Setup LuckPerms with API
_Tip: Use the LuckPerms Web-Editor. Type "/lp editor" on your server or console_

- Enable the luckperms-api in the `config.yml`.
- Now create a group for every rank in LuckPerms. The group needs the following details to work: Group name; Weight; Display name; Prefix
- Set the correct weight: For example if you have 10 ranks the owner rank needs to have a weight of 10 and the player rank a weight of 1.
The weight should not be higher than the amount of ranks. The rank with the highest weight is the highest in the tablist.

_Note: If you enabled the API, all ranks that you have configured in the `config.yml` will no longer be used. The plugin now uses the rank infos from LuckPerms._

### Setup LuckPerms without API

- Create a group for every rank.
- Change the `permission: 'rank.rankname'` option to `permission: 'rankname'`. The rankname has to match the name of the group that you have created for this rank.

_Note: The ranks are sorted in the tablist like in the `config.yml`. For example if the owner rank is on top in the `config.yml` it will also be on top in the tablist._


## PermissionsEx
- Create for every rank a group in PermissionsEx.
- Now configure the ranks in the `config.yml`.
- Change the `permission: 'rank.rankname'` option to `permission: 'rankname'`. The rankname has to match the name of the group that you have created in PermissionsEx.
- Configure the ranks in the `config.yml`.
- Now create a group for each rank and give the group the permission that you have set for the rank in the `permission: rank.rankname` option or give the permission to players directly.

_Note: The ranks are sorted in the tablist like in the `config.yml`. For example if the owner rank is on top in the `config.yml` it will also be on top in the tablist._

# Scoreboard (optional)
The scoreboards are located in `/plugins/PowerBoard/scoreboards`.
There is already one default scoreboard. You can edit it as you want. How you can configure it is explained in the header of the scoreboard.yml file.
If you want, you can also use multiple scoreboards. How this works is explained [here](https://github.com/Xitee1/PowerBoard/wiki/Create-and-use-multiple-scoreboards).

# Tablist (optional)
1. Go to `/plugins/PowerBoard/`
2. Open the `tablist.yml` file.
3. Here you can configure the tablist and there is everything explained you need to know.

(I just realized while writing this, I should really update these infos. But good news, you can pretty much apply the same infos from the scoreboard file to the tablist, there are almost identical).

# And you are done!!
Now just restart your server to apply all these things.
Please don't reload, it can cause bugs and slow down your server.