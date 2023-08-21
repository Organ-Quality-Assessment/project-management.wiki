1. To deploy make Strapi accessible behind https (necessary to avoid mixed content errors in Angular and for the mobile application) you should first create a VM on Oracle and add an A record in Cloudflare pointing your chosen url at the public IP of the VM (available through Oracle's UI). Log in to Cloudflare and select Mark's account, then orqa.uk. Create an A record and turn off proxy status by clicking the orange cloud.
1. Pull the latest Strapi code onto the VM (you will need to install git, yarn etc. - see orqa-strapi README). Note: to set up Deploy key follow these instructions: https://dylancastillo.co/how-to-use-github-deploy-keys/.
1. Create a docker-compose.yml file describing the nginx, certbot and strapi containers. Cerbot will be used to create the required certificates. You can also copy this from the orqa-strapi repo to the root.
```
version: "3"
services:
  strapi:
    image: orqa-strapi:latest
    build:
      context: ./orqa-strapi
    container_name: orqa-container
    restart: unless-stopped
    env_file: .env
    environment:
      - HOST:${HOST}
      - PORT:${PORT}
      - APP_KEY:${APP_KEY}
      - API_TOKEN_SALT:${APP_TOKEN_SALT}
      - ADMIN_JWT_SECRET:${ADMIN_JWT_SECRET}
      - JWT_SECRET:${JWT_SECRET}
      - DATABASE_NAME:${DATABASE_NAME}
      - DATABASE_USERNAME:${DATABASE_USERNAME}
      - DATABASE_PASSWORD:${DATABASE_PASSWORD}
      - DATABASE_SSL:${DATABASE_SSL}
      - DATABASE_PORT:${DATABASE_PORT}
      - DATABASE_HOST:${DATABASE_HOST}
      - PUBLIC_URL:${PUBLIC_URL}
      - PUBLIC_ADMIN_URL:${PUBLIC_ADMIN_URL}
      - BUCKET_URL:${BUCKET_URL}
      - NUMBERCOMPARISONIMAGES:${NUMBERCOMPARISONIMAGES}
      - NUMBERGRADINGIMAGES:${NUMBERGRADINGIMAGES}
      - SMTP_USERNAME:${SMTP_USERNAME}
      - SMTP_CLIENTID:${SMTP_CLIENTID} 
      - SMTP_KEY:${SMTP_KEY}
    networks:
      - strapi-network
    volumes:
      - ./app:/srv/app
    ports:
      - 1337:1337
  nginx:
    image: nginx:1.15-alpine
    ports:
      - 80:80
      - 443:443
    networks:
      - strapi-network
    # command: "/bin/sh -c 'while :; do sleep 6h & wait $${!}; nginx -s reload; done & nginx -g \"daemon off;\"'"
    volumes:
      - ./data/nginx:/etc/nginx/conf.d
      - ./etc-letsencrypt:/etc/letsencrypt
      - ./certbot/www/:/var/www/certbot
  certbot:
    image: certbot/certbot
    networks:
      - strapi-network
    #  entrypoint: "/bin/sh -c 'trap exit TERM; while :; do certbot renew; sleep 12h & wait $${!}; done;'"
    volumes:
      - ./etc-letsencrypt:/etc/letsencrypt
      - ./var-lib-letsencrypt:/var/lib/letsencrypt
      - ./certbot/www/:/var/www/certbot
      - ./var-log-letsencrypt:/var/log/letsencrypt
networks:
  strapi-network:
```
1. Create a `.env` file which contains the env variables listed in `docker-compose.yml`. Change the strapi urls to match what you set up in Cloudflare.
1. Create a nginx config file `data/nginx/app.conf`, replacing the urls with the one you set up in Cloudflare:
```
server {
    listen 80;
    server_name strapi-prod.orqa.uk;
    server_tokens off;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name orqa-strapi-prod.orqa.uk;
    server_tokens off;

    ssl_certificate /etc/letsencrypt/live/strapi-prod.orqa.uk/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/strapi-prod.orqa.uk/privkey.pem;

    location / {
        proxy_pass  http://strapi-prod.orqa.uk:1337;
        proxy_http_version 1.1;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Server $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $http_host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_pass_request_headers on;
    }
}

```
1. Ask certbot to create the required certificates `docker compose run certbot certonly -d strapi-prod.orqa.uk --manual --preferred-challenges dns` (inserting your url). You will be asked to provide your email address. At the point where you are asked to create a TXT file, go to Cloudflare and use the name and value provided by certbot to create a new TXT record in cloudflare. You can test this has worked by visiting the Google DNS dig service that certbot recommends (e.g. https://toolbox.googleapps.com/apps/dig/#TXT/_acme-challenge.orqa-strapi-dev.orqa.uk) and clicking 'Raw View'. Once this has worked, press Enter. 
1. You should see a message confirming that cerbot has created your certificates. 
1. You can now bring the rest of the stack up using `docker compose up -d`. Other useful commands are `docker compose restart`, `docker compose logs -f strapi` (replace strapi with nginx). If you encounter any issues, check that nginx has started correctly (`docker compose logs -f nginx`)

docker compose stop strapi
docker compose build --no-cache strapi
docker compose up -d strapi

This certificate will not be automatically renewed and expires after 3 months. We need to add here either instructions for setting up automatic renewal or how to renew. 

## Renewal

To do a dry run:
`docker compose run certbot certonly --force-renewal --webroot --webroot-path /var/www/certbot -d strapi-dev.orqa.uk --dry-run`

To run the renewal command for real:
`docker compose run certbot certonly --force-renewal --webroot --webroot-path /var/www/certbot -d strapi-dev.orqa.uk`

## Updating notification email
`docker compose run certbot update_account --email [email]`

## Links
https://pentacent.medium.com/nginx-and-lets-encrypt-with-docker-in-less-than-5-minutes-b4b8a60d3a71 (did not use the init script as found this did not work)
https://hackmd.io/@Vatten/HyA1k1_ut
https://www.willianantunes.com/blog/2022/08/create-a-certificate-using-certbot-through-docker/


Note: You need to make a change to the strapi config as described here to get the admin panel to work: https://stackoverflow.com/questions/74829211/resolve-strapi-io-content-security-policy-error 


For convenience, you can add your user to the docker users group to avoid using sudo: `sudo usermod -aG docker $USER` `newgrp docker`

If you need to restart this process, remove etc-letsencrypt and cerbot folders (`sudo rm -r certbot`), and all docker containers (`docker compose down` and `docker system prune`).

