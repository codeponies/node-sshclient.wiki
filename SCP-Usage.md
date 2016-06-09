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

#### `scp.upload(local_file_path, remote_path)`

Upload files to the connected host.

__Parameters__

|Name|Type|Description|Required|
|----|----|-----------|-------|
|`local_file_path`|string|Path to the local file for uploading.|Yes|
|`remote_path`|string|The remote destination path for the file.|Yes|

__Returns__

A [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise).

__Examples__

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

Batch Upload Files (async):

```js
var up1 = scp.upload('local/path/file', 'remote/path');
var up2 = scp.upload('local/path/file2', 'remote/path');
var up3 = scp.upload('local/path/file2', 'remote/path2');

Promise.all([up1,up2,up3]).then((results) => {
  console.log(results); //array [procRes1,procRes2,procRes3]
}, (reason) => { //batch failed
  console.log(reason);
});
``` 

## Downloading Files

#### `scp.download(remote_file_path, local_path)`

Download files from the connected host.

__Parameters__

|Name|Type|Description|Required|
|----|----|-----------|-------|
|`remote_file_path`|string|Path to the remote file for downloading.|Yes|
|`local_path`|string|The local destination path for the file.|Yes|

__Returns__

A [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise).

__Examples__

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

Batch Download Files (async):

```js
var down1 = scp.upload('remote/path/file', 'local/path');
var down2 = scp.upload('remote/path/file2', 'local/path');
var down3 = scp.upload('remote/path/file2', 'local/path2');

Promise.all([down1,down2,down3]).then((results) => {
  console.log(results); //array [procRes1,procRes2,procRes3]
}, (reason) => { //batch failed
  console.log(reason);
});
``` 