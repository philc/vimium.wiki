## Syntax
The syntax is like follows, where keyword is the keyword that you use to call the search. Any (and all) `%s` will be replaced with your search terms.

```
keyword: www.google.com?q=%s
# comments are lines that start with a # on them
```
calling syntax for the above example would be `keyword my_search_term` which would resolve to `www.google.com?q=my_search_term`.

## Shell script to extract your searches.
A script has been written by [hagabaka](https://github.com/hagabaka), it has been copied below:

```
#!/bin/sh
 
# This script lists user defined search engines in Chromium.
# It replaces {inputEncoding}, which appears in some search engine definitions, with
# UTF-8, {google:baseURL} with the Google URL, and omits other such tokens.
 
# Location of Chromium's 'Web Data' SQLite3 file
CHROMIUM_WEB_DATA="$HOME/.config/chromium/Default/Web Data"
 
# Location to create temporary copy of 'Web Data', since the database is locked while
# Chromium is running
COPY=$(mktemp)
 
cp "$CHROMIUM_WEB_DATA" "$COPY"
 
sqlite3 <<COMMANDS "$COPY" |
.echo off
.separator ': '
select keyword, url from keywords;
.quit
COMMANDS
sed -e \ '
s#{searchTerms}#%s#g
s#{google:baseURL}#https://google.com/#g
s#{inputEncoding}#UTF-8#g
s#&?[^{}?&]\+={[^}]\+}##g
s#{[^}]\+}##g
'
rm "$COPY"
```

## Useful search engines

The attached file is a list of useful and default google and other search engines 
in the format specified by [vimium](https://github.com/philc/vimium). Just copy paste it to your
SearchEngines box in settings in order to use. If you think there is something useful
missing feel free to add it.

```
# Default google search engines
google.com: http://www.google.com/search?q=%s&ie=utf-8&oe=utf-8&aq=t
search.creativecommons.org: http://search.creativecommons.org/?q=%s
rover.ebay.com: http://rover.ebay.com/rover/1/711-47294-18009-3/4?mpre=http://shop.ebay.com/?_nkw=%s
search.yahoo.com: http://search.yahoo.com/search?p=%s&ei=UTF-8
w: http://en.wikipedia.org/wiki/Special:Search?search=%s
d: https://duckduckgo.com/?q=%s
answers.com: http://www.answers.com/main/ntquery?s=%s&gwp=13
amazon.com: http://www.amazon.com/exec/obidos/external-search/?field-keywords=%s&mode=blended
bing.com: http://www.bing.com/search?setmkt=en-GB&q=%s
uk.ask.com: http://uk.ask.com/web?q=%s

# a few custom useful ones, please fork and add more :)
# down for everyone or just me
down: javascript:location='http://www.downforeveryoneorjustme.com/'%20+%20escape(location.hostname)%20+%20'%20'%20;%20void%200
# this shows google results only for the last year
goog: https://www.google.com/search?hl=en&tbo=1&tbs=qdr:y&q=%s
# quickly find your way from your home to places
maps: http://maps.google.com/maps?f=q&source=s_q&hl=en&q=from+INPUT+YOUR+ADDRESS+to+%s
# Stack Overflow
so: http://stackoverflow.com/search?q=%s
# Symbol Hound
sh: http://symbolhound.com/?q=%s
# Youtube
yt: http://www.youtube.com/results?search_query=%s
# omniref, for ruby documentation
rb: https://www.omniref.com/?q=%s
# use google to search your current site
site: javascript:location='http://www.google.com/search?num=100&q=site:'%20+%20escape(location.hostname)%20+%20'%20%S'%20;%20void%200
# hacker news
hn: https://www.hnsearch.com/search#request/submissions&q=%s&start=0
# imdb
imdb: http://www.imdb.com/find?s=all&q=%s
# amazon
a: http://www.amazon.com/s/ref=nb_sb_noss?url=search-alias%3Daps&field-keywords=%s&x=0&y=0
# google image
gi: https://www.google.com/search?tbm=isch&q=%s
# wolfram alpha
wa: http://www.wolframalpha.com/input/?i=%s
# github
git: https://github.com/search?q=%s
# sourcegraph brilliant code search company
sg: https://sourcegraph.com/search?q=%s
# search devdocs.io
dd: http://devdocs.io/#?q=%s
```

Some additional sites with suggestions:

* https://github.com/daturkel/custom-search-engines
* http://lifehacker.com/5971715/five-custom-searches-you-should-enable-in-your-browser-right-now
* http://www.minterest.org/how-to-create-custom-search-engines-google-chrome/