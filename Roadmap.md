### IDE development(Code easy web)
This will turn possible we construct a struct in JSON used by code easy extension to generate the node js code
> For that we need:

* [**Flow editor**](https://github.com/code-easy-platform/code-easy-web/wiki/Flow-editor)
  * [x] List of logic items like a flow
  * [x] It is possible to drop a item in the board
  * [x] Drag items around the board to arrange them
  * [x] Connect items by arrows to reference items
  * [x] For ACTION items, customizable icons are allowed
  * [x] For each item it is possible to indicate errors in red
  * [x] For each item it is possible to indicate warnings in yellow
  * [x] For each item it is possible to indicate that the item is selected
  * [x] Selection area
  * [x] Toolbar
    * [x] List of logic items that can be dropped on the editor board

* [**Tree manager**](https://github.com/code-easy-platform/code-easy-web/wiki/Tree-manager)
  * [x] List of resources in tree view
  * [x] Drag and drop resources between tree items or others components
  * [ ] Reorder items
  * [x] Indicates that an item is selected
  * [x] Indicates that an item is being edited
  * [x] Icons to expand items
  * [x] Custom icons for each item
  * [x] Select over a item can be disabled
  * [x] Double click over a item can be disabled
  * [x] Single click over a item can be disabled
  * [x] Drag over a item can be disabled
  * [x] Drop over a item can be disabled
  * [x] An item can receive a list of possible types to be dropped on it

* [**Properties editor**](https://github.com/code-easy-platform/code-easy-web/wiki/Properties-editor)
  * Fields: 
    * [x] Expression
      * [ ] Mapping objects to more fields
      * [ ] Mapping lists allowing manual add items in current list 
    * [x] Number
    * [x] Simple string
    * [x] Big string
    * [x] Full big string
    * [x] Selection
    * [x] Selection yes/No
    * [x] View only
    * [x] Boolean(Switch)
    * [x] Binary
    * [x] Assign
  * [x] Group of fields
  * [x] Errors indications
  * [x] Warnings indications
  * [x] Focus on render configured

* **Modal**
  * [x] Re-sizable
  * [ ] Custom footer content
  * [x] Draggable
  * [x] Maximizable

* **Home page**
  * [x] List of projects
    * [x] Search project by name
    * [x] Delete projects
  * [x] List of recently opened projects
  * [x] Configurations
  * [x] Import or export projects
  * [x] Add new project

* **Tabs manager**
  * [x] List of tabs tabs
    * [x] Close button
    * [x] Center click with mouse to close tab
  * [x] Mouse scroll to reveal more tabs when you have many tabs opened

* **Context menu**
  * [x] List of actions when you right click in some thing
  * [x] Options in the list
    * [x] Disabled options
    * [x] Line separator between options
    * [ ] Sub-items

* **Output panel**
  * Problems
    * [ ] Double click in a problem to open it
    * [x] Group problems by actions, routers or something
  * Output
   * [ ] Show history of interaction with the code easy extension
  * Notifications
    * [ ] Something that is important to be notified

* **Basic audit for almost all items**
  * [x] It will keep you a basic summary of the things that are changed

### Native cross platform application(Code easy extension)
This will generate and run the code in the user device

