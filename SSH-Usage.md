## Simple Commands

Set up an instance of SSH:

```js
var ssh = new SSH({
  hostname: 'x.x.x.x',
  user: 'root',
  port: 22
})

ssh.command('echo', 'Hello!')
  .then((procResult) => {
    console.log(procResult.stdout);
  });
```

## Chaining Commands

Some chain