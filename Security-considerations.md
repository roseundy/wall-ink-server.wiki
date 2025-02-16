## Image security

The [wall ink devices](https://github.com/roseundy/wall-ink) display whatever image they receive from the [wall-ink-server](https://github.com/roseundy/wall-ink-server).  A few precautions have be made to make sure that unauthorized images do not appear on a wall-ink device displayed in a public place.  

####  Man in the middle attacks

An image key is used to create a message authentication code, or MAC, that is included in the [wink file header](https://github.com/roseundy/wall-ink-server/wiki/Wall-ink-image-formats-and-image-handling#wink-file-header).  The imageKey setting in [settings.cfg](https://github.com/roseundy/wall-ink-server/wiki/Settings.cfg) contains the key used to generate the MAC. That same image key is [stored on a wall-ink device](https://github.com/roseundy/wall-ink/wiki/Wall-ink-Memory#rtc-memory) and is used to verify the validity of an image before it is displayed on it's e-ink screen.  This mechanism will only allow images to be displayed on a wall-ink device where the image key on the server is identical to the image key on the device.

The authentication code in the wink header also uses the network layer 2 MAC address of a wall-ink device to ensure that a wink file created by a server can only be displayed by the intended device, not just any device that uses the same server.

#### Replay attacks

The wink header also contains a message authentication code that is dependent on the timestamp in the wink file header.  When a wall-ink device receives a new wink file, it compares the time stamp in the header to the time stamp from the previous header stored in RTC memory.  If the newly received timestamp is either not validated by an authentication code, or is older than the timestamp stored in memory, the new wink file is rejected. 

Formatting of the necessary "wink" file is discussed in detail in the [image formats wiki article](https://github.com/roseundy/wall-ink-server/wiki/Wall-ink-image-formats-and-image-handling).

## htaccess files
Properly configured htaccess files are the only thing stopping others from accessing your device manager website,  your settings.cfg file, and all other files on your wall-ink-server website.  If you want to keep these files and web pages to yourself, make sure that your htaccess files are configured properly for your environment.  It is highly recommended that you test the security of especially your settings files to make sure your database passwords are not world readable.  There also may be apikeys or other passwords involved in your plugins which would also need to be protected by htaccess files.  The defaults may work in some environments, but should be verified in your environment.

## Input sanitation
Files on the server that take input and are publicly available (such as get_image.php) have their inputs sanitized. This should protect against SQL injection attacks. Buffer overflows shouldn't be possible against PHP programs, but if they were, this sanitation should protect against those too.

## autoRegister
It is not recommended to leave autoRegister enabled in the settings.cfg for any length of time outside of registering new devices.  Enabling autoRegister allows ANY remote system to insert new MAC addresses into the device database.  Leaving such an option enabled could lead to unauthorized entries in the device database, and possibly filling the disks on the SQL server with possibly questionable data.  autoRegister was included for convenience, when mass-importing new devices.

## Device security

The [security considerations of the wall-ink device](https://github.com/roseundy/wall-ink/wiki/Device-security) itself is discussed in a separate article.