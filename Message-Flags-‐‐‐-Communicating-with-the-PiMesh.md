# Network Flags
***

### <u>find</u>
**Description:** Find a part number corresponding to a given "line number" and light the number display on the corresponding Raspberry Pi.

**Syntax:**`find:line_number`

**Arguments:**  

- `line_number` (example: `12`)

***

### <u>echo</u>
**Description:** Instruct all receiving nodes to respond once with the identical message `echo`.

**Syntax:**`echo`

***

### <u>stop</u>
**Description:** Make all nodes gracefully death themselves.

**Syntax:**`stop`

***

### <u>config</u>
**Description:** Set's various client configuration settings on-the-fly without re initializing.  

**Syntax:** `config:setting:value`  

**Arguments:**
- `setting`
- `value`

Valid `setting`:`value` combinations are:
- `network_size:[some integer]` (set the network size)
- `network_architecture:['ring', 'mesh', or 'fully-complete'] (`switch to ring, mesh, or fully-complete mode on the fly)

***

### <u>ConnectTo</u>
**Description:** Make receiving nodes connect to some remote address

**Syntax:**`ConnectTo:address`  

**Arguments:**
- `address`

***

### <u>exec</u>
**Description:** Make receiving nodes execute a UNIX command if `command_execution` is set to `True` in `src/client/init_client.py`
**Syntax:**`exec:command`  

**Arguments:**
- `command`

***

### <u>newpage</u>
**Description:** Instruct all receiving nodes to create the file `src/inter/mem/[page_id].bin` where `[page_id]` is the only argument to `newpage:page_id`

**Syntax:**`newpage:page_id`  

**Arguments:**
- `page_id` (16 octet hexadecimal filename)

***

### <u>fetch</u>
**Description:** Broadcast the contents of [page_id] so other nodes can update their `src/inter/mem/[page_id].bin` file with changes from the rest of the network. Calls `sync:page_id:[pagefile contents]` to push changes to other nodes

**Syntax:**`fetch:page_id`  

**Arguments:**
- `page_id` (16 octet hexadecimal filename)
- `module_loaded` (optional argument) (If a function of some module needs to be run immediately after fetching, it should be specified here). For example, fetching with `discovery` as argument 2 will run special code which is only supposed to be run during peer discovery fetch: calls.

***

### <u>sync</u>
**Description:** Write this node's changes to `src/inter/mem/[page_id]/bin` to other node's to synchronize any completed work.

**Syntax:**`sync:page_id:pagefile_contents`  

**Arguments:**
- `page_id` (16 octet hexadecimal filename)
- `pagefile_contents` (Contents of `src/inter/mem/[page_id].bin`)

***

### <u>remove</u>
**Description:** Disconnect from a faulty node.

**Syntax:**`remote:node_to_remove`

**Arguments:**
- `node_to_remove` (IPV4 address of node to disconnect from)

***

### <u>vote</u>
**Description:** Start a network election for [reason]

**Syntax:**`vote:reason`

**Arguments:**
- `reason` (Identifier for whatever task will by executed by the elected representative of this election)

***

### <u>campaign</u>
**Description:** Campaign as a potential network representative for [reason]

**Syntax:**`campaign:reason:election_token:our_ip`

**Arguments:**
- `reason` (Identifier for whatever task will by executed by the elected representative of this election)
- `election_token` (Decimal number between 0 and 2^128. The node which campaigns for the highest number wins.)
- `our_ip` (This nodes IPV4 address)

***

### <u>elect</u>
**Description:** Elect the winning node of an election as network representative for [reason]
**Syntax:**`elect:reason:represenative`

**Arguments:**
- `reason` (Identifier for whatever task will by executed by the elected representative of this election)
- `representative` (IPV4 address of winning node)

***

### <u>bootstrap</u>
**Description:** Bootstrap the network to some other network architecture.
**Syntax:**`bootstrap:architecture:architecture_construction_parameter`

**Arguments:**
- `network architecture` (The only valid network architecture for this command is `mesh`)
- `architecture_construction_parameter` (For `mesh` networks, this specifies the number of random external nodes each node should connect to. Higher numbers create more redundant(interconnected) mesh networks. Must be less than network size.)

***