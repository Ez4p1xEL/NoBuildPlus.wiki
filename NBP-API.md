> ## Use of NoBuildPlus API (NBPAPI)  

### Get the instance of NBPAPI
```java
NBPAPI nbp = NoBuildPlus.getInstance().getAPI();
```

```java
// This method is to check if the flag should be executed.
// If NoBuildPlus should cancel the event, return TRUE
public boolean canExecute(String world, Flags flag) {
        // Example: If you dont want the players to break.
        // Then the return value should be TRUE.
        return flag.isEnabled(world);
    }
```
