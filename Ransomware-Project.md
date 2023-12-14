Scripts are [here!](https://github.com/mbraylyan/SEC-440-Tech-Journal/tree/main/Final%20Project)


## Attack

* To run the scripts located [here](https://github.com/mbraylyan/SEC-440-Tech-Journal/tree/main/Final%20Project):
    * Download the encrypt.py and decrypt.py scripts to the victim (or any way to actually reach the victim), and adjust the hard-coded target to point directly at the intended victim.
    * Run the encrypt.py script twice, firstly to create a key, and secondly to encrypt the victim's files.
    * To decrypt, run the decrypt.py script once, and the victim's files should be decrypted. 
    * To determine whether or not the scripts were successful, pay attention to the output in the terminal immediately after running. If the scripts were successful, each script will output the name of an affect file, and whether it was encrypted or decrypted. 
### For further explanation, there's a video available [here](https://drive.google.com/file/d/1OfgSwSn15_-v9DY4gzLaj_D874lmkIUF/view?usp=sharing).


## Remediation

The remediation method is super simple, and involves using rsync and crontab.

rsync is used back up the directory at risk to elsewhere on the system, but can very easily be backed up to an external server or source automatically. 
<br>
* Access crontab with `crontab -e`
* Write in a new line: `45 23 * * * rsync -a --delete /directory/to/backup/ /backup/directory/location/`
    * The line above, using cron (the task scheduler for Linux), will back up the `/directory/to/backup/` to the specific location (this can be to an external server as well) of `/backup/directory/location/`
    * The `45 23` specifies the time, with **23** referring to the hour, and **45** referring to the minute, making this scheduled task run at 11:45 PM.
    * The `* * *` tells the task to run on a daily schedule.
    * Meaning that the line tells cron to backup `directory/to/backup/` to `/backup/directory/location/` every day at 11:45 PM.
### For further explanation, there's a video available [here](https://drive.google.com/file/d/1O8GoTz3DE4y1WPd3Fttcv3Ry4cBmAV1k/view?usp=sharing).