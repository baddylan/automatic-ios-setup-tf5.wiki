Tinyfugue 5 highlighting
========================

The way tf5 handles highlighting is that when they're saved, they end up being written to /home/ish/tf-dir/hilite.tf. As a result, the file can be edited directly as well.

It takes advantage of regular expression for making matches when `-mregexp` is set on it, which I recommend for more precise control of matches.

Examples
--------
An example, which I happen to personally use in a slightly modified form, looks like this:

```
/def -Fp1 -aBCrgb540 -mregexp -t'^Somewhere.*muck,\\s[\\w.\'-]+\\shas\\s(dis|re)?connected\\.\\s?$'
```

This example creates a highlight that's bold yellow, and will match any of the
following:

```
Somewhere on the muck, Character has connected.
Somewhere on the muck, Character has reconnected.
Somewhere on the muck, Character has disconnected.
```

Or for the one I'm using there's also this version.

```
/def -Fp1 -aBCrgb540 -mregexp -t'^Somewhere.*muck,\\s[\\w.\'-]+\\shas\\s(dis|re)?connected\\sat\\s[0-9]+\\:[0-9]+\\:[0-9]+\\.\\s?$'
```

It triggers for these matching lines:

```
Somewhere on the muck, Character has connected at 15:40:32.
Somewhere on the muck, Character has reconnected at 15:40:32.
Somewhere on the muck, Character has disconnected at 15:40:32.
```
Note: For this to work, please make sure to do `@set me=/_prefs/con_announce_fmt:Somewhere on the muck, %n has %v at %t.` on the muck.