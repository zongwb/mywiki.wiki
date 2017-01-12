## awk - text processing

#### Print a column
`$ awk '{if (length($2)>16) print $2}'`

#### Print selected lines
`$ sed -n '30000,30002p' file.txt `
