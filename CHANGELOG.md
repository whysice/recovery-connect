# Changelog

## 2026-12-10: Share preview image

1. Links to the site shared on Facebook, LinkedIn, X, Slack, iMessage and similar now show a preview image: the RecoveryConnect name, "Recovery and reentry resources across Maine. Free to use, always." and the Maine county map. The page already pointed to og-image.png, but the file was missing, so shares showed no image.

## 2026-12-10: Companion-site links paused

1. Links to the Maine DOC Research Platform and "More from Whysice" are off the site until those sites are updated. They were in the footer, the © line, the About page and the bottom of the MDOC Data & Reports and County Jails & Facilities pages. The "Built by Whysice" and © credits are still there, as plain text with no link.
2. The design mockup in mockups/ no longer links to the Maine DOC Research Platform either.

## 2026-12-10: Open Door redesign

1. The home page is now the Open Door layout. The map landing and the slide-in home panel are gone; you land straight on the help. A red strip at the very top always shows 988, SAMHSA (1-800-662-4357) and Never Use Alone (1-800-484-3731), and a red Call 988 button sits in the header on every page.
2. The five stages (Right now, Pre-Release, Just Released, Building Forward, I had a setback) are tabs in the sticky header. Picking one swaps the rows of resources below and gives the page its own link (?view=stage_now and so on), so Back and shared links still work. Right now is the default.
3. One search bar does three things. Where opens a Maine map and a county list, and puts places in that county first. What you need searches every resource as you type, and the results show above the rows. Who it's for switches helper mode, which rewrites the stage descriptions and packet wording in the third person for someone helping a friend or client.
4. Each resource leads with what you need to act: the phone number in large type, or the email, the town, or the website when there is no number. Category pages show every resource in full, with no collapsed sections, and a row of jump links when a page has three or more sections. Call, Website and Directions, Was this helpful?, Share and the verified date are all still on every card.
5. My Pocket Packet: the bookmark on any resource saves it to a one-page list you can print (?view=packet_mine). It is kept in this browser tab only (sessionStorage) and is cleared when the tab is closed, because many people use this site on shared phones, library computers or a case manager's laptop, and a saved list of treatment or reentry services should not be left behind for the next person. The ready-made Pocket Packets for each stage are still there.
6. The site follows your phone or computer's light or dark setting until you pick one with the theme button; your pick is remembered. Before this, it always opened dark.
7. On phones the search folds into one button that opens a full-screen sheet, the stages scroll as chips, and a bar at the bottom holds Explore, Packet and Call 988.
8. The DM Sans font is now served from this site instead of Google Fonts, and the icons are built into the page instead of loaded from a third-party script. Loading the page no longer asks Google's font servers or a script CDN for anything, so those companies do not learn who is visiting a confidential recovery site, and the page, icons and font now work offline.
9. The service worker cache is now v3. It precaches the font and the home-screen icon at its new address (assets/icons), which fixes offline install: the old cache list pointed at an icon that had moved, so the offline copy could not be saved. The app's theme color is now white to match the light page.

## 2026-11-01: Motion layer

1. The Call, Website and Directions buttons on every resource card lift 5px on hover and keyboard focus. Their icons sit before the label, so the icons stay put instead of nudging right.
2. No scroll reveals: the landing page is a single screen (title, map, footer strip), and the panels are built in the browser after load. Crisis lines and resource cards appear at once, without waiting on an animation.
3. whysice-motion.css and whysice-motion.js, shared with the other Whysice sites, are linked after the page stylesheet with the script deferred, and the service worker precaches both (cache v2). With reduced motion on, nothing moves.
