# Tab Saver

A small Chrome extension (Manifest V3) that saves links. You type in a link to save it, and the list is kept in local storage so it stays after the browser closes. Written by hand in plain JavaScript in 2021.

## Install

1. Open `chrome://extensions` and turn on Developer mode.
2. Click "Load unpacked" and pick this folder.

## Known issue

The "Save tab" button refers to `myLeads` instead of `myTabs` in `index.js`, so saving the current tab does not work yet.
