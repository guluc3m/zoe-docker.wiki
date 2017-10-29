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

To create a new agent you can simply copy any of the existing agents, e.g. agent-mail, and change its name.
Now you have a new "agent" with the following folder structure:

* src
  * agent.py
* Dockerfile
* LICENSE
* pip-requirements.txt

From this files, you should only modify "agent.py" unless you want to use a non-standar python library, in that case, you have to add that library into "pip-requirements".

Agent.py it's your agent. You'll have to include the zoe library:

    from zoe import *

Now, to specify what class you must write the next decorator before the ``class` statement:

    @Agent('<name of your agent>')

For convention, the class name will have the following structure:

    <Name>Agent

Now you have your class declare as a Zoe Agent, you can specify which functions will be execute when receive a intent for this agent. To do that you have write this type of decorator before the function statement.

    @Intent('<agentName>.<function>')

Again, for convention the intent name will be: <the name of the agent> dot <function name>

Finally we only have to define the intent you send to the RabbitMQ pipeline. This will be explain in the next section [[Intent format|#intent-format]] (next).

Intent format
-----------

Intents are like JSON messages, but more coolers because they are called Intents and not JSON. E.g:

    {
        'intent': 'mail.send',
        'recipient': user,
        'subject': subject,
        'body': text
    }

If you want send a intent to execute some function, the intent must have the `intent` field. The value in the `intent` field must be the same you wrote in the Intent decorator, remember: `'<agentName>.<function>'`.

The rest of the intent can have the fields and values you want for your purposes.

And remember, the intents are send in the `return` statement.

# Run your new Agent

To start your new Agent, go to your Zoe folder (the one with the rabbitmq folder and all the agents) and modify the `docker-compose.yml`.

You can simply copy any of the other services and change the service name and the build path. E.g for the monkey island insult agent the text will be: 

    zoe-agent-insult:
        build: ./zoe-agent-insult
        depends_on:
          - rabbitmq
        environment:
          RABBITMQ_URL: "amqp://zoe:zoe@rabbitmq:5672/%2F"

Notice that I only changed 2 things: The service name, and the build path. There's no need to change more unless you know what are you doing.

Now you only need to repeat the build and up commands of docker-compose and ready to go!

# FAQ

## wait-for-rabbitmq.sh missing

In case you get this problem when starting the containers do (step 5 or `docker-compose up`):

`$> docker pull voiser/zoe-agent:v3`

Then, you can either go to step 5 or repeat `docker-compose up`

Other solution is reinstall all docker (CE and Compose)
