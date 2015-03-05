It's very simple to use the `EventHandler`. The `EventHandler` is an annotation that should be used to annotate methods. Any class that has `EventHandler` annotations annotating method should `implement EventListener`.

    @EventHandler
    public void myEvent(MyEvent event) {
        // code here.
    }

Also, the `EventHandler` has three Priorities: `Low`, `Normal`, and `High`. The default priority is `Normal`. To change the priority, simply use parenthesis after your annotation and put the wanted event type, so if I wanted it to be low:

    @EventHandler(EventPriority.Low)

A great thing to note is that the method that the `EventHandler` annotates MUST have one parameter, and it is to be the `Event` that you're wanting to handle. In this case, it was `MyEvent`. If you use 0 or 2+ parameters, the `EventHandler` WILL NOT register the method.
***
**[[Last Page: EventHandler|EventHandler]] . . . [[Go Home|Home]]**