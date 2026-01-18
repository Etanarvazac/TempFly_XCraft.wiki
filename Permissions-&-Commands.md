These are the permissions you can grant players and what they all do. If a command is missing, there is no command for it or it was listed elsewhere.

## Default Permissions
These are all available to players by default.<br/>

|                 Permission |             Commands          | Description                                                                        |
|                 ---------: |             :------:          | :----------                                                                        |
|      `tempfly.toggle.self` | `/tempfly` <br/> `/fly` `/tf` | Allows toggling your own flight.                                                   |
|        `tempfly.time.self` |          `/tf time`           | Allows viewing your own fly time.                                                  |
|              `tempfly.pay` |      `/tf pay [player]`       | Allows players to pay other players with their fly time[<sup>1</sup>](#footnote1). |
|             `tempfly.shop` |          `/tf shop`           | Opens the TempFly shop GUI. (if enabled)                                           |
|             `tempfly.help` |          `/tf help`           | Displays the TempFly Help menu.                                                    |
| `tempfly.time.display.self |    `/tf display [on/off]`     | Toggles the ActionBar fly timer.                                                   |

## Extras
These you can grant to your players for extra perks.
|                   Permission |         Command         | Description                                                                |
|                   ---------: |         :-----:         | :----------                                                                |
|         `tempfly.speed.self` |   `/tf speed [speed]`   | Allows players to set their own fly speed.                                 |
|             `tempfly.trails` |      `/tf trails`       | Opens the Particle Trail GUI.                                              |
| `tempfly.trails.remove.self` |                         | Allows players to remove their own trail.                                  |
|    `tempfly.trails.set.self` |                         | Allows players to set their own trail.                                     |
|   `tempfly.trail.[particle]` |                         | Gives players access to a specific trail[<sup>2</sup>](#footnote2).        |
|           `tempfly.infinite` |                         | Grants players infinite flight, regardless of how much fly time they have. |
|    `tempfly.infinite.toggle` | `/tf infinite [on/off]` | Allows players to toggle between their infinite flight and fly times.      |

## Staff
These permissions you can grant your staff to help manage flight.
|                                   Permission |            Commands             | Description                                                       |
|                                   ---------: |            :------:             | :----------                                                       |
|                           `tempfly.toggle.*` |                                 | Grants toggling flight of both self and others.                   |
|                       `tempfly.toggle.other` |     `/tf toggle [player]`       | Grants toggling flight of others.                                 |
|                            `tempfly.speed.*` |                                 | Grants changing fly speed of both self and others.                |
|                        `tempfly.speed.other` |  `/tf speed [speed] [player]`   | Grants changing fly speed of others.                              |
| `tempfly.speed.region.[region_name].[speed]` |                                 | Allows limiting the fly speed in certain regions.                 |
|   `tempfly.speed.world.[world_name].[speed]` |                                 | Allows limiting the fly speed in certain worlds.                  |
|                             `tempfly.time.*` |                                 | Allows viewing fly times for both self and others.                |
|                         `tempfly.time.other` |      `/tf time [player]`        | Allows viewing fly times for others.                              |
|                        `tempfly.max.[group]` |                                 | Defines the maximum fly time for a group. This should be defined in your config under `time`. |
|                              `tempfly.set.*` |                                 | Grants adding, removing, or setting a player's fly time.          |
|                                `tempfly.set` |   `/tf set [player] [amount]`   | Grants setting a player's fly time to a specific value.           |
|                               `tempfly.give` |  `/tf give [player] [amount]`   | Grants adding to a player's current fly time.                     |
|                            `tempfly.giveall` |     `/tf giveall [amount]`      | Grants adding to all players' fly times.                          |
|                             `tempfly.remove` |  `/tf remove [player] [amount]` | Grants removing some of a player's current fly time.              |
|                             `tempfly.bypass` |                                 | Grants bypassing flight requirements.                             |
|                      `tempfly.bypass.toggle` |                                 | Allows toggling flight bypass.                                    |
|                             `tempfly.reload` |           `/tf reload`          | Reloads the TempFly plugin.                                       |
|                      `tempfly.bonus.[group]` |                                 | Gives fly time bonuses to a group. This should be defined in your config under `bonus`. |
|                           `tempfly.trails.*` |                                 | Grants ability to set and remove trails for both self and others. |
|                `tempfly.trails.remove.other` |   `/tf remove_trail [player]`   | Grants ability to remove trails of others.                        |
|                   `tempfly.trails.set.other` |   `/tf trail [player] [trail]`  | Grants ability to set trails of others.                           |
|                         `tempfly.help.admin` |            `/tf help`           | Displays the admin help menu.                                     |
|                              `tempfly.admin` |                                 | Grants access to Admin Help Menu, Reload, Bypass, and Infinite Flight. |
|                                  `tempfly.*` |                                 | Grants all Tempfly permissions. Default: OP                       |
|                     `tempfly.time.display.*` |                                 | Grants ability to toggle own and other player's flight timers. Default: OP |
|                 `tempfly.time.display.other` | `/tf display [on/off] [player]` | Toggles the ActionBar flight timer of another player. Default: OP |


## Footnotes
<b><a name="footnote1">Paying Flight</a></b> - Players with Infinite Flight cannot pay players with the infinite time. They can only pay players with what Fly Time they have as these two times run separately. (e.g.: Steve have 3h fly time and Alex has 4h fly time. Alex also has infinite flight. Alex can only pay Steve a maximum of 4h fly time.)

<b><a name="footnote2">Trail Particles</a></b> - Servers using old versions of Spigot will need to use the [Effect list](https://helpch.at/docs/1.8/org/bukkit/Effect.html) for trails. For newer versions, use the [Particle list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html).