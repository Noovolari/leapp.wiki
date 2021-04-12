# Rotating Credentials
Leapp is created with security in mind: that is, **NO** credentials are saved in our system whatsoever. 
Nor in code neither in our configuration file. Every time a credential is generated is **temporary**, and **no long-term ones are ever saved** in plain accessible files or locations.

## Named Profiles
Leapp supports named profiles from release [0.4.7](https://github.com/Noovolari/leapp/releases/tag/v0.4.7), which means having active more than one set of credentials at a time for a given Service Provider **if** the named profile **is different**, otherwise the new [session](https://github.com/Noovolari/leapp/wiki/Session) with the same **named profile** will overwrite the previous one.