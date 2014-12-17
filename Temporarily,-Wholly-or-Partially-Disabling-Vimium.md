Vimium's key bindings are great, but they can get in the way of useful features on some sites.  For example, GMail has excellent keyboard shortcuts of its own.  So, how can you use Vimium on sites such as GMail?

You have three options...

### Insert Mode (Temporarily Disabling Vimium)

In *insert mode*, Vimium bindings are disabled, and all keystrokes  (except `Escape`) are passed through to the underlying page. Enter *insert mode* with `i`, and leave *insert mode* with `Escape`.

### Disable Vimium Entirely on a Site

Vimium implements exclusion rules.  These control how a when Vimium is enabled.  You can edit your exclusion rules on the Vimium options page or in the Vimium page popup.Each exclusion rule consists of two parts: a URL pattern and a list of excluded keys.

If the list of excluded keys is *empty*, then Vimium is wholly disabled on sites matching the URL pattern; for example:

    https?://mail.google.com/*

In this case, Vimium is wholly disabled on GMail.

### Disable Vimium Partially on a Site

If the list of excluded keys is *not empty*, then Vimium is only partially disabled; for example:

    https?://mail.google.com/*
    ?jk

In this case, Vimium is enabled as normal, except for the five listed keys.  These are passed through to the underlying page.  So, here, we're using GMails native `j`/`k` bindings, and GMails native help screen (`?`).

You can quickly change your excluded keys using the Vimium page popup.

### URL Patterns

Every exclusion rule has a URL pattern.  Patterns are [Javascript regular expressions](http://www.w3schools.com/jsref/jsref_obj_regexp.asp).  In addition, `*` is replaced with `.*` -- so it matches any sequence of zero or more characters.