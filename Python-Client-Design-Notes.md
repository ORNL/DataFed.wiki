The DataFed Python Client supports several operational modes, as follows:

* CLI Single-command - Execute a single command and exit
    -
* CLI Interactive Shell - Start a command shell with navigation aids, execute commands as provided
    -
* High-Level API - Load CommandLib as a module. Init connection and execute single commands per call to command()
    - Command function accepts string containing command in same format as CLI
    - Absolutely NO output to stdout or stderr
    - Results returned as python value (object, string, etc.)
    - Errors reported by exceptions
    - NackMessages from server are not thrown as exceptions
* Low-level API - Load MessageLib as a module. Create API class (inits connection), use Send/Recv methods to interact directly with DataFed server.
    - Must understand and use Protobuf IDL files
    - No output to stdout or stderr
    - Errors reported as exceptions
    - Can control if NackMessages are thrown as exceptions