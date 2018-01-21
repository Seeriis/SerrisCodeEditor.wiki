# TabsManager API documentation


``` javascript
//Access to TabsManager with sceelibs.tabsManager
var tabsManager = sceelibs.tabsManager;
```

### **Classes**
- [TabsManager](#tabsmanager)
- [Tab](#tab)
- [TabIDs](#tabids)

### **Enumerations**
- [ContentTypeInfos](#contenttypeinfos)

## Classes

### TabsManager
_Minimal SCEELibs version required: **0.5**_

### Tab

**Properties**

- id: **TabIDs**
> The IDs of the tab (the id of the tab and on the list)

_Minimal SCEELibs version required: **0.5**_

***

- pathContent: **string**
> The directory path of the file of the tab

_Minimal SCEELibs version required: **0.5**_

***

- tabContentType: **ContentTypeInfos**

_Minimal SCEELibs version required: **0.5**_

***

- tabType: **string**
> The type of the tab (JavaScript, HTML, C#...)

_Minimal SCEELibs version required: **0.5**_

***

- tabName: **string**
> The name of your tab

_Minimal SCEELibs version required: **0.5**_

***

- tabNewModifications: **bool**
> Indicate if the tab have modifications who was not saved

_Minimal SCEELibs version required: **0.5**_

***

- dateTabContentUpdated: **DateTimeOffset**
> The date of the last content update saved

_Minimal SCEELibs version required: **0.5**_

***

- tabDateModified: **string**

_Minimal SCEELibs version required: **0.5**_

***

**Functions**

- createTabFile() => **void**
> Create the file of the tab (with the path of the tab)

_Minimal SCEELibs version required: **0.5**_

***

- saveContentToFile() => **void**
> Save the code content of the tab to the file of the tab

_Minimal SCEELibs version required: **0.5**_

***

- getContent() => **IAsyncOperation - string -**
> Get the code content of the tab

_Minimal SCEELibs version required: **0.5**_

***

### TabIDs
_Minimal SCEELibs version required: **0.5**_

**Properties**

- listID: **int**
> The ID of the list where are the tab

_Minimal SCEELibs version required: **0.5**_

***

- tabID: **int**
> The ID of the tab on the list

_Minimal SCEELibs version required: **0.5**_

## Enumerations

### ContentTypeInfos
_Minimal SCEELibs version required: **0.5**_

Define the type of content of a tab

- 0 = **File**

> It's a file tab

- 1 = **Folder**

> It's a folder tab