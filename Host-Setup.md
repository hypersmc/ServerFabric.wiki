# Host Setup

## Running the host

```bash
java -jar ServerFabricHost.jar
```

You can also specify a custom config path:

```bash
java -jar ServerFabricHost.jar --config path/to/config.properties
```

## Example config

```properties
bindHost=127.0.0.1
bindPort=8085
hostId=local

token=CHANGE_ME_TOKEN

rootPath=dyn/

portMin=25570
portMax=25650

javaCmd=java
jvmArgs=-Xms512M,-Xmx1024M
```

## Folder structure

ServerFabric-Host stores data under:

```text
rootPath/templates/
rootPath/instances/
rootPath/build-cache/
rootPath/tools-cache/
```

## Notes

- `token` must match the proxy configuration
- `javaCmd` is used for runtime server launch
- build-time Java is managed separately through the internal JDK cache
