We primarily develop in docker containers using the VS Code remote extensions. Check out the `.devcontainer` folder for the dockerfile.

Some useful docker commands:
- docker ps to list all containers
- docker exec -it <container-name> bash get a bash shell inside a container
- docker-compose -f .devcontainer/docker-compose.yaml up to start from top level project dir
- docker-compose -f .devcontainer/docker-compose.yaml up --build to force the container to rebuild 
