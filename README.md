# Pacote Pense & Cre

Open **File > Build with PenseCre** to configure scenes and build output.

- **Build** creates the player without archiving or installer generation.
- **Build + Archive** builds the player, then applies the configured ZIP and installer options.
- **Archive** applies those options to existing build output.

### Include extra files and folders

In **To add**, directly below **To delete**, enter absolute paths in double quotes separated by spaces. One unquoted absolute path also works.

```text
"C:\Release Assets\README.txt" "D:\Delivery Files\Support"
```

For a combined build, use the first scene's field. With **One Build Per Scene**, each scene has its own field. The setting is optional and defaults to blank in existing configurations.

All three build commands copy the listed items after applying **To delete**. Files and folders retain their names and folder structure beside the player executable. Copying finishes before ZIP or installer creation. The console identifies skipped items, including missing, relative, or linked paths and names already present in the build folder. To refresh a previously copied extra, put its build-relative name in **To delete** and keep its absolute source path in **To add**.

When **Archive to Zip** is enabled, ZIP creation runs in the background after foreground build, output cleanup, additions, and installer steps finish. The editor remains available. One-build-per-scene mode produces a sequential batch of ZIPs. Existing ZIP names and destinations are preserved; a completed ZIP is never overwritten.

The build window shows the current archive, phase/file, processed file/byte counts for that ZIP (reset for each action), and its queue position, such as 2/4. These are activity counters, not an estimated completion percentage. Close and reopen the window to reconnect to the same ZIP operation.

Choose **Cancel ZIP** to stop unfinished zipping. The operation closes its files, removes its own temporary `.partial` output, and skips queued ZIPs. Uncompressed build output and ZIPs already completed remain available. An archive finishing publication as cancellation is requested may still complete; it is retained. If cleanup fails, the error identifies the leftover file to close/remove before rebuilding.

Requesting another Build, Build + Archive, or Archive while zipping first opens a confirmation. **Cancel ZIP and Build** (or Archive) cancels unfinished work and waits for partial-file cleanup before starting the requested action exactly once. **Keep Zipping**, Escape, or dismissing the dialog abandons the new action before its build side effects start. Closing the window while that new action is waiting discards the pending action.

When Unity reports script compilation starting, active zipping is cancelled. Assembly reload is deferred until worker cleanup finishes. Unity may defer the compilation itself while the ZIP owns its reload lock; use Cancel ZIP to apply pending script changes sooner. Quitting during zipping first requests cancellation and defers that quit attempt: retry normal quit when cleanup is finished, preserving Unity's regular save prompts. Forced termination cannot guarantee cleanup.

## Programmatic editor usage

Call `Build.AddAfterBuild(buildScenes, buildInfo, target, toAdd)` after output cleanup and before packaging to apply extras programmatically. Pass the scene setting for the build being prepared.

The existing `Build.Zip(...)` signature now schedules background work and returns promptly. Returning no longer means the ZIP exists. Observe `BuildZipOperation.IsActive` and `BuildZipOperation.Status` on the editor main thread for completion, cancellation, or failure; `Changed` notifications also run on the main thread. `BuildZipOperation.Cancel()` requests non-blocking cancellation. Direct conflicting `Build.Zip` / `Build.RunBuild` calls reject the conflict without silently cancelling another operation or displaying an interactive prompt.

Paths/configuration are captured before dispatch. Worker code reads ordinary files only; editing build output manually while it is being zipped is unsupported. Symbolic links/reparse points and directory depth beyond 128 fail explicitly rather than following cycles or silently omitting files. Very slow or stalled storage can delay cancellation beyond the normal local-storage target.

This change adds no packages, assembly definitions, or runtime settings. It uses the existing editor assemblies and framework ZIP/task APIs. The package's declared Unity minimum remains unchanged; legacy-version compatibility must be verified separately from Unity 6000.3.14f1 validation.
