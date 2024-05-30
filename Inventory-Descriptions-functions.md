Inventory Descriptions is one of exclusive/standalone feature from Pudding & Wakaba. Before Item Reminder is reworked in EID, Inventory Descriptions were used for held passive items and item wisps.

# Descriptions for Inventory Descriptions

## Adding player descriptions
```lua
local playerType = player:GetPlayerType()
EID:addEntity(InvDescEIDType.PLAYER, InvdescEIDVariant.DEFAULT, playerType, "PlayerName", "Player Descriptions", "en_us")
```

## Adding curse descriptions
```lua
local curse = 1 << (Isaac.GetCurseIdByName("Curse of Flames!") - 1)
EID:addEntity(InvDescEIDType.CURSE, InvdescEIDVariant.DEFAULT, curse, "CurseName", "Curse Descriptions", "en_us")
EID:AddIconToObject(InvDescEIDType.CURSE, InvdescEIDVariant.DEFAULT, curse, "CurseCustom")
```

# Defaults and Blacklists

## Adding/removing defaults

### InventoryDesctriptions:addDefault(category, target, entry)

### InventoryDesctriptions:removeDefault(category, target, entry)

## Adding/removing blacklists

### InventoryDesctriptions:addBlacklist(category, target, entry)

### InventoryDesctriptions:hasBlacklist(category, target, entry)

### InventoryDesctriptions:removeBlacklist(category, target, entry)

# Managing with Entries

## Entry Structure

An description entry consists following values : 

```lua
local entries = {
    {
        Type = 5,
        Variant = 100,
        SubType = 182,
    }
}
```
This list consists of single entry that shows in list.

## Loading predefined entries

### InventoryDesctriptions:getPlayers()

### InventoryDesctriptions:getDefaults()

### InventoryDesctriptions:getCurses()

### InventoryDesctriptions:getHeldActives()

### InventoryDesctriptions:getHeldCards()

### InventoryDesctriptions:getHeldPills()

### InventoryDesctriptions:getPassives()

### InventoryDesctriptions:getTrinkets()

### InventoryDesctriptions:getItemWisps()

## Creating/Showing custom entries

### InventoryDesctriptions:showEntries(entries `InvDescEntry[]`, listType? `"list" or "grid"`, stopTimer? `boolean = true`, listOnly? `boolean = true`)

### InventoryDesctriptions:ResetEntries()

## Retriving current entries

### InventoryDesctriptions:CurrentEntries()

# Callbacks

