The command line tool provides a good way to check that everything is working, i.e. that you have the right OOo version installed etc. To convert a document, just use the provided batch file, located in the bin directory of the cli module distribution.

### Syntax

The basic syntax of jodconverter-cli is

```
jodconverter-cli test.odt test.pdf
```

### Parameters

#### -a, --application-context <file>

Application context file (optional).

#### -c, --connection-url <url>

Remote LibreOffice Online server URL for conversion (optional).

#### -d, --output-directory <dir>

Output directory (optional; defaults to input directory).

#### -f, --output-format <arg>

Output format (e.g. pdf).

#### -g, --disable-opengl

Disable OpenGL (optional).

#### -h, --help

Displays help at the command prompt.

#### -i, --office-home <dir>

OOo home directory (optional; defaults to auto-detect).

#### -k, --kill-process

Kill existing office process (optional).

#### -m, --process-manager <classname>

Class name of the process manager to use (optional; defaults to auto-detect).

#### -o, --overwrite

Overwrite existing output file (optional; defaults to false).

#### -p, --port <arg>

Office socket port (optional; defaults to 2002).

#### -r, --registry <file>

Document formats registry configuration file (optional).

#### -t, --timeout <arg>

Maximum conversion time in seconds (optional; defaults to 120).

#### -u, --user-profile <dir>

Use settings from the given OOo user installation directory (optional).

#### -v, --version

Displays version information and exit.