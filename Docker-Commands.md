1. To See Image Logs:

```
docker logs -f <CONTAINER_ID>
```
2. You can push a new image to this repository using the CLI

```
docker tag local-image:tagname new-repo:tagname
docker push new-repo:tagname
````