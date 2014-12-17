Vimium's key bindings are great, but they can get in the way of useful features on some sites.  For example, GMail has excellent keyboard shortcuts of its own.  So, how can you use Vimium on sites such as GMail?

You have three options...

### Insert Mode (Temporarily Disabling Vimium)

In *insert mode*, Vimium bindings are disabled, and all keystrokes  (except `Escape`) are passed through to the underlying page:
- Enter *insert mode* with `i`.
- Leave *insert mode* with `Escape`.

### Disable Vimium Entirely on a Site

Vimium implements exclusion rules.  These control how a when Vimium is enabled.  You can edit your exclusion rules on the Vimium options page.

Each exclusion rule consists of two parts: a URL pattern and a list of excluded keys.  If the list of excluded keys is empty, then Vimium is wholly disabled on sites matching the URL pattern.

For example, the pattern might be:

    https?://mail.google.com/*

In this case, Vimium is wholly disabled on GMail.  See below for more information on how to write patterns.

### Disable Vimium Partially on a Site

If the list of excluded keys is *not* empty, then Vimium is only partially disabled.  Here's an example:

