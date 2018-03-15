# Load list information
```c#
// Load basic information
op.LoadList("List #1") // This also selects the list for further operations

// Use custom loader
op.LoadList("List #1", (context, list) => context.Load(list, l => l.EventReceivers));
```

# Select list to operate on
```c#
op.SelectList("List #1") // Now you can manipulate the list
```

# Retrieve items
*You have to choose list to operate on using `LoadList` or `SelectList` first*
```c#
// All items
var data = op.GetItems(); // Returns ListItemCollection

// Filter using CAML query
var data = op.GetItems("<Query><Where><Eq><FieldRef Name='Group'/><Value Type='Text'>Managers</Value></Eq></Where></Query>");
```

# Delete items
```c#
// All items
op.DeleteItems()
  .Execute();

// Filter using CAML query
op.DeleteItems("<Query><Where><Eq><FieldRef Name='Group'/><Value Type='Text'>Employees</Value></Eq></Where></Query>")
  .Execute();
```

# Add column
```c#
op.AddColumn("Notes", FieldType.Text)
  .Execute();
```

# Modify column
```c#
// Change column type to Choice
op.ModifyColumn("Group", FieldType.Choice)
  .Execute();
```

# Delete column
```c#
op.DeleteColumn("Note")
  .Execute();
```