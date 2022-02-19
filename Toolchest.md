Toolchest is the name of the main menu program on the [IRIX Interactive Desktop](https://en.wikipedia.org/wiki/IRIX_Interactive_Desktop). It's located on the upper left corner of the standard desktop, and consists of a number of menus and submenus.

# Customising The Toolchest
The `toolchest` program is automatically launched from FOO, and reads a number of configuration files:

|Path|Purpose|
|----|-------|
|`/usr/lib/X11/system.chestrc`|The system-wide default menu|
|`/usr/lib/X11/app-chests/*.chest`|Additional configuration files which are added to the system-default menu|
|`$HOME/.chestrc`|User-specific default menu, which *overrides* the aforementioned system-wide configuration|
|`$HOME/.auxchestrc`|User-specific configuration, which is *added* to the aforementioned configurations|
|`/usr/lib/X11/remote.chestrc|`|Alternate configuration file used by remote logins (via `/usr/sbin/accessworkstation` or `Toolchest->Desktop->Accessfiles`)|
|`/usr/lib/X11/app-defaults/Toolchest`|System-wide `.resource` file|

In practice, you probably just want to edit `/usr/lib/X11/system.chestrc` to get rid of unwanted defaults, and then add your own menus via `$HOME/.auxchestrc`. The configuration file format is quite flexible and won't seem that outlandish if you've used something like *fluxbox* or *pekwm*. Editing the main configuration file should give you a good idea on how to customize your menu, but here's an example:

```
# Create a menu containing some items. This will be automatically added to the top-level menu, ToolChest
Menu FooBar
{   
	# Invoke xmessage when you click on 'Say Hello'
	"Say Hello"  f.checkexec.sh "/usr/bin/X11/xmessage Hello"
    
    # Add a separator
	no-label  f-separator
    
	# Same as above, but show an animation (le = launch effect) when launched
    "Say Hello With Effect"  f.checkexec.sh.le "/usr/bin/X11/xmessage Hello" 
    
    # Add a separator    
    no-label  f-separator
    
    # Add a reference to a submenu
    "Hax" f.menu Hax
}

Menu Hax
{
    "XLoad" f.checkexec.sh.le "/usr/bin/X11/xload"
}

# Add a simple button to the end of the top-level menu
Menu ToolChest
{
	"Ladida" f.checkexec.sh.le "/usr/bin/X11/xmessage Ladida" 
}
```

I've not yet figured out *what* actually launches `toolchest` (or anyt other  default components of the desktop to be honest), so that's a pending task. Having a version of `grep` that supports the `-r` (recursive) option sure would be helpful ;)
The *resource* file can probably be used to modify some standard options (see the manpage) as well.


# References

* [IRIX Interactive Desktop](https://en.wikipedia.org/wiki/IRIX_Interactive_Desktop) on wikipedia
* [Toolchest(1X)](http://nixdoc.net/man-pages/IRIX/man1/toolchest.1.html) manpage#