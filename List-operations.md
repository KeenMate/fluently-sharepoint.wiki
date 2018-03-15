# Loading list information
```c#
op.LoadList("List #1") // This also selects the list for further operations
```

# Selecting list to operate on
```c#
op.SelectList("List #1") // Now you can manipulate the list
```

# Retrieve all items
```c#
// You have to choose list to operate on using LoadList or SelectList first
var data = op.GetItems(); // Returns ListItemCollection
```

# Retrieve items using CAML query
```c#
var data = op.GetItems("<Query><Where><Eq><FieldRef Name='Group'/><Value Type='Text'>Managers</Value></Eq></Where></Query>");
```

# Deleting column
```c#
op.DeleteColumn("Note")
  .Execute();
```