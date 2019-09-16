Vimium's key bindings are great, but they can get in the way of useful features on some sites.  For example, GMail has excellent keyboard shortcuts of its own.  So, how can you use Vimium on sites such as GMail?

You have three options...

### Partially Disable Vimium on a Site

Vimium implements exclusion rules.  These control how and when Vimium is enabled.  You can edit your exclusion rules on the Vimium options page or in the Vimium page popup.  Each exclusion rule consists of two parts: a _URL pattern_ and a _list of excluded keys_.

If the list of excluded keys is _not empty_, then Vimium is partially disabled; for example:

![Partial Exclusion](https://cloud.githubusercontent.com/assets/2641335/7896326/3bac8804-06ad-11e5-82c6-04ed0ba5bbac.png)

In this case, Vimium is enabled as normal, except for the three listed keys.  These are passed through to the underlying page.  Here, we're using GMail's native `j`/`k` bindings, and GMail's native help screen (`?`).  All other Vimium keys are handled by Vimium, as usual.

You can quickly change excluded keys using the Vimium page popup.

Here's a more complete exclusion rule example for GMail:

![GMail Exclusion](https://cloud.githubusercontent.com/assets/2641335/7896330/6b4ede68-06ad-11e5-9e8b-791e06b0ec32.png)

Here's a version that you can copy/paste:

```
?jkpxercgils#uld/`
```

### Wholly Disable Vimium on a Site

If the list of excluded keys is *empty*, then Vimium is wholly disabled; for example:

![Full Exclusion](https://cloud.githubusercontent.com/assets/2641335/7896332/86093816-06ad-11e5-83b6-76f51218cc7a.png)

In this case, Vimium is wholly disabled on GMail.

### Temporarily Disabling Vimium

In *insert mode*, all Vimium bindings are temporarily disabled, and all keystrokes  (except `Escape`) are passed through to the underlying page. Enter *insert mode* with `i`, and leave *insert mode* with `Escape`.

### URL Patterns

URL patterns are [Javascript regular expressions](http://www.w3schools.com/jsref/jsref_obj_regexp.asp).  In addition, `*` is replaced with `.*` -- so it matches any sequence of zero or more characters.

### Tip

It is common to add and/or remove excluded keys.  A quick way of doing so is to bind a keyboard shortcut (for example, `Ctrl-Shift-V`) to the Vimium popup on the Chrome extensions page (`chrome://extensions/`, at the bottom of the page).

![Extensions Page](https://cloud.githubusercontent.com/assets/2641335/7896345/47a1cdbc-06ae-11e5-96e0-4f43950ef940.png)

![Vimium Keyboard Shortcut](https://cloud.githubusercontent.com/assets/2641335/7896349/6f4760c0-06ae-11e5-9886-bd0aae13893a.png)
