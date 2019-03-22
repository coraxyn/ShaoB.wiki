Here are instructions to compile ShaoB.  If you wish, consider contributing your build to this project.

First, download all files in Source into single directory.  Then download latest stable build of Free Pascal Compiler from https://www.freepascal.org/download.html  

Next download Ararat Synapse source code from http://www.ararat.cz/synapse/doku.php/download
Synapse will download tree of files. Only 'source' directory is needed. Recommend 'source' be put into 'lib' sub-directory under ShaoB.  

Next get API keys from https://developer.oxforddictionaries.com This will provide OEDAppID and OEDKey, and  https://www.apixu.com for APIXU for APIXU.  These three parameters are required in shao.config file.  ShaoB will not start without these parameters.

Next compile program.

Typical compiler command:<br>/usr/local/bin/ppcx64 ShaoB.pas -gh -O2 -XX  -FU./intermediate-files/386 -Fu./intermediate-files/386 -k"  " -Fi"lib" -Fu"lib"

-gh is to include heaptrace unit.  This is optional<br>
-O2 (upper case letter Oh) optimizes code<br>
-XX attempt to smart link units. Optional<br>
-FU./intermediate-files/386 tell compiler to put intermediate file in sub-durectories<br>
-Fi"lib" -Fu"lib" instructs compiler to look for non FPC file in 'lib' sub-derectory.  This is where Ararat Synapse source files should live<br>

Hope this works for you