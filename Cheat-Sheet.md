## Change the log level globally

* Create the file `etc/rspamd/local.d/logging.inc`.
* Add the line `level = "debug";`
* Restart the service

**The log file will grow very fast!**

🔗 [Rspamd Logging](https://rspamd.com/doc/configuration/logging.html)<br>

## Change the log level specific for a module

Instead of enabling the logging globally to a high level, the logging can be set do debug mode on a per module level.

* Create the file `etc/rspamd/local.d/logging.inc`.
* Add the line `debug_modules = ["multimap"];`
* Restart the service

🔗 [FAQ Logging](https://rspamd.com/doc/faq.html#can-i-customize-log-output-for-logger)