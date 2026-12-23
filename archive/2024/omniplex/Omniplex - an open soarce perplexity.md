2024-07-0719:33
Status:
Tags:


So, I was looking into a perplexity where I could use my api openai  key, and combine with google-like searchs. So I found this ominplex, a interesting open source solution
that provides this... they have a online demo for you to test, and you can run it locally with a few commands in terminal

Since I was showed docker, is almost impossible to not think on it when runing any application, so I was attempted to try to dockerize the project.


First step: Create dockerfile

```dockerfile
# Use an updated Node.js version that satisfies the dependencies

FROM node:18
 
# Create and change to the app directory
WORKDIR /usr/src/app
  
# Copy package.json and yarn.lock first to take advantage of Docker's layer caching
COPY package.json yarn.lock ./
 
# Install dependencies
RUN yarn install
 
# Copy the rest of the application code to the container
COPY . .
  
# Expose the port the app runs on
EXPOSE 3000
  
# Start the app
CMD ["yarn", "dev"]
```


second step: dockercompose file

```docker-compose.yml 
version: '3.8'

services:

  app:

    build: .

    ports:

      - "3000:3000"

    environment:

      BING_API_KEY: ${BING_API_KEY}

      OPENAI_API_KEY: ${OPENAI_API_KEY}

      OPENWEATHERMAP_API_KEY: ${OPENWEATHERMAP_API_KEY}

      ALPHA_VANTAGE_API_KEY: ${ALPHA_VANTAGE_API_KEY}

      FINNHUB_API_KEY: ${FINNHUB_API_KEY}

    volumes:

      - .:/usr/src/app

      - /usr/src/app/node_modules

    command: yarn dev
```



and lastly, the dockerignore:
```
node_modules

npm-debug.log

yarn-error.log

.env

.DS_Store

*.log

.git
```


* In order to the code be working, you'll need to put the keys in .env file
BING_API_KEY= https://www.microsoft.com/en-us/bing/apis/bing-web-search-api
OPENAI_API_KEY= https://openai.com/
OPENWEATHERMAP_API_KEY= https://openweathermap.org/
ALPHA_VANTAGE_API_KEY= https://www.alphavantage.co/
FINNHUB_API_KEY=https://finnhub.io/
* Also, you'll need a project in google firebase to fill the object firebaseConfig in firebaseConfig.js
	* Create a project, then an app. in this moment, google will send you a instruction "SDK setup and configuration" with your parameters inside. you can copy it to the file.


then, to finish: go to terminal and run:
```
docker compose up
```
![[1docker runing.PNG]]
It will run beautifully, and give you your answers :)
![[2_runing web.PNG]]
Curiously, when I opened the github issues, some guy had asked how to do it, and was the same tought that I had opening the app. sometimes the things you can miss, are the same other persons are missing, and working as a comunity is big fun in IT

![[4_alive.PNG]]