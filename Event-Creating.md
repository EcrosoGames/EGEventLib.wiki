# Creating an Event Class

An Event is created by creating a Class that extends Event. It is an `abstract class` that comes with the basic information of being cancelled or not. It has no default `constructor`. It has two methods: `isCancelled()` and `setCancelled(boolean)`. It has one field: `boolean cancelled`.

For example, if I wanted to make an `Event` and call the class `MyEvent`:

    public class MyEvent extends Event ...
***
**[[Last Page: Home|Home]] . . . [[Next Page: Event Registering|Event-Registering]]**