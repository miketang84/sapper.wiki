2017-05-12

mike@mike-Vostro-3653:~/works2/wrk$ uname -a  
Linux mike-Vostro-3653 4.10.0-20-generic #22-Ubuntu SMP Thu Apr 20 09:22:42 UTC 2017 x86_64 x86_64 x86_64 GNU/Linux

Intel(R) Core(TM) i3-6100 CPU @ 3.70GHz  
4 cores, 8G DDR3  
but following benchmark result only use **single core** now.

return only: "hello world!"

```
mike@mike-Vostro-3653:~/works2/sapper/examples/tiny$ cargo run --release
     Running `target/release/tiny`
Listening on http://127.0.0.1:1337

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

Rocket test: added by Mike Tang 05-15  
return only: "hello world!"

mike@mike-Vostro-3653:~/works2/Rocket/examples/hello_world$ cargo run --release > /dev/null
```
mike@mike-Vostro-3653:~/works2/wrk$ ./wrk -t2 -c100 -d30s http://127.0.0.1:8000
Running 30s test @ http://127.0.0.1:8000
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   139.21us  487.65us  35.55ms   98.99%
    Req/Sec    30.68k     2.27k   33.76k    76.74%
  918810 requests in 30.10s, 127.93MB read
Requests/sec:  30525.16
Transfer/sec:      4.25MB

===========

mike@mike-Vostro-3653:~/works2/Rocket/examples/hello_world$ sudo ROCKET_ENV=prod /home/mike/.cargo/bin/cargo run --release
    Finished release [optimized] target(s) in 0.0 secs
     Running `/home/mike/works2/Rocket/target/release/hello_world`
🚀  Rocket has launched from http://0.0.0.0:80

mike@mike-Vostro-3653:~/works2/wrk$ ./wrk -t2 -c100 -d30s http://127.0.0.1:80
Running 30s test @ http://127.0.0.1:80
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    26.09us   68.10us  16.11ms   99.53%
    Req/Sec   147.01k    19.18k  167.21k    65.00%
  4389986 requests in 30.03s, 611.25MB read
Requests/sec: 146172.64
Transfer/sec:     20.35MB
```

Rocket will use all cores to execute at current version.
