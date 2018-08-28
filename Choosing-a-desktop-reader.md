The main standard for smart card readers on Desktop machines is [PC/SC](https://en.wikipedia.org/wiki/PC/SC) (also used by [javax.smartcardio](https://docs.oracle.com/javase/8/docs/jre/api/security/smartcardio/spec/javax/smartcardio/package-summary.html) in Java).

As a software API (vs a wire protocol) it is important to have PC/SC drivers for your device and preferrably a device with a standardized wire protocol - which for USB devices is [CCID](https://ccid.apdu.fr) - to not need vendor drivers at all. 

Proprietary features of contactless readers are usually accessed via pseudo-APDUs sent either via [SCardControl](https://pcsclite.apdu.fr/api/group__API.html#gac3454d4657110fd7f753b2d3d8f4e32f) (direct to readers) or [SCardTransmit](https://docs.microsoft.com/en-us/windows/desktop/api/winscard/nf-winscard-scardtransmit) (to a connected card)

Thus, searching for the [known reader list of the free and open source CCID driver for Linux and macOS](https://ccid.apdu.fr/ccid/features.html) might be a good start.

- A good and affordable reader could be Feitian R502-CL https://www.ftsafe.com/Products/reader/Contactless.
Another popular option is ACS 1252U www.acs.com.hk/en/products/342/acr1252u-usb-nfc-reader-iii-nfc-forum-certified-reader/.
- Proprietary API-s (often usable via PC/SC) are required for low level access like accessing UID-s or Mifare Classic.



