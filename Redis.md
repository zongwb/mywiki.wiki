##### Delete all keys matching a pattern
`$ redis-cli -p 6479 KEYS "prefix.*" | xargs redis-cli -p 6479 DEL`