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

