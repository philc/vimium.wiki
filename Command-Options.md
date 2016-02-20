#Command Options
This applies to version 1.55+

##Count Prefixes
Any commands which accept a count prefix, can also be mapped to a key binding with an explicit count prefix.  Here are some examples:

```
# This approximates a closeWindow command.
map q removeTab count=9999

# This approximates LinkHints.activateModeWithQueue.
map <a-f> LinkHints.activateModeToOpenInNewTab count=9999

# Download many links.
map <a-d> LinkHints.activateModeToDownloadLink count=9999

# Have multiple scroll speeds.
map J scrollDown count=3
```
