Checkout the example swarm.yml (below). It is a stack file that shows you how to run a minecraft server complete with regular backups and an overviewer map.

```bash
docker stack deploy minecraft --compose-file swarm.yml
```

```yml
version: '3.4'

services:
  # World server #
  # ##### ###### #
  world-server:
    image: ilix/minecraft-server:1.12
    networks:
      - default
    ports:
      - target: 25565
        published: 25565
        protocol: tcp
        mode: host
    volumes:
      - type: bind
        source: /minecraft
        target: /mc
    deploy:
      replicas: 1
      endpoint_mode: vip
      placement:
        constraints: [node.hostname == swarm-2.zencloud.se]
  world-overviewer:
    image: ilix/minecraft-overviewer:180603-2
    volumes:
      - type: bind
        source: /minecraft
        target: /mc
      - type: bind
        source: /minecraft-map
        target: /map
    deploy:
      replicas: 1
      placement:
        constraints: [node.hostname == swarm-2.zencloud.se]
  world-map-nginx:
    image: efrecon/docker-alpine-nginx
    networks:
      - default
      - proxy
    volumes:
      - type: bind
        source: /minecraft-map
        target: /etc/nginx/html
    deploy:
      replicas: 1
      placement:
        constraints: [node.hostname == swarm-2.zencloud.se]
      labels:
        traefik.port: 80
        traefik.docker.network: "proxy"
        traefik.frontend.rule: "Host:minecraft.ilix.se"

  # Sandbox server #
  # ####### ###### #
  sandbox-server:
    image: ilix/minecraft-server:1.13-fix
    networks:
      - default
    ports:
      - target: 25565
        published: 25565
        protocol: tcp
        mode: host
    volumes:
      - type: bind
        source: /minecraft
        target: /mc
    deploy:
      replicas: 1
      endpoint_mode: vip
      placement:
        constraints: [node.hostname == swarm-3.zencloud.se]
  sandbox-overviewer:
    image: ilix/minecraft-overviewer:180603-2
    volumes:
      - type: bind
        source: /minecraft
        target: /mc
      - type: bind
        source: /minecraft-map
        target: /map
    deploy:
      replicas: 1
      placement:
        constraints: [node.hostname == swarm-3.zencloud.se]
  sandbox-map-nginx:
    image: efrecon/docker-alpine-nginx
    networks:
      - default
      - proxy
    volumes:
      - type: bind
        source: /minecraft-map
        target: /etc/nginx/html
    deploy:
      replicas: 1
      placement:
        constraints: [node.hostname == swarm-3.zencloud.se]
      labels:
        traefik.port: 80
        traefik.docker.network: "proxy"
        traefik.frontend.rule: "Host:sandbox.minecraft.ilix.se"


networks:
  proxy:
    external: true

```