# Timezone
The simplest way to configure the timezone is to run the language configuration program from the *toolchest*. It can be found under *Desktop->Customize->Language*. This will also take daylight savings into account, and the resulting timezone string in `/etc/TIMEZONE` will be impressively complex.

You can of course edit the `TZ` variable in `/etc/TIMEZONE` by hand, but let me tell you, the syntax is baffling:
```
stdoffset<b>[dst<b>[offset<b>],[start<b>[/time<b>],end<b>[/time<b>]]]
```
Where 
* `std` and optionally `dst` is the timezone abbreviation for standard time (e.g `CET`, `BST` and so on) and daylight savings time respectively.
* `offset` is the number of hours we're away from [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time), be it positive or negative, and can contain hours and optionally minutes and secondds (`hh<b>[:mm<b>[:ss<b>]]`)
* `start/time,end/time` specifies when to switch to and switch back from daylight savings, in three different formats. See the `environ(5)` manpage.

The string produced by the language configuration program for Sweden is `CET-1CEST-2,M3.5.0/2,M10.5.0/3`. I read this as
* Standard time = `CET` (Central European Time) which is `UTC` minus 1 hour
* Daylight Savings = `CEST` (Central European Standard Time) which `UTC` minus two hours
* Daylight savings starts on the first (0th) weekday of the last (5th) week of the third month (March)
* Daylight savings ends on the first (0th) weekday of the last (5th) week of the tenth month (October)
* I have no idea what `/2` and `/3` mean, haha!

I encourage you to explore the timezone files in `/usr/lib/locale/TZ/`, they're actually full of fascinating source material and historical information about how different countries came to have the time schemes that they have. See also the last reference ("Guide for setting up TIMEZONE") for more excruciating details.

## References
* `/usr/lib/locale/TZ/` timezone files
* [IRIX (R) Admin System Configuration and Operation (008-2859-005)](https://irix7.com/techpubs/007-2859-005.pdf])
* [Guide for setting up TIMEZONE settings in IRIX 6.x](http://cspry.co.uk/computing/Indy_admin/TIMEZONE.html)
* [environ(5)](http://nixdoc.net/man-pages/IRIX/man5/environ.5.html) manpage