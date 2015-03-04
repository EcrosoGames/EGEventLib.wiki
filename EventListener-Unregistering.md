To unregister an `EventListener`, use `EventManager.unregisterEventListener(Class<? extends EventListener> listenerClass)`. Similar to unregistering an `Event`, the `EventHandlers` will still be cached if the `EventListener` is later added again to decrease load.

To unregister:

    // Say an instance of MyEventListener is registered.
    EventManager.unregisterEventListener(MyEventListener.class);

***
**[[Last Page: EventListener Registering|EventListener-Registering]] . . . [[Next Page: EventHandler|EventHandler]]**