# Logo Layout

A light design workspace for arranging existing logos, organising categories and exporting a scalable SVG.

The workspace has three areas: **Logos on this page** on the left, the canvas in the centre, and **Properties** (Page setup, Spacing, Headings, Advanced) on the right. Undo, Redo, Settings and Export SVG sit in the top bar; zoom, grids and hand-editing selection sit above the canvas. New users can click **Help** in the top bar (or **New here? See how it works** on the empty canvas) for a short step-by-step guide.

## Open it

Open the published website in a desktop browser, or unzip this package and open **index.html**. No account, installation or terminal is required. Chrome or Edge offers the most complete folder access. Other browsers use the folder-upload fallback; availability depends on the browser.

Choose **Open folder** and select the folder containing your category subfolders. Or choose **Try sample** to explore with generated geometric sample marks. Your source logos stay on your device; this package has no upload endpoint, analytics, remote fonts or external libraries.

Example folder:

```
My logos/
  1-Headline/
    01-First logo.svg
  2-Partners/
    01-Second logo.png
  A-Supporters/
    01-Third logo.jpg
  logo-layout.json
```

Numbered folders are size tiers in ascending order: 1 is the largest, and each higher number is smaller (by a 1.68 divisor). Letter folders have no size tier yet; they come after the numbered folders and start at a 30% placeholder for you to set later. You can override any category's percentage. Matching prefixes do not force categories into the same row.

## Arrange

- Check a category to show its logos. Open its list to choose individual logos. Group visibility preserves the chosen subsets.
- Edit the category **%** to resize the whole category. **Per row** accepts a number or a pattern such as `3,3,3,1`.
- Click a logo on the canvas and scroll while pointing inside its box to adjust that logo's optical size. Leaving the box stops wheel resizing. Drag the logo to move it.
- **Delete** removes checked groups and checked or partially checked category entries from the layout. Original files are retained. Removed original categories can be restored through Add; unchecked categories remain, ungrouped if their container is removed.
- **Ctrl+Z** undoes layout edits; **Ctrl+Shift+Z** or **Ctrl+Y** redoes. Undo/Redo buttons are in the top bar. History holds up to 60 steps for the current loaded source and resets on reload/source changes. Typing undo stays native inside inputs.
- While dragging a category, hold near the top or bottom of the sidebar to scroll continuously. Drop, cancel or leave the sidebar to stop.
- Use **Add group** to create a named colour group. Drag category handles into it. Inside the same group, Left/Right combines rows; Above/Below separates them. Drag to Outside group to remove membership.
- Hold **Ctrl** while dragging a category to copy it. A copy shares the original files but has independent selections and layout settings. The Duplicate category action inside the expanded list makes a hidden copy.
- **Fit into a background:** load artwork in Properties → **Reference image**, the page changes to the image's pixel size and the image fills it, with **Fit** controlling how (pick another size in Page setup → Size if needed; **Reference image size** switches back), then move all logos up or down together with **Move all** above the canvas (a dashed line marks the page centre; logos stay centred left to right) or Properties → **Position**. Tick **Include in SVG export** to export the image as the background layer; otherwise exports stay transparent.
- Use Page setup, Spacing and Headings in the Properties panel for page dimensions and text. The Selected logo inspector is intentionally hidden; direct manipulation and Reset selected hand edits (above the canvas) remain available.

## Keep your work

With permitted writable folder access, changes autosave to **logo-layout.json** in the selected folder. Otherwise they autosave in this browser. The status line tells you where saving occurred and reports failures. Browser storage is not a portable backup; clearing browser data removes it. Use distinct folder names for separate projects when relying on browser storage.

**Settings → Download settings** saves a portable JSON copy. Keep it with the original logos. Reopen the same folder and use **Settings → Load settings** to restore it. A folder-upload selection also reads a root-level logo-layout.json. Settings do not contain the source logo files, so share those separately when authorised. Copy metadata reconstructs from the same original category and logo names; retain those names.

**Export SVG** downloads the current artwork, or saves it into the selected writable folder. Heading text stays editable when Include headings in exports is enabled. Fonts use those installed on the recipient's device; no font files are bundled. PDF export is not offered in this static package.

## How it is hosted

The site is a single static page served by GitHub Pages. It needs no build step, server, account or secret, and contains no client logos, settings or credentials. `.nojekyll` is included.

## Verification

Tested in a hidden Chromium/Edge renderer: sample rendering, duplicate reconstruction, browser save/reopen, folder-upload settings, settings download/load, editable SVG with unique IDs, layout overflow checks at 1600px, 1280px and 760px, delete/re-add, undo/redo, wheel resizing and edge scrolling while dragging. Native folder-picker permission prompts and every browser/OS combination were not independently tested.

Version: studio-workspace-20261204.

## Licence

Copyright © 2026. All rights reserved. You are welcome to use the website, but no licence is granted to copy, modify or redistribute the code.
