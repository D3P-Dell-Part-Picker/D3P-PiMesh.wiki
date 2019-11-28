# nodeState
***

`nodeState` is a singleton-like list object initialized in the Server and and Client modules which contains the mutable state of the server or client. It is read with `self.readnodeState(index)` and written to via `self.writenodeState(nodeState, index, new_value)`

The client and and server have very different roles in maintaining the network, so the format of their `nodeState` differs slightly:


## Client nodeState
**Client nodeState:**  `nodeState = [(), [], False, False, [], "", [], 0, [], [], False, False, False]`

| Index           | Initial Value | Standard variable name | Description |
| -------------   | ------------- | -------------          | ------------|
| `0`             | `()`          | `net_tuple`            |Tuple containing one (socket, address) tuple per connected node          |
| `1`             | `[]`          | `message_list`         |List containing signatures (first 16 bytes) of all received messages             |
| `2` | `False` | `connecting_to_server`    | Mutex which prevents multiple threads from calling `Client.connect()` (not thread safe) at the same time. Evaluates `True` while `Client.connect()` connects to remote server and writes to `nodestate[2]`
|`3` |`False` |`terminated` | Evaluates true when Client receives `stop` and begins it's safe-shutdown routine.
|`4` | `[]` |`loaded_modules` | List of modules passed to `Client.initialize()` to be loaded upon startup. Set in `src/client/init_client.py`|
|`5`| `False` | `module_loaded` | String containing the name of the currently loaded module.
|`6`| `[]` | `page_list` | List of active pagefile filenames minus the `.bin` extension.
|`7`| `0` | `this_campaign` | Integer containing this node's contribution to the current network election.
|`8`| `[]` | `campaign_list` | List containing a tuple for each node's contribution to all current and previous network elections, in the form of `(reason, token)`.
|`9`| `[]` | `election_list` | List containing `(task, leader)` tuple for each elected network representative.
|`10`| `False` | `ongoing_election` | Mutex which prevents multiple cluster elections from being initiated by different `vote:` messages before the first election completes.
|`11`| `False` | `is_cluster_rep` | Evaluates `True` when this node is an elected network representative for any ongoing task.
|`12`| `False` | `do_mesh_propagation` | Set `True` after ring --> mesh bootstrapping has completed. When `do_mesh_propagation=True`, `Client.repond()` adds message signatures to `nodeState[1]` as messages are received. If `False`, `Client.broadcast()` will add messages to `nodeState[1]` as they are sent, effectively limiting message propagation to one iteration(maximum duplicate message count =`(2*N)-1` times where N = network size)

***  

## Server nodeState:
`nodeState = [(), [], False, False, False, [], False]`

| Index           | Initial Value | Standard variable name | Description |
| -------------   | ------------- | -------------          | ------------|
| `0`             | `()`          | `net_tuple`            |Tuple containing one (socket, address) tuple per connected node          |
| `1`             | `[]`          | `message_list`         |List containing signatures (first 16 bytes) of all received messages             |
|`2` |`False` |`terminated` | Evaluates true when Server receives `stop` and begins it's safe-shutdown routine.
|`3` |`True`|`net_injection`|When `True,` the server allows network messages to be 'injected' into the network by typing them into the terminal which `src/server/init_server.py` an/or `src/misc/init.py` was run in. `True` by default and when network injection is not explicitly disabled in `src/server/init_server.`|
|`4`|`False`|`injector_terminated`|Mutex which disables the network injector when a new client connects so the network injector can be re-initialized with an up-to-date network tuple. (`nodeState[0]`)
|`5` | `[]` |`loaded_modules` | List of modules passed to `Client.initialize()` to be loaded upon startup. Set in `src/client/init_client.py`|
|`6`| `False` | `do_mesh_propagation` | Set `True` when first `bootstrap:` flag is received. When `do_mesh_propagation=True`, `Server.respond()` adds message signatures to `nodeState[1]` as messages are received (fully-complete/mesh message propagation). If `False`, `Server.broadcast()` will add messages to `nodeState[1]` as they are sent (ring message propagation), effectively limiting message propagation to one iteration(maximum duplicate message count =`(2*N)-1` where N = network size) 