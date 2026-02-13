## Useful commands
```bash
# Show running containers
docker ps

# Run and build with config
docker compose up --build

# Run docker and build in demon mode
docker compose up --build -d

# View logs
docker compose logs -f

# Enter to container
docker exec -it <container_name_or_id> sh

# View logs for app (app - container`s name - docker ps)
docker compose logs -f app

# Stop containers
docker compose down

# Stop and remove volumes (deletes DB data)
docker compose down -v

# Stop containers, containers not remove, networks, volumes, containers - not remove
# you want to temporarily disable services
docker compose stop

# Quick start
docker compose start

# REMOVE ALL !!!!!!!!!!!!!!! in System!!!!
## Really ALL!!!!
docker system prune -a --volumes

```