Midnight Channels offers a high degree of configurability and control over its features.  
This section will provide an overview of the configurations, commands, and permissions associated with the module.

## Configurations
* [`config.yml`](https://github.com/ColinGrime/Midnight/blob/master/midnight-channels/src/main/resources/config.yml) - This file is where you can set up your database credentials and customize any other option available.
* [`filters.yml`](https://github.com/ColinGrime/Midnight/blob/master/midnight-channels/src/main/resources/filters.yml) - This file allows you to configure the filters that will be applied to all plugins using Midnight Channels.
* [`messages.yml`](https://github.com/ColinGrime/Midnight/blob/master/midnight-channels/src/main/resources/messages.yml) - This file allows you to change nearly every message associated with this plugin.

## Commands
* `/ignore <player>` (channels.ignore) - Ignore the specified player.
* `/nickname <name>` (channels.nickname) - Set your nickname to the specified name.
* `/unignore <player>` (channels.ignore) - Unignore the specified player.

## Permissions
* `channels.ignore` - Access to the **/ignore** and **/unignore** commands.
* `channels.filter.<type>` - Bypass a specific filter. Options: **profanity**, **advertise**, **spam**, **flood**
* `channels.filtered` - See all messages that have been filtered out.
* `channels.nickname` - Access to the **/nickname** command.
* `channels.nickname.color` - Access to color codes in the **/nickname** command.
* `channels.nickname.format` - Access to format codes in the **/nickname** command.
* `channels.staff` - Ensures staff members cannot be ignored by players (and that they cannot ignore players!).