#### Display listening ports
`$ netstat -ltunp`

#### Display all connections
`$ netstat -atunp`

#### Monitor socket keepalive options
`$ netstat -c --timer`

#### Display IO stats every 2 seconds
`$ iostat -kx 2`

#### Display virtual memory stats every 2 seconds, in MB
`$ vmstat -S m -w 2`