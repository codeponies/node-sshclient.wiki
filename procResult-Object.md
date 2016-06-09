The `procResult` Object is returned by each call to either the SSH or SCP classes.

__Properties__

A `procResult` has the following properties:

|Name|Type|Description|
|----|----|-----------|
|`stdout`|string|The output stream from a successful call.|
|`stderr`|string|Any error generated from the call.|
|`exitCode`|number|An exit code mostly used in SCP results.|

---

### Notes on `procResult`

 * The result will always contain the `stdout`, `stderr`, and `exitCode` properties, but they may not be used depending on the result. You can check for an empty string to determine what results you have.
 * Generally an `exitCode` of "0" means things went well. But, you should always check the `stdout` and `stderr` in the case the call is successful, but there was a process related error.

__Consider the following:__

```js
ssh.command('echo', 'Hello!')
  .then((procResult) => {
    if (procResult.exitCode === 0) { //it might be a trap!
      if (procResult.stderr.length > 0) { //double check
        console.log(procResult.stderr);
        console.log(procResult.exitCode); //its 0, but we have an error
      } else { //there might be something in stdout
        if (procResult.stdout.length > 0) {
          console.log(procResult.stdout); //success!
        } else {
          console.log('this is awkward'); //this probably wont happen
        }
      }
    } else { //error for certain
      console.log(procResult.exitCode);
      console.log(procResult.stderr); //may be empty
    }
  });
```