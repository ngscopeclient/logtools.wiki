Logtools has a standardized set of command-line arguments that applications can use for configuration.

There are five possible verbosity levels: error, warning, notice, verbose, and debug. The default level is "notice".

# Arguments

## -q, --quiet

Decreases logging level. Can be specified once to reduce log level to "warnings", or twice to reduce log level to "errors only". Errors cannot be hidden.

## --verbose

Increases logging level to "verbose".

## --debug

Increases logging level to "debug".

## -l, --logfile _filename_

Records a copy of all log messages to _filename_.

## -L, --logfile-lines _filename_

Same as --logfile, but output is line buffered.

## --trace _class_

Enables extremely verbose debug trace output for _class_. Requires ``--debug``.

Example: ``--debug --trace ARMDebugMemAccessPort``.

## --stdout-only

Makes all console logging go to stdout, regardless of severity. (By default, error/warning messages go to stderr while notice/verbose/debug/trace messages go to stdout).
