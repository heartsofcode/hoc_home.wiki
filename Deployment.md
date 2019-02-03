# EVERYTHING HERE IS CURRENTLY NOT TRUE

hoc_home is currently running on Uberspace.de

You can ask for ssh access if you're a member.

## Production config

On Uberspace, all secrets config variables production are stored in `~/.bash_profile`.

## Supervisor.d

There is a hoc_home service running through Supervisor.d.

It is configured in `~/etc/services.d/hoc_home.ini`.

If you make changes to the config you have to tell the Supervisor.
`$ supervisorctl reread`
 
See the status with `$ supervisorctl status`.

Start/ stop/ restart the service with `$ supervisor start|stop|restart hoc_home`.

### Debugging
- Curl to see what comes back
`$ curl -I localhost:$PORT`

- grep for ports
`$ netstat -tulpen | grep $PORT`