RDP, or Remote Desktop Protocol is one of the ways to have remote access to the CIF servers. It can be accessed on most computers. 

## Connecting
On Windows, the builtin utility `Remote Desktop` is the easiest way to connect. On Linux, many distros come preloaded with `Remmina` that enables similar functionality. Should a particular connection be one that is often used, profiles with login information can be saved.

Next, enter the IP or device name that you wish to connect to. You can either provide login credentials now in the advanced tab, or later when the server asks. 

It is highly recommended to set a usable default resolution in the options, and to use the same resolution for all devices used to connect for reasons that will be explained below.

Hit Connect. If the credentials were not provided earlier, a teal login screen will appear. Otherwise, the next screen will be the desktop of the server.

When disconnecting, it is recommended to logout as opposed to just closing the connection. 

## Troubleshooting

If you are greeted with an error message mentioning that the x-server encountered a problem on the teal landing page, hit OK. If you are then able to login as normal, everything should be fine going forward. If the login loops back to the error, then it is likely you did not logout during your last connection and are trying to login at a different resolution. You now have a couple choices: if you know what resolution you were previously at, use that to sign in. If you do not remember, either SSH in and kill the user instance or reboot the server.