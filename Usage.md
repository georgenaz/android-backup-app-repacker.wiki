## Usage
### Syntax
```bash
./abrepack.sh <command> <package/application name>

	Commands:
		search <string> - search string in package list on device
		get <app>       - backup app into ab-file
		unpack          - unpack ab-file (unpack to tar and untar)
		repack          - pack untared data into ab-file
		extractapp <app> - backup app, unpack to tar-file and untar it
		clear           - remove all tmp files and dir apps

```

`./abrepack.sh extractapp com.android.game.name` - will get application from android device and unpack it into current directory in ./apps . Then you can do some changes in it.

`./abrepack.sh repack` - will repack ./apps (which was gotten with `extractapp` or `get && unpack`) into backup.mod.ab . Then you can execute `adb restore backup.mod.ab` to restore backup to android device.

`./abrepack.sh clear` - will delete got from device and additional generated files (without backup.mod.ab)


### Example
```
$ ./abrepack.sh search vector
com.nekki.vector		- package:/data/app/com.nekki.vector-1/base.apk=com.nekki.vector

$ ./abrepack.sh extractapp com.nekki.vector
Now unlock your device and confirm the backup operation...
Backup com.nekki.vector is done. Backup was saved in backup.ab
Backup unpacked into backup.tar
Files list was extracted
AB-headers were extracted

$ ./abrepack.sh repack
Backup was created. Now use can execute:
    adb restore backup.mod.ab

$ adb restore backup.mod.ab
Now unlock your device and confirm the restore operation.

```