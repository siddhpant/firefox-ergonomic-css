Some CSS hacks application for more ergonomic use of Firefox.

Highly opinionated, but basically allows for better use of real estate.

## Installation steps:

1. Go to `about:config`.
2. Set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
3. Go to `about:profiles`.
4. Open a terminal in the shown root directory.
5. We will use a common dir so remove any existing `chrome` folder.
6. Run `ln -s ../chrome_common/ chrome`.
7. Then `cd ../`
8. Now run `git clone <this-repo-link> chrome_common`.
9. Restart firefox.

A part of sidebery extension setting is also present in the `bonus` dir
which you can import. At least will aid in better display if you want
the sidebar to be on the right-side.

## Credits

https://github.com/MrOtherGuy/firefox-csshacks for collating different hacks.
