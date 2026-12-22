These are a collection of decoders and rules I made for Wazuh. I created these since there is no native
watchguard syslog decoder built into Wazuh, and with the 5.0 update this has never been easier.

Feel free to use these for your WatchGuard firewall. All that is needed to make sure it works with these
decoders is that "Time Stamp" and "Serial Number" are enabled in the syslog settings. 


General Rundown:

In wazuh, logs are run through an integration. In that integration, there are rules and decoders. Decoders
break down the logs into a readable values and the rules read those values and see if anything triggers.
Each decooder puts it's relevent dataset which can be referenced later on for dynamic rule reading. A 
root (or parent) decoder is needed as a base for each of the decoders. The decoders work via regexes and
first find a 