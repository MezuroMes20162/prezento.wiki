On the database machine we set at `/etc/cron.daily` the following script:

```shell
#!/bin/bash

now=$(date +"%Y.%m.%d-%H.%M.%S")
dest_dir=/root/pg-backup/$now
dbs="kalibro_configurations_production kalibro_processor_production mezuro"
ret=0

mkdir -p "$dest_dir"

for db in $dbs; do
    echo "Creating backup of $db in $dest_dir"
    if ! sudo -u postgres pg_dump "$db" > "$dest_dir/$db.sql"; then
        echo "ERROR: FAILED TO BACKUP $db!!!!"
        ret=1
    fi
done

if (cd "$dest_dir" && tar czf "backup.tar.gz" *.sql); then
    rm $dest_dir/*.sql
    if ! drive upload --title "mezuro-db-backup-$now.tar.gz" -f "$dest_dir/backup.tar.gz"; then
        echo "ERROR: FAILED TO UPLOAD BACKUP!!!!"
        ret=1
    fi
else
    echo "ERROR: FAILED TO COMPRESS BACKUP!!!!"
    ret=1
fi

exit $ret
```

Notice it uses `drive upload` command. Which needs to get configured by creating a folder `.gdrive` at the root user home and placing inside it the following files:

* `config.json` holding the client_id and secret_id for the google account

```
{
    "ClientId": "367116221053-7n0vf5akeru7on6o2fjinrecpdoe99eg.apps.googleusercontent.com",
    "ClientSecret": "1qsNodXNaWq1mQuBjUjmvhoO"
}
```

* `token.json`