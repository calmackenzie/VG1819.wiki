### Coroutines / Jobs
The purpose of a Job (in kitten) is to offload a task to a different thread.
A K_Routine is a type of Job that calls a std::function in a loop.
The bound function, funcName, must be of the form `void funcName(std::tuple<Args...> p_parameter)`.
You can make a function that takes as many parameters as you want with the tuple.
Additionally, you may pause and resume your thread at any time.  If you plan to have your routine paused for a long time then you should delete and recreate your coroutine instead of pausing and resuming it. 

### QuickStart Example
AsyncFileOperations is a class that uses the Job system.  It binds the function `fileOperationCycle(std::tuple<int> p_params)` to a K_Routine through the job manager in its constructor.  It does not require a `std::tuple<int>` as a parameter to operate, but every bound function must have a single `std::tuple` as a parameter -- even if you do not need it.

Here is how it creates the job:
```
std::function<void(std::tuple<int>)> func = BIND_FUNC(AsyncFileOperations, fileOperationCycle);
m_fileSavingRoutine = K_JobManager::createJob<int>(func, std::make_tuple(0), true);
```
BIND_FUNC is a macro in K_JobManager:
```
#define BIND_FUNC(className, funcName) std::bind(&className::funcName, this, std::placeholders::_1)
```
It is a shortcut to bind a member function. It will not work for static functions! You have to type that yourself or make a macro for it somewhere.

In `K_JobManager::createJob<int>(func, std::make_tuple(0), true);` func is the bound function,`std::make_tuple(0)` is the parameters for the function, and `true` is a boolean indicating the job should continuously repeat. 

The types you put in <> are the types,in order, your `std::tuple` takes.

### Deleting Your Coroutine
If your coroutine is only going to run once, then it will automatically be deleted when it reaches the end of its life by `K_JobManager` for you.  You can ignore the pointer returned by `createJob`.

If your coroutine will run continuously, then it will be deleted asynchronously when you call `K_JobManager::deleteJob(K_Job* p_job)`. You are guarenteed that your function will exit before the thread is terminated.
You can also block the thread you are on and wait for your coroutine to finish by calling `stop()` on your `K_Routine` or `K_Job`. It will then be asynchronously deleted by `K_JobManager`.

### Why don't I always stop coroutines asynchronously with `deleteJob()` ?
If your routine uses member variables that are about to be deleted or go out of scope, then you have to `stop()` your routine or it will try access something that it cannot.  If your routine does not require member variables (it should probably be static then as well) and can operate on nothing or through parameters, then it is best to delete it asynchronously with `deleteJob()` as to not block the thread you are on.

### Another example
`K_JobManager` actually uses coroutines to make other coroutines work! You can see an example of changing the parameters while the coroutine is running in `K_JobManager` as well. 