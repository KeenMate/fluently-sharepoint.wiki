# Welcome to the FluentlySharePoint wiki!

## History, motivation, future
The original idea to create this library comes from years of experience working with CSOM. CSOM at times can be very descriptive and tedious to work with but can be quite "easily" reworked into serious of extension methods. 

Although it seems everything is now machine learning and Javascript, we at KEEN|MATE still think there is a lot of applications this library will be useful to.

The plan is to have a library that can easily save and load POCO objects to SharePoint without a need to do anything else (through the magic of .NET reflection), to be able to use CAML builder to build complex queries and retrieve already populated data models. To be able to create multiple lists, folders, items at once. Simply to make it more fun to use CSOM and SharePoint then before.

## Contents

- [Basic usage](Basic-usage)
  - [How to connect](Basic-usage#how-to-connect)
  - [Retrieve all items](Basic-usage#retrieve-all-items)
  - [Retrieve items using CAML query](Basic-usage#retrieve-items-using-caml-query)
- [List operations](List-operations)
  - [Load list information](List-operations#load-list-information)
  - [Select list to operate on](List-operations#select-list-to-operate-on)
  - [Add column](List-operations#add-column)
  - [Modify column](List-operations#modify-column)
  - [Delete column](List-operations#delete-column)
- [Items operations](Items-operations)
  - [Retrieve items](Items-operations#retrieve-items)
  - [Delete items](Items-operations#delete-items)
- [Folder operations](Folder-operations)
  - [Create folder](Folder-operations#create-folder)
  - [Delete folder](Folder-operations#delete-folder)
- [Web operations](Web-operations)
  - [Load webs](Web-operations#load-webs)
  - [Load web](Web-operations#load-web)
  - [Select web](Web-operations#select-web)
  - [Add web](Web-operations#add-web)
  - [Delete web](Web-operations#delete-web)
  - [Create list](Web-operations#create-list)
  - [Delete list](Web-operations#delete-list)
- Site operations
- [Technical details](Technical-details)
  - [Basic data loading](Technical-details#basic-data-loading)