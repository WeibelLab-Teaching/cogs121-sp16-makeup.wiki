# COGS 121 - Makeup Assignment
*Due: Tuesday 5/30, 12:00pm* 

The purpose of this assignment is to formalize the understanding of environment setup, OAuth 2.0, and data visualization. The assignment aims to integrate these concepts to design principles in application level.

## Required Tools
* [Node.js] (https://nodejs.org/en/)
* [MongoDB] (https://www.mongodb.com/) + [Mongoose] (http://mongoosejs.com/)
* [Passport.js] (http://passportjs.org/)
* [D3.js] (https://d3js.org/)

## Notes
* This assignment is intended to be done individually.
* This assignment may feel overwhelming, so **please start early**
* DO NOT PUSH OR SEND PULL REQUEST TO BOILERPLATE REPOSITORY
* DO NOT PUSH ``.env`` OR ANY OTHER SENSITIVE INFORMATION TO REPOSITORY.

## Goals:
* Manage ``node_modules`` and projects through ``package.json`` file
* Implement login feature through third-party websites using Passport.js (e.g. Twitter, Facebook, etc.)
* Extract DELPHI data with SQL and visualize them with D3

## Before Starting
If you are not exposed to the concept of OAuth, SQL, and D3, it is recommended that you go through following:

* https://www.youtube.com/watch?v=tFYrq3d54Dc
* http://www.w3schools.com/sql/
* https://www.youtube.com/watch?v=7Vtl2WggqOg
* http://sqlzoo.net/
* https://square.github.io/intro-to-d3/
* https://www.youtube.com/watch?v=8jvoTV54nXw

It is also recommended that you read through Part I of following assignments (but not required to do them):

* [Assignment 0] (https://github.com/WeibelLab-Teaching/cogs121-sp16-ass0/wiki)
* [Assignment 1] (https://github.com/WeibelLab-Teaching/cogs121-sp16-ass1/wiki)
* [Assignment 2] (https://github.com/WeibelLab-Teaching/cogs121-sp16-ass2/wiki)

Make sure that following are functional:

* ``node`` command
* ``npm`` command
* ``mongod`` command
* pgadmin3
* GitHub
* Heroku Toolbelt

## The Assignment
1. Fork and Clone: https://github.com/WeibelLab-Teaching/cogs121-sp16-makeup
2. Use ``npm`` to create package.json and install following ``node_modules``: express (4.13.4), express-handlebars (3.0.0), body-parser (1.15.0), mongodb (1.4.30), mongoose (3.8.23), connect-mongo (1.1.0), cookie-parser (1.4.1), dotenv (2.0.0), express-session (1.13.0), method-override (2.3.5), passport (0.3.2), pg (4.5.3)
3. Choose one scenario for your application
    * **Uber/Lyft Drivers** Help Uber/Lyft drivers around San Diego get the most profit by helping them position themselves closer to high demand areas. Alternatively, help Uber/Lyft drivers be in better positions to help people that are under the influence get home safely.
    * **Patrolling San Diego** Design a tool to help law enforcement officers efficiently patrol areas that unsafe (ie. have high crime rates).
    * **AirBnB Rentals** Design a tool to help AirBnB customers find the best renting deals around San Diego.
    * **Housing Deals** Help real estate agents analyze housing rates and get the most profit through selling housing property around San Diego.
4. Once you chose a scenario, create a web application for that scenario in which:
    * a user can login with their social media account (e.g. Twitter, Facebook, etc.), and
    * visualize a DELPHI dataset of your choice using D3
5. Your application should be intuitive and has applied [10 usability heuristics] (https://www.nngroup.com/articles/ten-usability-heuristics/)
6. When your application is finished, push to GitHub and Deploy to Heroku
    * Create your own GitHub repository and Heroku application
    * To allow MongoDB to work in Heroku, you may need following command:
    ```heroku addons:add mongolab```
    * If you used ``.env`` to keep API key and API secret of third-party provider of your choice, you may need following command (this is an example for Twitter):
    ```
    heroku config:set TWITTER_CONSUMER_KEY=<your consumer key without quotes>
    heroku config:set TWITTER_CONSUMER_SECRET=<your consumer secret without quotes>
    heroku config:set SESSION_SECRET=4fa238c5d0d632881b6786f3b2d944950169948f
    ```
    * If you used ``.env`` to keep DELPHI database connection URL, you may need following command:
    ```
    heroku config:set DATABASE_CONNECTION_URL="postgres://cogs121_16_user:Delph!4COGS121@delphidata.ucsd.edu/delphibetadb"
    ```
## Rubric
TBA
| Criteria                                                                                       | Points |
|------------------------------------------------------------------------------------------------|--------|
| The application utilizes Postgres to extract data from the DELPHI database                     | 1      |
| The application utilizes D3 to visualize data from the dataset                                 | 1      | 
| The application utilizes Passport to authenticate user(s)                                      | 1      | 
| The application utilizes MongoDB to store user accounts                                        | 1      |
| The application successfully addresses a specific problem in the scenario                      | 1      |
| The application properly incorporates all 10 usability heuristics                              | 10     |
| Design decisions are properly justified                                                        | 1      |
| The application is creative/intuitive                                                          | 2      |
| **INDIVIDUAL**: Peer review completed (CATME)                                                  | 2      |