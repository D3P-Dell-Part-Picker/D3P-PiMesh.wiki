# nodeConfig
***

`nodeConfig` is another singleton-like object which stores the immutable state of the client. There is no server `nodeConfig`.


## Client nodeConfig
`nodeConfig = [3705, False, "Debug", "Client", None, None, "", 0, "", "", "", socket.socket()]`

| Index           | Initial Value | Standard variable name | Description |
| -------------   | ------------- | -------------          | ------------|
| `0`             | `3705`          | `port`            |Port number to listen and connect on          |
| `1`             | `False`          | `allow_command_execution`         |Allows UNIX commands to be executed by a special "exec:" flag. Don't enable this unless you want your network pwned. Set `command_execution=False` in `client_configuration.json` to disable.             |
| `2` | `Info` | `log_level`    | Sets log verbosity. `Warning` only shows errors, exceptions and failures. `Info` (recommended) shows limited debugging information as well as errors, warnings, exceptions, and announcements. `Debug` displays all verbose debugging information as well as errors, warning, exceptions, announcements.
|`3`| `"Client"` | `sub_node` | Tells the primitives module that the calling function is coming from a client. Used to formulate log messages. Don't touch.
|`4`| `None` | `SALT` | Salt used to create unique message signatures, establish anonymous `ADDR_ID` for file distribution/distributed memory. Initialized as 16 byte hexadecimal integer upon startup.
|`5` |`None` |`ADDR_ID` | 16 byte hexadecimal token used to anonymously identify nodes during file distribution/distributed memory operations. Initialized upon startup. 
|`6` | `0` |`original_path` | Path to src/client/ directory.|
|`7` | `0` |`network_size` | Amount of nodes in network. Used for peer discovery.|
|`8`| `""` | `network_architecture` | `"Mesh"` or `"Ring"` or `"Fully Complete"`. Set upon startup.
|`9`| `""` | `output_node` | Obsolete variable used by obsolete fallback peer discovery algorithm. Don't touch.
|`10`| `""` | `directory_server` | String containing IP Address/URL to directory server /hosted/ directory.
|`11`| `socket.socket()` | `localhost` | Socket used by client to connect to localhost server.