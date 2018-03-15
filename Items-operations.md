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