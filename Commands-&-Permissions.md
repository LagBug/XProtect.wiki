# Commands
A list of all the available commands this plugin includes. The table below includes the command name, the usage, the description and the permission required for it to work.

| Command | Description | Permission |
| ------------- | ------------- | ------------- |
| `/captcha <add/remove/check/test/reload>` | The main command for this plugin | **captcha.use** |
| `/captcha add <player>` | Force verifies a player | **captcha.add** |
| `/captcha remove <player>` | Force unverifies a player | **captcha.remove** |
| `/captcha check <player>` | Gets if a player is verified or not | **captcha.check** |
| `/captcha test <player>` | Puts the player under a verification test | **captcha.test** |
| `/captcha reload` | Reloads the configuration files of the plugin | **captcha.reload** |

# Permissions
Other than the permission of each command above, there are other permissions for other things in the plugin.

| Permission| Description |
| ------------- | ------------- |
| `captcha.*` | Basically gives all of the permissions |
| `capthca.bypass` | Bypasses the captcha test on join |
| `captcha.notify` | Get notified when a player completes/fails a test |