> This is a real-world example for traefik. Only sensitive information is hidden.

__What I have?__
- One host.
- Multiple websites.

__What do I want?__

- Run these websites in this host.
- Just open 80 and 443 ports.
- Must access to these websites by the domain name.
- Only use like ` https://example.com `. In other words, all starts with `http` and `www` must permanently redirect to `https://example.com`.

__What do I do?__

- Running all websites in Docker separately.
- Using proxy access them - I choose traefik.

So, Let's do it.

---------------- 

## Running trarfik  

#### Config traefik in `traefik.yml` file

```yml

providers:
  docker:
    exposedByDefault: false

# API and dashboard configuration
api:
  # insecure: true
  dashboard: true

entryPoints:
  web:
    address: :80
    # For global redirect
    # http:
    #  redirections:
    #    entryPoint:
    #      to: websecure
    #      scheme: https

  websecure:
    address: :443

certificatesResolvers:
  letsencryptResolver:
    acme:
      email: your-email@domain.com
      storage: /letsencrypt/acme.json
      httpChallenge:
        entryPoint: web

# pilot:
#    token: "token-string"

```  

##### Some explanation:

- You can rewrite the entry point name (`web` and `websecure`) as you want, but you also need to change the name you use later.
- `letsencryptResolver` just a name, and you can change it. but remember we will use it later.
- __pilot__ is a service for monitoring, probably not needed. See [https://traefik.io/traefik-pilot/](https://traefik.io/traefik-pilot/) for detail. 

##### What you must change?

- The value of ` certificatesResolvers.letsencryptResolver.acme.email `

#### Create traefik container

I like to use docker-compose.

```yml

version: '3'

services:
  reverse-proxy:
    image: traefik:v2.3
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      # - "8080:8080"
    volumes:
      - ./letsencrypt:/letsencrypt
      - ./traefik.yml:/etc/traefik/traefik.yml
      # So that Traefik can listen to the Docker events
      - /var/run/docker.sock:/var/run/docker.sock:ro
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.api.entrypoints=websecure"
      - "traefik.http.routers.api.rule=Host(`your-domain-for-dashboard.com`)"
      - "traefik.http.routers.api.tls.certresolver=letsencryptResolver"
      - "traefik.http.routers.api.service=api@internal"
      - "traefik.http.routers.api.middlewares=dash-auth"
      - "traefik.http.middlewares.dash-auth.basicauth.users=tester:the-encrypted-password"
``` 

##### Some explanation:

- __8080__ is the default port of dashboard web UI (enabled by api.insecure=true), probably not needed cause I access it by secure.
- I config a router for traefik dashboard. Cause I use a secure dashboard, in this case, must use a domain to access it (as far as I know).
- You can change the name of `dash-auth` middleware name.
- How to get an encrypted password? See the doc: [https://doc.traefik.io/traefik/middlewares/basicauth/](https://doc.traefik.io/traefik/middlewares/basicauth/) (It recommend use ` echo $(htpasswd -nb user-name password) | sed -e s/\\$/\\$\\$/g `)

##### What you must change?

- The value ` traefik.http.routers.api.rule=Host(`your-domain-for-dashboard.com`) `
- The value ` traefik.http.middlewares.dash-auth.basicauth.users=tester:the-encrypted-password `

The structure looks like:

```bash
├── docker-compose.yml
├── letsencrypt
└── traefik.yml
```

#### Up the traefik

```bash
docker-compose up -d
```

If it successfully running up. You can access traefik dashboard by `your-domain-for-dashboard.com`.

Next, I will run my websites. But I won't explain the detail of the app container.

## Running apps

#### First app

This is a simple php cms app. Its domain is [baipiaoquan.com](https://baipiaoquan.com).

Just see `docker-compose.yml` content in `baipiaoquan.com` directory.

```yml
version: "3"

networks:
  proxy:
    external:
      name: traefik_default
  backend:
    driver: ${NETWORKS_DRIVER}

services:
  php-fpm:
    build:
      context: ./php-fpm
    container_name: baipiaoquan-php
    volumes:
      - ../:/var/www:cache
    expose:
      - "9000"
    networks:
      - backend

  nginx:
      image: nginx:alpine
      volumes:
        - ../:/var/www:cache
        - ./nginx/sites:/etc/nginx/sites-available
      depends_on:
        - php-fpm
      container_name: baipiaoquan-nginx
      labels:
        - "traefik.enable=true"
        - "traefik.docker.network=traefik_default"

        - "traefik.http.middlewares.baipiaoquan-https.redirectscheme.scheme=https"
        - "traefik.http.middlewares.baipiaoquan-https.redirectscheme.permanent=true"

        - "traefik.http.middlewares.baipiaoquan-nonwww.redirectregex.regex=^(https?://)www.(.*)$$"
        - "traefik.http.middlewares.baipiaoquan-nonwww.redirectregex.replacement=$${1}$${2}"
        - "traefik.http.middlewares.baipiaoquan-nonwww.redirectregex.permanent=true"

        - "traefik.http.routers.baipiaoquan-http.rule=Host(`baipiaoquan.com`, `www.baipiaoquan.com`)"
        - "traefik.http.routers.baipiaoquan-http.entrypoints=web"
        - "traefik.http.routers.baipiaoquan-http.middlewares=baipiaoquan-https"

        - "traefik.http.routers.baipiaoquan.rule=Host(`baipiaoquan.com`, `www.baipiaoquan.com`)"
        - "traefik.http.routers.baipiaoquan.entrypoints=websecure"
        - "traefik.http.routers.baipiaoquan.tls.certresolver=letsencryptResolver"
        - "traefik.http.routers.baipiaoquan.middlewares=baipiaoquan-nonwww"
```

- We accept accesses of `https://baipiaoquan.com`, `https://www.baipiaoquan.com`, `http://baipiaoquan.com`, and `http://www.baipiaoquan.com`, but all of the last three will redirect to `https://baipiaoquan.com` that one of the benefits is good for SEO.
- Middleware `baipiaoquan-https` for redirect http to https, and middleware `baipiaoquan-nonwww` for redirect www to non-www.

