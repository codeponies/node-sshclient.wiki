The `procResult` Object is returned by each call to either the SSH or SCP classes.

__Properties__

A `procResult` has the following properties:

|Name|Type|Description|
|----|----|-----------|
|`stdout`|string|The output stream from a successful call.|
|`stderr`|string|Any error generated from the call.|
|`exitCode`|number|An exit code mostly used in SCP results.|

---

### Using the `procResult`

