#### Display hex
`:%!xxd`

#### Save with sudo
`:w !sudo tee %`

#### Save with sudo
`:%s/\s\+$//`

#### grep in quickfix
`:vimgrep /an error/ *.c`

`:vimgrep /\<FileName\>/ *.h include/*`

`:vimgrep /myfunc/ **/*.c`

Related commands:
* hexdump
* hd
* man ascii