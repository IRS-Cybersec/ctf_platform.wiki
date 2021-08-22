# Development Deployment

## Dependencies
- [Nodejs](https://nodejs.org/en/)
- [MongoDB](https://docs.mongodb.com/manual/installation/)

## Get The Repo
```bash
git clone https://github.com/IRS-Cybersec/ctf_platform.git
```

## Install Stuff
```
cd ctf_platform
cd client && npm i
cd ../api && npm i
```

## Start the API & React dev server
*Please make sure that your MongoDB server is running beforehand on `localhost:27017`*
```
# Starting the API
cd api
npm install -g nodemon
npm run dev

# Starting the client
cd client
npm start
```
**Start development 😄** 

### Footnotes:
- You will likely want to change the Sieberrsec CTF logos to your own logos, and `window.ipAddress` in `/client/public/index.html` to point to your own API address
- A variable (`window.production`) in `/client/public/index.html` determines whether to use `localhost:27017` as the API address, or to use the production ip address specified by you
- The API will automatically insert Validation & Indexes into MongoDB
- When in development mode, `eruda` is activated for easier debugging on Mobile Devices