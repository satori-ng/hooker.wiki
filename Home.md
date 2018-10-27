Yellow! This is a simple project that makes the "hooking" plugin architecture a bit easier in python.

Here, take a look:

```python
import hooker
# State your hook
hooker.EVENTS.append("fire", help="This is called when the gun is fired")

@hooker.hook("fire")
def cock():
    print("-> Fire was shot")

print("Gun loaded")
print("Firing")
hooker.EVENTS["fire"]()
```