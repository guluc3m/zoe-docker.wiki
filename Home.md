# Installation
0. Install docker-ce [(here)](https://docs.docker.com/engine/installation/linux/docker-ce/debian/)
1. Install docker-compose [(here)](https://docs.docker.com/compose/install/).
2. Clone [this repo](https://github.com/guluc3m/zoe).
3. Execute download.sh. This will download zoe's agents.
3. Inside the folder, run the next docker-compose commands:

    `$> docker-compose build`

    `$> docker-compose up`

Build will download the other Zoe repositories and things necessary to run.

Run initialize the agents, except the shell, which has to be started after.

4. Without closing it, open another shell and start the Zoe-Agent-Shell.

    `$> docker-compose run zoe-agent-shell`

5. Now you can pass intents to rabbitmq.


***

# Create

## Agents

WIP

## Intent format

WIP

***

# Run

WIP


# FAQ

## wait-for-rabbitmq.sh missing

In case you get this problem when starting the containers do (step 5 or `docker-compose up`):

`$> docker pull voiser/zoe-agent:v3`

Then, you can either go to step 5 or repeat `docker-compose up`
