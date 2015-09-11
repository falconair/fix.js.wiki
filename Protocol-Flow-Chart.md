Protocol Flow Chart
===================
```
[is loggedin]->yes[handle persistence]
[handle persistence]->always[check req fields]

[is loggedin]->no[has tag 35]
[has tag 35]->false[ERROR]
[has tag 35]->true[is logon]
[is logon]->false[ERROR]
[is logon]->true[handle heartbeat]
[handle heartbeat]->always[should respond to logon]
[should respond to logon]->true[send logon response]
[send logon response]->always[handle logon ok]
[should respond to logon]->false[handle logon ok]
[handle logon ok]->always[handle persistence]

[handle persistence]->always[has required fields]
[has required fields]->false[ERROR2]

[has required fields]->seq-reset[handle seq-reset]
[has required fields]->not seq-reset[check seqnums]

[check seqnums]->expected[process msg]
[check seqnums]->too low[ERROR3]
[check seqnums]->too high[request resend]
[check seqnums]--[<note>what if posdup?]

[process msg]->seq-reset[handle seq-reset]
[process msg]->test-request[handle test-request]
[process msg]->resend-request[handle resend-request]
[process msg]->logout[handle logout]
```



http://www.nomnoml.com/