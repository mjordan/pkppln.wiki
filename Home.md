# Overview

## draft in progress

![PKP PLN Overview](https://dl.dropboxusercontent.com/u/1015702/linked_to/PKPPLNOverview.png)

# SWORD API

Atom document used to create the deposit:

```xml
<entry xmlns="http://www.w3.org/2005/Atom"
        xmlns:dcterms="http://purl.org/dc/terms/"
        xmlns:lom="http://lockssomatic.info/SWORD2">
    <email>journal_manager@example.com</email>
    <title>Journal of Foo Studies</title>
    <id>urn:uuid:1225c695-cfb8-4ebb-aaaa-80da344efa6a</id>
    <updated>2013-10-07T17:17:08Z</updated>
    <lom:content size="102400" checksumType="sha1" checksumValue="bd4a9b642562547754086de2dab26b7d">http://jfs.example.org/download/file1.zip</lom:content>
    <lom:content size="46899" checksumType="sha1" checksumValue="226190d94b21d1b0c7b1a42d855e419d">http://contentprovider.example.org/download/file2.zip</lom:content>
</entry>
```