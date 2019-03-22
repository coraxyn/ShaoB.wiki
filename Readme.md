This file explains ShaoB, small IRC bot.

ShaoB is pronounced Sh - ow - Bee.  Shao means ‘small’ in Mandarin Chinese.

In order to use ShaoB you will need:

1 - Executable is called ShaoB, currently compiled for Mac OS
2 - shao.8ball is list of snippy responses 
3 - shao.config is basic configuration data
4 - shao.ops soon to be deprecated
5 - shao.prof soon to be deprecated
6 - shao.weather is user (nick) location information

Currently these files must be placed in same directory as ShaoB executable.

You will also need keys from:

1 - https://developer.oxforddictionaries.com  API ID and key<br>
2 - https://www.apixu.com API key

Both these sites offer free limited ID and/or keys

FILES:

- shao.8ball contains list of CRLF delimited pithy lines to respond to .8Ball command.  Knock yourself out<br>
- shao.config knows of the following parameters:<br>

Network: irc.freenode.net<br>
Port: 6667<br>
Channel: fpc<br>
Username: ShaoB_<br>
Password:<br>
OEDAppID:<br>
OEDKey:<br>
APIXU:<br>

In order to run ShaoB requires Network:, Channel:, OEDAppID:, OEDKey:, and APIXU: parameters<br>
Network: tells ShaoB which IRC network to join<br?
Port: is TPC port number to use.  If absent 6667 is used<br>
Channel: tells ShaoB which IRC channel to join. If not prefixed with # then one is added. Channel is required<br>
Username: tells ShaoB her user name or nick. If absent then ShaoB is used<br>
Password: tells ShaoB login password for network. If absent then it is assumed none is required<br>
OEDAppID and OEDKey are obtained from Oxford Dictionaries web site and allow access to dictionary.  Used for
APIXU is obtained from APIXU site mentioned above

- shao.ops is CRLF delimited file with names of ops in channel Channel:<br>
- shao.prof contain profile information from .profile commands<br>
- shao.weather contain location data for .weather command<p>

BUILDING ShaoB:

Ararat Synapse code library is required to build ShaoB.  This can be found at http://www.ararat.cz/synapse/doku.php/download

STARTING ShaoB:

ShaoB optionally accepts one parameter on start up: Channel.  This will override Channel: parameter in shao.config

ShaoB is console or terminal application.  It is recommended that terminal be 132 columns wide and 50 rows long, though other sizes will also work.

RUNNING ShaoB:

ShaoB clears console and write one line at top of screen with name and version number.  Bottom line is blank.  Both these lines are in inverted video.  If shao.config is correct then ShaoB connects to IRC network mentioned in Network: parameter, attempts to log in using Username: and join channel specified by Channel:
Once fully connected one can type message that will be sent to channel.  If one presses TAB key then QUIT [Y/N] message is displayed.

FPC:

Free Pascal Compiler can be found at https://www.freepascal.org

Have fun