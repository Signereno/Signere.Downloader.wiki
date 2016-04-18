# Technical information

The service is a Windows service created with TopShelf, and installs with a install.bat file.
The service used the [Signere.no event library](https://github.com/Signereno/Signere.Events) to subscribe to document events. 

The service downloades: SDOs and PADES PDFs files and can also download metadata an save as xml og json.


The xml and json files are the serialized version of the metadata files from the Signere.Events library.




