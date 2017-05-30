#### Turn off buffering completely for stdin, stdout and stderr
`$ stdbuf -i0 -o0 -e0 <command>`

#### Change stdout and stderr to line buffering
`$ stdbuf -oL -eL <command>`

