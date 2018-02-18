Welcome to the cheetah wiki!

**Table of Contents**
<!--ts-->
* [Introducction](#introducction)
* [Agile boards](#agile-boards)
* [Architecture](#architecture)
* [Technology](#technology)
* [cheetah-api defintion](#cheetah-api-definition)
<!--ts-->

# Introducction
Cheetah and [cheetah-api](https://github.com/marcosflobo/cheetah-api) make a web application to visualize and manage graphical representation of work using agile methodologies for agile teams.

Please take a look to the mockup demo for this project https://github.com/marcosflobo/demo-agile-toolbox

# Agile boards
Here you will find the agile boards used by this project to manage all the development work.
## cheetah
https://github.com/marcosflobo/cheetah/projects/1?fullscreen=true
## cheetah-api
https://github.com/marcosflobo/cheetah-api/projects/1?fullscreen=true

# Architecture
![Architecture proposed](https://github.com/marcosflobo/cheetah/blob/master/wiki/images/cheetah-architecture.png)

# Technology
## cheetah
cheetah project is the web application faced to the final user, ie, the frontend. The techonolgy to develop this application is:
### Language
JavaScript. The idea would be create a pure JavaScript application, all in client side.
### Frameworks and libraries
- AngularJS https://angularjs.org/
- Jasmine (unit testing) https://jasmine.github.io/

## cheetah-api
cheetah-api (https://github.com/marcosflobo/cheetah-api) is the backend for this project
### Language
Python 2.7
### Frameworks and libraries
- Flask for the REST layer http://flask.pocoo.org/
- uniitest (uni testing) https://docs.python.org/2/library/unittest.html

## Database
The database selection is up to the user. Our idea would be to have a high availability database system. Suggestions:
- MariaDB

# cheetah-api definition
https://github.com/marcosflobo/cheetah-api/wiki/Cheetah-API