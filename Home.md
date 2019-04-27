# Horse Inspector

## What is it?
Horse Inspector is a simple Spigot/Craftbukkit mod which allows players to acquire data about horses' speed, hp, jump height, and tamer without having to build in-game contraptions to test them. Also works on Donkeys, Mules, Llamas, and Skeleton Horses.

## How to use (Players)
Hit a horse with a stick. No damage will occur, and the server will send you the horse's speed, max hp, jump height, and name of the player who tamed the horse.

## How to use (Server Admins)
Download `Horse_Inspector.jar` from the SpigotMC [resource page](https://www.spigotmc.org/resources/horse-inspector.64721/), or from the GitHub [releases page](https://github.com/AnomalyTea/Horse-Inspector/releases), and drop it into your server's Plugin directory. No further configuration is necessary, but there are a few options if you wish to tweak it.

### Config File

The config file can be reloaded without restarting the server by issuing the `/horseinspector reload` command. This command only functions for server OPs, or can be executed from the console (without the slash).

![config](https://drive.google.com/uc?export=download&id=1HNksv1-z44U5GCLbyQXXnj4sOPpG5QKD)

`show-tamer: { true | false }` - The plugin will include the name of the player who tamed the horse when sending the horse's stats to the player. Set to `false` to disable. Default value: `true`.

`item: name` - This is the name of the item used to trigger the mod. If it is unable to find an item with the name provided, it will use the default value of `stick`.

`check-for-updates: { true | false }` - The plugin will check to see if an update is available when the server loads, and will display a console message if so. Set to `false` to disable. Default value: `true`.

## Version Compatibility
| Minecraft/Spigot | Horse Inspector |
| --- | --- |
| 1.14 | 1.2.1 |
| 1.13.2 | 1.0.0 thru 1.2.0 |

You can find all past releases at [https://github.com/AnomalyTea/Horse-Inspector/releases](https://github.com/AnomalyTea/Horse-Inspector/releases)

## Support
For bug reports, feature suggestions, etc, please [open an issue](https://github.com/AnomalyTea/Horse-Inspector/issues) on GitHub.