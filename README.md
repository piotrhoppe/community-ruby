# Community Ruby

The Community Ruby is a plugin for NetBeans that provides an integrated 
development environment for building, running, testing, and debugging Ruby and 
Ruby on Rails applications.  
Is based on the original [(c) Oracle Corporation plugin](http://hg.netbeans.org/community-ruby)
which has been donated to the [Apache NetBeans](https://netbeans.org) part of
[Apache Software Fundation](https://www.apache.org).

## Support the project

If you find this project useful, please consider supporting its development.

Your support helps me spend more time maintaining and improving NetBeans Ruby support, fixing bugs, and keeping the project up to date.

Every contribution is greatly appreciated. Thank you for supporting open source development!

[![Sponsor](https://img.shields.io/badge/Sponsor-support%20the%20project-ea4aaa?logo=github)](https://github.com/sponsors/piotrhoppe)

## Plugin features
* Editing
* Refactoring
* Projects
* Ruby on Rails
  * support version from 1.8.x to 3.3.x
* Debugging
* Unit Testing
* Code Coverage Support
* Rake Runner
* Live Code Templates
* Quickfixes and Hints
* Keyboard Shortcuts
* Additional Plugins
* Ruby Gems Manager
* Ruby Options

## Requirements
- NetBeans >= 14.0

## Documentation
* [Community Ruby Documentation](https://piotrhoppe.github.io/community-ruby-documentation) - Basend on the [Old Ruby Plugin Wiki](https://web.archive.org/web/20111030214144/http://wiki.netbeans.org/Ruby) 

## Installation

### Community Ruby plugin (update center - recommended)
Install the **Community Ruby Update Center** router plugin once (from the
[NetBeans Plugin Portal](https://plugins.netbeans.apache.org) or
[Maven Central](https://central.sonatype.com/artifact/io.github.piotrhoppe.communityruby.updatecenter/updatecenter)),
then let the IDE install and update all Community Ruby modules from the
project's own update center:

1. run NetBeans and go to "Tools|Plugins > Settings" tab
2. click on "Add" button, name it e.g. `Community Ruby` and set the URL to
   `https://piotrhoppe.github.io/community-ruby/updates.xml.gz`
3. go to "Available Plugins" tab, select the **Community Ruby Kit** plugin
   (category *Ruby*) and click "Install"

Updates of all Community Ruby modules will then arrive from the Community Ruby
update center; the router plugin itself is updated from the NetBeans Plugin
Portal.

### Community Ruby plugin (manual)
- go to [releases](https://github.com/piotrhoppe/community-ruby/releases) and
download latest release.
- unpack downloaded file
- run NetBeans and go to "Tools|Plugins > Downloaded" tab
- click on "Add Plugins..." button and go to the directory where you put the 
unpacked files and select all *.nbm files and click on the "Open" button
- when all plugins are selected click on the "Install" button and next follow
the instructions


> [!NOTE]  
> **Original Ruby plugin**  
> For versions prior to NetBeans 14.0 you can use the old original plugin from
the (c) Oracle Corporation. It is still available, please follow below steps:
> - download plugin from [https://web.archive.org](https://web.archive.org/web/20180505141239/http://plugins.netbeans.org/plugin/38549/ruby-and-rails)
> - unpack downloaded zip file to new directory
> - run NetBeans and go to "Tools|Plugins > Downloaded" tab
> - click on "Add Plugins..." button and go to the directory where you put the 
> unpacked files and select all *.nbm files and click on the "Open" button
> - click again on the "Add Plugins..." button and change "Files of Type:" into 
"OSGI Bundle files (*.jar)" next select the "org-jruby-jruby.jar" file and click 
on the "Open" button
> - when all plugins are selected click on the "Install" button and next follow
the instructions

## Limitations
* the current version does not include JRuby, as the original version did.

## Licence
[Apache license 2.0](LICENSE)
