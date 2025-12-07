# Design Notes

This describes the design of the kit it does not imply the code yet works or will work this way.

## Alpha Kit (concept only)

Alpha kit (working name) is the kit that enables all other kits to be created. It enables kits to have pages, and pages to have collections of other stuff.

`wish $this is the mediaCard kit`

`wish $this is page 1 of mediaCard kit`

`wish file mediacard.folk is page 1 of mediaCard kit`


## MediaCard Kit (concept only)

**To create a blank mediacard**

`wish $this is a blank mediaCard`

This will create a **blank** mediacard with a QR code either projected on to it or printed on it.

Scanning this QR code will lead to a web page where media can be uploaded.

When media is uploaded the mediaCard will no longer be blank, and will instead have a thumbnail of the media either printed or projected on it.

`wish $this is a mediaCard with mediaUrl https://192.168.1.35/dog.png`

This will create a new mediaCard with media associated with it via url.
