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