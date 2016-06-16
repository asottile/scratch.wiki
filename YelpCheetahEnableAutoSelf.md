This refers to: https://github.com/Yelp/yelp_cheetah/ and the setting `enable_auto_self` introduced in [v0.15.2](https://github.com/Yelp/yelp_cheetah/#0152) and defaulted to `False` in [v0.17.0](https://github.com/Yelp/yelp_cheetah/#0170) and scheduled for removal in 0.18.0.

## Variable lookup in various versions of yelp_cheetah

To fully understand the change we must analyze what `$foo` means.  For historical context (though it's not entirely relevant to this discussion) let's look at the original behaviour and how that has changed over time.

### v0.0.0

`$foo.bar` may invoke autocall and autokey, meaning it could mean any of the following things:
- `foo.bar`
- `foo().bar`
- `foo.bar()`
- `foo().bar()`
- `foo['bar']`
- `foo()['bar']`
- `foo['bar']()`

`$foo` attempted the following lookup to find `foo`:
- `locals()`
- "the search list"
    - "cheetah globals"
    - `self`
    - the template namespace(s)
- `globals()`
- `builtins`

This had notable problems:
- template environment variables had higher precedent than globals / builtins

### v0.4.0

"cheetah globals" were eliminated from the "search list"

### v0.6.0

The "search list" was moved to be last in lookup.

`$foo` now attempts the following to look up variables:
- `locals()`
- `globals()`
- `builtins`
- "search list"
    - `self`
    - template namespace(s)

You'll notice that the beginning of that lookup is identical to python lookup \o/

### v0.7.0
When possible, the python lookup above was optimized statically.  When python lookup is detected correctly, `$foo` now only refers to `self.foo` or (find the first namespace which has a `'foo'` key and return the value in that namespace)

### v0.11.0
Autocall / autokey are removed.  The search "list" is now a single namespace.

`$foo.bar` is now either `self.foo.bar` or `NAMESPACE['foo'].bar`

### v0.18.0 (future)
`enable_auto_self` is removed.  `$foo.bar` is now unambiguously `NAMESPACE['foo']`

## Lookup and how it pertains to auto-self

For the sake of discussion, we'll refer to the "current" lookup as the lookup in version 0.15.2.

### Statically determined lookup

Most cases when the variable is in locals / globals / builtins the variable statically optimized to just be a python literal:

```cheetah
#py x = 1
$x
```

In this case, the compiler detects that `x` is a local variable and doesn't emit the lookup function in the source:

```python
        # [[snip]]
        x = 1 # generated from line 1, col 1.
        _v = x # u'$x' on line 2, col 1
        if _v is not NO_CONTENT: self.transaction.write(self._CHEETAH__currentFilter(_v)) # generated from line 2, col 1.
        # [[snip]]
```

### Dynamically determined lookup

When it cannot determine statically, it emits the lookup function:

```cheetah
$x
```

compiles to

```
        # [[snip]]
        _v = VFFSL("x", locals(), globals(), self, NS) # u'$x' on line 1, col 1
        if _v is not NO_CONTENT: self.transaction.write(self._CHEETAH__currentFilter(_v)) # generated from line 1, col 1.
        # [[snip]]
```

The function (`VFFSL`) which performs lookup is called `value_from_frame_or_search_list`.

It tries the various namespaces from left to right until it finds a match (with `builtins` in-between `globals()` and `self`).  We'll only be discussing the interesting cases when it has been properly optimized.

#### Variables on `self`

```cheetah
#def foo(): test

$foo()
```
It will perform the following:
- check `locals()` (miss)
- check `globals()` (miss)
- check `builtins` (miss)
- check `self` (hit)

So for any variable on `self`, it must perform a function call (`VFFSL`) and 4 lookups before finding the variable.

#### Variables in the namespace

```cheetah
$x
```

It will perform the following:
- check `locals()` (miss)
- check `globals()` (miss)
- check `builtins` (miss)
- check `self` (miss)
- check `NAMESPACE` (hit)

So for any variable in the `NAMESPACE`, it must perform a function call (`VFFSL`) and 5 lookups before finding the variable.

### Under `enable_auto_self = False`

### Variables on self

With auto-self disabled, one must write `$self.foo()` to refer to a template defined function.

```cheetah
#def foo(): test
 
$self.foo()
```

Here the lookup is optimized since `self` is known to be a local variable so it just does python lookup.

#### Variables in the namespace

Variable lookup for namespace variables looks similar to under auto-self with one minor change:

```cheetah
$x
```
- `locals()` (miss)
- `globals()` (miss)
- `builtins` (miss)
- NAMESPACE (hit)

This performs 1 function call (`VFFSL`) and 4 lookups (avoids one lookup since `self` is no longer attempted)

## Improvements

auto-self:
- `x` on `self`: lookup requires 1 function call and 4 lookups
- `x` in namespace: lookup requires 1 function call and 5 lookups

no-auto-self:
- `x` on `self`: lookup is avoided (statically optimized out)
- `x` in namespace: lookup requires 1 function call and 4 lookups

## Migrating

0.15.2 introduces a setting to enable the new behaviour (similar to a `__future__` import in python).

You can opt in to the old behaviour (and allow gradual migration) by adding the following to the top of a template:

```cheetah
#compiler-settings
enable_auto_self = True
#end compiler-settings
```

To check a template for being trivially converted (if it doesn't do any terrible magic!) use [this](https://gist.github.com/asottile/296cd1dcafc40d880426b9baafed5361).

During the migration period, you should not add this to new templates.

"Fixing" templates which have this is relatively simple.  Let's consider the general cases in the following example:

base.tmpl (a template which is `#extend`ed by other templates):
```cheetah
#compiler-settings
enable_auto_self = True
#end compiler-settings


#attr base_attr = 'hello from base_attr'

#def base_method(): hello from base_method
```

extending.tmpl (a template which `#extend`s the base template):
```cheetah
#compiler-settings
enable_auto_self = True
#end compiler-settings

#extends base

#implements respond


#attr extending_attr = 'hello from extending_attr'

#def extending_method(): hello from extending_method

## These are defined in the base template
$base_attr
$base_method()

## These are defined in this template
$extending_attr
$extending_method()

## This one is passed via the cheetah namespace
$some_variable_thats_passed_in
```

In this example, converting the base template is trivial!  It doesn't do any variable lookup at all!

```diff
--- base.tmpl	2016-06-15 11:36:10.848121376 -0700
+++ base.tmpl.fixed	2016-06-15 11:36:23.495749849 -0700
@@ -1,8 +1,3 @@
-#compiler-settings
-enable_auto_self = True
-#end compiler-settings
-
-
 #attr base_attr = 'hello from base_attr'
 
 #def base_method(): hello from base_method
```

Converting the extending template is also pretty easy.  Simply convert any variables that were `attr` or `def` (on either the template itself or any base classes) to explicitly use `self.{thatvariable}`:

```diff
--- extending.tmpl	2016-06-15 12:13:02.339529337 -0700
+++ extending.tmpl.fixed	2016-06-15 12:13:16.655113025 -0700
@@ -1,7 +1,3 @@
-#compiler-settings
-enable_auto_self = True
-#end compiler-settings
-
 #extends base
 
 #implements respond
@@ -12,12 +8,12 @@
 #def extending_method(): hello from extending_method
 
 ## These are defined in the base template
-$base_attr
-$base_method()
+$self.base_attr
+$self.base_method()
 
 ## These are defined in this template
-$extending_attr
-$extending_method()
+$self.extending_attr
+$self.extending_method()
 
 ## This one is passed via the cheetah namespace
 $some_variable_thats_passed_in
```