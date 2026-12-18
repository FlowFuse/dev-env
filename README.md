# FlowFuse Development Environment

This repository provides a quick and easy way to set up a local FlowFuse development
environment.

## Getting Started

1. Clone this repository

2. Install npm through a [Node version manager](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm#using-a-node-version-manager-to-install-nodejs-and-npm) (e.g. NVM, Volta) or with a [custom global install directory](https://docs.npmjs.com/resolving-eacces-permissions-errors-when-installing-packages-globally#manually-change-npms-default-directory).

3. In the root of this repository run:

       npm install
       npm run init
      
   This will install the immediate dependencies of the development environment,
   clone all of the required repositories under the `packages` directory, link the packages to one another, then install
   all of the dependencies of those repositories. It will then run `npm run build`
   on any of the repositories that require it.

You can now start developing the code normally in the directories under `packages`.

```
dev-env
├── LICENSE
├── README.md
├── lib
├── package.json
└── packages
    ├── flowfuse
    │   └── ... 
    ├── driver-localfs
    │   └── ...
    .... and all the other repos
```

### Running FlowFuse

After running `npm run init`, you will be able to start FlowFuse with its default
configuration by running:

    cd packages/flowfuse
    npm run start

To run in development mode, where it automatically rebuilds the frontend and restarts
the application when changes are made, run:

    cd packages/flowfuse
    npm run serve

More details on how to develop FlowFuse itself are provided in the [main docs](https://flowfuse.com/docs/contribute/introduction/).

### Changing a repos dependencies


**Do not run `npm install` in one of the repository directories under `packages`.**

If you do, you'll need to delete the `node_modules` directory that gets created.

If you need to modify a repository's dependencies:

1. Edit its `package.json` to add the dependencies in the normal way
2. Run `npm install` in the root of *this* repository.


## Commands

### `npm run init`

Setup the development environment. You can run this repeatedly - such as when
a new repository has been added that you need to add to your environment

### `npm run status`

Get the current status of each repository, including what branch they have checked out
and whether there are unstaged (`*`) and staged (`+`) changes.

For example:

```
Package git status
 + flowfuse (main *+)
 ...
```

### `npm run checkout`

For each repository on the `main` branch, pull the latest code.

### `npm run git <cmd>`

Run any git command on each repository. For example, to ensure all repositories
are on the main branch:

```
npm run git checkout main
```

## Why is this needed?

The FlowFuse platform consists of a number of npm modules. Each module is maintained
in its own git repository. When developing the code and you need to make changes
across multiple modules, you want to be sure that your development code is loaded.

We used to achieve that by running a script that modified the package.json of which
module to point to a relative location. That left the package.json file modified
and would get in the way when committing and merging changes.

Thankfully, npm workspaces solves that particular problem. Whilst it is more
often used in monorepos, this repo provides the setup required to get them working
with our multiple repositories.


## Other terminal tips

You can run any command in all repos using either of the following methods:

1. `npm exec`

    ```
    npm exec --ws -- /usr/bin/git checkout main
    ```

    However, the command will require a full path and you cannot use shell built-ins.

2. `find ...`

    ```
    find packages -name .git -type d -exec git checkout main
    ```


## Auxiliary services

### PostgreSQL

By default, FlowFuse uses SQLite for development. Given production systems do not
tend to use SQLite but PostgreSQL (PG) it's advised to run PG for development too.
As prerequisite, one should install PG on their own system.

To use PG as development database ensure `packages/flowfuse/etc/flowforge.local.yml`
has `postgres` set as database type. The host must be set to an **absolute** path
to the root `FlowFuse/dev-env` repository with `data` appended. For example:

```yaml
db:
  logging: false
  type: postgres
  host: /path/to/flowfuse-dev-env/data
  port: 54321
```

Then run `npm run init` to setup your database.

Start the server by running `postgres -s -D ./data/pg -k $(pwd)/data -p 54321`
from the root directory, and keep the terminal window open. Just once you'll
need to run `createdb -h $(pwd)/data -p 54321 flowforge`.

### Verdaccio

To enable the Team Node Repository, you need a running verdaccio instance configured
with the authentication plugin for FlowFuse.

To enable it, you will need to edit your `packages/flowfuse/etc/flowforge.local.yml` to include:

```yaml
npmRegistry:
  enabled: true
  url: http://localhost:4873
  admin:
    username: admin
    password: secret
```

To run verdaccio:

```
cd verdaccio
npm start
```

The default configuration file for verdaccio expects the forge app to be running on `http://127.0.0.1:3000`
If that is not the case, edit `verdaccio/config/config.yaml` with the correct url. 

### EMQX

To enable the Team Broker, you need a running EMQX configured to use FlowFuse to authentication connections.

The best way to do that requires docker to be installed.

To enable, edit your `packages/flowfuse/etc/flowforge.local.yml` to include:

```yaml
broker:
  url: mqtt://127.0.0.1:4880
  public_url: ws://127.0.0.1:4881
  teamBroker:
    enabled: true
    host: 127.0.0.1:4880
```

EMQX can the be run with:

```
cd emqx
sh ./start-emqx.sh
```

Note: Windows users may have to run the docker command manually - YMMV.

To stop emqx, run `docker stop emqx`.

The default configuration file for emqx expects the forge app to be running on `http://127.0.0.1:3000`.
If you are running on a different port, edit `emqx/cluster.hocon` to update the references to port 3000 throughout the file.

EMQX will run with a native MQTT listener on port 4880, and a WebSocket listener on port 4881. If you need to change either of those, you will need to update the `flowforge.local.yml` configuration as well as the docker command that maps to those ports.

### QuestDB (time-series)

To use the time-series feature, you need a running QuestDB. With the localfs driver every team's time-series database uses this one server and its login, so any team's instances can read and write every table. This is a development setup only, not how the feature runs in production.

The best way to do that requires docker to be installed. Start QuestDB with:

```
docker run -d --name questdb -p 9000:9000 -e QDB_HTTP_USER=admin -e QDB_HTTP_PASSWORD=quest questdb/questdb:10.2.0
```

To enable, edit your `packages/flowfuse/etc/flowforge.local.yml` to include:

```yaml
timeseries:
  enabled: true

driver:
  type: localfs
  options:
    timeseries:
      protocol: ws
      host: localhost
      port: 9000
      username: admin
      password: quest
```

Restart the forge. It logs `Timeseries initialized`, and a team can then create its time-series database. The data stays in the container when a team's database is deleted.

To stop QuestDB, run `docker stop questdb`.
