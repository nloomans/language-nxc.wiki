## Linux
Try running this in the terminal

1. `sudo sh -c "echo 'SUBSYSTEM==\"usb\", ATTRS{idVendor}==\"0694\", GROUP=\"nxt\", MODE=\"0660\"' > /etc/udev/rules.d/70-nxt.rules"`
2. `sudo groupadd nxt`
3. `sudo usermod -a -G nxt USERNAME`

**note:** replace USERNAME with your username

## Windows
See if it works in [bricxcc](http://bricxcc.sourceforge.net/), and if is does, create an issue.

## Mac OSX
As I don't own a mac I couldn't test it, so it's no surprise it doesn't work.
If you have the time, please try to make it work yourself and create a pull request.