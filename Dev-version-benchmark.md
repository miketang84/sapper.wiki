2017-05-12

mike@mike-Vostro-3653:~/works2/wrk$ uname -a  
Linux mike-Vostro-3653 4.10.0-20-generic #22-Ubuntu SMP Thu Apr 20 09:22:42 UTC 2017 x86_64 x86_64 x86_64 GNU/Linux

Intel(R) Core(TM) i3-6100 CPU @ 3.70GHz  
4 cores, 8G DDR3  
but following benchmark result only use **single core** now.

return only: "hello world!"

```
==== sapper ====
mike@mike-Vostro-3653:~/works2/wrk$ ./wrk -t2 -c100 -d30s http://127.0.0.1:1337
Running 30s test @ http://127.0.0.1:1337
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   630.67us  178.49us  12.56ms   95.92%
    Req/Sec    80.06k     9.00k   96.27k    76.00%
  4778589 requests in 30.00s, 405.59MB read
Requests/sec: 159271.74
Transfer/sec:     13.52MB

==== hyper ====
mike@mike-Vostro-3653:~/works2/wrk$ ./wrk -t2 -c100 -d30s http://127.0.0.1:3000
Running 30s test @ http://127.0.0.1:3000
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   526.03us  208.00us  13.00ms   96.47%
    Req/Sec    96.36k     8.62k  114.40k    78.67%
  5752087 requests in 30.00s, 482.73MB read
Requests/sec: 191706.79
Transfer/sec:     16.09MB
```
