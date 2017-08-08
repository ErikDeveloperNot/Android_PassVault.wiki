# Work Arounds
---
[Passvault Hangs Generating Password](#passvault-hangs-generating-password)  
  
### Passvault Hangs Generating Password
If running Passvault desktop client on a UNIX/Linux machine (most likely on a VM) the application hangs while generating a password this could have to do with a misbehaving random number generator on the machine. To test check the following from a terminal window.  
* run `cat /dev/random`, which should continue to produce random data on the terminal window. To stop do a `ctrl-c`
* run `cat /dev/urandom`, which should also produce continuous data on the terminal window.  
If /dev/random does not produce a continuous stream use the work around found [here](https://docs.oracle.com/cd/E13209_01/wlcp/wlss30/configwlss/jvmrand.html). Another quick, not correct workaround would be to run the following commands as root,  
`rm /dev/random  
ln -s /dev/random /dev/urandom` 
