# Known issues of TempelPlus software

## Operations with DDOC and BDOC signatures
1. (TEM-90) When at first creating an unsigned container with "container" command and later adding a signature to the container with "sign" command then the signature is erroneously created without an OCSP confirmation (BES profile). Fixed in development, see https://github.com/sertkeskus/TempelPlus/commit/2b5ae63da659379091fd7ea1d0590d4d35ffc5fe  
1. (TEM-93) Creating an unsigned container with "container" command fails if the data file to be added to the container doesn't have a file extension (i.e. doesn't contain a '.' symbol in its name). 
1. (TEM-35) When using the "extract" command with optional "-verify" parameter (i.e. data file extraction should be done only if the container’s signature is valid) then extraction is done also in case of unsigned containers that do not have any signatures. 
1. (TEM-84) Modifying digitally signed documents (creating new documents, adding/removing signatures) in old SK-XML 1.0, DIGIDOC-XML 1.1 and DIGIDOC-XML 1.2 formats is not supported.
1. (TEM-41) Signing large files (>20Mb) is not supported. 
1. (TEM-27) The "extract" command does not work without specifying the output folder. 

## Encryption & decryption operations
1. (TEM-88) Decrypting CDOC documents created with DigiDoc3 Crypto v3.9 desktop application fails as the temporary intermediary DDOC containers used by DigiDoc3 Crypto v3.9 are in incorrect format. 
1. (TEM-89) Decryption of CDOC files that have been created without using a temporary intermediate DDOC container (the default encryption mechanism used in DigiDoc3 Crypto desktop application since v3.10) is not supported. 
1. (TEM-34) When decrypting in follow mode then the last file that is processed remains bound with the TempelPlus session, i.e. the last decryption result cannot be deleted from the output folder (but can be copied) until TempelPlus is terminated or a new file in the queue is taken for processing. 
1. (TEM-17) Tempelplus may sometimes fail when decrypting a CDOC container where the initial encrypted data file is an empty file. 

## General
1. (TEM-92) When using the "-follow" parameter in case of a folder where TempelPlus has read only rights then the application will end up in a continous loop (as deleting the input file is not possible).
1. (TEM-18) When an error situation is detected while using the "-follow" mode with commands other than "sign" and "extract" then follow mode is terminated and the error is returned to the user. In case of "sign" and "extract" commands, the erroneous file is saved to a separate folder and the process is continued with the next input file. 
1. (TEM-64) Location of logging output can be configured from two separate configuration files: Tempelplus/Tempelplus.conf, (parameter log_file) and Tempelplus/JDigiDoc/log4j.properties (parameter log4j.appender.file.file). In order to get all the logging output, both of the configuration parameters should point to the same value. 
1. (TEM-91, TEM-38) In case of some environments (e.g. Windows server 2008 R2), reading the TempelPlus configuration settings may fail, causing NullpointerException to be thrown (at Tempelplus.readConfig(Tempelplus.java:523)). Workaround is to always use the "-config /some/path/TempelPlus.conf" parameter pointing to the TempelPlus.conf file's location.
1. (TEM-87) TempelPlus doesn't support using certificates which have '\' (backslash) characters in the CN field's value. 
1. (TEM-81) Installation process of a new TempelPlus version overwrites previous version of TempelPlus.conf file, including possible modifications made by the user. 
1. (TEM-70) TempelPlus supports specifying the location of configuration file with command line parameter "-config /some/path/TempelPlus.conf". However, this functionality is not documented in the TempelPlus User Manual. 
1. (TEM-33) Using mapped network drives as input or output folder locations is not supported (e.g. in case of Windows operating systems and Samba file servers).
1. (TEM-46) Uninstallation of TempelPlus requires Java to be installed in the system. 
1. (TEM-40) In case of the TempelPlus automated tests, the testCleanUp() function does not delete all the additional files from TestData directory that were created when running the tests. 
1. (TEM-22, TEM-29) Test case no 38 of TempelPlus automated tests may never terminate (due to using the follow mode). 
