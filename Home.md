# EGEventLib Wiki

EGEventLib is an Annotated Event Managing System. It uses Annotations to manage events. This is a library that I (Michael Musgrove) hope for developers to use.

## Creating an `Event` Class

An `Event` is created by creating a `Class` that `extends Event`.

For example, if I wanted to make `MyEvent`:

    public class MyEvent extends Event { ...

`Event` is an `Abstract Class`.

### Registering your `Event` Class

When registering your `Event` class is what makes this `Event` useful. To register, use this method in the `EventManager`:

    EventManager.registerEventClass(Class<? extends Event> eventClass);

So, since in we created an `Event` called `MyEvent`, we can register it like this:

    EventManager.registerEventClass(MyEvent.class);

### Unregistering your `Event` Class

If you every feel that there is a need to unregister your `Event` class, just call the method:

    EventManager.unregisterEventClass(MyEvent.class);