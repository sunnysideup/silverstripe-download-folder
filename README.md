# Download Folder

[![Build Status](https://travis-ci.org/sunnysideup/download-folder.svg?branch=master)](https://travis-ci.org/sunnysideup/download-folder)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/download-folder/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/download-folder/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/download-folder/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/download-folder?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/download-folder/version)](https://packagist.org/packages/sunnysideup/download-folder)
[![License](https://poser.pugx.org/sunnysideup/download-folder/license)](https://packagist.org/packages/sunnysideup/download-folder)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/download-folder/d/monthly)](https://packagist.org/packages/sunnysideup/download-folder)

## TL;DR

### How it works

In the cms, you can set for a folder to be download-able. Browse to any folder in the assets section and click the edit button.

If you do this, you can visit a link that goes like this: `/download-folder/download/MyPictures/ID`

The ID is the ID of the folder. MyPictures is the name of the folder.

This will download a zip file of the folder.

It respects canView for the folder and all the files.

### Under the bonnet

There is a controller with a method that is called `download`. This controller checks for the files in the folder and calculates the
size and creation time for each of the files, bypassing any resized images. This results in a hash.

If the hash is the same as the last time the folder was downloaded, the old zip file is returned.
Otherwise a new zip file is created and returned.

The zip is saved in a protected assets folder and is shared by everyone who can view the folder and the same files.

### Download Link for a folder.

To get the download link for a folder, you can use this method: `AllowFullFolderDownloadLink`.
This method returns the link to the folder.  This is an absolute link so it is easy to add to emails, etc...

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/download-folder
```

### Configuration

In the `_config` folder you will find the `download-folder.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `download-folder.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
