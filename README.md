# node-kit

> **Note:** an old personal project, no longer actively maintained.

🐢🚀 A Node.js Kit with TypeScript, REST, TypeORM, PostgreSQL and awesome tools.

## Features

- Using TypeScript.
- Setup Babel, ESLint and Husky.
- Setup a basic RESTful API.
- Using TypeORM and PostgreSQL.
- Integrating Docker.

## Prepare

- [Docker](https://phoenixnap.com/kb/how-to-install-docker-on-ubuntu-18-04)
- [Node](https://nodejs.org/en/)
- [Yarn](https://yarnpkg.com/en/)

## Usage

```sh
yarn

yarn start:dev
```

### Optional: run with 🐳 Docker

```sh
docker network create node-kit-net

docker run --name node-kit-db -it -p 5432:5432 --network=node-kit-net -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=postgres postgres

docker build . -t cuongtk8/node-kit

docker run --name node-kit -it -p 9000:9000 --network=node-kit-net --env-file ./.env cuongtk8/node-kit
```

## Related

- [node-graphql-kit](https://github.com/cuongtk8/node-graphql-kit) - 🧘🚀 A Node.js Kit with GraphQL, Prisma, PostgreSQL, MongoDB and awesome tools. [![GitHub stars](https://img.shields.io/github/stars/cuongtk8/node-graphql-kit?style=social)](https://github.com/cuongtk8/node-graphql-kit/stargazers)

- [node-boilerplate](https://github.com/cuongtk8/node-boilerplate) - 🌏🚀 A Node.js boilerplate with RESTful, GraphQL, Prisma, PostgreSQL and awesome tools. [![GitHub stars](https://img.shields.io/github/stars/cuongtk8/node-boilerplate?style=social)](https://github.com/cuongtk8/node-boilerplate/stargazers)

- [node-rest-boilerplate](https://github.com/cuongtk8/node-rest-boilerplate) - 🌌🚀 A Node.js boilerplate with RESTful, Prisma, PostgreSQL and awesome tools. [![GitHub stars](https://img.shields.io/github/stars/cuongtk8/node-rest-boilerplate?style=social)](https://github.com/cuongtk8/node-rest-boilerplate/stargazers)

## License

MIT © [cuongtk8](https://github.com/cuongtk8)
