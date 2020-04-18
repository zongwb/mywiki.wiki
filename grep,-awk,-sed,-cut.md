#### grep OR condition
`$ grep "pattern_a\|pattern_b" file`

#### grep a text file with binary data
`$ cat -v file.txt | grep <pattern>`

#### grep from Golang files, ignoring the .git and vendor folder
`find . -type f -name "*.go" -not -path "./vendor/*" -not -path "./.git/*" | xargs grep -ni --color <search_phrase>`

#### Print 2nd column only if its length is greater than 16
`$ awk '{if (length($2)>16) print $2}'`

#### Print selected lines
`$ sed -n '30000,30002p' file.txt `

#### Print the 4th column separated by a space
`$ cut -d' ' -f4 keys.done`

#### Delete matching lines
`$ sed -i '/git.garena.com\/shopee-server\/shopee/d' search/*.go`

#### Replace text in a file
`sed -i -e 's/few/asd/g' hello.txt`

#### Compute the average of a column
`$ awk '{ total += $2; count++ } END { print total/count }' file.txt`

or

`$ count=0; total=0; for i in $( awk '{ print $2; }' file.txt );\
do total=$(echo $total+$i | bc ); \
((count++)); done; echo "scale=2; $total / $count" | bc
5.25`

#### Shell parameter expansion
`$ string="a,b,c,d,e" `

`$ echo "${string//,/$'\n'}" `

`a`

`b`

`c`

`d`

`e`
