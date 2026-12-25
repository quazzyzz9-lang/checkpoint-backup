# Checkpoint Backup

Checkpoint Backup is a local browser prototype for manually recording tasks, progress, next steps, and relevant locations. The interface is in Romanian. It keeps browser-local drafts and checkpoint history and supports JSON export and import.

Download and open CheckpointBackup.html in a browser. Update the fields manually, create checkpoints, and export a separate JSON backup. Optional file synchronization depends on browser support; after reloading, reconnect the file and import it first if you need to recover its contents.

Browser storage can be cleared, so keep an export. The app does not automatically read conversations or Skydive memory and cannot guarantee recovery after an abrupt crash. Backup JSON can contain private context; keep it private.

Testing: reload, history restore, and JSON export/import worked in Brave. Local file synchronization was unavailable there. In Edge InPrivate, synchronization to a new test file and recovery after reload/import worked. Crash recovery and automatic memory access were not verified.
