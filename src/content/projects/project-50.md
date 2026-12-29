---
title: 'Wonder Trade Mod'
description: "Trading Pokemon across virtual board game tables"
image:
    url: '/wonder trade/image.jpg'
    alt: 'icon'
video: '98wk6_kP8fo'
worksImage1:
    url: ''
    alt: ''
worksImage2:
    url: ''
    alt: ''
platform: Tabletop Simulator
stack: Lua, Python, Flask
website: https://steamcommunity.com/sharedfiles/filedetails/?id=3406185984
github: https://github.com/stevenharperja/LoS-Wonder-Trade
date: January 12th 2025
---
It is a mod for a game called Legends of Sinnoh, a Pokemon game on the Tabletop Simulator platform. Tabletop Simulator is a video game which allows you to play board games online with friends.

This mod implements *wonder trading* using a web server, allowing users to randomly trade Pokémon with users at other tables.

It is implemented using two parts:
- A client that converts Tabletop Simulator game objects into json and sends them off to the web server. 
- A web server that stores received json files, and returns a different json file for the client to load as game objects.

To use it, a user places their Pokémon onto a panel and presses a button.
It gets sent off to the server in exchange for a Pokémon that someone else sent earlier.
