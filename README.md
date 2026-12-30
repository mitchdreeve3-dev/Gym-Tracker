# Gym Tracker

A home screen workout tracker for Upper A, B and C, plus Hyrox A and B. Log weight and reps for every set and get progressive targets each week. Hyrox sessions log one number per station per round.

Open the Pages link on your iPhone in Safari, then tap Share and Add to Home Screen. Your sessions are stored on the device. Use the Backup buttons in the History tab to copy or restore them.

## Automatic sending

History has a "Send to Claude automatically" card. Once turned on, every workout is saved to `workouts.json` in the private `gym-logs` repository. It needs a fine-grained GitHub access key limited to that repository with Contents set to Read and write. The key is stored only on the phone. Workouts done offline are sent the next time the app is opened with a connection.

## Home

The app opens on Home, unless a workout is in progress: then it opens on that workout. In progress means something is filled in and it was last touched under two hours ago. It shows the week's sessions with ticks, today's session and food targets, and the weekly health goals. An unfinished workout stays saved and shows at the top. Claude writes the week to `plan.json` in `gym-logs`, and the app reads it with the same access key.

## Running

The Running tab only shows runs, it does not record them. Claude reads them from Garmin and saves them to `runs.json` in `gym-logs`, and the app reads that file with the same access key. Easy means an average heart rate of 145 or under. Runs named as intervals, threshold, repeats, walk run or time trial are left out of the pace charts.

## Health

The Health tab only shows data, it does not record any. Claude reads it from Garmin and saves it to `health.json` in `gym-logs`: daily readings, a written review and weekly, monthly and yearly targets. The app reads that file with the same access key and works out progress towards each target. Personal data belongs in that private file, never in this repository.
