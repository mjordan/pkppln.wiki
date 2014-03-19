After OJS has deposited an issue with the PKP PLN staging server, several processes are applied to the issue to prepare it for preservation in the LOCKSS network.

# Compressed archive size and checksum verification

Tested against size and SHA-1 checksum value declared in deposit metadata.

# Virus checking

Results of virus check are written to a temporary file so they can be included in the bag-info.txt file of the Bag created in the next step, in the 'Virus-Check' tag.

If no viruses are found, the result is: ```No viruses found.```

If viruses are found, a file named 'virus_report.txt' is created that lists the files and the virus name and the tag value```Viruses found; see virus_report.txt.``` is used.

The version of ClamAV that is used is added to the 'Virus-Checked-By' tag.

# OJS export XML tests

Not XML validation, just check to confirm that XML meets minimum requirements.

# Bagging the content and results of the virus check

Name of serialized Bag will be in pattern ```Journal UUID-journal title.zip```

# Staging of the content to be harvested by LOCKSS

# SWORD deposit against LOCKSS-O-Matic to initiate harvest
