
## Getting Started

pull the repository located at https://github.com/gluecksbaerchi/NSpM-telegram-bot

### Prerequisites

You need to have docker and docker-compose installed an running.
You need a telegram account and a telegram client running on mobile or desktop.

### Installing

First you will need get a BOT-TOKEN therefore you need to talk to the Botfather, wich is another Telegram Bot. There are many Tutorials on how to create a new Bot and get an TOKEN
```
https://telegram.me/BotFather //adds @botfather to your chats
```

If you got the Token you need to add it to the project. There is an enviroment variable in the docker-compose.yml file.
```
environment:
      - BOT_TOKEN= [INSERT TOKEN HERE]
 ```

Now you can start the project

 ```
 sudo docker-compose up
 ```
 To talk to your bot you need to add him to your chatlist
 
 ```
https://telegram.me/[YOUR BOT NAME]
 ```