#### Time wait
`$ sysctl net.ipv4.tcp_fin_timeout`

#### Port range
`$ sysctl net.ipv4.ip_local_port_range`

#### Connection reuse (use with care)
`$ net.ipv4.tcp_tw_reuse=1`

#### Connection recycle (use with care)
`$ net.ipv4.tcp_tw_recycle=1`

#### Complete connection queue (accept queue)
`$ sysctl net.core.somaxconn=1024`

#### Incomplete connection queue (SYN queue)
`$ sysctl net.ipv4.tcp_max_syn_backlog`

#### Show process listening on a port
`lsof -nP -iTCP:$PORT | grep LISTEN`

`lsof -nP -i:$PORT | grep LISTEN`
