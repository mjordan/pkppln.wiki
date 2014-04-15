# Overview

OJS instances participating in the PKP PLN register new content (typically on the publication of a new issue) by initiating a SWORD deposit request against the PLN's staging server. After this happens, several processes are applied to the content to prepare it for preservation in the LOCKSS network. Each set of related processes is carried out by a microservice (in the form of a Python script) as follows.

## Harvesting

Tested against size and SHA-1 checksum value declared in deposit metadata.

## Unzipping the deposit payload file




## Checking all files for viruses

Results of virus check are written to a temporary file so they can be included in the bag-info.txt file of the Bag created in the next step, in the 'Virus-Check' tag.

If no viruses are found, the result is: ```No viruses found.```

If viruses are found, a file named 'virus_report.txt' is created that lists the files and the virus name and the tag value```Viruses found; see virus_report.txt.``` is used.

The version of ClamAV that is used is added to the 'Virus-Checked-By' tag.

## Verifying the validity of OJS export

Validates the XML in the export.

## Re-Bagging the content and results of the virus check

Name of serialized Bag will be in pattern ```Journal UUID-journal title.zip```

## Staging of the content to be harvested by LOCKSS

## Initiating the SWORD deposit against LOCKSS-O-Matic

# Implementation of the microservices

Controller runs on a cron job, specifying which microservice to invoke. Each microservice is configured to use as its input the output of the previous task. Each micrservice will only run if the previous microservice reports that it has finished and that it produced no errors.

Results of the microservice, and any errors that occurred, are logged in a database. If the database fails to update, the database error is logged to a file and emailed to SFU Library staff.
