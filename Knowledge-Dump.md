## Useful information and links
Please post useful documentation/conceptual links you find here! Hopefully we can get a solid library of knowledge built by the end of the project.

### Docker
[Docker: Present and Future (infoq)](http://www.infoq.com/articles/docker-future?utm_source=reddit&utm_medium=link&utm_campaign=docker_evolution_article) : useful high-level tech overview

[Docker Tutorial](https://www.docker.com/tryit/)

### Go
[A tour of go](http://tour.golang.org/#1)

### JavaScript
Obligatory talk from [Doug Crockford](http://www.youtube.com/watch?v=hQVTIJBZook) about JavaScript.

### Helpful Docker commands

- Destroy all stopped containers (add -f to destroy running containers as well):
`docker rm $(docker ps -aq)`

- Delete all images:
`docker rmi $(docker images -q)`

- Delete all old images:
`docker rmi $(docker images -q | grep "<none>" | awk '{print $3}')` 