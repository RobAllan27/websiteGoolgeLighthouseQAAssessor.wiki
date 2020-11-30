# Welcome to the websiteGoolgeLighthouseQAAssessor wiki!

## Introduction
This tool is run using nodejs and allows the user to measure the basic google lighthouse functions or 
 - performance
 - accessibility
 - seo
 - best practices 
 - pwa - progressive web application


## Usage
Please look at the README.md for how top install this.

The Major configuration files are for 
* the base URLs for the site.
* and then the subsequent URLs that are used within any one site.

## Config

### dataBaseURL.js
This lists the base URLs of a site. 
This lists the set of base URLs that may be used

### dataSiteURL.js
This lists the URLs with in a site that may be use -for example.
module.exports.urls_mode = [
    { url: "/", mode: "desktop" },
    { url: "spirits", mode: "desktop" }
  ];

There is a bit of an assumption here that the same resources exist at both of the sites -  like  www.smh.com.au/XXX and www.abc.com.au/XXX - the XXX exists at both abc and smh website - fairly easy to refactor in futuer if required.