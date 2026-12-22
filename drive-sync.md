# Google Drive Sync

Drive sync backs up extension page state through the Save to Notion account integration. It is a separate cloud path from Notion page creation. The feature is documented as Beta in the user guide: automatic sync uploads a local snapshot; restoring from Drive is a user-initiated operation that merges cloud data into local state.

```mermaid
flowchart TD
    Mutation[Local page / highlight mutation] --> Dirty[Dirty revision tracking]
    Alarm[Chrome alarm scheduler] --> Check[Auto-sync eligibility]
    Dirty --> Check
    Check -->|eligible| Snapshot[Build unified local snapshot]
    Snapshot --> Hash[Compute snapshot hash]
    Hash --> Upload[Account token + Drive upload]
    Upload --> Meta[Update uploaded revision / metadata]
    Manual[User clicks Restore] --> Download[Fetch cloud snapshot]
    Download --> Merge[Merge with local state]
    Conflict[Remote snapshot newer / conflict] --> Review[Mark for manual review]
```

## Automatic sync is upload-only

Dirty tracking marks mutations that should trigger a later backup. The scheduler determines whether an upload can run, and the orchestrator builds and hashes a snapshot before uploading. Automatic sync does not silently download or replace local data. Failed upload is not an immediate unbounded retry loop; scheduling and error metadata determine later eligibility.

## Manual restore and conflict behavior

The user guide describes restore as manual merge: cloud-only records can be added or updated while local-only records remain. If remote state is newer in a way that requires user judgment, automatic upload must not force-overwrite it; the sync state is marked for manual review. If the UI reports a sync size limit, export a local backup and remove unneeded records before trying again.

## Source

- [Drive sync controller](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/DriveCloudSyncController.js)
- [Drive handlers](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/handlers/driveSyncHandlers.js)
- [Auto-sync orchestration](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/handlers/driveAutoSync.js)
- [Alarm scheduler](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/handlers/driveAlarmScheduler.js)
- [Snapshot builder](https://github.com/cowcfj/save-to-notion/blob/main/scripts/sync/driveSnapshot.js) · [Snapshot hash](https://github.com/cowcfj/save-to-notion/blob/main/scripts/sync/driveSnapshotHash.js)
- [Beta behavior and restore notes](https://github.com/cowcfj/save-to-notion/blob/main/USER_GUIDE.md)
