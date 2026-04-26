# Simple mosquito mqtt server

```shell
apk add docker docker-cli-compose openrc
rc-update add docker boot
service docker start
```
```shell
chmod 0700 ./data/mosquitto.db
chmod 0700 ./config/pwfile
chown 1883:1883 -R ./config
docker compose up
```

# Creating password file
```shell
docker run -it --rm -v $(pwd)/config:/mosquitto/config eclipse-mosquitto mosquitto_passwd -b /mosquitto/config/pwfile <username> <password>
```
