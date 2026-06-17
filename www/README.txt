Debt Freedom Tracker
====================

This is your own copy of the app. It runs entirely on your device — there is no
account, no sign-up, and nothing is sent anywhere. Everything you type is saved
right in your browser on the device you use.

Inside this folder
-------------------
  index.html              the app itself
  manifest.webmanifest    lets it install like a real app
  service-worker.js        lets it work offline
  icons/                  the app icon


1) Use it as a web app (quickest)
---------------------------------
Just double-click "index.html". It opens in your web browser and works straight
away. Your data is saved automatically in that browser.

Tip: bookmark the page so it's easy to come back to.


2) Put it on your phone like an app
-----------------------------------
To install it on a phone (with a home-screen icon and offline support), the
folder needs to be opened from a web address rather than a file. The easiest
free way:

  a. Go to https://app.netlify.com/drop in your computer's browser.
  b. Drag this whole folder onto the page.
  c. It gives you a web link (e.g. https://something.netlify.app).
  d. Open that link on your phone, then:
       - iPhone (Safari):  tap Share, then "Add to Home Screen".
       - Android (Chrome): tap the menu (⋮), then "Install app" /
         "Add to Home screen".

That's it — you'll get an icon on your phone. After the first open it works
without internet, and your data stays on the phone.

(Any static host works — GitHub Pages, Vercel, Cloudflare Pages, etc. Netlify
Drop is just the no-account option.)


Keeping your data safe
----------------------
Because everything is stored on your device, clearing your browser data or
switching phones will wipe it. Use the "Back up" button now and then — it saves
a small file. "Restore" loads it back, even on a different device or browser.

If you used the earlier in-chat version and backed it up there, you can Restore
that same file here — your numbers will carry straight over.


A note on the look
------------------
The app uses two web fonts for its styling. Online (or after the first load on
your phone) they look their best; with no internet on the very first open, it
falls back to your device's built-in fonts, which still look clean. Nothing
about your data depends on being online.
