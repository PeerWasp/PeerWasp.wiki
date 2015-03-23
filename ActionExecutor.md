The `ActionExecutor` is responsible for the execution of network operations that are ready. This includes two tasks: checking if `FileComponent`s are ready to initiate the start of the execution and periodically checking and reacting on the execution's state. As soon as the operation ends successfully or with an error, appropriate measurements have to be taken

***

* [[The two threads | actionexecutor#the-two-threads]]
* [[Start an execution | actionexecutor#start-an-execution]]
* [[Handle a terminating execution| actionexecutor#handle-a-terminating-execution]]
* [[Properties| actionexecutor#properties]]
* [[Methods| actionexecutor#methods]]

***

##The two threads
These two permanent and parallel tasks are performed in two separate threads.

`executorThread`: checks periodically if the `FileComponent` at the head of the `FileEventManager.fileComponentQueue` is ready. In this case, it initiates the start of the desired operation by calling `execute()` on the `FileComponent`s `Action`, which in turn generates an `ExecutionHandler` for this operation. 

`asyncHandlesThread`: is responsible to periodically check these `ExecutionHandle`s to see if a network operation concluded, either successfully or with an error.

## Start an execution

In `processActions()` the `executorThread` runs an endless loop to

1. check if the `FileComponent` at the head of `FileEventManager.fileComponentQueue` is [[ready|TODO]] to be executed (using `isTimerReady()`) and if an execution slot is free. In this case
2. remove the `FileComponent` from [[various data structures]] (e.g. from previously failed operations)
3. start the next operation using the ExecutionHandle ehandle = Action.execute(IFileManager)
4. Put `ehandle` to the `BlockingQueue<ExecutionHandle> asyncHandles`

## Handle a terminating execution

The thread `asyncHandlesThread` starts the Runnable `ExecutingActionHandler` to repeatedly take the first `ExecutionHandle` from the queue and wait some time for it to finish (~ some seconds). Note that the described procedure is only relevant if the application is not in the force synchronization state described [[here|TODO]]. In the force synchronization state, the whole PeerWasp content is compared between the network and the local file system and inconsistencies are resolved. Thus, the executions which are still running are not relevant in this case anymore. If PeerWasp is not in the force synchronization state, do the following.


1. If a `TimoutException` occurs, the `Future` in the `ExecutionHandle` did not conclude in time.
 1. Increment the timeout counter `ExecutionHandle.incrementTimeouts()`
 2. If the maximal number of acceptable timeouts is not yet reached, put the `ExecutionHandle` back to the `BlockingQueue<ExecutionHandle> asyncHandles`
 3. Otherwise, add the path of the file to the `FileEventManager.failedOperations` and initiate a forced synchronization procedure as described [[here|TODO]].
2. If an `ExecutionException` occurs, determine the correct handling depending on the `ErrorCode`.
3. If no exceptions occur, the execution was successful. Publish a `FileExecutionSucceededMessage` on the `MessageBus` and finalize the execution.
  1. Set the `isUploaded()` flag to true if the file is not in the `LocalHardDeleteState`, to false otherwise.
  2. Call `Action.onSucceeded()` to cleanup it up as described [[here|TODO]].
  3. If the `Action` changed during the last execution, put it back to the `FileEventManager.fileComponentQueue`

## Properties

* `IPeerWaspConfig peerWaspConfig`: Used to define important runtime parameters, e.g. how many execution slots (to limit the number of concurrent interactions with Hive2Hive) are available.

* `IFileManager fileManager`: Provided to the `Action` to use the Hive2Hive API.

* `BlockingQueue<ExecutionHandle> asyncHandles`: Used to store the handles of running executions.

* `Thread asyncHandlesThread`: Used to check periodically the running executions.

* `Thread executorThread`: Used to start new executions.

* `boolean forceSyncRunning`: Returns `true` if the force synchronization is currently active.


## Methods
* `onForceSync(ForceSyncMessage message)`: Is a handler listening on the `MessageBus` for messages of the specified type. They are used to define if PeerWasp is in the force synchronization state or not.

* `isExecuteSlotFree()`: Returns true if the number of active `ExecutionHandles` is lower than the maximal number of concurrent executions defined in `peerWaspConfig`.

* `isTimerReady(IAction action)`: Returns true if `action` is old enough to be handled.
