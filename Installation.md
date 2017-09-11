DICE-TraCT has a Client-Server architecture: the client is distributed as Eclipse plugin, while the server consists in a python Flask web application.

### <a name="inst-client">DICE-TraCT Client (Eclipse Plugin)</a>
#### <a name="inst-client-ide">DICE IDE installation</a>
The client component is already installed in the DICE IDE, therefore no installation step is required.
#### <a name="inst-client-standalone">Standalone Installation (Eclipse Neon)</a>
On an [Eclipse Neon](https://projects.eclipse.org/releases/neon) instance with [Papyrus](http://www.eclipse.org/papyrus/download.html) installed, from the menu bar, select `Help -> Install New Software...` and use <http://dice-project.github.io/DICE-Trace-Checking/updates> to install the DICE-Trace-Checking plugin.
### <a name="inst-server">Server (multi-container Docker application)</a>
Clone the [DICE-Trace-Checking](https://github.com/dice-project/DICE-Trace-Checking) repository. Create and activate a virtual environment with virtualenv and install the required package via pip. Then, from the [dicetract](https://github.com/dice-project/DICE-Trace-Checking/tree/master/dicetract) directory, simply run `python dicetractservice.py`.

