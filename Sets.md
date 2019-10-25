An example set file is included in `/smount/sets` the format is

```
# name           sharedriveID
td_anime         teamdriveID1
td_audiobooks    teamdriveID2
td_ebooks        teamdriveID3
td_movies        teamdriveID4
td_tv            teamdriveID5
#eof
```

The name corresponds exactly to the name of a remote listed in in your rclone config file. The sharedrive ID can be found by viewing the sharedrive in the [google drive GUI](https://drive.google.com) and copy the last part of the URL when you are in the root of the drive. If you do not need to generate an rclone config file you can put any characters in here you like as a placeholder.

Use at least two spaces to separate columns. Include an octothorpe as shown as a final line to ensure the last drive on the list is included.