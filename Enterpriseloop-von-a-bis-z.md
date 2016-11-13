# Awk
```awk
BEGIN { 
  while(1) { 
    system("./doit.sh") 
    system("sleep 1"); 
  } 
}
```
# Batch
```batch
@echo off
cls
:loop
start run.exe
ping -n 2 127.0.0.1 > NUL
goto :loop
```
# Cron
```
*/1 * * * * ps -ef | grep server || /etc/init.d/server start
```
# Docker
```
docker run --restart=yes shop
```
# Erlang
```erlang
-module(worker_sup).
-behaviour(supervisor).
...
start_link() ->
  supervisor:start_link({local, ?MODULE}, ?MODULE, []).

restart_child() ->
  supervisor:restart_child(?MODULE, worker).

init([]) ->
  {ok, {{ one_for_one, 5, 10}, [
    {worker, {worker, start_link, []}, transient, 2000, worker, [worker]}
  ]}}.
```
# Fortran
# Go
```go
package main
import "time"

func mymain() {
	defer func() {
		recover()
	}()
	doit()
}

func main() {
	for {
		mymain()
		time.Sleep(1 * time.Second)
	}
}
```
# Haskell
# Java
# Kixtart
```
WHILE 1
    shell run.exe
    sleep 1
LOOP
```
# LabView
# Monit
```
check process mysqld with pidfile /var/run/mysqld/mysqld.pid
  group mysql
  start program = "/etc/init.d/mysql start"
  stop program = "/etc/init.d/mysql stop"
  if failed host 127.0.0.1 port 3306
    with timeout 15 seconds
  then restart
```
# NASM
# Objective-C
# PHP
```php
<?php
while (true) {
    try {
        $dbh = new PDO("mysql:host=localhost;dbname=blahblah", $user, $pass);
        break;
    } catch (PDOException $e) {
        echo "Something went wrong, retrying...";
        usleep(500);
    }
}
```
# Python
```python
from time import sleep
while True:
  main()
  sleep(1)
```
# Ruby
```ruby
loop do
  main rescue nil
  sleep 1
end
```
# Systemd
```
[Service]
Type=forking
ExecStart=/etc/init.d/esb start
ExecStop=/bin/sh -c "kill -9 \"$(cat /var/run/esb.pid)\""
# Retry harder
Restart=always
RestartSec=1s
```
# Tcl
```
proc retry {body args} {                                                                                                                
    if {[lindex $args end-1] == "finally"} {                                                                                            
        set traps [lrange $args 0 end-2]                                                                                                
        set finally [lrange $args end-1 end]                                                                                            
    } else {                                                                                                                            
        set traps $args                                                                                                                 
        set finally {}                                                                                                                  
    }                                                                                                                                   
    while 1 {                                                                                                                           
        uplevel [list try $body {*}$traps on ok {} break {*}$finally]                                                                   
    }                                                                                                                                   
}                                                                                                                                       
                                                                                                                                        
retry {                                                                                                                                 
    send_message "Hello"                                                                                                                
} trap NetworkBusy {msg info} {                                                                                                         
    puts "Ooopsi: $msg"                                                                                                                 
    after 1                                                                                                                             
}proc retry {body args} {                                                                                                                
    if {[lindex $args end-1] == "finally"} {                                                                                            
        set traps [lrange $args 0 end-2]                                                                                                
        set finally [lrange $args end-1 end]                                                                                            
    } else {                                                                                                                            
        set traps $args                                                                                                                 
        set finally {}                                                                                                                  
    }                                                                                                                                   
    while 1 {                                                                                                                           
        uplevel [list try $body {*}$traps on ok {} break {*}$finally]                                                                   
    }                                                                                                                                   
}                                                                                                                                       
                                                                                                                                        
retry {                                                                                                                                 
    send_message "Hello"                                                                                                                
} trap NetworkBusy {msg info} {                                                                                                         
    puts "Ooopsi: $msg"                                                                                                                 
    after 1                                                                                                                             
}
```
# Unix Shell
```sh
while sleep 1; do
:
done
```
# Visual Basic for Applications (VBA)
# XSLT
# Z
goto [#Awk](https://github.com/eloop-congress/enterprise-patterns/wiki/Enterpriseloop-von-a-bis-z#awk)
