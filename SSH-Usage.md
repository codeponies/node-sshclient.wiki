## SSH Api

#### `ssd.command(cmd, args)`

__Params__

|Name|Description|Required|
|----|-----------|--------|
|`cmd`|The shell command to execute|Yes|
|`args`|The additional command arguments|No|

__Returns__

A [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise).

## Simple Commands

Set up an instance of SSH:

```js
var ssh = new SSH({
  hostname: 'x.x.x.x',
  user: 'root',
  port: 22 //optional, default
})
```

Call a command line process:

```js
ssh.command('echo', 'Hello!')
  .then((procResult) => {
    console.log(procResult.stdout);
  });
```

## Chaining Commands

Some chain