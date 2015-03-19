The `ActionExecutor` is responsible for the execution of network operations that are ready. This includes two tasks: checking if `FileComponent`s are ready to initiate the start of the execution and periodically checking and reacting on the execution's state. As soon as the operation ends successfully or with an error, appropriate measurements have to be taken

##The two threads
These two permanent and parallel tasks are performed in two separate threads.

`executorThread`: checks periodically if the `FileComponent` at the head of the `FileEventManager.fileComponentQueue` is [[ready|TODO]]. In this case, it initiates the start of the desired operation by calling `execute()` on the `FileComponent`s `Action`, which in turn generates an `ExecutionHandler` for this operation. 

`asyncHandlesThread`: is responsible to periodically check these `ExecutionHandle`s to see if a network operation concluded, either successfully or with an error.

##Starting a network operation

In `processActions()` the `executorThread` runs an endless loop to
1. check if the `FileComponent` at the head of FileEventManager.fileComponentQueue` is ready to be executed (using `isTimerReady()`). In this case
2. check if an execution slot is free
3. remove the `FileComponent` from [[various data structures]] (e.g. from previously failed operations)
4. start the next operation using the ExecutionHandle ehandle = Action.execute(IFileManager);
5. Put `ehandle` to the `BlockingQueue<ExecutionHandle> asyncHandles`
##Useful methods
