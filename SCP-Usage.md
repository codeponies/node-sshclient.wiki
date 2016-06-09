## SCP Api

#### `new` Constructor

Creates a new __scp__ instance for file transfers.

```js
scp = new SCP(config);
```

__Parameters__

The __scp__ constructor takes a `config` object with the following properties:

|Name|Type|Description|Required|
|----|----|-----------|-------|
|`hostname`|string|The host to connect the client to.|Yes|
|`user`|string|The remote user to connect with.|Yes|

__Returns__

A new __scp__ instance ready for file transfers.

__Example__

```js
var scp = new SCP({
  hostname: '192.168.0.100',
  user: 'root'
});
```

## Uploading Files

Set up an instance of SCP:

```js
var scp = new SCP({
  hostname: 'x.x.x.x',
  user: 'root'
});
```

Upload a single file:

```js
scp.upload('local/path/file', 'remote/path')
  .then((procResult) => {
    console.log(procResult.exitCode);
  });
```

Upload multiple files by chaining Promises:

```js
scp.upload('/local/path/file', '/remote/path')
  .then((procResult) => {
    console.log(procResult.exitCode);
    return scp.upload('local/path/file2', '/remote/path');
  }).then((procResult) => {
    console.log(procResult.exitCode);
    ...
  });
```

## Downloading Files

Set up an instance of SCP:

```js
var scp = new SCP({
  hostname: 'x.x.x.x',
  user: 'root'
});
```

Download a single file:

```js
scp.download('remote/path/file', 'local/path')
  .then((procResult) => {
    console.log(procResult.exitCode);
  });
```

Download multiple files by chaining Promises:

```js
scp.download('/remote/path/file', '/local/path')
  .then((procResult) => {
    console.log(procResult.exitCode);
    return scp.download('remote/path/file2', '/local/path');
  }).then((procResult) => {
    console.log(procResult.exitCode);
    ...
  });
```