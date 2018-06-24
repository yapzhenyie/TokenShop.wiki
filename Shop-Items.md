# Token Shop Items

You can simply add items by reference example. </p>
Make sure you have read the whole page before creating items.
<p> </p>

- [DisplayName](#displayname-top)
- [Material](#material-top)
- [SpawnEggs, Potions, PlayerHeads](#spawneggs-potions-playerheads-top)
- [Quantity](#quantity-top)
- [Buy-Price](#buy-price-top)
- [Sell-Price](#sell-price-top)
- [Permissions](#permissions-top)
- [Give Item](#give-item-top)
- [Commands](#commands-top)
- [Enchantments](#enchantments-top)
- [Lore](#lore-top)

<p> </p>


<p> </p>

- [Examples](#examples-top)
----

<p> </p>

## DisplayName ([top](#token-shop-items))
```
# The displayName of the item.
# Leave it blank, if you want to display the default name of that item.
DisplayName: '&eStone'
```

## Material ([top](#token-shop-items))
```
# The material of the item.
# Material Format: [Material ID]:[Material Data]
# Skull Head Format: head:[texture]
Material: '1:0'
```

## SpawnEggs, Potions, PlayerHeads ([top](#token-shop-items))
* SpawnEggs
```
# The material of the item.
# Material Format: [Material ID]:[Material Data]
# https://minecraftitemids.com/types/spawn-egg
Material: '383:92'
```

* Potions
```
# The material of the item.
# Material Format: [Material ID]:[Material Data]
# https://minecraftitemids.com/types/potion
Material: '438:8201'
```

* PlayerHeads
```
# Skull Head Format: head:[texture]
Material: 'head:eb7af9e4411217c7de9c60acbd3c3fd6519783332a1b3bc56fbfce90721ef35'
```
* How to get a player's skin texture?
You can get a player's skin texture using "Skin Texture finder".
 1) Install this software in your computer. [Link](https://www.dropbox.com/s/0kq5eelmw4vqefs/Skin%20Texture%20Finder.jar?dl=1)
 2) Type player's username or paste the "Give-Code" copied from [minecraft-heads.com](https://minecraft-heads.com).
 3) Copy the URL and paste it into the file.

Here is a sample of an URL
</p>

 http://textures.minecraft.net/texture/eb7af9e4411217c7de9c60acbd3c3fd6519783332a1b3bc56fbfce90721ef35
</p>

You just need to copy these thing as [texture].
```
eb7af9e4411217c7de9c60acbd3c3fd6519783332a1b3bc56fbfce90721ef35
```

## Quantity ([top](#token-shop-items))
```
# You can remove this if don't want to change the amount.
# Default setting is '1', if you didn't modify it.
Quantity: 32
```

## Buy Price ([top](#token-shop-items))
```
# How many tokens should be taken from player when they purchase.
# Set to 0 means player can buy this item for free.
Buy-Price: 50
```

## Sell Price ([top](#token-shop-items))
```
# How many tokens player will receive when they sell item back to shop.
# # Set to 0 means player can sell this item for free.
Sell-Price: 2
```

## Permissions ([top](#token-shop-items))
```
# Setup these infos if require permission to buy/sell this item.
Required-Permission:
  Buy-Permission:
    Enabled: true
    Permission: tokenshop.buy.building.stone
  Sell-Permission:
    Enabled: true
    Permission: tokenshop.sell.building.stone
```

## Give Item ([top](#token-shop-items))
```
# You can remove this section if you want to give player this item.
# Default setting is 'true'.
Give-Item: false
```

## Commands ([top](#token-shop-items))
```
# Execute commands when player successful purchase this item.
# You can add your own commands.
Commands:
- 'give {PLAYER} minecraft:sand 64 0'
```

## Enchantments ([top](#token-shop-items))
```
# For the enchantment ids visit http://minecraft.gamepedia.com/Enchanting
# Enchantment Format: [Enchantment ID];[Enchantment Level]
Enchantments:
- 32;5
- 34;4
```

## Lore ([top](#token-shop-items))
```
Lore:
- '&7Left-Click to buy 32 stone.'
- '&7Right-Click to sell 32 stone.'

```



## Examples ([top](#token-shop-items))
```
# You can simply add items by reference example.
Items:
  Stone:
    # The displayName of the item.
    # Leave it blank, if you want to display the default name of that item.
    DisplayName: '&eStone'
    # The material of the item.
    # Material Format: [Material ID]:[Material Data]
    # Skull Head Format: head:[texture]
    Material: '1:0'
    # You can remove this if don't want to change the amount.
    # Default setting is '1', if you didn't modify it.
    Quantity: 32
    # How many tokens should be taken from player when they purchase.
    Buy-Price: 50
    # How many tokens player will receive when they sell item back to shop.
    Sell-Price: 2
    # Setup these infos if require permission to buy/sell this item.
    Required-Permission:
      Buy-Permission:
        Enabled: true
        Permission: tokenshop.buy.building.dirt
      Sell-Permission:
        Enabled: true
        Permission: tokenshop.sell.building.dirt
    Lore:
    - '&7Click to buy 32 stone.'
  Grass:
    Material: '2:0'
    Quantity: 32
    Buy-Price: 65
    Sell-Price: 5
  Sand:
    Material: '12:0'
    Quantity: 64
    Buy-Price: 55
    Sell-Price: 3
    # You can remove this section if you want to give player this item.
    # Default setting is 'true'.
    Give-Item: false
    # Execute commands when player successful purchase this item.
    # You can add your own commands.
    Commands:
    - 'give {PLAYER} minecraft:sand 64 0'
  Oak:
    Material: '17:0'
    Quantity: 5
    # Set to 0 means player can buy this item for free.
    Buy-Price: 0
    # Set to 0 means player can sell this item for free.
    Sell-Price: 0
  Santa:
    DisplayName: '&eSanta Head'
    # Skull Head Format: head:[texture]
    Material: 'head:7d6b32a9412fc12bf458f14368b1969c0bc913d3027fb66e11a4baf28398ad'
    Quantity: 1
    Buy-Price: 50
Iron-Sword:
    Material: '267:0'
    Quantity: 1
    Buy-Price: 300
    Enchantments:
    - 16;3
    - 19;2
    - 20;1
```

Go to the [top](#token-shop-items) of the page
