## Using the default docker image

docker run --name beehive -d -e CANONICAL_URL="http://192.168.0.1:8181" -p 8181:8181 fribbledom/beehive

## Customizing the docker image

There are a few reasons you might wish to customize the docker image.  To do so, it probably easiest to use a Dockerfile like [this](https://github.com/rocket357/beehive-kitchensink/blob/main/Dockerfile):

> FROM fribbledom/beehive:latest
> # Uncomment to add additional scripting languages for CMD bee usage
> # Added as a new layer intentionally
> RUN apk update && \
>     apk add --no-cache \
>     bind-tools \
>     curl \
>     jq \
>     bash \
>     python3 \
>     perl \
>     ruby \
>     lua \
>     php   # whatever else you want
> # Where the admin interface will be served from
> ENV CANONICAL_URL=http://localhost:8181
> # Expose the application port
> EXPOSE 8181
> # create a volume for the configuration persistence
> VOLUME /conf
> # This form of ENTRYPOINT allows the beehive process to catch signals from the `docker stop` command
> ENTRYPOINT /go/bin/beehive -config /conf/beehive.conf -bind 0.0.0.0:8181 -canonicalurl ${CANONICAL_URL}

Then simply build:
> docker build yourusername/beehive .

