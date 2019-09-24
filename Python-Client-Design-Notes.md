The DataFed Python Client supports several operational modes, as follows:

* CLI Non-interactive - For non-Python scripting use. Execute a single, specified command and exit
    - Commands are text based with various options
    - Response is a JSON object with reply or error information
    - NO other I/O from/to stdout or stderr
    - NackMessages are returned as a normal reply
* CLI Interactive - Start a command shell with navigation aids, execute commands as prompted
    - Commands are in same format as non-interactive mode
    - Response is human-friendly text (can be overridden to JSON)
    - Errors and NackMessages are printed in human-friendly format
    - Confirmation prompts and authentication input is enabled (unless overridden)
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