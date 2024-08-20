## Computers

All RTC work machines must be pop-os compatible. Everyone regardless of department will be on pop-os. See software section of this doc for supporting non-compatible software for different departments such as; creative, HR, etc.

pop-os compatible

* 64 bit

## Operating System

ALL RTC machines will use pop-os linux distro.

## Software

Favor software directly compatible with pop-os without installing packages.

Exceptions:

* Building our own software may require additional package installation. For example, ffmpeg for video processing.
* For software that may offer significant advantages over pop-os compatible alternatives containers can be used. Any containers created specifically for an non-compatible software product must be available as an opensource image or private image. Private images must always be hosted on the RTC Github account using independent repos. Custom RTC images must be organized under the source repo for the image. Example, Adobe Creative Suite product.

## Web

The official RTC domain is rollthecloud.com. Subdomains will be used for other websites, etc. for the charity. No more registering new domains for different initiatives. Doing so is difficult to manage also goes against our policy of neutralizing costs wherever possible. Differentiating between different environments separate from prod is implemented as a prefix such as; -dev, -qa, -test, -{employee/contractor/vendor/demo}, etc. Non-generic, dedicated environments for employees, contractors, vendors, demos for projects may include another generic environment prefix such as; -dev, -qa, -test.