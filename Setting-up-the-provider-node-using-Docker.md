Since Ubuntu 18.04 LTS has a very old version of OpenMPI, it's recommended to run the provider inside the Docker image until golem-unlimited gets native Docker support. You can also run the hub inside the Docker image to avoid double builds.

After the `docker run` step (as described in this repository), you can ssh into the container:

```
ssh -i /path/to/docker-openmpi/ssh/mpi -p 4222 mpirun@localhost
```

The root password is `root` in case you need to install any packages.

Then proceed compiling golem-unlimited as usual. You can find the instructions how to run the provider and the hub here: https://github.com/golemfactory/golem-unlimited/tree/feature/gh-76-docker-basic
 