FOOTFALL COUNTER - camera footfall counter and dashboard for Android tablets
============================================================================

What it does
- Uses the tablet's camera and an on-device person detector (TensorFlow.js COCO-SSD).
- Count mode "Count everyone in view" (default): every person who appears in the camera
  view is counted once. They are not counted again while they stay in view, or if they are
  hidden for a few seconds and reappear in the same spot.
- Count mode "Count only people crossing a line": a yellow line runs down the picture and
  only people who walk across it (from left or right) are counted, once each.
- Every count is saved on the tablet with its date and time.
- Video is processed on the tablet and is never recorded or uploaded.

The two screens
- Counter: the live camera, today's footfall, +1 person / Undo for corrections, settings.
- Dashboard: choose a date range (From date / To date), a time window (From time / To time),
  and how to group the counts (15 min, 30 min, 1 hour, day). Quick buttons: Today, Yesterday,
  Last 7 days, Last 30 days, This month, All data. It shows:
    - total footfall in the selected period
    - the busiest period and the average per hour
    - a bar chart over time (tap a bar to see its count)
    - the busiest hours of the day
    - a table you can download as CSV, plus a CSV of every single timestamp

CSV files (saved to the tablet's Downloads folder)
  footfall_<dates>_<grouping>.csv  -> date, location, period_start, period_end, footfall (+ TOTAL row)
  footfall_<dates>_timestamps.csv  -> timestamp, date, time, location, source (camera or manual)

1. Put it online (camera access needs an https:// address)
   Option A - GitHub Pages (free, permanent)
     1. Make a free account at github.com and create a new public repository, e.g. "footfall".
     2. "Add file > Upload files": upload index.html, manifest.webmanifest, icon-192.png, icon-512.png.
     3. Settings > Pages: Source "Deploy from a branch", branch "main", folder "/ (root)", Save.
     4. After about a minute it is at https://<your-username>.github.io/footfall/
   Option B - Netlify Drop
     Go to app.netlify.com/drop, drag the unzipped folder onto the page, and sign up so the site is kept.

2. Install it on the tablet
   1. Open the https address in Chrome on the tablet.
   2. Chrome menu (three dots) > "Add to Home screen" (or "Install app").
   3. Open it from the home-screen icon. It runs full screen like a normal app.

3. Set up the tablet
   - Fix it on a stand facing the area where people walk past from side to side.
     Mount it so people are fully in view and the camera is a little above head height if you can.
   - Keep it plugged in. The app keeps the screen awake while counting.
   - Press "Start camera" and allow camera access.
   - Leave "Count everyone in view" selected. To count only people passing a point, choose
     "Count only people crossing a line", then "Draw count line" and tap its two ends.
   - Type a location name. It goes into every CSV row.

Accuracy
- The app tracks each person in real time, so slow and fast tablets give similar counts.
  It still needs at least about 3 checks per second. The Counter screen shows the speed and
  says "Slow tablet" when it is too low.
- To measure accuracy, open "Check accuracy", press Start test and tap the yellow button every
  time a new person comes into view. After 5-10 minutes it shows how many the app found.
- Two tablets only give the same count if they see the same area from a similar position.

Tips
- The detector downloads once from the internet when you first start the camera (about 7 MB).
- Detector "Standard" suits most tablets. Try "High accuracy" on a newer tablet that still
  shows more than 5 checks per second. "Basic" is for very old tablets only.
- Bags or shadows being counted: raise "Detection confidence". People missed: lower it.
- Counts are saved in Chrome on that tablet. Clearing Chrome's site data deletes them,
  so download the timestamps CSV regularly as a backup.
- The app only counts while it is open on screen. Don't switch to another app.
- In the UK, put up a notice that a camera is in use, even though nothing is recorded.
