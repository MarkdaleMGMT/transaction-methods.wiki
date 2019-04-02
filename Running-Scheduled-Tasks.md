### Set Timezone of Server

All scheduled tasks will be written as shell scripts located in the **/scripts/cronjobs** folder. Task scheduling is done using the cronjob utility available on Linux environments.

1. Make sure your time zone is set correctly as all cronjobs will be scheduled based on the time.

```text
$ timedatectl
 Local time: Fri 2019-01-18 23:01:17 EST
                  Universal time: Sat 2019-01-19 04:01:17 UTC
                        RTC time: Sat 2019-01-19 04:01:18
                       Time zone: America/Toronto (EST, -0500)
       System clock synchronized: yes
systemd-timesyncd.service active: yes
                 RTC in local TZ: no

```

2. If the time zone is not set correctly then set it as follows:

Get the list of timezones to check the naming convention

```text
$ timedatectl list-timezones
Africa/Abidjan
Africa/Accra
Africa/Addis_Ababa
Africa/Algiers
Africa/Asmara
Africa/Bamako
Africa/Bangui
Africa/Banjul
Africa/Bissau
Africa/Blantyre
Africa/Brazzaville
Africa/Bujumbura
Africa/Cairo
Africa/Casablanca
Africa/Ceuta
Africa/Conakry
Africa/Dakar
Africa/Dar_es_Salaam
Africa/Djibouti
Africa/Douala
Africa/El_Aaiun
Africa/Freetown
Africa/Gaborone
lines 1-23
...
```

Set the timezone as appropriate, in our case we will follow America/Toronto and verify using the timedatactl command in step 1

```text
$ timedatectl set-timezone America/Toronto
```

### Schedule Tasks

Go to the **scripts/cronjobs** folder and make all scripts executable

```text
$ cd /path/to/project
$ cd scripts/cronjobs
```

Update the configuration parameters in **schedule\_cronjobs.sh** file 

```text
nano schedule_cronjobs.sh
```

Make the the following changes

```text
//schedule_cronjobs.sh
#config paramters ----> update this
mysql_username="user"
mysql_password="pass"
db_name="live"

#end config
```

Make the **schedule\_cronjobs.sh** executable and then run it. This sets up all the cronjobs for you automatically.

```text
$ chmod +x schedule_cronjobs.sh
$ ./schedule_cronjobs.sh
```

Check the configured cronjobs

```text
$ crontab -l #to view list of crontabs
```

All cronjobs follow the below format:

```text
# +---------------- minute (0 - 59)
# |  +------------- hour (0 - 23)
# |  |  +---------- day of month (1 - 31)
# |  |  |  +------- month (1 - 12)
# |  |  |  |  +---- day of week (0 - 6) (Sunday=0)
# |  |  |  |  |
  *  *  *  *  *  command to be executed
```

If you want to edit the cronjobs, then type the below command to edit the crontabs file and Press Ctrl+X, save and then hit Enter

```text
$ crontab -e #to edit crontabs
```





