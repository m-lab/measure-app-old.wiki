# Design Choices

Measure App is a browser application that provides framework for the structural collection of Internet performance diagnostic information through the HTML5 compatible Network Diagnostic Tool.

## Objectives

Measure App seeks to improve Measurement Lab's ability to offer partners and the public highly-configurable, structured performance diagnostics through the platforms' open measurement tools and open data. M-Lab is interested in data from a broad diversity of regions, networks and connectivity types, so Measure App's core principle is code portability. Additionally, network transparency is broadly relevant to different countries and contexts, and so Measure App seeks to be simple to translate and contextualize.

### Features

* Manual Server Selection Across M-Lab's Platform
* Historical Data Retention with CSV Export
* Notation of Tests 
* Scheduled Testing, Including Recurrent Testing
* Display of Important Internet Performance Statistics with Metadata on Collection

### Next Steps

* Complete code review according to M-Lab's style and development requirements.
* Allow Measure App to run in single threaded environments where Chrome messaging API is not available.
* Post build information and offer package.json with application and development dependencies enumerated. 

## Supported Platforms 

* Current
  * Chrome App

* Planned
  * Android (4+)
  * Mozilla Firefox

## Dependencies

### Development
* Grunt
* Node 
* Cordova 

### Application 
* AngularJS
* Ionic framework 
* [Network Diagnostic Tool](https://github.com/m-lab/ndt-javascript)

### Supporting Platforms
* Transifex