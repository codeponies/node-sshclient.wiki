## SCP Api

|Name|Args|Description|Returns|
|----|----|-----------|-------|
|`scp.upload`|`local_path_file`, `remote_path`|Uploads a file to the remote host.|\<Promise\>|
|`scp.download`|`remote_path_file`, `local_path`|Downloads a file from the remote host.|\<Promise\>|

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