### Remove orphaned docker volumes
**List:**
`$ docker volume ls -qf dangling=true`

**Cleanup:**
`$ docker volume rm $(docker volume ls -qf dangling=true)`

### Docker: Run a simple application
[https://docs.docker.com/engine/userguide/containers/usingdocker/](https://docs.docker.com/engine/userguide/containers/usingdocker/)