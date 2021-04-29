> This mini-howto is for connecting 13.65MHz Type A or B ISO 14443-4 devices to a desktop PC with a USB reader, not applicable to other RFID standards or frequencies

The main standard for smart card readers on Desktop computers is [PC/SC](https://en.wikipedia.org/wiki/PC/SC) (also used by [javax.smartcardio](https://docs.oracle.com/javase/8/docs/jre/api/security/smartcardio/spec/javax/smartcardio/package-summary.html) in Java).

As a software API (vs a wire protocol) it is important to have PC/SC drivers for your device and preferrably a device with a standardized wire protocol - which for USB devices is [CCID](https://ccid.apdu.fr) - to not need vendor drivers at all and use the CCID driver bundled with your operating system (Windows, macOS or Linux). 

Thus, searching for the [known reader list of the free and open source CCID driver for Linux and macOS](https://ccid.apdu.fr/ccid/features.html) might be a good start.

- A good and affordable reader could be R502-CL from Feitian
  - https://www.ftsafe.com/Products/reader/Contactless
- Another popular option is 1252U from ACS 
  - https://www.acs.com.hk/en/products/342/acr1252u-usb-nfc-reader-iii-nfc-forum-certified-reader/.

Proprietary features (reading Mifare Classic, RF protocol tweaks etc) of contactless readers are often accessed via pseudo-APDUs sent either via [SCardControl](https://pcsclite.apdu.fr/api/group__API.html#gac3454d4657110fd7f753b2d3d8f4e32f) (direct to readers) or [SCardTransmit](https://docs.microsoft.com/en-us/windows/desktop/api/winscard/nf-winscard-scardtransmit) (to a powered card). To access low level features - if supported by the reader device - please check the specification and/or user manual of the device for further assistance.


## Reader issues debugging: macOS(X)

Create `sysreport.sh` containing the following:
```sh
#!/bin/bash

exec > sysreport.txt 2>&1
uname -a
sw_vers
/usr/sbin/system_profiler SPHardwareDataType
java -version
/usr/sbin/system_profiler SPUSBDataType
ls -lR /usr/local/libexec/SmartCardServices /usr/libexec/SmartCardServices
```

Run `bash sysreport.sh` and send the resulting `sysreport.txt`
