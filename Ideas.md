A very rough list of ideas.

**Semaphore**

This will allow locks to be placed around a command.

* Only execute one at a time in a distributed environment.
* Only execute once per a certain time frame. The lock would need to be released in the future. If the command crashed we would need a way to release it.
* The command should be able to define its own hash. So if it was once per database row, the id of the row could be used along with the command hash.
* There could also be a can execute function...


**Retry logic**

**Caching**

**Unique**

**Guaranteed**



**Distributed**
