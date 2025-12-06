# Design Notes

This describes the design of the kit it does not imply the code yet works or will work this way.

## MediaCard Kit (concept only)

**To create a blank mediacard**

`Claim $this is a blank mediaCard`

This will create a **blank** mediacard with a QR code either projected on to it or printed on it.

Scanning this QR code will lead to a web page where media can be uploaded.

When media is uploaded the mediaCard will no longer be blank, and will instead have a thumbnail of the media either printed or projected on it.

`Claim this is a mediaCard with mediaUrl https://127.0.0.35/dog.png`

This will create a new mediaCard with media associated with it via url.
