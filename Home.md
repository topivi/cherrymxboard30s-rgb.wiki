Welcome to the cherrymxboard30s-rgb wiki!

# Things to notice

## apt permission error

When you install the tool using apt, you may see the following error message:
`Notice: Download is performed unsandboxed as root as file '/home/user/Downloads/cherrymxboard30s-rgb_0.1.3-1_amd64-ubuntu26.04.deb' couldn't be accessed by user '_apt'. - pkgAcquire::Run (13: Permission denied)
`
This is normal and caused by apt. You can move the installation deb file to /tmp and install from there. It will remove this notification.

## LSUSB_ERROR_ACCESS

If you see the following error when you try to run the hardware_test.sh command file
`2026-10-16T18:34:56 ERROR Error opening device - LIBUSB_ERROR_ACCESS - Abort.`

It means the udev rules need reloading. Issue the following commands:

`
$ sudo udevadm control --reload-rules && sudo udevadm trigger --subsystem-match=usb
`
and disconnect and reconnect the keyboard to your PC. It fixes the issue.
