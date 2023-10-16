# Starting point
MyFin is a **self-hosted** solution. That means that in order for you to use the frontends ([android](https://github.com/afaneca/myfin-android) or [web](https://github.com/afaneca/myfin)) you need to first setup and launch your own instance of the [API](https://github.com/afaneca/myfin) in your own server. You can find instructions on how to do that in [the wiki](https://github.com/afaneca/myfin-api/wiki/Getting-started).

# Initial Setup
1. Upload this project into your server (using `git clone` is the recommended path)
2. Set the variable `REST_SERVER_PATH` from `consts.js` (_/js/consts.js_) to the base url of your API instance:
````js
var REST_SERVER_PATH = "https://api.querty.xyz/"; // PUT YOUR API INSTANCE BASE URL HERE
````

# Updating
1. Replace the old version of the project files withe the updates ones:
````sh
git add ./
````
2. Stash your current changes to the consts.js file amongst any others you might have wanted to make (keep in mind that your changes might interfere with the update)
````sh
git stash
````
3. Update the project files
````sh
git pull
````
4. Apply your custom changes back on top of the updates files
````sh
git stash apply
````

