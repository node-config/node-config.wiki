## Command Line Usage

Convenience tool for exploration and debugging

```
    usage:
      node-config check [environments...]
      node-config dump [target] 
      
      commands can be:
      
      check:        used to verify config files
      dump:         output the NODE_ENV/NODE_CONFIG_ENV config to a json file
  
```

available since 4.0.1

### `check`

Check is useful for CI/CD workflows, to avoid issues in production or in integration tests.

This can be run with an enumeration of the environments your applications run in, and it will
sequentially load each of the configurations and report an error if any parsing problems occur.

`node-config check development production testing`

### `dump`

Useful for triage situations. If you have an image that is misbehaving, verifying that the 
canonical configuration is as expected is a useful triage tool. 

`NODE_CONFIG_ENV=production node-config dump /tmp/config.json`
