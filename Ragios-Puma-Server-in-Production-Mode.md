Ragios server is powered by Puma, and runs in development mode by default. To run it in production mode edit the *server.rb* file in the Ragios root directory and uncomment the following settings.
```ruby
environment 'production'

daemonize true

stdout_redirect 'log/stdout.log', 'log/stderr.log'
stdout_redirect 'log/stdout.log', 'log/stderr.log', true
```

Puma doesn't create log files so we have create it from Ragios root directory:
```
touch log/stdout.log
touch log/stderr.log
```
We can then run Ragios in Production mode by starting it as we would normally do:
```bash
./ragios s start
# Puma starting in single mode...
# * Version 2.10.2 (ruby 2.1.2-p95), codename: Robots on Comets
# * Min threads: 0, max threads: 16
# * Environment: production
# * Daemonizing...

```
It can be stopped using the command: 
```bash
./ragios s stop
# Stopping Ragios...
# Command stop sent success
```
The logs standard output log could be monitored from the Ragios root directory with tail:
```bash
tail -f log/stdout.log -n 300
```
The error logs could be monitored with:
```bash
tail -f log/stderr.log -n 300
```
