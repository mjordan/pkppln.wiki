# Overview

## Draft in progress

![PKP PLN Overview](https://dl.dropboxusercontent.com/u/1015702/linked_to/PKPPLNOverview.png)

# SWORD API

## Retrieve Service Document

```
curl -v -H 'On-Behalf-Of: a120bcd6-3204-4c65-b454-6effd76a2bed' http://localhost:9999/api/sword/2.0/sd-iri
```
Response: HTTP/1.0 200 OK

```xml
<service xmlns:dcterms="http://purl.org/dc/terms/"
    xmlns:sword="http://purl.org/net/sword/terms/"
    xmlns:atom="http://www.w3.org/2005/Atom"
    xmlns:lom="http://lockssomatic.info/SWORD2"
    xmlns="http://www.w3.org/2007/app">
    <sword:version>2.0</sword:version>
    <sword:maxUploadSize>1000</sword:maxUploadSize>
    <lom:uploadChecksumType>SHA-1</lom:uploadChecksumType>
    <workspace>
        <atom:title>PKP PLN deposit for a120bcd6-3204-4c65-b454-6effd76a2bed</atom:title>     
        <collection href="http://localhost:9999/api/sword/2.0/col-iri/a120bcd6-3204-4c65-b454-6effd76a2bed">
            <accept>application/atom+xml;type=entry</accept> 
            <sword:mediation>true</sword:mediation>
        </collection>
    </workspace>
</service>

```
## Create Deposit
```
curl -v --data-binary @atom_create.xml --request POST http://localhost:9999/api/sword/2.0/col-iri/a120bcd6-3204-4c65-b454-6effd76a2bed
```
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
</entry>
```
Response: HTTP/1.0 200 OK

```xml
<entry xmlns="http://www.w3.org/2005/Atom" xmlns:sword="http://purl.org/net/sword/">
    <sword:treatment>Issues for preservation in the PKP PLN from journal Journal of Foo Studies (a120bcd6-3204-4c65-b454-6effd76a2bed).</sword:treatment>
    <content src="http://localhost:9999/api/sword/2.0/cont-iri/a120bcd6-3204-4c65-b454-6effd76a2bed/1225c695-cfb8-4ebb-aaaa-80da344efa6a" />
    <link rel="edit-media" href="http://localhost:9999/api/sword/2.0/col-iri/a120bcd6-3204-4c65-b454-6effd76a2bed" />
    <link rel="edit-media" href="http://localhost:9999/api/sword/2.0/cont-iri/a120bcd6-3204-4c65-b454-6effd76a2bed/1225c695-cfb8-4ebb-aaaa-80da344efa6a" />
    <link rel="http://purl.org/net/sword/terms/add" href="http://localhost:9999/api/sword/2.0/cont-iri/a120bcd6-3204-4c65-b454-6effd76a2bed/1225c695-cfb8-4ebb-aaaa-80da344efa6a/edit" />
    <link rel="edit" href="http://localhost:9999/api/sword/2.0/cont-iri/a120bcd6-3204-4c65-b454-6effd76a2bed/1225c695-cfb8-4ebb-aaaa-80da344efa6a/edit" />
    <link rel="http://purl.org/net/sword/terms/statement" type="application/atom+xml;type=feed" href="http://localhost:9999/api/sword/2.0/cont-iri/a120bcd6-3204-4c65-b454-6effd76a2bed/1225c695-cfb8-4ebb-aaaa-80da344efa6a/state" />
</entry>
```
## Retrieve SWORD Statement

```
curl -v http://localhost:9999/api/sword/2.0/cont-iri/a120bcd6-3204-4c65-b454-6effd76a2bed/1225c695-cfb8-4ebb-aaaa-80da344efa6a/state
```
Response: HTTP/1.0 200 OK
```xml
<atom:feed xmlns:sword="http://purl.org/net/sword/terms/"
           xmlns:atom="http://www.w3.org/2005/Atom"
           xmlns:lom="http://lockssomatic.info/SWORD2">
    <atom:category scheme="http://purl.org/net/sword/terms/state" term="agreement" label="State">The PKP LOCKSS network agrees internally on content checksums</atom:category>
    <atom:entry>
        <atom:category scheme="http://purl.org/net/sword/terms/" term="http://purl.org/net/sword/terms/originalDeposit" label="Orignal Deposit"/>
        <atom:content type="application/zip" src="http://jfs.example.org/download/file1.zip"/>
    </atom:entry>
</atom:feed>
```

## Modify metadata

```
curl -v -H "Content-Type: application/xml" -X PUT --data-binary @atom_modify.xml http://localhost:9999/api/sword/2.0/cont-iri/a120bcd6-3204-4c65-b454-6effd76a2bed/1225c695-cfb8-4ebb-aaaa-80da344efa6a/edit
```

Atom document used to update the metadata:

```xml
<entry xmlns="http://www.w3.org/2005/Atom"
        xmlns:dcterms="http://purl.org/dc/terms/"
        xmlns:lom="http://lockssomatic.info/SWORD2">
    <email>journal_manager@example.com</email>
    <title>Journal of Foo Studies</title>
    <id>urn:uuid:1225c695-cfb8-4ebb-aaaa-80da344efa6a</id>
    <updated>2013-12-02T15:25:46Z</updated>
    <lom:content size="102400" checksumType="sha1" checksumValue="d47a9b642562547754086de2dab26c6e">http://jfs.example.org/download/file1.zip</lom:content>
</entry>
```
Response: HTTP/1.0 200 OK