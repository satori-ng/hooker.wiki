# For Hook Users

## Event discovery

First of all you have to find the events that the developer of your project provides.
If the author does not give any info about the events or they are outdated
`python -m hooker <script>` can help. It doesn't work too well, but it's a
good start. If the developer does not give any help even with `python -m hooker`,
break his balls to add some.

You can inject your code by adding your script too `HOOKER_SCRIPTS`. Either as
module path or as regular filepath:

`HOOKER_SCRIPTS=plugins.simple_hook:plugins.simple_hook_with_dependency`
is exactly the same with
`HOOKER_SCRIPTS=plugins/simple_hook.py:plugins/simple_hook_with_dependency.py`

On the other hand, regular python's `import` will work as well, but it will
not give you the flexibility to interchange modules on each run.

## Hook declaration

### The simple one

This is the simplest hook declaration.

What you need to keep in mind is that you need to know how many arguments your
hook expects.

`simple_hook.py`
```python
import hooker

@hooker.hook("on_start")
def foo(argument_1):
    print("I'll be called when crawler starts!")
    return "hello"
```

### The dependent one

This on the other hand utilizes dependencies,
`bar` function will be called AFTER `foo` function! If `foo` is not found,
hooker will throw a `HookException`!

`simple_hook_with_dependency.py`
```python
import hooker

@hooker.hook("on_start", "simple_hook")
def bar(argument_1):
    print("I'll be called when crawler starts, but after simple_hook is run")
    return "world"
```

# The one that uses previous hooks

This hook uses the magic argument `retvals`. This argument contains all the
return values of previously executed hooks in an OrderedDict:
`{<function_pointer>: <return value>}`

It also uses a list of dependencies. If you want to hook multiple events,
you can use a list of event names as well.

`retvals_with_multi_deps.py`
```python
import hooker

@hooker.hook(["on_start"], ["simple_hook", "simple_hook_with_dependency"])
def baz(argument_1, retvals):
    print(retvals)
    print("I'll be called after simple_hook and simple_hook_with_dependency")
    return "asdf!"
```