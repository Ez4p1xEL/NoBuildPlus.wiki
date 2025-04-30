## Add Other Plugins Compatibilities
### Fork or download the source code
You should get the source code before adding stuff.

### Add a class
The name of the class should starts with H + abbreviation (or first three letters) of the corresponding plugin name.  
E.g. Making a class for Residence, the name of the class should be HRes  
```java
public class ClassName extends Hooks {

   // NoBuildPlus will cancel it's checking if the below functions are returning true.

    @Override
    public boolean cancel(player player) {
        // Add your code here.
        return false;
    }

    @Override
    public boolean cancel(Entity entity) {
        // Add your code here.
        return false;
    }

    @Override
    public boolean cancel(Block block) {
        // Add your code here.
        return false;
    }

    @Override
    public boolean cancel(Location loc) {
        // Add your code here.
        return false;
    }
}
```

### Pull Request!
Or use it for yourself


## Use of NoBuildPlus API (NBPAPI)  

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
