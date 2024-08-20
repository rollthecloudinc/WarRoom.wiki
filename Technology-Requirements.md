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

# Data Storage

The official data storage system for the charity is our hedge deployment.

* hedge.rollthecloud.com

Any data being stored will be brokered regardless of end storage through hedge. As required new storage adaptors will be created to facilitate differing storage requirements between initiatives, departments, etc. New adapters will favor implementation as a extension within a separate repo and/or independent Lambda from hedge source code, main repo. However, hedge doesn't yet support a closed extensible architecture like Quell/Spearhead does. Therefore, until hedge does it is acceptable to integrate adapters directly into the main source as separate branches with pull requests. Integrations may consider using separate repos with packages hosted on Github to facilitate transition to a completely closed yet highly extensible architecture for hedge. However, creating independent packages for reusable Go 1.x Hedge adapters is not a requirement merely a suggestion when and where it may make sense.

## Web Hosting

No exceptions all websites will be deployed on Azure Static Web App. The charity always favors building websites to be hosted statically. In cases where this is not possible when working with a client for example it is up to the enterprise architect. However, there are always only two choices: AWS or Azure. The charity ONLY hosts infrastructure on either AWS or Cloud. So if you would like to use something like Cloudflare, Heroku out of luck. No exception.

## Api Hosting

We favor serverless architecture on aws. However, using azure can be acceptable. AWS is our goto for hosting APIs using AWS Api Gateway and Lambda. High volume apis may be migrated Azure to take advantage of the grant. However, given our philosophy of building for maximum portability may not really be necessary given the rolling architecture.

## Ai

* scent.rollthecloud.com

All employees will have access to scent the charities official generic Ai using Azure OpenAI. Contractors, Volunteers may request access to scent. Access to scent will only be granted for duration of contractor contract or volunteering duration. Intellectual property of the charity such as; code, documents, etc. may be freely used in ai via copy paste, training, etc. Intellectual property of the charity can only be used, copy pasted into scent. Do not copy and paste, share code, document text, files, etc. on other Ai platforms like a personal gmail account with Gemani.

Initiative specific Ai will be implemented using Azure Open Ai. Requests for initiative specific Ais require request, review, and sign-off from enterprise architect.

## Websites and Apps

* https://github.com/rollthecloudinc/spearhead
* https://github.com/rollthecloudinc/simple

All websites are to be created using Spearherad. The only exceptions will be smaller projects. Smaller projects may use simple instead. Simple may also be used in edge cases where talent, resources are not proficient with Angular. However, it is highly discouraged to use simple for anything requiring data collection, advanced user interaction. The primary use case for simple is landing pages and/or sites with a single or afew static pages. Canva is also another option to put up a website or concept quickly especially for non devs.

Spearhead does not yet support native apps. However, once spearhead supports native app building building native apps for iphone, android, etc. will only be done via Spearhead.
