Vimium's key bindings are great, but they can get in the way of useful features on some sites.  For example, GMail has excellent keyboard shortcuts of its own.  So, how can you use Vimium on sites such as GMail?

You have three options...

### Partially Disable Vimium on a Site

Vimium implements exclusion rules.  These control how and when Vimium is enabled.  You can edit your exclusion rules on the Vimium options page or in the Vimium page popup.  Each exclusion rule consists of two parts: a _URL pattern_ and a _list of excluded keys_.

If the list of excluded keys is _not empty_, then Vimium is partially disabled; for example:

![Partial Exclusion](http://gdurl.com/fnM2)

In this case, Vimium is enabled as normal, except for the three listed keys.  These are passed through to the underlying page.  Here, we're using GMail's native `j`/`k` bindings, and GMail's native help screen (`?`).  All other Vimium keys are handled by Vimium, as usual.

You can quickly change excluded keys using the Vimium page popup.

Here's a more complete exclusion rule example for GMail:

![GMail Exclusion](https://cloud.githubusercontent.com/assets/2641335/5424132/ba2234c4-82da-11e4-911c-a84a420d27ae.png)

### Wholly Disable Vimium on a Site

If the list of excluded keys is *empty*, then Vimium is wholly disabled; for example:

![Full Exclusion](http://gdurl.com/yMQB)

In this case, Vimium is wholly disabled on GMail.

### Temporarily Disabling Vimium

In *insert mode*, all Vimium bindings are temporarily disabled, and all keystrokes  (except `Escape`) are passed through to the underlying page. Enter *insert mode* with `i`, and leave *insert mode* with `Escape`.

### URL Patterns

URL patterns are [Javascript regular expressions](http://www.w3schools.com/jsref/jsref_obj_regexp.asp).  In addition, `*` is replaced with `.*` -- so it matches any sequence of zero or more characters.