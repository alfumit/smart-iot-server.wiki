Welcome to the smart-iot-server wiki!

Hi, everyone by this moment I'm working on backend functionality and reached certain progress.
I remind you that this first of all a Rapberry Pi project.
So here's how the backend part would look like:
Node.js
koa.js, based on async-await, as the main framework
mongoose as the main DB
pm2 and redis to support possible distribution between several PIs
eslint with eslint:recommended and google-style-guide based config
mocha+chai for tests
webpack

