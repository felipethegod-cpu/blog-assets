## Exploring Omniplex: The Open Source Perplexity Competitor You Can Run Locally (now with Docker)


In the ever-evolving landscape of data solutions, we constantly seek tools that offer flexibility, scalability, and ease of use. Recently, I found myself on the hunt for an open-source alternative to Perplexity, a well-known search engine incorporating OpenAI's models. This quest led me to Omniplex, an intriguing open-source solution that allows users to leverage their own API keys while combining powerful features akin to Google-like searches.

Omniplex stands out by offering an online demo for immediate testing ([Omniplex](https://omniplex.ai/)), and better yet, it can be deployed locally with just a few terminal commands. This local deployment capability grants users more control over their data and performance, all while utilizing their personal API keys.

Here's how I stepped in to contribute to this amazing project: I dockerized the application, streamlining the setup process, especially for newcomers. Below are the steps I took to accomplish this.

### Step 1: Create the Dockerfile

The first step in dockerizing any application is to create a Dockerfile. This file will define the environment in which our app will run, ensuring consistency and eliminating the "it works on my machine" problem.

Here's the Dockerfile:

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

### Step 2: Create the Docker Compose File

Next, I created a `docker-compose.yml` file to manage the application's services. Docker Compose simplifies multi-container Docker applications, making it easy to start, stop, and rebuild projects.

Here's the Docker Compose file:

```yaml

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

### Step 3: Create the Docker Ignore File

To optimize the Docker build process, we use a `.dockerignore` file to exclude files and directories that aren't needed in the Docker image.

Here's the `.dockerignore` file:

```

node_modules

npm-debug.log

yarn-error.log

.env

.DS_Store

*.log

.git

```

### Configuration: API Keys and Firebase Setup

To make the application work, you'll need to add your API keys in a `.env` file like so:

```dotenv

BING_API_KEY=your_bing_api_key_here

OPENAI_API_KEY=your_openai_api_key_here

OPENWEATHERMAP_API_KEY=your_openweathermap_api_key_here

ALPHA_VANTAGE_API_KEY=your_alpha_vantage_api_key_here

FINNHUB_API_KEY=your_finnhub_api_key_here

```

Additionally, you'll need to configure Firebase. Create a project and an app in Firebase, then copy the provided configuration to the `firebaseConfig.js` file.

### Step 4: Run the Application

Finally, it's time to run the application. Open your terminal and execute:

```sh

docker-compose up

```
![[1docker runing.PNG]]
This command will start the application, and you'll be able to access it locally (http://localhost:3000/). ![[2_runing web.PNG]]

It works beautifully and provides the answers you need.
![[4_alive.PNG]]
### Reflections

Interestingly, while perusing the project's GitHub issues, I noticed that others had the same idea to dockerize the project. It goes to show how common challenges can inspire community-driven solutions. Contributing to open source projects not only resolves immediate issues but also enriches the entire community.

In conclusion, Omniplex offers a powerful, flexible alternative to Perplexity, enriched by the ease of Docker. Whether you are new to Docker or an experienced user, this setup allows you to deploy Omniplex efficiently and explore its full potential with your own data securely.

Repo: [Omniplex-ai/omniplex: Open-Source Perplexity (github.com)](https://github.com/Omniplex-ai/omniplex)

Stay tuned for more explorations and contributions in the evolving field of data solutions!