If you every feel that there is a need to `unregister` your Event class, just call the method:

    EventManager.unregisterEventClass(MyEvent.class);

Note that any `EventListener` objects that were still associated with the `Event` will still be cached, just in case the event will want to be added back at a later time.

***
**[[Last Page: Event Registering|Event-Registering]] . . . [[Next Page: Event Calling|Event-Calling]]**