# Advanced Features

This pages documents some of Vimium's advanced features, features which aren't
immediately obvious or documented elsewhere.

## Command Options

In the *Custom key mappings* input on the options page, some commands take
additional flags or parameters which tweak their behaviour.

Any commands which accept a count prefix, can also be mapped to a key binding with an explicit count prefix.  Here are some examples:

A key binding can have a pre-specified count:

```
# This approximates a closeWindow command.
map q removeTab count=9999

# This approximates LinkHints.activateModeWithQueue.
map <a-f> LinkHints.activateModeToOpenInNewTab count=9999

# Download many links.
map <a-d> LinkHints.activateModeToDownloadLink count=9999

# This scrolls faster than "j".
map J scrollDown count=3
```

If you have appropriate custom search engines defined, then
you can bind keys to open them directly:
```
# Directly open a google custom search (say).
map sg Vomnibar.activate keyword=g

# Directly open a Wikipedia custom search (say).
map sw Vomnibar.activate keyword=w
```

The `toggleMuteTab` has two special forms:

```
# Either unmute all tabs, or mute all tabs which are playing audio.
map X toggleMuteTab all

# The same as above, but excluding the current tab.
map Y toggleMuteTab other
```

## Link Hints

Sometimes link hints overlap, with one hint obscuring another.

`<Space>` toggles the stacking order of hints.  In filtered-hints mode (where
you can also type the link's text), you will need to use a modifier; for
example, `<c-Space>`.

## Key Mapping

(This only applies to releases after 1.57, exclusive.)

In the *Custom key mappings* input on the options page, you can also do key
translation (for some modes).

Key translation applies to normal mode, visual mode and detection of `Escape`.

```
# Apparently, this works better on Brazilian keyboards.  When "ç" is entered,
# it is treated as "l":
mapkey ç l

# Add additional mappings for Escape:
mapkey <c-c> <c-[>

# Disable <c-[>:
mapkey <c-[> <anyOldJunk>
```

Only single-key mappings are supported.
