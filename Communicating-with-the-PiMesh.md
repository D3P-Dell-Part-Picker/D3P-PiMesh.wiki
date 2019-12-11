# PiMesh message format
### <u>Message Format</u>
All messages sent to the PiMesh are bytestreams sent via a TCP socket(`AF_INET`, `SOCK_STREAM`), and are colon-separated ASCII-encoded strings formatted like so:
[message signature = 16 unique/random UTF-8 encoded octets]:[flag]:[argument_1]:[argument_2]..... :[argument_n]

So, for example: the followowing message is a correctly formatted message starts a network election for task `do the thing`:

    abc739273eea8374:vote:do-the-thing
    [message sig]   [flag] [argument 1]

Here's another example: 

    ffffffffffffffff:find:029-39-293

That message tells the receive node to find part number 029-39-293 and light the number display. Since it was signed with `ffffffffffffffff`, the receiving node will not propagate the message, so it will not be broadcast and therefore no other nodes will receiver/respond-to it.
(vote and find do not take more than one argument, see: [the Message Flags Wiki](https://github.com/D3P-Dell-Part-Picker/D3P-PiMesh/wiki/Message-Flags-%E2%80%90%E2%80%90%E2%80%90-Communicating-with-the-PiMesh) for more information...)

***
### <u>Message Flags</u>
See [The Message Flags Wiki](https://github.com/D3P-Dell-Part-Picker/D3P-PiMesh/wiki/Message-Flags-%E2%80%90%E2%80%90%E2%80%90-Communicating-with-the-PiMesh) for a thourough description of all implemented message flags, what they do, there arguments, etc etc.
***
### <u>Message Propagation</u>
All messages recevied by PiMesh nodes are automatically broadcast(unless specifically disallowed) and propagated according to one of two redundant message propagation algorithms, one for ring network and one for mesh networks (The Pimesh will automatically select the correct message propagation algorithm according to the current network architecture).

After broadcasting a message, all PiMesh nodes store the message signature(first 16 bytes) in a global lookup table called `message_list`.

After node receives a message, it 
1. checks to see if it has already been added to the `message_list`. 
2. If it has, than it doesn't respond to it, because it must have already been responded to and subsequently rebroadcast by this node(see next sentence). If the message signature isn't in the `message_list`, the receiving node responds to the message, automatically broadcasts the message to all connected nodes, and adds it's signature to the `message_list`.

This process is repeated every time a message is received.

Optionally, if the user wants to send a message to a PiMesh node which shouldn't be broadcast, the user should replace the 16-octet UTF-8 encoded message signature with `ffffffffffffffff`(which will be referred to as `no_prop`). If an incoming message is signed with `no_prop`, nodes will detect this and skip the rebroadcast-the-message part of step #2 above.

***
### <u>How to connect to Pimesh</u>
Using any socket-like object,`send()` a message with the format specified above to the IPv4 address of any running PiMesh node on port 3705.