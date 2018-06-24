# Shop Items

You can simply add items by reference example.
Make sure you have read the whole page before creating items.
<p> </p>

- [DisplayName](#displayname-top)
- [Material](#material)
- [SpawnEggs, Potions, PlayerHeads](#spawneggs-potions-playerheads)
- [Quantity](#quantity)
- [Buy-Price](#buy-price)
- [Sell-Price](#sell-price)
- [Permissions](#permissions)
- [Give Item](#give-item)
- [Commands](#commands)
- [Enchantments](#enchantments)
- [Lore](#lore)

----

<p> </p>

## DisplayName ([top](#shop-items))
```
# The displayName of the item.
# Leave it blank, if you want to display the default name of that item.
DisplayName: '&eStone'
```

## Material
```
# The material of the item.
# Material Format: [Material ID]:[Material Data]
# Skull Head Format: head:[texture]
Material: '1:0'
```

## SpawnEggs, Potions, PlayerHeads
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

## Quantity
```
# You can remove this if don't want to change the amount.
# Default setting is '1', if you didn't modify it.
Quantity: 32
```

## Buy Price
```
# How many tokens should be taken from player when they purchase.
# Set to 0 means player can buy this item for free.
Buy-Price: 50
```

## Sell Price
```
# How many tokens player will receive when they sell item back to shop.
# # Set to 0 means player can sell this item for free.
Sell-Price: 2
```

## Permissions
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

## Give Item
```
# You can remove this section if you want to give player this item.
# Default setting is 'true'.
Give-Item: false
```

## Commands
```
# Execute commands when player successful purchase this item.
# You can add your own commands.
Commands:
- 'give {PLAYER} minecraft:sand 64 0'
```

## Enchantments
```
# For the enchantment ids visit http://minecraft.gamepedia.com/Enchanting
# Enchantment Format: [Enchantment ID];[Enchantment Level]
Enchantments:
- 32;3
- 34;2
```

## Lore
```
Lore:
- '&7Left-Click to buy 32 stone.'
- '&7Right-Click to sell 32 stone.'

```
