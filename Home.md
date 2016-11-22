# Spotlight To Desktop

## What is it?

A very simple utility to allow you to use the Windows Spotlight images on your desktop wallpaper.

## How do I get it?

Download and run the latest executable from the [releases](../releases) page.

## How do I use it?

Simply double-click the executable and your wallpaper will change to one of the images that Windows Spotlight has already downloaded. You must have the Windows Spotlight option enabled as your lock screen wallpaper or there will be no images available.

### Installation

If you want your wallpaper to change on a nightly basis, run the executable with the argument `-installscheduledtask`. A new nightly task will be created for you in Windows Task Scheduler.

If you want to add an option to your desktop background context menu to change the wallpaper for you, run the executable with the argument `-installcontextmenu`.