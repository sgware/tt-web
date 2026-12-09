# Tandem Tales Web Server

This repository defines a Docker image for running a web server that includes
the [Tandem Tales Server](https://github.com/sgware/tt-server), a web-based
client for human play, and other resources. It serves as both a convenient way
to run a local server for development and testing of Tandem Tales agents as well
as documentation of how all the parts of the Tandem Tales platform fit together.

It is built on [Ubuntu](https://ubuntu.com) and includes:
- The [Tandem Tales Server](http://github.com/sgware/tt-server) and its story
  worlds
- The [Tandem Tales Test Agent](https://github.com/sgware/tt-test-agent) so
  there is always at least one agent available for testing
- The [Tandem Tales Web Player](https://github.com/sgware/tt-web-player) so you
  can play Tandem Tales via a web browser
- A [Java Runtime Environment](https://java.com) to run the Tandem Tales server
  and test agents
- The [Apache Web Server](http://httpd.apache.org) with
  [PHP](http://www.php.net) to serve the Tandem Tales website and web player
- [OpenSSL](http://www.openssl.org) for generating self-signed public and
  private TLS keys at startup for use in SSL and HTTPS
- [websockify](http://github.com/novnc/websockify) to allow JavaScript
  WebSockets to connect to Tandem Tales from a web browser
- [Python](https://www.python.org) to run websockify

Because this server requires several different technologies to be properly
configured, it is published as a [Docker](http://docker.com) image, which is
basically a lightweight virtual machine that should make it easy to set up and
run this server.

## Docker Hub

You can download and run this image from
[Docker Hub](https://hub.docker.com/repository/docker/sgware/tt-web) using
[Docker Compose](https://docs.docker.com/compose/). Create a new file named
`compose.yaml` with the following content:
```
services:
  server:
    image: sgware/tt-web
    ports:
      - "80:80"     # HTTP
      - "443:443"   # HTTPS
      - "9005:9005" # Tandem Tales
      - "9006:9006" # Tandem Tales (WebSockets)
```

Then open a terminal, navigate to the directory where the above file exists, and
type:
```
docker compose up
```

You can now connect to the Tandem Tales server on port 9005 using any TLS client
or on port 9006 using a secure WebSocket.

Open a web browser and visit [https://localhost](https://localhost) to see a
local copy of the Tandem Tales website and server. You will probably see a
warning about it being insecure because, by default, this image creates its own
self-signed TLS encryption certificate the first time it starts. Accept the
warning to play Tandem Tales via any of the play links on the main page.

## Build from Source

Make sure [Docker Compose](http://docker.com) is running. Make sure
[Git](http://git-scm.com) and Docker are on your path. Then open a terminal and
type these commands:
```
git clone https://github.com/sgware/tt-web.git
cd tt-web
docker compose build
docker compose up
```

## License

Tandem Tales, this Dockerfile and Compose configuration, and the source code in
this repository were developed by Stephen G. Ware PhD, Associate Professor of
Computer Science at the University of Kentucky. Development was sponsored in
part by a grant from the US National Science Foundation, #2145153.

Tandem Tales is released under the
[GNU General Public License version 3.0 (GPL 3)](https://www.gnu.org/licenses/gpl-3.0.en.html).
This means you are free to share and modify this software, even for commercial
purposes, as long as you give credit to the original creators and you also
release your modifications under the GPL 3 license. See the license file for
details. The University of Kentucky retains all rights not specifically granted.

To license Tandem Tales for a project not compatible with the terms of the GPL
license, contact the University of Kentucky Office of Technology
Commercialization at [otcinfo@uky.edu](mailto:otcinfo@uky.edu).

The other software used in this Docker image, like Ubuntu Linux, the Java
Runtime Environment, the Python interpreter, etc. have their own licenses which
are not covered by and may not be compatible with the GPL 3 license.

## Version History

- Version 1.0.0: First major release.