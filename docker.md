### Delete all untagged images 
`$ docker rmi $(docker images -q --filter "dangling=true")`

### Delete all containers
`$ docker rm $(docker ps -aq)`