The [Inventory class](https://github.com/DRincs-Productions/Inventory-System-toolkit/blob/main/game/tool/inventory.rpy#L28) is the fundamental element.


### Define an Inventory

(**code-snippets**: `DR_InventoryDefine`)

```renpy
######### DEFINE INVENTORIES ##########    
define mc_inventory_name = __("MC")
default mc_inventory = Inventory(name="[mc_inventory_name]", money=500, interest_percentage=0/100,
    inventoryItems = {
        "coin":     4,
        "sword":    1,
        "eye":      1,
        "but":      2,
        "fabric":   3,
        "yarn":     2,
    }
)
```

### Add an Item in Inventory

(**code-snippets**: `DR_Inventory_AddItemInInventory`)

```renpy
$ mc_inventory.addItem("coin", amt=1, max = 100, min = 0)
```

### Remove an Item in Inventory

(**code-snippets**: `DR_Inventory_RemoveItemInInventory`)

```renpy
$ mc_inventory.dropItem("coin", amt=1, max = 100, min = 0)
```

### Deposit Money

(**code-snippets**: `DR_MoneyDeposit`)

```renpy
$ mc_inventory.depositMoney(100)
```

### Withdraw Money

(**code-snippets**: `DR_MoneyWithdraw`)

```renpy
$ mc_inventory.withdrawMoney(100)
```