## Project Structure

Vessel files end in `.v`. You can access other vessel files in various ways by assigning to the file itself, optionally specifying a name.

## Syntax

Vessel files are anonymous scopes. Usually you would define a single class within a `.v` file.

Vessel files are meant to be easy on the eyes with the possibility to minify.  Commas indicate separate statements.  Newlines also indicate separate statements, except when an "indetation block" is opened.

These are all the same
```
a, b, c

a
b, c

a, b
c

a
b
c
```

These are also the same:
```
a b c

a
  b
  c

a b
  c

a
  b
    c
```

#### config.v
```
config {
  app-name 'My Awesome App'
}
```

#### app.v
```
:config
:system.print
:..relative
snapp-http-server:'https://github.com/SnappLab/snapp-http-server'

print ('starting %s' % config.app-name)
# prints 'starting My Awesome App'
```

## Basic Template

#### app.v
```
:system

app {
  run {
    system print 'hello'
  }
}

app[] run
```
This is a basic app entry point template.  Since scope lookup is allowed to fall outside the file, this could have been written in one line:

```
system print 'hello'
```

`system` would not be found in the file and would be looked up using the following precedence:

1. File or folder called `system` in the same folder
2. File or folder called `system` in the system vessel include path
3. Package from the Vessel CDN called `system` (which would then be cached locally)
