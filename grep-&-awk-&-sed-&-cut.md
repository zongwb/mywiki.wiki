#### grep a text file with binary data
`$ cat -v file.txt | grep <pattern>`

#### Print a column
`$ awk '{if (length($2)>16) print $2}'`

#### Print selected lines
`$ sed -n '30000,30002p' file.txt `

#### Print the 4th column separated by a space
`$ cut -d' ' -f4 keys.done`

#### Delete matching lines
`$ sed -i '/git.garena.com\/shopee-server\/shopee/d' search/*.go`