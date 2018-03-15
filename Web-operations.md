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