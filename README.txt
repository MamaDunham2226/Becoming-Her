BECOMING HER — PERSONAL LIFE ORGANIZER
VERSION 17 — MAIN CHARACTER ENERGY + NEW APP ICON
Growing in Grace. Living with Purpose.

This is a personal-use Progressive Web App (PWA) prototype.

WHAT'S INCLUDED
- Today dashboard with Scripture, daily progress, quick links, priorities, habits, and a daily focus note
- Plan: daily to-do list and daily focus
- Wellness: simple breakfast/lunch/dinner planner and movement notes
- Glow Up: customizable habits, AM/PM skincare notes, and a daily routine builder with morning, workday, evening, and bedtime routines; add, edit, and remove routine steps and personalize each routine title and Scripture reference
- Faith: Bible study notes, prayer journal, gratitude, and Scripture
- Home: household chores that can repeat daily, weekdays, weekends, weekly, or on selected weekdays
- Progress calendar: month navigation, date-by-date review, and a summary of completed scheduled items
- Date-based completion history for habits, tasks, recurring chores, and routine steps
- Local browser storage (no account or subscription required)
- Backup download and restore using a JSON file; older version 1 and 2 backups are supported; routine information is included in version 3 backups
- PWA manifest and service worker for installability/offline caching

HOW THE PROGRESS HISTORY WORKS
- Habits are available each day from the date they were added.
- A task added to the daily to-do list belongs to that date.
- Recurring chores appear according to the schedule selected when they are added.
- Each check-in is saved against its calendar date, so later days do not overwrite earlier check-ins.
- The calendar lets you review the completion count for a selected date. A day with no scheduled items will show no activity count.

IMPORTANT
- Your information is saved in the browser on the device where you use the app.
- Clearing browser/site data may erase your information. Use Home → Backup & restore to download a JSON backup regularly and store it somewhere safe.
- Restoring a backup replaces the information currently saved in that browser. Make a fresh backup first if you want to preserve the current version.
- Backups are manual; the app does not automatically upload or sync your information between devices.
- This is not a native App Store app.
- Installing it on an iPhone as an app icon requires hosting the files on an HTTPS website.

IPHONE INSTALLATION
1. Upload the contents of this folder to a free HTTPS static host, such as GitHub Pages.
2. Open the published HTTPS address in Safari on your iPhone.
3. Tap Share, then Add to Home Screen.
4. Open Becoming Her from the new Home Screen icon.

PREVIEW
You can open index.html in a desktop browser to preview the app. PWA installation and service-worker offline support require HTTPS.

ROUTINE BUILDER
- Open Glow Up → Daily routines to customize four routines: morning, workday, evening, and bedtime.
- Edit routine names and Scripture references, add steps, rename steps, remove steps, and check them off daily.
- Each routine step keeps its own completion history by date.

NEXT DEVELOPMENT IDEAS
- Optional reminders and notifications
- More detailed meal planning and grocery lists
- Customizable Scripture translations and devotional prompts
- Automatic cloud sync (would require an account/backend)


NUTRITION & WELLNESS CENTER (v5)
- Daily water cup tracker with a customizable cup goal.
- Daily meal and snack log (no calorie counting).
- Movement log with optional duration and freeform movement notes.
- Optional mood, energy, and sleep check-in.
- Optional weight and body-progress notes; these fields are never required.
- Wellness entries are stored by date in this browser and included in app backups.

Privacy note: this is a local-first personal app. Wellness entries are not sent to a health provider or cloud service by the app. Export backups regularly and keep them somewhere private.


GLOW UP & SELF-CARE CENTER (v6)
- Customizable AM and PM skincare checklists with daily completion tracking.
- Skincare product inventory organized by product type.
- Haircare / wash-day log.
- Self-care appointments and dated reminders.
- Monthly self-care intentions with completion checkboxes.
- All self-care information is stored locally in this browser and included in version 6 backups.

Note: The self-care date list is an in-app planner, not a phone notification system. Before-and-after photo storage is not included in this update; keeping large personal photos in browser storage could make backups unwieldy.


GLOW UP & SELF-CARE CENTER (v6)
- Customizable AM and PM skincare checklists with daily completion tracking.
- Skincare product inventory organized by product type.
- Haircare / wash-day log.
- Self-care appointments and dated reminders.
- Monthly self-care intentions with completion checkboxes.
- All self-care information is stored locally in this browser and included in version 6 backups.

Note: The self-care date list is an in-app planner, not a phone notification system. Before-and-after photo storage is not included in this update; keeping large personal photos in browser storage could make backups unwieldy.


FAITH & SPIRITUAL GROWTH CENTER (v7)
- Custom reading list with completion checkboxes for passages or chapters.
- Prayer list where requests can be marked as answered.
- Scripture study entries organized around passage, observations, and personal application.
- Faith and gratitude journal for prayers, praises, and reflections.
- Original Bible study, prayer, and gratitude notes from earlier versions remain available in the expandable legacy-notes section.
- Faith entries are stored locally in this browser and included in version 7 backups.

The Faith Center is a personal reflection and organization tool, not a substitute for a Bible, church community, or pastoral guidance. Scripture references in the app are labeled NLT. To respect Tyndale House Ministries’ online-use guidance, the app displays original devotional reflections and links users to the official New Living Translation website for the full NLT text; it does not reproduce NLT Bible text within this website. See https://www.tyndale.com/permissions and https://www.tyndale.com/faq for current guidance.


VERSION 8 — FAMILY & HOME MANAGEMENT CENTER
- Grocery and household essentials list with quantity notes and check-off controls.
- Family schedule for dated events, appointments, optional times, and notes.
- Simple monthly expense log with a running total for the current calendar month.
- Existing recurring chores and cleaning routines remain available.
- Family/home entries are included in version 8 backups and remain stored locally in this browser.
- Budget entries are manual notes only; there is no bank connection, account sync, or financial advice.


VERSION 9 — PERSONAL COMMAND CENTER
The Today dashboard now brings together daily essentials, morning/today/evening views, a seven-day overview, weekly consistency, family events, and monthly self-care intentions. Tap a day in the weekly strip to open it in the progress calendar. The selected dashboard view is saved locally. Backup format version 9 remains compatible with versions 1–9.

VERSION 10 — NAVIGATION, DASHBOARD CUSTOMIZATION & WEEKLY REVIEW
- Added a More menu for quick access to the progress calendar, dashboard customization, and weekly reflection.
- Kept the six main app areas in the bottom navigation, with a compact horizontally scrollable layout for smaller screens.
- Dashboard cards can be individually shown or hidden from More → Customize dashboard. These preferences are saved locally and included in backups.
- Added a weekly reflection with a completion snapshot, space to record wins, challenges, gratitude, and intentions for the next week.
- Weekly dashboard and weekly review now use the same Monday–Sunday week as the weekly planner.
- Backup format version 10 includes the new dashboard preferences and weekly reflections and accepts earlier backup versions 1–10.

The weekly reflection is a personal journaling tool. Completion percentages are descriptive snapshots of scheduled checklists, not a measure of personal worth or overall wellbeing.

VERSION 11 — IPHONE FINISHING PASS
- Improved touch target sizes for checkboxes, buttons, and edit/remove controls.
- Prevented iPhone Safari's automatic zoom when focusing text fields.
- Added safe-area spacing for iPhone screens and the Home Screen app view.
- Made the bottom navigation swipeable on narrow screens and easier to tap.
- Added visible keyboard-focus styling, reduced-motion support, and current-page navigation semantics.
- Updated the service-worker cache name so an installed app can pick up this release.
- Existing data structure and backup compatibility are unchanged.

PUBLISHING WITH GITHUB PAGES (FREE STATIC HOSTING)
1. On GitHub, create a new repository. For a personal project, a private repository is fine if your GitHub Pages plan/settings allow Pages for it; otherwise use a public repository and remember that the site itself is public.
2. Unzip this download on a computer. Open the `becoming_her_app` folder and upload the files and the `icons` folder inside it to the top level of the repository. Upload `index.html`, `styles.css`, `app.js`, `manifest.webmanifest`, `service-worker.js`, `README.txt`, and `icons/` — do not upload only the ZIP file.
3. In the repository, open Settings → Pages. Under Build and deployment, choose Deploy from a branch, select the `main` branch and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the site. The Pages screen will show its website address. Open that address in Safari on the iPhone.
5. In Safari, tap Share → Add to Home Screen. If offered, enable Open as Web App, then tap Add.
6. Open Becoming Her from the new Home Screen icon. Check that it loads before relying on it offline.

MOVING YOUR EXISTING INFORMATION
Before replacing an older hosted version, open its Family → Backup & restore section and download a fresh JSON backup. After the new version is published, open it and use Family → Backup & restore → Restore from backup. Restoring replaces the data currently in that browser, so keep the backup file somewhere safe. If the old app was never hosted or used, there may be no existing data to transfer.

HOSTING AND PRIVACY REMINDERS
- GitHub Pages publishes a website; it does not make this a native App Store app.
- A public Pages site can be viewed by anyone with its address. Your app entries are stored locally in your browser, not in the GitHub repository or on the website server. Do not type private information into a shared/public device.
- The app does not currently sync between devices. Each browser/device has its own local data.
- Keep regular JSON backups. Clearing Safari website data, deleting browser data, or changing browsers can remove locally stored entries.
- Google Fonts may need an internet connection; the app's core interface and local data features are designed to work without a network after the app has been cached, but first load and installation require internet access.


VERSION 12 — NLT READING LINKS
- Replaced embedded KJV quotations with original devotional reflections and NLT passage references.
- Added links from Scripture cards to the official New Living Translation website.
- Updated the home-screen verse and cache version.
- Existing local data keys and backup compatibility are unchanged.

VERSION 13 — HABIT TRACKER
- Added a dedicated Habit Tracker accessible from More.
- Track habits across a Monday–Sunday weekly grid, with daily check-ins, current streaks, category grouping, and weekly consistency.
- Add custom habits and assign Wellness, Faith, Movement, Self-care, Home, or Personal categories.
- Includes quick-add ideas for water, Bible study, workouts/walks, skincare, and a short home reset.
- Habit check-ins continue to use the existing saved habit data and appear in the progress calendar.
- Existing backups remain importable; new backups use format version 11.

VERSION 14 — THE VISUAL GLOW-UP
- Added a cohesive blush, cream, sage, lavender, and soft-gold visual layer across the app.
- Added decorative botanical, bow-adjacent, sparkle, and floral accents to the dashboard and section cards.
- Refined section headings, cards, habit check-ins, navigation, buttons, and progress visuals.
- Preserved the existing app features, local data format, and icon assets.


VERSION 15 — LITTLE CELEBRATIONS
Checking off daily tasks, habits, Bible readings, routine steps, and self-care intentions now triggers a brief, gentle sparkle/petal celebration and encouraging toast. Animations respect the device's Reduce Motion accessibility setting. No new saved-data fields are required.


VERSION 16 VISUAL UPDATE
- Brighter, more colorful palette with hot pink, bubblegum, coral, lavender, sunshine yellow, lime, and aqua accents.
- Updated dashboard copy and more playful, high-energy styling across the app.
- Existing app features, saved-data structure, and check-off celebrations are retained.


VERSION 17 APP ICON UPDATE
- Replaced the Home Screen app icon artwork with the new glossy pink-and-lavender Becoming Her design.
- Includes the BH monogram, satin bow, crown, floral accents, sparkles, and faith-inspired cross detail.
- Updated both icons/icon-192.png and icons/icon-512.png for PWA installation.
- The original high-resolution artwork is included as icons/becoming-her-icon-master.png.
- Updated the service-worker cache version to v17 so the new icon files are not served from the old cache.
- To see the new Home Screen icon on iPhone, remove the old Home Screen shortcut and add the site to Home Screen again after the updated files are published.
