Maintainer's guide
==================

See the Contributing.md for Vimium's design goals.

Process for handling tickets and pull requests
----------------------------------------------

* PRs should be code reviewed. For small PRs, it's often faster to just merge the PR and then fix up the code, rather than leaving comments.
* Not every new feature PR should be merged in. A new feature has a cost -- it may make Vimium's feature set more bloated, or it may significantly increase the complexity of the code. See the [contributors guide](https://github.com/philc/vimium/blob/master/CONTRIBUTING.md) for some merge/no-merge heuristics. It's okay for some PRs to live on forks.
* If a bug isn't well-described or you think it's relatively unimportant, just close it. Having lots of github issues open makes it much harder to find the signal in the noise.
* If a question or unfixable bug gets filed more than once, add a [FAQ entry](https://github.com/philc/vimium/wiki/FAQ) for it so it's less likely to appear again.

## How to release Vimium to the Chrome Store

This process is currently only done by Phil.

1. Ensure debug logging is not enabled in lib/utils.js
2. Increment the version number in manifest.json. If the major and/or minor version number changes, then users will be notified about the new release;
   otherwise they will not.  `1.45` and `1.45.0` are taken to be identical, so for patch releases start with `1.45.1`.
3. Update the Changelog in README.md

    You can see a summary of commits since the last version: `git log --oneline v1.45..`

4. Push your commits
5. Create a git tag for this newly released version

        git tag -a v1.45 -m "v1.45 release"

6. Push the new tag to the appropriate remote

        git push origin v1.45

7. Run `./make.js package`
8. Take the distributable found in `dist` and upload to the 
   [Chrome Store](https://chrome.google.com/webstore/developer/dashboard)
9. Upload to the [Firefox addons store](https://addons.mozilla.org/en-US/developers/addon/vimium-ff/edit).
10. Upload to the [Edge store](https://partner.microsoft.com/en-us/dashboard/microsoftedge/overview)
11. Celebrate
