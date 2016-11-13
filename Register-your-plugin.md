## Setup the library

You just need to init the library by passing a plugin instance.
```JAVA
PluginBase.INSTANCE.init(<Your plugin instance>);
```
Or, if you are going to use the default config file use this:
```JAVA
PluginBase.INSTANCE.init(<Your plugin instance>, <Config loader>);
```
It is explained in Configuration File section