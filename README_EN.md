[简体中文](README.md) | **English**

---

## 1.0.15 Developer Credit

Added “Developed by SNKWZ” to the bottom of the main application window.

## 1.0.14 Relaxed Watch and Output Folder Restrictions

Within the same task, the watch folder and output folder must only be different physical directories. Parent and child directories, as well as directories used by other tasks, can now be selected. Symbolic links pointing to the same directory are still treated as identical. Output directories recorded by older versions no longer cause entire directories to be excluded.

Loop prevention now skips individual output files that have actually been saved, rather than excluding entire output directories. Output paths from existing tasks, removed tasks, and reprocessing archives are restored on launch. These files remain excluded after restarting, while other source videos in the same directories continue to be scanned. This rule identifies files by their original saved paths; videos manually moved or copied to new paths are treated as new sources.

## 1.0.13 Quit Confirmation and Window Restoration

Fixed an issue where choosing to continue processing after clicking Close prevented users from returning to the main window. The main window is now retained until quitting is confirmed. The confirmation prompt appears within the window, and choosing to continue processing restores the original window. Clicking the Dock icon also restores the window without restarting background tasks.

## 1.0.12 Automatic Output Subfolders

Only one destination path needs to be selected when saving. The application automatically creates an appropriately named subfolder inside it. Individual processing uses the source video name, for example, `Output/Video A/Video A.mp4`. Automatic merging uses the watch folder name, with both full-length and episodic outputs stored in that folder. Manual merging uses the specified output name or, if none is provided, the first video’s name. This applies to both manual and automatic processing.

Existing folders with the same name are reused. Output files with duplicate names are still automatically numbered, preserving previous outputs. If the destination subfolder path is an existing file or symbolic link, a save error is displayed and another destination can be selected. Previously saved outputs are not moved, and completion records are retained. The new rule applies to newly saved outputs.

## 1.0.11 Vocal Separation Progress Display

Fixed an issue where overall progress remained at 94% after a merged video entered vocal separation. Manual processing and automatic task cards now display the current stage, the number of segments with generated vocals, the segment currently being processed, and elapsed stage time. Audio preparation, vocal organization, and audio track mixing also have separate progress indicators. Separation progress is calculated from completed segments. The percentage may remain unchanged while an individual segment is being processed, but elapsed time continues to update. This stage reaches 100% only after all segments have been confirmed as generated and the separation process has exited successfully.

This release does not change the separation model or audio quality settings, nor does it accelerate model inference. Previously cancelled tasks must be restarted. Changes take effect after installing the new version.

## 1.0.10 Source-Based Naming and Automatic Stop on Completion

Task cards use the original watch folder name. Individual processing preserves source video filenames. Full merging produces `Source Folder Name.mp4`, while merging into approximately 50-minute episodes produces names such as `Source Folder Name-第001集.mp4` (Episode 001). Automatic tasks no longer use the manual processing section’s “Output Name” setting; each source is named independently. Existing outputs are not renamed, and duplicate filenames are still automatically numbered.

“Automatically Stop When Finished” is enabled by default for each group. Once all file stabilization, queuing, encoding, and saving operations for the current source are complete, the group stops while retaining its task card and completion records. Other groups continue processing. Videos added after a group stops require clicking Start again. Successfully processed versions are skipped. To receive new videos continuously, stop the group, disable this option, and restart it.

The status explicitly displays “Processing complete; automatically stopped,” or “Processing finished with failed videos; automatically stopped” when failures occur. Failed saves still retain recoverable outputs and display an error. Empty folders stop after one stabilization window. Zero-byte copy placeholders continue waiting, and tasks do not stop prematurely while saving.

Before quitting, the engine status is checked again. If all tasks are complete and no folders are being watched, the application exits directly. If it is only watching folders, the prompt makes clear that no videos are being processed. A warning about interrupting current tasks is shown only when processing or saving is actually underway.

## 1.0.9 Merging and Compression Support for Automatic Tasks

Fixed an issue that forcibly disabled merging for automatic tasks. On startup, tasks now use the selected full merge, approximately 50-minute episode merge, video compression, and other effects settings. Task cards display the current mode, compression setting, and encoding method for verification. Existing tasks retain their startup settings; stop and restart a task to apply changes made in the settings above.

Merge mode waits until all currently observed files are stable, then combines unprocessed videos into a batch in numeric filename order. Zero-byte copy placeholders continue waiting. Transition videos require at least two main videos. Newly added videos form the next batch rather than being appended to previously saved outputs. Each group merges independently, and multiple tasks continue to be scheduled in rotation. Output naming uses the “Output Name” setting above. To assign different names to different tasks, change the name before starting each task.

Completion records from older tasks, such as Task 8, continue to exclude previously processed source files. To switch to merging and reprocess all sources, stop the task and wait until the current video has been saved, click “Reprocess All (Keep Existing Outputs)” on its card, select merging/compression, and start again. This archives previous processing records without deleting source videos or existing outputs. Duplicate output filenames are automatically numbered.

## 1.0.8 Guided Task Startup and Error Messages

When required directories have not been selected, the task card displays “Select Folders and Start.” Clicking it prompts for the missing watch and output folders in sequence, saves the configuration, and starts the task immediately. Configured tasks continue to display “Start This Task.” Start All checks each group individually, clearly highlighting tasks with missing directories in red without preventing other configured tasks from starting. Folder selection, parameter, and engine errors appear both on the task card and at the top of the automatic tasks section, which scrolls to the message. Cancelling folder selection also indicates that the task has not started.

## 1.0.7 Multi-Task Startup Fix

Starting automatic tasks ignores the manual mode’s merge, full merge, and transition settings while retaining other visual and output settings, without changing the manual mode’s selections. Add and Start buttons are restored immediately after folder selection. Once both folders have been configured for each group, use “Start This Task” or “Start All.” The “Start Manual Processing” button above is intended for imported videos.

# Video Dedupe for Mac

A standalone macOS desktop application based on `Playground/video-dedupe.html` and its video processing engine. The current build targets Apple Silicon (M1, M2, M3, M4, etc.) and requires macOS 13.5 or later.

## 1.0.6 Multiple Folder-Based Tasks

Each pair of watch and output folders now forms a separate task. “Task 1” is displayed by default, and its configuration is automatically saved once both folders are selected. Click “+ Add Task” to create Task 2, Task 3, and so on. Complete configurations persist across refreshes and application restarts. There is no fixed limit on the number of task groups.

Each group supports Start, Stop, Requeue Failed Videos, Open Output Folder, and Remove. Start All and Stop All are also available. Tasks use the processing settings selected above at startup, allowing all groups to share the same settings or each group to be started with different settings. Running tasks retain their startup parameters.

Multiple groups watch folders simultaneously, while videos are processed serially and scheduled in rotation. Each group saves outputs only to its own output folder. Stopping one group does not affect the others. If a video is currently being processed, it is completed and saved first. A group must be stopped and its current video completed before removal. Removing a group does not delete source videos or saved outputs.

Starting with 1.0.14, only output files with saved records are excluded, and parent-child directory relationships are no longer restricted. Existing single-group configurations and completion records from 1.0.5 are automatically migrated to Task 1. The directory list is stored in `auto-queues.json`, and each group’s completion records are stored in `watch-groups/<任务编号>/auto-queue.json` (where `任务编号` denotes the task ID). Legacy single-group records are retained as backups.

## 1.0.5 Automatic Continuous Processing

In the “Automatic Continuous Processing” section, select a watch folder and an output folder, configure the visual processing settings above, and click “Start Automatic Processing.” Existing and newly added videos are recursively scanned, processed individually in natural filename order, and automatically saved. Each session uses a fixed set of parameters; stop and restart to change them. In this version, automatic mode processes videos individually without merging or transitions.

- By default, files are queued after their size and modification time remain unchanged for 10 consecutive seconds. This can be adjusted from 3 to 600 seconds. If a source file changes during processing, temporary results from that attempt are discarded, and the new version is queued again once stable. Consider increasing the stabilization period when network transfers or large file copies pause for extended periods.
- The output folder may be inside or above the watch folder. Only saved output files with existing records are skipped; the two folders must not be identical. Symbolic links are not followed, and auxiliary videos and hidden files are excluded.
- Completion records track file path, size, and modification time, preventing the same version from being processed again after refreshing or restarting. To reprocess successfully completed videos with new parameters, use standard manual batch processing.
- Individual video failures are skipped so processing can continue. After stopping, the current video is completed and saved, and the next video is not started. Pending videos resume the next time the task starts.
- A save failure stops acceptance of new files, while unsaved outputs are retained. After fixing or selecting another output folder, click Start to retry saving first and avoid unnecessary re-encoding. If an output has expired, requeue the failed video for processing.
- Failed or previously interrupted videos can be requeued using “Requeue Failed Videos” before restarting. Quitting the application stops folder monitoring and cancels active encoding. Start must be clicked manually after reopening. Picture-in-picture auxiliary videos must be selected again after restarting.

Automatic mode runs only while the local application is open. Directories, parameters, and processing records are stored in `auto-queue.json` in the application data directory. The latest 100 records are displayed in the interface. Imported source videos are neither deleted nor moved. Duplicate output naming and save verification remain enabled.

## 1.0.4 Refresh Button

Added a “↻ Refresh” button in the upper-right corner, with support for ⌘R. When idle, it reloads the interface while retaining settings, videos and auxiliary videos imported through native file pickers, current results, and the output folder. During processing, it refreshes progress only. Active import and save operations are preserved. For files dragged in through the browser, the list is refreshed instead to preserve file objects.

## 1.0.3 Black Line Display Fix

In previous versions, the black line was positioned within the outermost 2 pixels, causing it to overlap with enabled black borders. The new version draws a single horizontal line after cropping, border application, and scaling. Default settings are 90% vertical position, 8px thickness, and 100% opacity, all adjustable. A position of 0% represents the top, 50% the center, and 100% the bottom. Thickness is measured in final output pixels. Enabling “Black Line” applies to new tasks; existing outputs must be reprocessed.

## 1.0.2 Performance Optimization

On the first launch after upgrading, Apple hardware acceleration is automatically enabled, original audio tracks are preserved when compatible, and the software encoding preset is changed to `veryfast`. Subsequent manual changes are retained. Local files are read directly, and video re-encoding is skipped when no visual changes are required and the output codec is compatible. Processing status displays the real-time FFmpeg speed multiplier.

Hardware-encoded output file sizes may differ from software-encoded outputs. Visual effects still require frame-by-frame processing.

## Usage

Open `dist/视频去重.app`, or open the DMG and drag the application into the Applications folder. Select videos or an entire folder, enable the desired processing features, click “Start Processing,” and select an output folder. Folder imports recursively include videos in natural filename order. The order can be adjusted in the list.

Version 1.0.1 removed start/end trimming and always-on mirroring, along with their corresponding legacy settings.

The application retains the original episode merging, full merging, transitions, grid overlays, cropping, color adjustments, sharpening, borders, black lines, picture-in-picture, H.264/H.265 compression, pause, resume, cancel, and logging features. In this application, “dedupe” refers to these video processing operations, not detecting and deleting duplicate files.

Node.js, FFmpeg, and FFprobe are bundled with the application. The main interface uses a native window and WebKit, requiring neither the original website, a service on port 8080, nor a backend login. Videos are not uploaded to external services. Native file selection reads local source files directly without copying them in advance during import. Files dragged in through the browser are still processed using local temporary copies. Original files are not modified; keep them in their original locations until processing finishes. Duplicate output filenames are automatically numbered. Internal output copies are removed only after saving is complete and file size verification succeeds.

Unsaved outputs are retained for 24 hours. Cleanup is paused while the application is closed, and expiration is checked the next time it launches. Quitting cancels active tasks. Unsaved outputs can be saved by selecting a destination folder the next time the application starts. Interrupted encoding tasks must be submitted again.

Vocal separation uses an optional local Demucs installation. By default, the application checks `~/Library/Python/3.9/bin/demucs`; an alternative can be specified through the `DEMUCS_BIN` environment variable. Demucs and its models are not included in the installer, and the first use of a model may require an internet connection for downloading. Regression tests use a mock separator to verify ordering, segmentation, and audio mixing. Real Demucs model inference and output audio track tests have also passed locally using synthetic test audio; subjective audio quality has not been evaluated using real speech recordings.

## Build

```sh
./scripts/build.sh
```

Building requires Xcode Command Line Tools. By default, FFmpeg and FFprobe are extracted from the original `Playground` project dependencies, and Node.js is obtained from the current PATH. Alternative locations can be specified using `NODE_BIN`, `FFMPEG_BIN`, `FFPROBE_BIN`, or `VIDEO_DEDUPE_ORIGINAL`. The current build script targets arm64.

```sh
node --test tests/engine-original.test.js tests/desktop.test.cjs tests/features.test.cjs tests/black-line.test.cjs tests/auto-queue.test.cjs tests/auto-queue-manager.test.cjs tests/auto-queue-desktop.test.cjs
VD_TEST_DEMUCS=1 node --test --test-name-pattern="installed Demucs" tests/features.test.cjs
VD_SELF_TEST_REPORT=/tmp/video-dedupe-smoke.json dist/视频去重.app/Contents/MacOS/VideoDedupe
cat /tmp/video-dedupe-smoke.json
```

Tests cover 18 regression cases from the original engine, as well as desktop service authentication, local imports, actual encoding, output duration, audio tracks, duplicate filename protection, and source file verification. The application self-test verifies the WebKit page, script loading, and desktop adapter. Manual clicking through native file selection dialogs has not been automatically verified.

Local data and diagnostic logs are stored in `~/Library/Application Support/VideoDedupeMac/`. Options are stored in application preferences. The internal HTTP service binds only to a randomly selected port on `127.0.0.1`, generates a unique token on every launch, and validates Host and Origin.

The application uses local ad-hoc signing and has not been signed and notarized through Apple Developer ID. The current build is intended for local use. The reused FFmpeg build contains nonfree components, and its `-L` output explicitly states that it is not redistributable. This package is for local use only. Before public distribution, replace it with a redistributable build and complete formal signing and notarization.

## Files

- `Sources/App.swift`: Native window, file selection, engine lifecycle, and settings persistence.
- `Resources/video-dedupe.html`: Adapted page with an embedded desktop adapter script.
- `Resources/desktop.js`: Desktop adapter source script. Synchronize the embedded page content when modifying it.
- `Resources/server.cjs`: Standalone local service, local imports, and secure saving.
- `Resources/services/video-dedupe/index.js`: Performance-optimized original processing engine.
- `Resources/auto-queue.cjs`: Continuous scanning, file stability detection, serial queues, completion records, and automatic saving.
- `Resources/auto-queue-manager.cjs`: Multi-group task management, persistence, round-robin scheduling, and global output directory exclusion.
- `Resources/auto-queue-ui.js`: Multi-task list, per-group folder selection, and status updates.
- `tests/`: Engine regression, desktop integration, and automatic queue tests.
