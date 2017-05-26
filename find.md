#### Delete files older than 5 days in the current directory
`find /path/to/files* -maxdepth 1 -type f -mtime +5 -exec rm {} \;`