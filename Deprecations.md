# Deprecations

Backwards compatibility is really important to scientists. Thus, now that Treemaker's v1.0 release is out, things will not be removed (as a general guideline), but merely deprecated-- as in, a warning will be printed out if you try to use them in a plugin or config file. This page tracks all deprecated features and explains what you should do instead.

## Treemaker v1.1: makeCuts method.

As of Treemaker v1.1, the ```makeCuts``` method in plugins has been deprecated. The ```analyze``` method now takes an extra argument, ```cutArray```, and returns a tuple of ```variables, cutArray```.

The old way of doing things is still supported, but to upgrade your plugins and silence the error, you just need to change this:

```def analyze(event, variables, labels, isData):```

to:

```def analyze(event, variables, labels, isData, cutArray)```

and the return statement at the end:

```    return variables```

To this:

```    return variables, cutArray```

Any filling of cut objects should now happen in the ```analyze``` method instead of ```makeCuts```. Then delete ```makeCuts``` to silence the message.