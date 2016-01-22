When you're choosing a name for:

- A route in an API you're designing
- A property in a schema you're defining
- A keyword in a language you're inventing
- A variable in a function you're writing
- An identifier in a specification you're editing
- A class name in a document you're styling

If you're considering a word that has a definition in this dictionary, if your usage doesn't match one of the definitions listed for that word (or even if it matches a less-popular definition of the word), **you should pick a different word**. The fewer shades of meaning around a word, the fewer opportunities for confusion - or collisions.

Also, for senses that *are* listed in this dictionary, please *do* use one of
the words in this dictionary rather than picking a new one, so as to not reduce
the space of names available.

Importantly, only use a word if only *one* of the senses of it can be construed
as applicable in the context it is being used. For example, if you're designing
a schema to refer to items that can both be highlighted by the user, and can
be in a running or non-running state, you should not use the word "active" to
refer to one of these. Doing so would be ambiguous, and is very likely to
result in developer head-rubbing as they constantly have to visit your
documentation to confirm which sense *your* schema means it in, versus the
sense that *other* schemas they have to deal with use it in. (Average-case
scenario: see "static". Worst-case scenario: see "pointerevents".)
