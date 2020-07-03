1. To See Image Logs:

```
docker logs -f <CONTAINER_ID>
```
2. You can push a new image to this repository using the CLI

```
docker tag local-image:tagname new-repo:tagname
docker push new-repo:tagname
````

3. mySql on Docker

```
docker run --detach --env MYSQL_ROOT_PASSWORD=dummypassword --env MYSQL_USER=root --env MYSQL_PASSWORD=dummytodos --env MYSQL_DATABASE=todos --name mysql --publish 3306:3306 mysql:5.7
```

4. Docker container stop

```
docker stop image-name
```

4- check all container list

```
docker container ls -a
```

5- To see docked images

```
 docker images
```

6- To create docker image

```
docker build . -t brainy-api
```