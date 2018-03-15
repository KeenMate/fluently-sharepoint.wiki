# Load list information
```c#
// Load basic information
op.LoadList("List #1") // This also selects the list for further operations
  .Execute(); // Don't forget to execute to actually load the data

// Use custom loader
op.LoadList("List #1", (context, list) => context.Load(list, l => l.EventReceivers))
  .Execute();
```

# Select list to operate on
```c#
op.SelectList("List #1") // Now you can manipulate the list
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