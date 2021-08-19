## Rough Usage Guide
- Clone the `/client` and `/api` directories to the places where you want to host the client and API. You can use something like `nginx` to host and serve the files

### Client
- Install [NodeJS](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)
- Run `npm i` inside `/client` to install the dependencies
- Modify `window.ipAddress` inside `/client/src/app.js` to wherever your API is hosted at
- Make any other modifications you want in `src` and then `npm run build` to compile the client. 
- The resulting client files will be located in `/client/build`. Copy them into a place where you can serve them to the web.
### Server
- Install MongoDB by following [this](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-18-04) and [NodeJS](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions) (if you haven't)
- Run `npm i` inside `/api` to install the dependencies
- Use `pm2` or anything else to run `api.js` in the background (E.g `pm2 start api.js`)