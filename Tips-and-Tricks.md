This page compiles a random assortment of useful tips and tricks for using VIVO with Docker

## Remove Docker caches
If you aren't seeing expected code or dependency updates, try removing Docker's caches before composing.   
`docker-compose up -d --build --force-recreate --renew-anon-volumes`

## Login to Docker shell
1. Confirm docker image name  
`sudo docker ps`
2. Run bash (replace vivo-docker2_vivo with the image name determined above if different).  
`sudo docker exec –it vivo-docker2_vivo_1 /bin/bash`

## View Docker compose logs
`docker logs vivo-docker2_vivo_1`  
`docker logs vivo-docker2_vivo_1 --follow`
