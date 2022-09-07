# Mongodb

## Installation (versions 2.6 and 3.0 are similar)

Reference: http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/

```bash
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
```


Version 3.2:
```
echo "deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list
```
Version 3.0 (outdated):
```
echo 'deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse' | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
```
Version 2.6 (outdated):
```
echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
```
```
sudo apt-get update
sudo apt-get install mongodb-org
```

Create a systemd init script, needed for Ubuntu >= 15.04: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/#ubuntu-16-04-only-create-systemd-service-file

Enable the service:
```
sudo systemctl enable mongod.service
```

Change the default `bind_ip` in order to allow access *not* only from localhost:
```
sudo nano /etc/mongod.conf
```
Version 3.x:
```
# bind_ip: 127.0.0.1
bind_id: 0.0.0.0
```
Version 2.6 (outdated, commenting out is sufficient):
```
# bind_ip = 127.0.0.1
```

## Change Storage Location

... to `xxx/mongodb/`.

Reference: http://stackoverflow.com/questions/5961145/changing-mongodb-data-store-directory#24702994

```
sudo service mongod stop
sudo mv /var/lib/mongodb xxx/mongodb
sudo ln -s xxx/mongodb /var/lib/mongodb
```

Restart:
```
sudo service mongod start
```

## Clients
Use, e.g., `robomongo` and try to connect to the server on port 27017.

## Upgrade from 2.6 to 3

Cf. http://adammonsen.com/post/1319