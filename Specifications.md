# Introduction
This project take place during "Web Development" course at He-Arc and the target is to develop a web app using Django. We have decided to implement a simple chat application.

In the aim of discovering SPA architecture we have although decided to experiment the following technologies:
- React and Redux
- GraphQL
- Django Channels
- JWT Authentication

# Functionalities
## Accounts
Users will be able to login and register with a valid email and a password. A simplified friend system will allow a user to add friend to his friend list. Adding a friend doesn't require a validation of the other user.

## Server/Channel
The application is based on two main concepts. The first one is " Server" and the second one is "Channel". A server is a logic entity which contains channels. A channel allow user to send messages. A server is not accessible by everybody. If somebody wants to access a server, he needs to be added by an admin of the given server. Each people on server has one of the following right:
- Emperor : Add users, ban users, edit server settings + Master's rights
- Master : Create Channels + Padawan's rights
- Padawan : Send message, read messages

A special server settings allow an Emperor user to choose from which right it's allowed to add a user. The settings allow to create a Server where everybody can add a friend to the server without having the emperor's right.

## Message/Reaction
A message can be sent via a channel. All user currently connected received notifications when they receive a message. It's possible to react to a message via the reaction functionality. A reaction is a simple emoji.