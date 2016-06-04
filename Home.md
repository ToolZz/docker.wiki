### Remove orphaned docker volumes
**List:**
`$ docker volume ls -qf dangling=true`

**Cleanup:**
`$ docker volume rm $(docker volume ls -qf dangling=true)`
