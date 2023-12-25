### Q: Why does the Prefix/Scoreboard not show up or the whole plugin does not work?
**A**: A reason because this may won't work is that you might have another Scoreboard Plugin installed. Other prefix plugins also count as scoreboard plugin because they also use scoreboards (scoreboard is not always the right board on your screen! They are used for a lot of other stuff too!)

To check which Plugin may cause the error, remove all Plugins from your server and then slowly add them again. Just add a few and then reload the server to check if the scoreboard still works. If not, then the last plugin that you added back to your server causes the error.
Then there are only two options:
1. Contact the dev of the other plugin and ask if they can fix it (probably not because of the way MC works)
2. Remove the plugin or find a similar one.

If you removed all Plugins from your Server but it still doesn't work, then you should check if the Plugin is correctly configured and installed.
To check if there is a wrong setting, rename the PowerBoard folder to something else and restart (no reload) the Server.
A new folder with the default settings will be created. If the Plugin still does not work with the default settings and no other Plugins on the Server, check your Server Software and maybe update to a newer one.

It is only confirmed that the Plugin will work with Spigot and PaperSpigot. Please also make sure you have an supported Minecraft version.

<br>

### Q: Why does the owner and admin have the same prefix/suffix?
**A**: This problem occur when you have no permission system set in the config.yml of the scoreboard. When there is no permission system set then the plugin uses permissions for the rank system. But if the admin has '*' permissions then of course he also has the permission that you have set for the owner rank.

<br>

### Q: Is it possible to sort the Players in the tablist alphabetically?
**A**: No, sadly this is not possible.

<br>

### Q: How can I display the playtime?
**A**: For this you have to install a playtime plugin on your server. Make sure that the playtime plugin supports PlaceholderAPI and you have the plugin PlaceholderAPI installed on your server. The placeholders for the playtime should be in the plugin description of the playtime plugin.

<br>

### Q: What are the commands for the scoreboard and ranks?
**A**: The only command that exists is /powerboard, which is only there for managing the plugin itself.
There aren't any commands to create ranks or change the scoreboard. You need a permission System like LuckPerms to make PowerBoard's ranks work. You can only change the scoreboard in the config file. 