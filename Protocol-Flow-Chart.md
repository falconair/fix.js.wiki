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
[has required fields]->true[handle seq-reset (no gap-fill)]
...
```



http://www.nomnoml.com/