When you call an `Event` is when everything runs for the `Event`. This enables all `EventHandlers` to do as they've been waiting to do.

There are two ways to call an `Event`. The first way is without an `EventExecutor`. The method will take the parameters `(Class<? extends Event>, Object... eventArgs)`. When you're calling an `Event`, the `Object... eventArgs` should match with the parameters of the `Constructor` that you're wanting to initiate.

    EventManager.call(MyEvent.class);

If MyEvent.class has a constructor of just one `String`, it would be like so:

    EventManager.call(MyEvent.class, new String("Test"));

What will happen is all of the `EventHandlers` will do their job, but nothing else happens otherwise.

The other way is to have an `EventExecutor` in the first parameter. `EventExecutor` is a `Functional Interface`, so Lambda works with it.

    // the parameter event will be of the provided class.
    // In this case, event will be of type MyEvent.
    EventManager.call(event -> {
        // code here.
    }, MyEvent.class, new String("Test"));

But of course, you can always stick to the traditional method of an `Anonymous Inner Type`.

    EventManager.call(new EventExecutor<MyEvent>() {
        public void execute(MyEvent event) {
            // code here.
        }
    }, MyEvent.class, new String("Test"));

***
**[[Last Page: Event Unregistering|Event-Unregistering]] . . . [[Next Section: EventListener|EventListener]]**