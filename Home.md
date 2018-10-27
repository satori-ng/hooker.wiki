Yellow! This is a simple project that makes the "hooking" plugin architecture a bit easier in python.

Here, take a look:

```python
import hooker
# State your event
hooker.EVENTS.append("fire", help="This is called when the gun is fired")

# Hook your event
@hooker.hook("fire")
def cock():
    print("-> Fire was shot")

print("Gun loaded")
print("Firing")
# Fire your hooked event
hooker.EVENTS["fire"]()
```