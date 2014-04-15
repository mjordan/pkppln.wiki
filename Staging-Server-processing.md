# Overview

OJS instances participating in the PKP PLN register new content (typically on the publication of a new issue) by initiating a SWORD deposit request against the PLN's staging server. After the new content is registered with the staging server, several processes are applied to the content to prepare it for preservation in the LOCKSS network. Each set of related processes is carried out by a microservice (in the form of a Python script) as follows.

## Harvesting

Retrieves deposits with a state of 'depositedByJournal' and downloads the payload file (which is a zipped Bag). If successful, updates the deposit's state to 'harvested'.

## Verify payload

Retrieves deposits with a state of 'harvested' and verifies that the size and SHA-1 checksum value declared in the SWORD deposit match those of the downloaded file. If successful, updates the deposit's state to 'payloadVerified'.

## Unzipping the deposit payload file

Retrieves deposits with a state of 'payloadVerified' and unzips the payload file. If successful, updates the deposit's state to 'unserialized'.

## Checking all files for viruses

Retrieves deposits with a state of 'unserialized' and checks all files in the payload for viruses. The results of the check are written to a log file (one line per checked file) named 'virus_report.txt'. The version of ClamAV that is used is added to the file as well. If successful, updates the deposit's state to 'virusChecked'.

## Verifying the validity of OJS export

Retrieves deposits with a state of 'virusChecked' and validates the OJS export XML using xmllint. If successful, updates the deposit's state to 'contentVerified'.

## Re-Bagging the content and results of the virus check

Retrieves deposits with a state of 'contentVerified' and creates a new Bag from the unzipped payload files and virus check log and sets status to 'reserialized'.

As part of the process of creating a new Bag, adds the following tags to bag-info.txt: Bagging-Date, External-Description [value of the journal title and issue number], External-Identifier [value of the deposit URL], PKP-PLN-Journal-UUID, PKP-PLN-Deposit-UUID. The serialized (zipped) Bag is given a filename using the pattern journaluuid.issueuuid.zip.

## Staging of the content to be harvested by LOCKSS

## Initiating the SWORD deposit against LOCKSS-O-Matic

# Implementation of the microservices

Controller runs on a cron job, specifying which microservice to invoke. Each microservice is configured to use as its input the output of the previous task. Each micrservice will only run if the previous microservice reports that it has finished and that it produced no errors.

Results of the microservice, and any errors that occurred, are logged in a database. If the database fails to update, the database error is logged to a file and emailed to SFU Library staff.
