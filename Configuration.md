# TokenShop Configuration

Here you can find the default config of TokenShop.
- [Sample Config](#tokenshop-sample-config)


----




### TokenShop Sample Config
```
# This option allows you to set where
# player's data do you want to save.
# 
# Storages: 'file', 'mysql', 'coins-jasperjh', 'coinsapi', 'playerpoints', 'vault'.
# 
# If you enable mysql, you need to setup MySQL infos.
Tokens:
  Storage: file
  MySQL:
    hostname: localhost
    username: root
    database: minecraft
    port: '3306'
    password: password

# The shop item settings.
Shop-Item:
  # The name of the item.
  Name: '&aToken Shop'
  # The material of the item.
  Material: '371:0' 
  # Slot: 0-8
  Slot: 8
  # Should give player shop item when they join the server?
  Give-On-Join: true
  # Set to true allows player to move shop item to another slot.
  Able-To-Move: false
  Lore:
  - '&7Tokens: &b{TOKENS}'
  - ''
  - '&7You can buy items and sell'
  - '&7items here!'

#Player has a chance to get tokens by playing on the server.
Tokens-Reward:
  Enabled: true
  Chance: 60
  Play-Time:
    Hours: 1
    Minutes: 0
    Seconds: 0
  Tokens:
    Min: 4
    Max: 8
  Message: '&eYou get &b{TOKENS} &etokens by playing on this server.'

# Player shop settings.
Player-Shop-Settings:
  # The lowest price that player can sell items in their shop.
  Lowest-Price: 5
  # The highest price that player can sell items in their shop.
  Highest-Price: 1000000
  # Reopen GUI menu after player purchase item?
  Reopen-GUI-Menu-After-Purchase: true
  # Prevent player add items while in creative mode.
  Prevent-Creative-Mode: true
  # The expire item of shop item?
  Item-Expire-Time:
    Hours: 12
  # The items that not allow player to sell on their shop.
  # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
  # Material Format: [Material]:[Material Data]
  Blacklist-Items:
  - ARROW
  - ANVIL
  - BOAT
  - STONE:1
  - STONE:2

# List of the worlds where players can access token shop.
Enabled-Worlds:
- world
- world_nether
- world_the_end

Permission:
  # When player doesn't have the permission of that category.
  No-Permission-To-Browse-Category:
    # Should close GUI menu when player selected 
    # a item which he doesn't have the permission.
    Close-GUI-Menu-After-Select: true
    Send-Message:
      Enabled: true
      Message: '{PREFIX}&cYou don''t have the required permission {PERMISSION} to browse this category!'
    # Set to true, will play sound 
    # when player select the item.
    # 
    # Sounds: https://github.com/OnlyNoobDied/TokenShop/wiki/Sounds
    Play-Sound:
      Enabled: true
      Sound: ENTITY_ENDERMEN_TELEPORT
  # When player doesn't have the permission to buy item.
  No-Permission-To-Buy:
    # Should close GUI menu when player selected 
    # a item which he doesn't have the permission.
    Close-GUI-Menu-After-Select: true
    Send-Message:
      Enabled: true
      Message: '{PREFIX}&cYou don''t have the required permission to buy &b{ITEM}&c!'
    # Set to true, will play sound 
    # when player select the item.
    # 
    # Sounds: https://github.com/OnlyNoobDied/TokenShop/wiki/Sounds
    Play-Sound:
      Enabled: true
      Sound: ENTITY_ENDERMEN_TELEPORT
  # When player doesn't have the permission to sell item.
  No-Permission-To-Sell:
    # Should close GUI menu when player selected 
    # a item which he doesn't have the permission.
    Close-GUI-Menu-After-Select: true
    Send-Message:
      Enabled: true
      Message: '{PREFIX}&cYou don''t have the required permission to sell &b{ITEM}&c!'
    # Set to true, will play sound 
    # when player select the item.
    # 
    # Sounds: https://github.com/OnlyNoobDied/TokenShop/wiki/Sounds
    Play-Sound:
      Enabled: true
      Sound: ENTITY_ENDERMEN_TELEPORT
  Has-Permission-To-Buy:
    Close-GUI-Menu-After-Select: false
    Play-Sound:
      Enabled: true
      Sound: ENTITY_PLAYER_LEVELUP
  Has-Permission-To-Sell:
    Close-GUI-Menu-After-Select: false
    Play-Sound:
      Enabled: true
      Sound: ENTITY_PLAYER_LEVELUP
  # When player doesn't have the permission to open player shop menu.
  No-Permission-To-Open-Player-Shop:
    Send-Message:
      Enabled: true
      Message: '{PREFIX}&cYou don''t have permission to open player shop.'
    Play-Sound:
      Enabled: true
      Sound: ENTITY_ENDERMEN_TELEPORT

# When player clicks 'Go Back' button will execute these commands.
# If you enabled this option, it won't open the main menu of token shop.
# Variables: {PLAYER}
Back-To-Main-Menu:
  Execute-Commands:
    Enabled: false
    Commands:
    - say {PLAYER}

# Set to true will fill the blank slots of inventories with the item you set.
Fill-Empty-Slot-With-Item:
  Enabled: false
  Material: '160:15'

# Check for updates if you set to true.
Check-Update: true

# Do not edit this.
Config-Version: 1.0.2
``` 

Go to the [top](#tokenshop-configuration) of the page