## Configuration
The following is the **config.yml** file for [Version 2.2.0](https://github.com/axelrindle/Broadcaster-Plugin/releases/tag/v2.2.0):

```yaml
# # # # # # # # # # # # # # # # # # #
#                                   #
#     Broadcaster configuration     #
#                                   #
# # # # # # # # # # # # # # # # # # #

# Broadcast specific options
Cast:

  # The prefix for all messages (e.g. "&b[&3Info&b] >" )
  Prefix: "&b[&3Info&b] > "

  # The interval in which the messages should be broadcasted.
  # Value in seconds (60 = 1 minute)
  Interval: 5

  # Should the Broadcast automatically start on server startup?
  OnServerStart: true

  # Do the players need to have permission to see messages?
  NeedPermissionToSee: false

  # Whether to broadcast the messages in a random order.
  Randomize: false
  
  ### NEW WITH v2.2.0 ###
  # Whether to pause the broadcast when no players are online.
  PauseOnEmptyServer: false
  ### ### ### ### ### ###

# Messages moved to files in lang/ directory

# Placeholders for symbols.
# Define as many as you want.
# Predefined are:
#   %n - New Line (\n)
#   %online_players% - How many players are online
#   %max_players% - Server player limit
Placeholders:
  - ["<3", "❤"]
  - ["[*]", "★"]
  - ["[**]", "✹"]
  - ["[p]", "●"]
  - ["[v]", "✔"]
  - ["[+]", "♦"]
  - ["[++]", "✦"]
  - ["[x]", "█"]
  - ["[/]", "▌"]
```