It felt amazing to build and run your very first container in docker that contained a flask microservice to greet someone at port 4000.
But now I want to build a whole network for my containers to talk to each other in. Introducing Docker Networks :)

First we create a bridge
`$ docker network create bridgey --driver bridge` \
and check what is in our bridge by using `$ docker inspect bridgey`

Now declare nginx to be the server and yourfirefly to be the client ( Note here, it is not a container rather an image being referenced so myflass container is not used rather the image name is used.) \
`$ docker run -dit --name server --network bridgey myjavaap` \
`$ docker run -dit --name client --network bridge yourfirefly`

Now we have a client and a server.
To get into the client we use \
`$ docker attach client ` but it leads you directly to the springboot terminal :) which may not the directly needed but now the 2 images have containers on the same network.

And they can talk :) so we can do more with this another time. 
Join the docker conversation next time using Docker Networks !


