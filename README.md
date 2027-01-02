# Gym Tracker

A home screen workout tracker for Upper A, B and C, plus Hyrox A and B. Log weight and reps for every set and get progressive targets each week. Hyrox sessions log one number per station per round.

Open the Pages link on your iPhone in Safari, then tap Share and Add to Home Screen. Your sessions are stored on the device. Use the Backup buttons in the History tab to copy or restore them.

## Swapping an exercise

Each exercise has a Swap button for when its equipment is busy. It offers others for the same muscle. A swap lasts for that session only, keeps any sets already done, and is logged under the exercise actually done, which then has its own targets. The saved session lists its swaps. The choices are in `ALTS` and `SWAPS` in `index.html`.

## Automatic sending

History has a "Send to Claude automatically" card. Once turned on, every workout is saved to `workouts.json` in the private `gym-logs` repository. It needs a fine-grained GitHub access key limited to that repository with Contents set to Read and write. The key is stored only on the phone. Workouts done offline are sent the next time the app is opened with a connection.

## Home

The app opens on Home, unless a workout is in progress: then it opens on that workout. In progress means something is filled in and it was last touched under two hours ago. It shows the week's sessions with ticks, today's session and food targets, and the weekly health goals. An unfinished workout stays saved and shows at the top. Claude writes the week to `plan.json` in `gym-logs`, and the app reads it with the same access key.

## Running

The Running tab only shows runs, it does not record them. Claude reads them from Garmin and saves them to `runs.json` in `gym-logs`, and the app reads that file with the same access key. Easy means an average heart rate of 145 or under. Runs named as intervals, threshold, repeats, walk run or time trial are left out of the pace charts.

## Cycling

The Cycling tab only shows rides, it does not record them. Zwift sends rides to Garmin, Claude saves them to `rides.json` in `gym-logs`, and the app reads that file with the same access key. Easy means an indoor ride with an average heart rate of 140 or under. Rides named as intervals, or whose normalised power is at least 11% above the average, count as intervals. Watts are only compared between indoor rides. The fitness test is 75% of the best minute in a ramp test. A day in `plan.json` can be `ride`, with an optional `min` for its length.

## Health

The Health tab only shows data, it does not record any. Claude reads it from Garmin and saves it to `health.json` in `gym-logs`: daily readings, a written review and weekly, monthly and yearly targets. The app reads that file with the same access key and works out progress towards each target. Personal data belongs in that private file, never in this repository.
