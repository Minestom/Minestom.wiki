Schedulers are pretty straightforward, it allows to execute an action based on time.

There are 3 kinds of schedulers, each one of them is accessible by getting the SchedulerManager by calling
```java
SchedulerManager schedulerManager = MinecraftServer.getSchedulerManager();

// First scheduler, the repeating task
schedulerManager.addRepeatingTask(new TaskRunnable() {
   @Override
   public void run() {
   // This method is gonna be called every 5 ticks
}, new UpdateOption(5 /*Time in tick*/, TimeUnit.TICK));

// Second scheduler, the delayed task
schedulerManager.addDelayedTask(new TaskRunnable() {
   @Override
   public void run() {
   // This method is gonna be called after 1 tick
}, new UpdateOption(1 /*Time in tick*/, TimeUnit.TICK));

// The third and last one, the shutdown task
schedulerManager.addShutdownTask(new TaskRunnable() {
   @Override
   public void run() {
   // This method is gonna be called when the server shutdown
   // Can be used to save cached data
});

```