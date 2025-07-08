# docker
## Build a docker image
`docker build -t <image_tag> <dir_with_dockerfile>`

## Run a docker container...
### in the background
`docker run <image_tag>`

### in the foreground/with user input
`docker run -it <image_tag>`

# docker-compose
## build docker image and run in the foreground
`docker-compose up --build`

## build docker image and run in the background
`docker-compose up -d --build`

## stop docker-compose container
`docker-compose down`