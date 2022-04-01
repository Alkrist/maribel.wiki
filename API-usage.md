# Event Handlers
Many processes are carried through events. Events allow us to refer to far parts of the code unrelated to the core and do necessary stuff whenever the event is fired. Event can be called under some conditions, for example **PostInitializationEvent** is called on PostInit stage. When the Event is called, all of the (registered) listeners are checked for the corresponding methods marked as **@EventHandler**. Hence, we can do multiple actions from multiple classes that are tagged as **Listeners** for one single event.

### To make an Event Listener,
we need to do 3 essential steps:
1. Create a class that implements **Listener**
2. Add methods marked as **@EventHandler** and which receive a specific event as argument. Otherwise, this will be just blank listener.
3. Register this class in **MaribelRegistry** _EventManager.registerEvents(new EventSubclass(), Owner.class);_

Example:
```
public class MyListener implements Listener{
     @EventHandler
     public void onSomeEvent1(SomeEvent1 event){
     ...do something
     }

     @EventHandler
     public void onSomeEvent2(SomeEvent2 event){
     ...do something else
     }
}
```

## To make a new Event,
we have to make a class, that extends **Event** and create a handler list inside. The class have to contain 2 very similar methods,
```
public class MyEvent extends Event{
        private static final HandlerList handlers = new HandlerList();
	
	@Override
	public HandlerList getHandlers() {
		return handlers; 
	}

	public static HandlerList getHandlerList() {
		return handlers;
	}
}
```
Later on, the event can be fired from basically anywhere using