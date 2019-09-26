The following table lists all CLI commands and sub-commands and indicates the how they are supported for the various modes that the CLI can be run in. The meanings of the table columns are:

* Text = Interactive use with text-formatted output
* JSON = Interactive use with JSON-formatted output
* Script = Non-interactive use with default JSON formatted output
* API = Python client module using high-level command() function

"Interactive use" means running the CLI with the "-i" option which starts a DataFed client shell. In this mode, the CLI retains certain state information to improve the user experience. "Script" mode is simple the CLI run without the "-i" option, where only a single command can be executed at a time and no state information is available. By default, interactive mode uses human-readable text output; whereas script/non-interactive mode uses JSON output. Most commands support options to select a specific output format.

The "Text" and "JSON" columns indicate whether a given command always complies with the default or specified output mode. Some commands only support text output regardless of output mode (for example, all help functions). Generally JSON is support for commands that retrieve records from the DataFed server as opposed to client-local state information.

If a command is not supported at all, either an error message will be displayed (in the appropriate output format), or, for API mode, and exception will be raised. The API mode suppresses all console output, and the "-" status indicates commands that, when run in API mode, will produce no output.

|Command|Text|JSON|Script|API|
|-------|----|----|------|---|
|Coll Help|:heavy_check_mark:|Text|Text|-|
|Coll Create|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Coll View|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Coll Update|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Coll Add|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Coll Remove|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Coll Delete|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Data Help|:heavy_check_mark:|Text|Text|-|
|Data Create|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Data View|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Data Update|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Data Get|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Data Put|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Data Delete|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Data Batch Create|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Data Batch Update|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Project Help|:heavy_check_mark:|Text|Text|-|
|Project List|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Project View|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Project Select|:heavy_check_mark:|Text|Error|:heavy_check_mark:|
|Project Who|:heavy_check_mark:|Text|Error|:heavy_check_mark:|
|User Help|:heavy_check_mark:|Text|Text|-|
|User All|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|User Collab|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|User View|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|User Who|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Xfr Help|:heavy_check_mark:|Text|Text|-|
|Xfr List|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Xfr Stat|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Shared Help|:heavy_check_mark:|Text|Text|-|
|Shared User|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Shared Project|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Shared Ls|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Ep Help|:heavy_check_mark:|Text|Text|-|
|Ep List|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Ep Set|:heavy_check_mark:|:heavy_check_mark:|Error|:heavy_check_mark:|
|Ep Get|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Ep Default Set|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Ep Default Get|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Query Help|:heavy_check_mark:|Text|Text|-|
|Query List|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Query Exec|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Ls Help|:heavy_check_mark:|Text|Text|-|
|Ls|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Wc Help|:heavy_check_mark:|Text|Text|-|
|Wc Set|:heavy_check_mark:|:heavy_check_mark:|Error|:heavy_check_mark:|
|Wc Get|:heavy_check_mark:|:heavy_check_mark:|Error|:heavy_check_mark:|
|Wp Help|:heavy_check_mark:|Text|Text|-|
|Wp Get|:heavy_check_mark:|:heavy_check_mark:|Error|:heavy_check_mark:|
|Output Help|:heavy_check_mark:|Text|Text|-|
|Output Set|:heavy_check_mark:|Text|Error|Exception|
|Verbosity Help|:heavy_check_mark:|Text|Text|-|
|Verbosity Set|:heavy_check_mark:|Text|Error|Exception|
|More|:heavy_check_mark:|:heavy_check_mark:|Error|Exception|
|Setup|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Exit Help|:heavy_check_mark:|Text|Text|-|
|Exit|:heavy_check_mark:|:heavy_check_mark:|Error|Exception|
|Help|:heavy_check_mark:|Text|Text|-|
