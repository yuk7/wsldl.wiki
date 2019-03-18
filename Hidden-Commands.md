These are commands for distribution developers, so there is no need for documentation.
## Common
### version
```cmd
>{InstanceName}.exe version
wsldl, version 19031200
```

## Installed
### Silent Install
`{InstanceName}.exe silent` or `{InstanceName}.exe install --root`

The latter was added for compatibility with MS launcher.
### tgz
```cmd
>{InstanceName}.exe tgz {filename}
```
Install from the specified `.tar.gz`.
### Silent Cleanup
```cmd
>{InstanceName}.exe clean -y
```