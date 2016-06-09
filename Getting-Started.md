## Install

```sh
npm install node-sshclient-promises --save
```

## Setup

```js
var SSHClient = require('node-sshclient-promises');
const SSH = SSHClient.SSH;
const SCP = SSHClient.SCP;
```

## SSH Api

|Name|Description|
|----:|----------|
|commands|Runs a shell command on the remote host.|

## SCP Api