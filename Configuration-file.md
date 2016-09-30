You have to create a class which implements ConfigDataInterface for loading the params in your config.
```JAVA
public class ConfigLoader {
    // I did into an inner class for keeping a bit more organized
    public class ConfigDataStore {
        private boolean variable1;

        public void setV1(boolean v1) {
            this.variable1 = v1;
        }

        public boolean isV1() {
            return this.variable1;
        }    
    }

    @Override
    public void loadParams(FileConfiguration fc) { 
        this.setV1(fc.getBoolean("variable1"));
    }
}
```

In order to get it be loaded correctly, you have to pass an instance of "ConfigLoader" to the init method.
```JAVA
ConfigLoader cLoader = new ConfigLoader();
PluginBase.INSTANCE.init(<Your plugin instance>, cLoader);
```