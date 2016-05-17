# How to get a test version?

## DockerHub

apytram is available in a docker container.
(If you don't have docker, you can find [here](https://docs.docker.com/linux/step_one/) installation instruction.)

You can get and run the container in typing in a terminal:

```docker run -t -i -v $your_data:/data carinerey/apytram```

And you're done!

The -v option allows you to share a directory ($your_data) of your computer with the virtual environment in the docker container.

