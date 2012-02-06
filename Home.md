# Introduction

RecordManager provides metadata management functionality that can be useful e.g. for getting data into the search index of a discovery service. It uses MongoDB as the database for storing and processing the metadata. Multiple record formats can be used with pluggable record drivers. RecordManager provides the following main functions:

* Harvest records using OAI-PMH protocol
* Import records from files
* Split records using XSLT
* Normalize records using XSLT
* Deduplicate records using the fancy built-in algorithm
* Export records to files
* Directly update a Solr index (used e.g. with VuFind)

# Installation 

See the accompanying INSTALL file for short installation instructions.

# Configuration

See the [Configuration](wiki/Configuration) wiki page for information on the settings. 

# Usage

See the [Usage](wiki/Usage) wiki page for basic instructions. 

# Command Line Functions

See the [Command Line Reference](wiki/Command Line) for more information.

# Additional Information

Installing MongoDB on MAMP in Mac OS X: http://www.davidgolding.net/mongodb/installing-mongodb-on-mamp-1-9-5.html