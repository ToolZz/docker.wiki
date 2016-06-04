### Remove orphaned docker volumes
**List:**
`$ docker volume ls -qf dangling=true`

**Cleanup:**
`$ docker volume rm $(docker volume ls -qf dangling=true)`

### How do I delete unpushed git commits?
Delete the most recent commit, keeping the work you've done:
`git reset --soft HEAD~1`

Delete the most recent commit, destroying the work you've done:
`git reset --hard HEAD~1`

### Creating a web application with CouchDB and AngularJS
[http://ashishware.com/CouchApp.shtml](http://ashishware.com/CouchApp.shtml)

### Queue – A thread-safe FIFO implementation
[https://pymotw.com/2/Queue/](https://pymotw.com/2/Queue/)

### Docker: Run a simple application
[https://docs.docker.com/engine/userguide/containers/usingdocker/](https://docs.docker.com/engine/userguide/containers/usingdocker/)