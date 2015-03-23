### Overridden event handlers

#### handleRemoteDelete()
The moved files was hard-deleted on another device. Since it is still used, upload it again. However, the history of the file is lost due to the hard-delete.

1. Perform the task [[updateTimeAndQueue|Aggregation-Queue#update-an-actions-timestamp-and-restore-the-queue-order]].
2. Change to `LocalCreateState`.

#### handleRemoteCreate (), handleRemoteMove (), handleRemoteUpdate ()

Handling these cases is considered to complex for the state machine. Hence, they are solved by issuing a force synchronization operation as described [[here|TODO]]