# VERTIGO-Website

As the first surge of popularity hit our website, we knew PHP wasn't gonna cut it. Not because PHP is a bad language, but also because PHP is a bad language (especially raw PHP)... while I do know about Laravel and CakePHP and all these other frameworks, I also hate working with them. They definitely are good for somebody and something, but that somebody isn't me and that something we don't think is VERTEXIA... And, having prior experience (a lot, of prior experience) in GO and many VERTEXIA components being already built in GO, we thought: "why not just... rewrite it in GO?". This brought us here!

GO is very fast, and it is also very easy. Not only is GO very easy, but Fiber (the library we picked) is also very easy and perfect for VERTEXIA, since we are moving (sorta) from Express.JS (Fiber is quite similar to it).

## How to set up

VERTIGO requires the following toolchain:

- Go 1.25 or newer.
- Git, to fetch the `fauxgl` submodule.
- A MySQL or MariaDB server.
- Redis, only when the game server manager is on (`GSM_ENABLED=true`).

### Installation

1. Clone the repository with the fauxgl submodule:

   ```sh
   git clone --recurse-submodules https://github.com/VertexiaGame/VERTIGO-Website.git
   cd VERTIGO-Website
   ```

  > [!IMPORTANT]
  > In an existing checkout, run `git submodule update --init`. The build fails without it, because `go.mod` replaces `fauxgl` with the `./fauxgl` folder.
   

2. Create an empty database and load the schema:

   ```sql
   CREATE DATABASE vertexia;
   ```

   Then notify Xampp so they can give you a dump of the latest schema.

3. Create the configuration file:

   ```sh
   cp .env.example .env
   ```

  (And of course, edit it given the conventions)

4. Start the server:

   ```sh
   go run .
   ```
  Runs on port 3000.

5. Make the first admin. Register an account at `/register`, then raise its
   power level in the database:

   ```sql
   UPDATE users SET power = 5 WHERE username = 'yourname';
   ```

> [!NOTE]
> Levels: 0 member, 1 trainee, 2 moderator, 3 head manager, 4 Vertexia team, 5 owner. Level 1 and above can use the admin tools.
