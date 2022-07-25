## Using the default docker image

docker run --name beehive -d -e CANONICAL_URL="http://192.168.0.1:8181" -p 8181:8181 fribbledom/beehive

## Customizing the docker image

There are a few reasons you might wish to customize the docker image.  To do so, it probably easiest to use a Dockerfile like [this](https://github.com/rocket357/beehive-kitchensink/blob/main/Dockerfile):

> FROM fribbledom/beehive:latest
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
> ENV CANONICAL_URL=http://localhost:8181
> EXPOSE 8181
> VOLUME /conf
> ENTRYPOINT /go/bin/beehive -config /conf/beehive.conf -bind 0.0.0.0:8181 -canonicalurl ${CANONICAL_URL}

Then simply build:
> docker build yourusername/beehive .

