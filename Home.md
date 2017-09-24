# Installation
1. Install docker-compose [(here)](https://docs.docker.com/compose/install/).
2. Install Pika via Pip.

    `$> sudo pip install pika`

3. Clone [this repo](https://github.com/guluc3m/zoe).
4. Inside the folder, run the next docker-compose commands:


    `$> docker-compose build`

    `$> docker-compose up`

Build will download the other Zoe repositories and things necessary to run.

Run init the agents, except the shell, which has to be start after.

5. Start the Zoe-Agent-Shell.

    `$> docker-compose run zoe-agent-shell`

6. Do your stuff


***

# Create

WIP

***

# Run

WIP


# FAQ

## ## wait-for-rabbitmq.sh missing

In case you get this problem when starting the containers do (step 5 or `docker-compose up`):

`$> docker pull voiser/zoe-agent:v3`

Then, you can either go to step 5 or repeat `docker-compose up`
