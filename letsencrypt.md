```
#!/bin/bash

sudo service apache2 stop
sudo service haproxy stop

sudo letsencrypt certonly -d d1 d2 d3

sudo service apache2 start
sudo service haproxy start

sudo cp -Lrp  /etc/letsencrypt/live/d1/privkey.pem dest
sudo cp -Lrp  /etc/letsencrypt/live/d1/fullchain.pem dest

sudo chown melvin:melvin  dest/*
```