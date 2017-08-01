#### Find swap usage per process
`for file in /proc/*/status ; do awk '/VmSwap|Name/{printf $2 " " $3}END{ print ""}' $file; done | sort -k 2 -n -r `

#### To free page cache:
`echo 1 > /proc/sys/vm/drop_caches`

#### To free dentries and inodes:
`echo 2 > /proc/sys/vm/drop_caches`

#### To free page cache, dentries and inodes:
`echo 3 > /proc/sys/vm/drop_caches`

#### Change swappiness
`echo 1 > /proc/sys/vm/swappiness`