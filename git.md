#### Show a file's history (with diff)
`$ git log -p <file>`

#### Revert a file to a specific commit
`$ git checkout <commit id> -- file1/to/restore file2/to/restore`

#### Change a remote's URL
`$ git remote set-url origin https://github.com/USERNAME/OTHERREPOSITORY.git`

#### Use SSH instead of HTTP(S)
`$ git config --global url."ssh://git@github.com".insteadOf "https://github.com"`

#### Delete a remote tag
`$ git push --delete origin tagname`