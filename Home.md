# Technical overview of the PKP Private LOCKSS Network (PLN)

The PKP Private LOCKSS Network (PLN) has four components: OJS journals that are participating in the network, a staging server that harvests content from the journals and prepares it for preservation, LOCKSS-O-Matic, and the Private LOCKSS Network itself. The movement of journal content into the PLN is illustrated below.

![PKP PLN Overview](https://dl.dropboxusercontent.com/u/1015702/linked_to/PKPPLNOverview.png)

Detailed information is available on [how OJS communicates](https://github.com/mjordan/pkppln/wiki/PKP-PLN-SWORD-API-implementation) with the staging server, and on the [processes that prepare content](https://github.com/mjordan/pkppln/wiki/Staging-Server-processing) for long-term preservation in the LOCKSS network. [LOCKSS-O-Matic](https://github.com/mjordan/lockss-o-matic) is independent of the PKP PLN but plays a central role in its operation.