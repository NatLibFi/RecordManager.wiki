# Introduction

RecordManager provides metadata management functionality that can be useful e.g. for getting data into the search index of a discovery service. It uses MongoDB as the database for storing and processing the metadata. Multiple record formats can be used with pluggable record drivers. RecordManager provides the following main functions:

* Harvest records using OAI-PMH protocol
* Import records from files
* Split records using XSLT
* Normalize records using XSLT
* Deduplicate records using the [fancy built-in algorithm](wiki/Deduplication)
* Export records to files
* Directly update a Solr index (used e.g. with VuFind)
* Provide records to other harvesters with the built-in [OAI-PMH Provider](wiki/Setting-up-the-OAI-PMH-Provider)
* Harvest database descriptions (IRDs) [from MetaLib](wiki/Harvesting MetaLib IRDs)
* Harvest SFX knowledgebase records

The basic idea is that metadata can be harvested from multiple data sources and indexed into a single Solr index. To make sure records from different sources can be identified and kept separate, RecordManager prepends any ID fields with the data source ID (e.g. local record ID 123 becomes source.123). This means that any software using the Solr index can identify the source of the record, but must also take care to strip the prefix before, for instance, linking to a UI in the source system or fetching holdings information via an API.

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