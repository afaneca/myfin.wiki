# Starting point
MyFin is a **self-hosted** solution. That means that in order for you to use the frontends ([android](https://github.com/afaneca/myfin-android) or [web](https://github.com/afaneca/myfin)) you need to first setup and launch your own instance of the [API](https://github.com/afaneca/myfin) in your own server. You can find instructions on how to do that in [the wiki](https://github.com/afaneca/myfin-api/wiki/Getting-started).

You can get started using MyFin in one of 2 ways:
- Through Docker or Docker Compose
- Manually installing the api and frontend in your web server/machine

# Docker
## Automatically deploy to Hostinger
In partnership with Hostinger, you can use the button below to choose your hosting plan.  
Hostinger will automatically set up and launch **MyFin** for you, making this the fastest and simplest option for most users:

[![Deploy on Hostinger](https://assets.hostinger.com/vps/deploy.svg)](https://www.hostinger.com/vps/docker-hosting?compose_url=https://github.com/afaneca/myfin/blob/master/docker-compose.yml&REFERRALCODE=SC1ADNFANHG6)

*Note: The button includes my referral code, which gives me a small commission if you subscribe to a Hostinger plan.*


## Deploy to your own server
We also provide the following docker images:
- [myfin-api](https://github.com/afaneca/myfin-api/pkgs/container/myfin-api) - docker image for the API, hosted by [ghcr.io](https://ghcr.io)
- [myfin](https://github.com/afaneca/myfin/pkgs/container/myfin) - docker image for the web frontend, hosted by [ghcr.io](https://ghcr.io)

We also maintain a [docker-compose config](https://github.com/afaneca/myfin/blob/master/docker-compose.yml) you can use to bootstrap the whole platform (api + web) by simply running:

````sh
docker compose up
````

# Manual installation
## Initial Setup
1. Upload this project into your server (using `git clone` is the recommended path)
2. At the root directory, create a new `.env` file (you can use the provided `.env.example` as a starting point). There, you need to set the URL endpoint to your API instance.
````sh
VITE_MYFIN_BASE_API_URL=https://api.querty.xyz/; # PUT YOUR API INSTANCE BASE URL HERE
````
3. Install the dependencies
````sh
npm install
````
4. Build the app
````sh
npm run build
````
5. Make the necessary web server changes to set a custom document root for the domain:
````
<PROJECT_ROOT>/dist
````

## Updating
1. Update the project files
````sh
git pull
````
2. Install the dependencies
````sh
npm install
````
3. Build the app
````sh
npm run build
````
