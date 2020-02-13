# pywebsocket3 #

## What is it? ##
The pywebsocket3 project aims to provide a [WebSocket](https://tools.ietf.org/html/rfc6455) standalone server.
It is the successor of the [original pywebsocket project](https://github.com/google/pywebsocket) which is now deprecated and archived.

Run this to read the general document:
```
$ pydoc mod_pywebsocket
```

pywebsocket is intended for **testing** or **experimental** purposes only.
pywebsocket supports RFC 6455 and the following extension.

  * [WebSocket Per-message Compression (permessage-deflate)](https://tools.ietf.org/html/draft-ietf-hybi-permessage-compression-17)

## How can I use it? ##

To try mod\_pywebsocket, please do:
```
git clone https://github.com/GoogleChromeLabs/pywebsocket3.git
```
and follow the instructions in the [README](../blob/tree/master/README.md).

To run mod\_pywebsocket as a standalone server, please read comments in
[mod\_pywebsocket/standalone.py](../blob/tree/master/mod_pywebsocket/standalone.py).

See [TestingYourWebSocketImplementation](TestingYourWebSocketImplementation) for quick tutorial for testing your WebSocket implementation using pywebsocket.

## Designs ##
For a design document of pywebsocket3, please look at this [document](https://docs.google.com/document/d/1hX-R0G-jnfPs2c-neMqqOj5HcLGKAV1_6sqYrkvRKeI).

## Examples ##

The following is a list of **third party** examples.

  * https://code.google.com/p/websocket-sample/

## Questions or suggestions? ##

File an issue to the GitHub repository for questions or suggestions.

## For developers who intend to contribute to pywebsocket ##

### Legal ###

You must complete the [Individual Contributor License Agreement](https://cla.developers.google.com/about/google-individual). You can do this online, and it only takes a minute. If you are contributing on behalf of a corporation, you must fill out the [Corporate Contributor License Agreement](https://cla.developers.google.com/about/google-corporate) and send it to us as described on that page.

### Nuts and bolts ###

Basically, we apply [yapf](https://github.com/google/yapf) with PEP-8 styling to Python code in this project and in some case we follow some rules from [Google Python style guide](http://google.github.io/styleguide/pyguide.html) if they don't conflict with PEP-8.

We use pull requests for reviewing code. Please send a pull request and get lgtm. See [CodeReviewInstruction](CodeReviewInstruction) for more details.

See also [WebSocketProtocolSpec](WebSocketProtocolSpec), a note for developer about WebSocket protocol design.

### Watching reviews and bugs ###

[Watch pywebsocket3 repository on GitHub](https://help.github.com/articles/watching-repositories/) to watch reviews and bug issues.