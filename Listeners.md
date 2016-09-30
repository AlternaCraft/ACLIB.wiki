You have to create an enum, which implements HandlersInterface, with all your Listeners...
```JAVA
public enum Handlers implements HandlersInterface {
    CHAT(new ChatHandler()), // Handler instance
    LOGIN(new LoginHandler()); // ...
    
    private final Listener listener;

    Handlers(Listener listener) {
        this.listener = listener;
    }

    @Override
    public Listener getListener() {
        return listener;
    }
}
```

And into your main:
```JAVA
// Pass your enum to this method
HandlersRegister.load(Handlers.class);
```