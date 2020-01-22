<p align="center">
  <img height="128" src="https://github.com/Manevolent/manebot/raw/master/manebot.png">
  <br/>
  <a href="https://discord.gg/qJPzQX3"><img height="28" src="https://img.shields.io/discord/563010101254815776.svg?label=Discord&logo=discord&style=for-the-badge"></a> <img height="28" src="https://img.shields.io/github/issues/manevolent/manebot.svg?style=for-the-badge">
</p>

GitHub: https://github.com/Manevolent/manebot

**Manebot** is a a plugin-based chatbot framework in Java, supporting a variety of *chat platforms*. The goal of this project is to provide a multi-platform API for both developers and community leads to offer cool, automated features across all their online communities at the same time.

Do you have a community, such a Discord server, Skype group, IRC, and/or Teamspeak 3 server? Manebot can provide you with a platform to host an automated bot system across all of your platforms that your community exists on. It's easy to run, and has a docker container to get started quickly. Manebot comes with a command-line interface that allows you to set up and configure your bot from scratch with no other dependencies and without messing around with files.

# Docker

To run Manebot, simply use this Docker image to get started. Manebot requires a database as well, so make sure you supply a JDBC connection URL for a database server.

```
docker run -e database.hibernate.connection.url=jdbc:postgresql://host/database manevolent/manebot
```

## Setup as a Docker stack

You can save yourself some time by running Manebot as a **Docker stack**, which for our purposes will be a database container and a Manebot container run side-by-side. This saves on configuration annoyance, and is best if you just want a simple, straightforward installation with no database connections *external* to Docker.

#### Compose a stack

Save the following as `docker-compose.yml`:
https://github.com/Manevolent/manebot-docker/blob/master/docker-compose.yml

#### Run the stack

Run `docker-compose up -d` to run the stack.

#### Attach to container

Attach to the container: `docker attach manebot-app` and run `ping` to see if the container attached.

## Setup with Environment Variables

**Manebot** is designed to run stand-alone as a Docker container. You also need to provide Manebot with a SQL database, such as:

* MySQL/MariaDB
* PostgreSQL
* Microsoft SQL Server

*(Those DBMS have JDBC drivers which are already bundled in this container. We use Hibernate, so we support a wide variety of DBMS. If you want another DBMS, you'll need to add its JDBC driver in your container)*

### Environment Variables

Environment variables can be assigned when you create a Docker container at the command-line or shell with the **-e**, **--env,** or **--env-file** parameters: https://docs.docker.com/engine/reference/commandline/run/#set-environment-variables--e---env---env-file.

Manebot has several **environment variables** which control its database connectivity and Maven repository system. You should definitely specify options for your database, but also specifying any Maven parameters is up to you and your needs.

| Name                                    | Required | Default | Description                                                                                                                                                                                |
|-----------------------------------------|----------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| database.hibernate.dialect              | No       | *None*  | Hibernate dialect to use.                                                                                                                                                                  |
| database.hibernate.connection.url       | **Yes**  | *None*  | Hibernate JDBC connection URL. Refer to the **JDBC** section for more information.                                                                                                         |
| database.hibernate.connection.username  | No       | *None*  | Database username.                                                                                                                                                                         |
| database.hibernate.connection.password  | No       | *None*  | Database password.                                                                                                                                                                         |
| database.hibernate.connection.pool_size | No       | *None*  | Maximum number of pooled database connections.                                                                                                                                             |
| database.*                              | No       | N/A     | Anything after "*database.*" will be passed to Hibernate. Use this to configure advanced options: https://docs.jboss.org/hibernate/orm/3.3/reference/en-US/html/session-configuration.html |
| mavenPath                               | No       | `.m2`   | Maven local repository location.  |

### JDBC Connection URL

Hibernate, the ORM layer that drives Manebot's database connectivity, requires you to specify a JDBC connection to connect to your database. Here is what one looks like:

```
jdbc:mysql://127.0.0.1/manebot?useLegacyDatetimeCode=false&
```

| Component                   | Description                                                                                            |
|-----------------------------|--------------------------------------------------------------------------------------------------------|
| jdbc                        | JDBC standard URI prefix                                                                               |
| mysql                       | JDBC driver to use to connect to the database. This could be *postgresql* for PostgreSQL, for example. |
| 127.0.0.1                   | Host to connect to. You can also specify a port: *127.0.0.1:1234*                                      |
| manebot                     | Database to use for Manebot's tables.                                                                  |
| useLegacyDatetimeCode=false | Example JDBC parameter: disable legacy date-time code.                                                 |
| serverTimezone=UTC          | Example JDBC parameter: server timezone set to UTC                                                     |

# I have it running, now what?

Once your Docker container is up and running, getting started with Manebot is super easy. Since Manebot's main functionality is a chatbot, every installation comes with a **console bot**, which is signed in as **root**, the default system administrator (that's a Manebot user and not a Unix user, by the way).

```
75/root console> (type your command here!)
```

For a list of built-in commands that are available to you at this point, see: https://github.com/Manevolent/manebot/wiki/Built-in-Commands

You should be able to get up and running with a simple bot on your favorite platforms just with this console.

If you don't want to deal with a terminal, and would rather set up your bot on something like Discord, you can do that.  All you have to do is install the **Discord** plugin, then set the *token* property on that plugin. Plugins are configurable, and support various properties that pertain to their needs. For a list of properties that Discord supports, see the plugin's GitHub page: https://github.com/Manevolent/manebot-discord

```
75/root console> plugin install discord
```

Of course, other platform plugins are available too, such as Teamspeak.
