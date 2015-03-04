# Registering your Event Class

Registering your `Event` class is what makes this `Event` useful. To register, use this method in the `EventManager`:

EventManager.registerEventClass(Class<? extends Event> eventClass);

So, since in we created an `Event` called `MyEvent`, we can register it like this:

EventManager.registerEventClass(MyEvent.class);

When an `Event` is called, if the called `Event` isn't registered, the `Logger` writes a message and cancels it.

***
**[[Last Page: Event Creating|Event-Creating]] . . . [[Next Page: Event Unregistering|Event-Unregistering]]**