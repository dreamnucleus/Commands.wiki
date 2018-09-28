A very rough list of ideas.

**Semaphore**

This will allow locks to be placed around a command.

* Only execute one at a time in a distributed environment.
* Only execute once per a certain time frame. The lock would need to be released in the future. If the command crashed we would need a way to release it.
* The command should be able to define its own hash. So if it was once per database row, the id of the row could be used along with the command hash.
* There could also be a can execute function...

**Build**
Something similar to the asp.net core builder with ext methods.

**Logging**

**Validation**

**Caching**

For read commands, a cache could be used.

**Unique**

**Guaranteed**

Could we somehow create a way to 

**Retry logic**

Interesting... This cannot be done with pipelines or notifications... Both cannot return new result what is what we need. It is different to how ASP.NET Core did it with calling next.. This also stops caching from occuring...

**Sharing of data**

Interesting how to best share data between many commands. It can be done, but how best to do it without writing a lot of code.

**Distributed Commands**

**Distributed Pipeline/Notification**

A notification could be sent out via a queue. There would need to be a call back mechanism to ensure the execution actually occurred.

**Code Generation**

Swagger...

**RX**


**Blockchain**


**Allow multiple handlers**

**Operation**

A simpler way to join many commands, flowing on the data...

**Roslyn**

**Names**

command, do, arrange, act, perform, fulfil, accomplish, satisfy, work, ask, flow, stream, result

conocido, commando, comandar, arreglo, acuerdo, medida, realizar, conquista