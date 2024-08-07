Welcome to the Firefly wiki! For Windows.

Feel free to use another name for yourfirefly :) 
 `$ mkdir yourfirefly`
 `$ cd yourfirefly`

 Haha lowercase reponame because of Docker
 `$ python -m venv envi`

 This activates the virtual environment.
 `$ envi\Scripts\activate` 

 Install Flask
 `$ pip install Flask`

 Create greet.py or use mine (but place it outside the venv as my docker did not recognise it.)

Now to create a requirements file
`$ pip freeze > requirements.txt`

You can exit the virtual environment and go to the project folder in another terminal and continue these steps.
Now create the dockerfile or use mine.
Then build the dockerfile but make sure to start the docker engine first on your system
`$ docker build -t yourfirefly .`

**HINT**
You may need to use `docker build -f yourdockerfilename.extenstion -t yourfirefly .` if it is not recognized by Docker.

Now you can run the image as a container and choose a name
`$ docker run -d -p 4000:80 --name myflaskms yourfirefly`

To verify a container is created
`$ docker images`

To verify the container a running
`$ docker ps`

Check your logs with
`$ docker logs myflaskms`

Use curl to see the end result of the web page
`$ curl http://localhost:4000`

Then you can stop the container now.
`$ docker stop myflaskms`

Everytime you make a change, build your dockerfile and then run it. Since it is hard to do this everytime we automate the process and I'll talk about it next Sprint.

To start an existing container
`$ docker ps-a` shows all the existing containers

Choose the appropriate one and then `$ docker start myflaskms`

To access the container shell
`$ docker exec -it myflaskms /bin/sh`

