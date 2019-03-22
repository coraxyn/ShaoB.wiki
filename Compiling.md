Here are instructions to compile ShaoB.  If you wish, consider contributing your build to this project.

First, download all files in Source into single directory.  Then download latest stable build of Free Pascal Compiler from https://www.freepascal.org/download.html  Would recommend that intermediate file be tucked into separate directory.

Next download Ararat Synapse code from http://www.ararat.cz/synapse/doku.php/download
Recommend this be put into 'lib' sub-directory.

Typical compiler command: /usr/local/bin/ppcx64 ShaoB.pas -gh -O2 -XX  -FU./intermediate-files/386 -Fu./intermediate-files/386 -k"  " -Fi"lib" -Fu"lib"

-gh is to include heaptrace unit.  This is optional.
-O2 (upper case letter Oh) optimizes code


Next get API keys from https://developer.oxforddictionaries.com This will provide OEDAppID and OEDKey, and  https://www.apixu.com for APIXU.  These three parameters are required in shao.config file.  ShaoB will not start without these parameters.