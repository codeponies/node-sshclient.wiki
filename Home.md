# node-sshclient-promises

 * __sshclient-promises__ is a lightweight SSH/SCP library for [node](https://nodejs.org) using [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise).
 * __sshclient-promises__ doesn't support interactivity, so you need to allow login without a password. Google "_ssh login without a password_" for more info.
 * __sshclient-promises__ is best used in a local environment to talk with your network devices.

## Credits

Extended from the original callback based `node-sshclient` module found [here](https://github.com/sperka/node-sshclient).

## TOC

__[Getting Started](Getting Started)__

  1. [Installation](Getting-Started#install)
  1. [Setup](Getting-Started#setup)

__[SSH Usage](SSH-Usage)__

  1. [SSH Api](SSH-Usage#ssh-api)
  1. [Simple Commands](SSH-Usage#simple-commands)
  1. [Chaining Commands](SSH-Usage#chaining-commands)

__[SCP Usage](SCP-Usage)__

  1. [SCP Api](SCP-Usage#scp-api)
  1. [Uploading Files](SCP-Usage#uploading-files)
  1. [Downloading Files](SCP-Usage#downloading-files)

__[procResult Object](procResult-Object)__