# petibot

PetiBot est une application permettant de créer, suivre et afficher les résultats de pétitions à choix multiples sur Discord. Elle associe un bot Discord, une API REST et une interface web afin de gérer les votes et les consulter en temps réel.

## Running
Steps:
- create .env file in the project root directory
- create config.py in the bot directory
- docker-compose up -d db
- docker-compose up -d

## API 

### BASE URL
http://localhost:4000/api

### Routes
- /petitions
- /petitions/{id}

## Web
https//localhost
