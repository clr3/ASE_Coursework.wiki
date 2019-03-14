*  Stage 1 fixes

**_Convert Code to MCV Pattern:_**
M-V-C should be separate modules that are largely independent from each other.

**MODEL** (All our functionality classes)
- File Manager
- FoodItem
- Menu
- etc.

**VIEW** 
- GUIs

**CONTROLLER**: Handles the interactions between VIEW and MODEL
- MenuController == CustomerOrderController (Due to our design)
- OrdersManagerController

**_Staff view:_**
- Display Queue of customer Orders
- Display which staff member is working on next order
- Display details of said Order

**_`Threads:`_** in our case, the controllers might need threads.
- One order at a time should be added to the OrderManager -> LogCustomer Orders
- One staff member at a time can remove an object from the Queue

_**Log:**_
- LOG Class implementing Singleton Pattern 
-log and OrderManager should be connected