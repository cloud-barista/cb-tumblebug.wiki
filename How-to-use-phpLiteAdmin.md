### Run phpLiteAdmin as a container
```
docker run --name cb-tumblebug-phpliteadmin -p 2015:2015 -v $HOME/go/src/github.com/cloud-barista/cb-tumblebug/meta_db/dat/:/db/ acttaiwan/phpliteadmin
```

### Access to phpLiteAdmin

- URL: http://{{host}}:2015/phpliteadmin.php
- Password: `admin`

