# MassiveHiggsField Playground

This repository is being used as a playground for myself and will be used as a showcase for me...

Basic development environment: 

- Ubuntu 24.04.4 LTS
- IntelliJ IDEA Ultimate

All app variants try to implement the same basic todo-app: 

- CRUD task items
  - task: id(string) : title(string) : description(string) : schedule(1:n) : state(int) : tags(string[])
  - schedule: id(string) : recurring(null|hourly:daily:once...) : ...
- sortable task overview by next / filter by tags
- some kind auf auth mechanism

**All backends try to implement the exact same api endpoints and dto definitions!**

## Development

This project will use a lot of different docker environments, so there would be a lot of port problems when more than
one container will be started. So i have tried to give every service their own custom port. Current port list:

PHP-Symfony-Base / HTTP: 4001
PHP-Symfony-Base / HTTPS: 4002
PHP-Symfony-API-Platform: / HTTP: 4011
PHP-Symfony-API-Platform: / HTTPS: 4012

These are just the default ports, every app variant might have a way to override these (mostly ENV vars)

Everything specific to an app variant will be place in the OVERVIEW.md in the variants root folder.

### IntelliJ Configurations

My .idea project files are committed. Also every app variant has their own run configurations and scopes defined. 

### 