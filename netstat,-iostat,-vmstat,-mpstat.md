#### Display listening ports
`$ netstat -ltunp`

#### Display listening ports (MacOS)
`$ lsof -n -i:$PORT | grep LISTEN`

`$ lsof -n -i4TCP:$PORT | grep LISTEN`

`$ lsof -n -iTCP:$PORT | grep LISTEN`

#### Display all connections
`$ netstat -atunp`

#### Monitor socket keepalive options
`$ netstat -c --timer`

#### Display IO stats every 2 seconds for 5 times
`$ iostat -kx 2 5`

#### Display virtual memory stats (in MiB) every 2 seconds for 5 times
`$ vmstat -S m -w 2 5`

#### Display CPU stats every 2 seconds for 5 times
`$ mpstat -A 2 5`