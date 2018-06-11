## Virtual Box

Once you use Virtualbox to run PHP in Linux envireoment when you develop on Windows mashine, 
it's good idea to use shared forder to sync your files between Host and Guest. Some words about:

I use last stable Debian. Ubuntu also good choice.

After installing Virtual Box Guest Additions ([Debian manual](https://wiki.debian.org/VirtualBox)) you need to share a folder. Following instruction for Debian 9.

### On host

Make a shared folder in Virtualbox Manager interface:

Click on your mashine -> Settings -> Shared Folders -> add (+).

For example, shared forder name is "sites"

### On guest

Use your preferred editor (as root) to add a line in /etc/fstab:

`sites   /home/user/sites vboxsf uid=user,gid=user,rw,dmode=777,fmode=777,comment=systemd.automount 0 0`

Where:
**sites** - name of your shared folder
**user** - name you use to login to Guest

The string `comment=systemd.automount` means that mount will be done when vboxfs became available. Without it you'll got boot error.