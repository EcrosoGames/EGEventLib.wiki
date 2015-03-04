When you register an `EventListener`, it puts it to use by grabbing all of the `EventHandlers` in the class and storing them, for later use.

To register an `EventListener`, use the method `registerEventListener(EventListener)` in the `EventManager` class.

    EventManager.registerEventListener(new MyEventListener());

***
**[[Last Page: EventListener Creating|EventListener-Creating]] . . . [[Next Page: EventListener Unregistering|EventListener-Unregistering]]**