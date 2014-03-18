# Overview

## draft in progress

![PKP PLN Overview](https://dl.dropboxusercontent.com/u/1015702/linked_to/PKPPLNOverview.png)

# SWORD API

Atom document used to create the deposit:

```xml
<entry xmlns="http://www.w3.org/2005/Atom"
        xmlns:dcterms="http://purl.org/dc/terms/"
        xmlns:lom="http://purl.org/lockssomatic/terms/SWORD">
    <!-- The OJS journal manager's email address is sent with every deposit,
      so the PKP PLN always has the most current address available. -->
    <email>journal_manager@example.com</email>
    <!-- Title of the journal. -->
    <title>Journal of Foo Studies</title>
    <!-- Deposit UUID. The journal UUID is sent as the value of the
      'On-Behalf-Of' HTTP request header. -->
    <id>urn:uuid:1225c695-cfb8-4ebb-aaaa-80da344efa6a</id>
    <updated>2013-10-07T17:17:08Z</updated>
    <lom:content size="102400" checksumType="sha1" checksumValue="bd4a9b642562547754086de2dab26b7d">
        http://jfs.example.org/download/file1.zip
    </lom:content>
</entry>
```