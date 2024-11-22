# Starting point
MyFin is a **self-hosted** solution. That means that in order for you to use the frontends ([android](https://github.com/afaneca/myfin-android) or [web](https://github.com/afaneca/myfin)) you need to first setup and launch your own instance of the [API](https://github.com/afaneca/myfin) in your own server. You can find instructions on how to do that in [the wiki](https://github.com/afaneca/myfin-api/wiki/Getting-started).

# Initial Setup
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

# Updating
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
