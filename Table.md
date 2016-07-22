#Table.Concat
Returns a string containing some or all the values in a table. The values will be separated by the delimiter of your choice.

Parameters: Table, Separator, Start, End

```lua
result_string = Table.Concat({"One", "Two", "Three"}, ";", 1, 3)
```

* The result in this case will be "One;Two;Three".

#Table.Count
Returns the total number of items in a table.

```lua
result_number = Table.Count({"January", "February"})
```

* The result in this case will be 2.

#Table.Insert
Inserts an item into a numerically indexed table at a specific position.

Parameters: Table, Position, Value

```lua
mytable = {"Lainz", "Circular", "Aradeonas"}
Table.Insert(mytable, 1, "Graeme")
```

#Table.Remove
Removes an item into a numerically indexed table at a specific position.

Parameters: Table, Position

```lua
mytable = {"Lainz", "Circular", "Aradeonas"}
Table.Remove(mytable, 1)
```

#Table.Sort
Sorts the items of a numerically indexed table.

Parameters: Table, CompareFunction

```lua
mytable = {"Lainz", "Circular", "Aradeonas"}
Table.Sort(mytable, nil)
```

This is an example of a sort function:

```lua
function sorter(v1, v2)
  if (v1 > v2) then
    return true;
  else
    return false;
  end
end
```