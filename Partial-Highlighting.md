Partial Highlights
==================
Partial highlights for TinyFugue. Goes in the $HOME/tf-dir folder as partial.tf.

Example
-------

Using part of my own partial.tf file I can provide some examples.

A custom color for someone I always want to notice is Arkanis. As a result, I have it highlight the name.
It is a somewhat bold, bright cyan looking color. It's color attribute is defined as: BCrgb145.

```
/def -Fp1 -P0BCrgb145 -t'(\bArkanis\b)' 
```


Almost everyone else gets the standard BCrgb035 instead. This is due to me adding `/set hilitettr=BCrgb035` to my tfrc file.

I tend to group them together like this just to not have a bunch of seperate entries. It makes it a bit cleaner.

```
/def -Fp1 -P0h -t'(\bName\b|\bName 1\b|\bName 2\b|\Name 3\b)'
```