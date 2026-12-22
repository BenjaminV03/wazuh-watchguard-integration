These are a collection of decoders and rules I made for Wazuh. I created these since there is no native watchguard syslog decoder built into Wazuh, and with the 5.0 update this has never been easier.

Feel free to use these for your WatchGuard firewall. All that is needed to make sure it works with these decoders is that "Time Stamp" and "Serial Number" are enabled in the syslog settings. 


General Rundown:

In wazuh, logs are run through an integration. In that integration, there are rules and decoders. Decoders break down the logs into a readable values and the rules read those values and see if anything triggers. Each decoder puts it's relevant dataset which can be referenced later on for dynamic rule reading. A root (or parent) decoder is needed as a base for each of the decoders. The decoders work via regex's and first find a common start (configd, admd, msg_id="3000-*) and from there break the log down further. The rules work by reading those values and searching for any key words (like event codes). The decoders are fairly linear and are made from much trial and error on my part reading logs and getting what I want out of them. The rules are more fluid and can be set up just about any way to get whatever you might want. Feel free to tinker with these and create any decoders for logs I might not have seen and create rules for various different things. If you wanted, you could create a rule for each event code that the firewall might possibly send.

How to set this up:

In the Wazuh 5.0 dashboard, go to Ruleset management -> Overview, This is where all this lands. I don't believe there is a way to upload these yaml files directly so for each of these, you will need to create a new decoder or rule, then paste the contents into it, then save. You will also need to put these in an integration, which you can make while making the decoders. After you added all these, you will need to go back to overview and promote these to test. When these are promoted, I recommend doing some log tests to make sure your logs read properly. After you confirm your logs are decoding properly, you can promote these once again to custom, which will start decoding these in the discovery. You will need to also make a detector and add the integration you made to it.

Side Notes:
In the future, if you are reading this and make any custom rules for your setup, please fork this and commit your own rules to the list or even some decoders that I most likely did not cover. I would like for this to become the go-to for watchguard syslog decoding in the future and any additions you wish to make are greatly welcomed.

References:
https://www.watchguard.com/help/docs/fireware/12/en-US/log_catalog/Log-Catalog_v12_6.pdf

:)
