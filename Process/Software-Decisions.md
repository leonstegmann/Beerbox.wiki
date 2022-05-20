[[_TOC_]]

# Decisions

## Frontend

### Framework

Framework: Flutter
Language: Dart

Considering the use-case of using multiple web-apps accessed by mainly mobile devices and tablets, it was decided to use Flutter to develop accordingly designed apps. The next biggest consideration was the React framework together with Bootstrap and other matching tools and typescript instead of JavaScript. The main advantage would have been the big and sturdy community behind it. Flutter did win the race after test implementing both because of its pleasant first development impression.

### Hosting

The frontends and parts of the backend have yet to be deployed, as the development had to focus on the creation of the MVP. 

Actually deployed is the Order's database on Heroku, serving as the main data storage and exchange for the moment.

## Backend

### Database

#### Orders

**Relational Database** for holding the menu and order related stuff.

The implementation of SQLite as an often used database resulted in major troubles in terms of file management. Therefor, PostgreSQL was chosen as the next best option for a proper SQL-based database.

Currently, the database is hosted by Heroku, serving as the main data storage and exchange for the moment.

### Logging

How the logging will be handled is still to be decided.
The "debugPrint()" was used occasionally for the development and should get exchanged in future versions.

# Considerations

## Frontend

### Languages

| Option | Pro | Con |
| ------ | ------ | ------ |
| Plain HTML, CSS & JS | very basic and fundamental | not very very comfortable to use |
| Typescript instead of JS| additional operations to learn | <ul><li>more robiust</li><li>easyer to find flaws</li>  |

### JS-Frameworks

| Option | Pro | Con |
| ------ | ------ | ------ |
| React | biggest framework right now | |
| Angular | | steep learnig courve |
| Vue| considered as easier and fun to use | |
| Svelte | easy to learn and lihgtweight | less options |

Mentionable:
- Materialize (based on Material Design)
- Bulma
- Foundation

React is one of the most popular if not the most popular framework with a lot of options.
Svelte would also have been a great choice, but for this course we will go with React.

UI Kits (for React):
- Material UI
- Onsen UI
- Chakra UI
- React Bootstrap

We will go with Material UI as it is one of the most popular for React based apps.


### CSS-Frameworks/Libs

| Option | Pro | Con |
| ------ | ------ | ------ |
| Sass | easy to learn | |
| Bootstrap| <ul><li>easier to get started quickly</li><li>very popular</li> | much overload |
| Tailwind CSS | low level | | |
| Mantine | many out of the box elements | specific to react |

Unexplored Options:
- Ant Design
- Material Design
- Rebass
- Chakra 
- Tamagui 
- Tailwind CSS
- Bulma

### Package Manager

NPM

## Backend

### Programming Language

| Option | Matching Framework (suggestion) | Pro | Con |
| ------ | ------ | ------ | ------ |
| Node.js | Express / Fastify | prob best JavaScript based backend option | JavaScript is trash ;p |
| Python | Django | less acclimatization | |
| GoLang | Beego | modern and fast | | 
| Ruby | Ruby on Rails | widely used | out of date |
| Java | Spring / Struts | widely used | not as fast |
| Kotlin | Spring| | |

- Socket.io & Real-Time Technologies

### Database

#### Menu

- PostgresSQL?
- Firebase?

#### Logs

- 

### Authentication

Look into:

- JSON Web Tokens
- Cookies & Sessions
- OAuth 
- protecting endpoints and routs


## DevOps

### Hosting

| Option | Pro | Con |
| ------ | ------ | ------ |
| Heroku | simple | |
| Digital Ocean | good for scalling | - takes more knowledge |

### Webserver

| Option | Pro | Con |
| ------ | ------ | ------ |
| Apache http server | | |
| Tomcat | super basic | |
| Nginx | modern, small, still quite simple | |

- Server Side Rendering? -> Next.js for React based services (Remix would also be an option but its quite new)
- Static Site Generator? -> Gatsby / Next.js
- Headless CMS? -> Strapi (Node.js based) / GraphCMS (lightweight and intuitive)

### Containerization

Out of personal experiences, Docker is used to deploy components.
It was decided to not use Kubernetes because it would be overkill and can still be added later on.

### CI/CD

Not necessary for now.

## Code Management
### Version Control System

By default, it was decided to use Git as the VCS.
GitLab was chosen as the web app to manage handle git.

### IDE

Webstorm for Frontend and IntelliJ for Backend?