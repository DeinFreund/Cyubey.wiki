`Inventory`:
<br\>The Inventory is a Script attached to the Player GameObject which manages item access from and to it.
<br\>Every change is automatically display with the UI GameObject `Grid` and `Bar`. 
*  `AddItem(int id, int amount): int`
<br\>Adds `amount` occurrences of an Item with ID `id`. Returns number of failed insertions (Inventory is full).
*  `RemoveItem(int id, int amount): int`
<br\>Removes `amount` occurrences of an Item with ID `id`. Returns number of failed removals (Not enough Items to remove).
*  `CountItem(int id): int`
<br\>Counts and returns occurrences of Item with ID `id`.
