# Load webs
*Loads all sub-webs of currently selected web*
```c#
op.LoadWebs()
  .Execute();
```

# Load web
*This also sets loaded web as the one to operate on*
```c#
op.LoadWeb("Dashboard")
  .Execute();
```

# Select web
```c#
op.SelectWeb("Dashboard"); // Now you can operate on the selected web
```

# Add web
```c#
// Default template
op.CreateWeb("Customers", "customers") // URL is relative to current web
  .Execute();

// Using custom template
op.CreateWeb("Customers", "customers", "CustomersTemplate")
  .Execute();
```

# Delete web
```c#
op.SelectWeb("Customers")
  .DeleteWeb()
  .Execute();
```

# Create list
```c#
// Using predefined templates
op.CreateList("Documents", ListTemplate.DocumentLibrary)
  .Execute();

// Using custom template name
op.CreateList("Tasks", "Custom tasks")
  .Execute();
```

# Delete list
```c#
op.DeleteList("List #1")
  .Execute();
```