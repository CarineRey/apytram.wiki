# How to get a test version?

## DockerHub

apytram is available in a docker container available in DockerHub.

(If you don't have docker, you can find [here](https://docs.docker.com/linux/step_one/) installation instruction.)

You can get and run the container with this unique command:

```docker run -t -i -v $your_data:/data carinerey/apytram```

And you're done!

The -v option allows you to share a directory ($your_data) of your computer with the virtual environment in the docker container.

apytram can be call directly in the docker container terminal.

Warning, the container is in development, if you have any problem don't hesitate to contact me (carine.rey@ens-lyon.fr).

