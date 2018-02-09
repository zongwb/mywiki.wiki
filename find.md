#### Find all files belonging to a user
`$ find /path -user <user> -type f`

#### Find all directories belonging to a user
`$ find /path -user <user> -type d`

#### Delete files older than 5 days in the current directory
`find /path/to/files* -maxdepth 1 -type f -mtime +5 -exec rm {} \;`

#### Replace text in multiple files
`$ find . -name *.go -exec sed -i 's/pattern/replacement/g' {} \; `

#### Delete files smaller/larger than 30KB in the current directory
`find /path/to/files* -maxdepth 1 -type f -size -30k -exec rm {} \;`
`find /path/to/files* -maxdepth 1 -type f -size +30k -exec rm {} \;`
