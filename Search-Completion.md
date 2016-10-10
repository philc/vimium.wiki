
Vimium supports search completion for custom search engines (not for the default search engine).  Search completion is activated whenever the search URL of a custom search engine matches one of the completion engines built into Vimium.

To activate search completion, type the search completion keyword as defined in settings (such as 'g') and press space.

Here are a couple of examples of how the vomnibar looks with search completion.

![Search completion example 1](https://cloud.githubusercontent.com/assets/2641335/7901656/fed1aad4-078a-11e5-8458-63079a20ba0d.png)

![Search completion example 2](https://cloud.githubusercontent.com/assets/2641335/7901660/286e910e-078b-11e5-96a0-95799e9bef3e.png)

## Available completion engines

The current list of completion engines (and the regular expressions which their search URLs must match) is available [here](https://github.com/smblott-github/vimium/blob/document-completion-engines/misc/completion_engines/completion_engines.md#completion-engines).

Here is a list of some example custom search engines for which completion is available.

```
# Wikipedia.
w: http://en.wikipedia.org/w/index.php?title=Special:Search&search=%s Wikipedia

# Google.
g: https://www.google.ie/search?q=%s Google
l: https://www.google.ie/search?btnI&q=%s I'm feeling lucky...
gm: https://www.google.ie/maps?q=%s Google maps

# Youtube.
y: http://www.youtube.com/results?search_query=%s Youtube

#DuckDuckGo
d: https://duckduckgo.com/?ia=about&q=%s DuckDuckGo

# Amazon
az: http://www.amazon.co.uk/s/?field-keywords=%s Amazon

# Dictionary (Merriam-Webster).
dw: http://www.merriam-webster.com/dictionary/%s Merriam-Webster

# Bing
b: https://www.bing.com/search?q=%s Bing
```

## Contributing completion engines

PRs contributing completion engines are most welcome.  Completion engines are not hard to write.  Here's an example:

```Coffeescript
class DuckDuckGo extends RegexpEngine
  # Example search URL: https://duckduckgo.com/?q=%s
  constructor: -> super "^https?://([a-z]+\.)?duckduckgo\.com/"
  getUrl: (queryTerms) -> Utils.createSearchUrl queryTerms, "https://duckduckgo.com/ac/?q=%s"
  parse: (xhr) ->
    suggestion.phrase for suggestion in JSON.parse xhr.responseText
```

For details and more examples, see [here](https://github.com/philc/vimium/blob/master/background_scripts/completion_engines.coffee).

## Completion for default search

Search completion is available for custom search engines only, not for the default search engine.
Nevertheless, you can get search completion for your default search engine by adding it also as a custom search engine.  For example:

```
g: https://www.google.com/search?q=%s Google
```

