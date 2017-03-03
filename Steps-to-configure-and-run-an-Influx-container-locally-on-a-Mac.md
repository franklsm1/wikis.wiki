#### 1.) Install and Setup Docker (if not already done):
a.) Export your GitHub token to get rid of API rate limit errors:

`export HOMEBREW_GITHUB_API_TOKEN=<YOUR-GITHUB-TOKEN>`

b.) Install virtual box (needed to run docker):

`brew cask install virtualbox virtualbox-extension-pack`

c.) Install the docker toolbox (contains all the parts of docker needed):

`brew cask install docker-toolbox`

d.) Start up a default docker machine:

`docker-machine create --driver virtualbox default`

e.) Export default docker variables (helps connect to the docker machine):

`eval "$(docker-machine env default)"`

Note: you can add this command to ~/.bash_profile so you don’t need to type each time you open a terminal

f.) A docker machine is now running (can verify if the `docker ps` command doesn’t throw an error)

Note: if you restart your machine you need to run `docker-machine start default` to start the default docker machine (not done automatically)

#### 2.) Get sample influx data from a test machine (optional)
See example below if desired. Getting sample data is not necessary. Having the docker container create the shared volume directory and starting with no data works as well for just testing.

#### 3.) Configure and set up Influx
a.)Clone the franklsm/influxdb repo locally (if not already cloned)

`git clone git@github.com:franklsm/influxdb.git`

b.) **If using sample data**, add the following two lines to the `Dockerfile`:
```bash
RUN usermod -u 1000 influxdb
RUN usermod -G staff influxdb
```
This eliminates permission errors that may exist by using a shared volume that was not created by the container

c.) Build the docker image (called within the cloned Influxdb directory):

`docker build -t hc_influx .`

d.) Create influx.env file and run the docker image:

Add the following to a file named `influx.env` in the current directory:
```
# influx.env
#
# Variables sent to influxdb containers
HEALTH_CHECK_DATABASE=test
DB_READ_ID=reader
DB_READ_PASSWORD=xxx
DB_WRITE_ID=writer
DB_WRITE_PASSWORD=xxx
INFLUX_ADMIN_ID=admin
INFLUX_ADMIN_PASSWORD=xxx
STANDARD_CRYPT__KEY=xxx
STANDARD_CRYPT__IV=xxx
```

Then run the following command to run the docker container:
```bash
docker run -d -i \
-p 8086:8086 \
-v ~/shared/influxdb:/var/lib/influxdb:rw \
--env-file ./influx.env \
--name influxdb hc_influx
```

e.) Get the IP of your docker machine:

`docker-machine ip default`

f.) Perform a query to verify using the IP

**Example query:** 

192.168.99.100:8086/query?db=test&q=SELECT * FROM /apim.summary/ ORDER BY time DESC limit 2

#### Useful docker commands:
-Get IP of a docker container:

`docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name`

-See last 100 lines of output on influxdb container:

`docker logs --tail 100 influxdb`

-Attach to the influxdb container:

`docker exec -it  influxdb bash`

-Stop all containers:
 	
`docker stop $(docker ps -a -q)`

-Delete all containers:

`docker rm $(docker ps -a -q)`

-Delete all images:

`docker rmi $(docker images -q)`