# Environment Variables
MiniWeb doesn't need a lot of environment variables and as of now it only needs one. You will need to sett the env ```MINIWEB_SOURCE``` which is set to where the website files are stored. When using the dockerfile, ```MINIWEB_SOURCE``` will be sett by default to ./app, but this can be overwriten my using a ```-e``` flag to the docker command.

### Variables needed
```
MINIWEB_SOURCE # Where the website files lives
```

