# Swagger Definitions for P1C Studio

The project is here primarily due to our swaggerhub being a little difficult to work with.

The intention is that we will develop our swagger files here then copy them into swaggerhub.


## Caveats

If you are using 42crunch vscod plugin, the imports of external refs will fail. There are some settings around trusted hosts and adding API tokens, and even with all that done it will still fail.

I even tried using local file with the same name, however that fails too...

### Versioning

Its not expected that a version number will be assigned to a yaml file, but that the version number is within the openapi, and when loading it to swaggerhub we assign the version number there.