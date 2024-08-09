This time let us use something readymade like 2 minutes noodles.

Create a folder  \
`$ mkdir dbstuff` \
`$ cd dbstuff`

Now we will take a pre-built image from the Docker Hub for mongodb our db. \
`$ docker pull mongo:latest`  

Run this container and use -v to persist the data in your local a cool way to ensure containers may come and go but my data remains with me in mongodib\
`$ docker run -d -p 2717:27017 -v mongodib:/data/db --name mydb mongo:latest`

NOTE: upon inspecting using `$ docker inspect mongo:latest` we find 2 places are used to store volumes at "_/data/db_" and "/_data/configdb_" so you can stop the container and remove the anonymous volume if needed but it is recommended to keep it. BUT if you must remove a volume use `$ docker rm --volumes mydb` after stopping mydb to remove anonymous volumes only!

Verify the container is running \
`$ docker ps`

Now access the mongo shell
`$ docker exec -it mydb bash` \
`mongosh` \

HINT: To access only the mongoshell without container use
`mongosh localhost:2717`
