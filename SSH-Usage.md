## SSH Api

#### `new` Constructor

Creates a new ssh client instance to connect with.

```js
ssh = new SSH(config)
```

__Parameters__

The __ssh__ constructor takes a `config` object with the following properties:

|Name|Type|Description|Required|
|----|----|-----------|--------|
|`hostname`|string|The host to connect to the client.|Yes|
|`user`|string|The user for the remote connection.|Yes|
|`port`|number|The connection port. Default: 22|No|

__Returns__

A new `ssh` client instance.

__Example__

```js
var ssh = new SSH({
  hostname: '192.168.0.100',
  user: 'root',
  port: 22
});
```

---

#### `ssh.command(cmd, args)`

Executes a shell command on the remote host using a client instance.

__Parameters__

|Name|Type|Description|Required|
|----|----|-----------|--------|
|`cmd`|string|The shell command to execute.|Yes|
|`args`|string|The additional command arguments.|No|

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

Issue multiple commands by chaining Promises.

```js
ssh.command('echo', 'Hello!')
  .then((procResult) => {
    console.log(procResult.stdout);
    return ssh.command('ls', '-l');
  }).then((procResult) => {
    console.log(procResult.stdout);
    ...
  });
```

## Batch Commands (async)

Start a batch of commands asynchronously and collect the results using [Promise.all](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all).

```js
var cmd1 = ssh.command('echo', 'Hello!');
var cmd2 = ssh.command('ls', '-l');
var cmd3 = ssh.command('cat', '/usr/www/index.html');

Promise.all([cmd1,cmd2,cmd3]).then((results) => {
  console.log(results); //array [procRes1,procRes2,procRes3]
}, (reason) => { //batch error
  console.log(reason);
});
```