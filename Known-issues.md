# Known issues of TempelPlus software

1. (TEM-90) When at first creating an unsigned container with "container" command and later adding a signature to the container with "sign" command then the signature is erroneously created without an OCSP confirmation (BES profile). Fixed in development, see https://github.com/sertkeskus/TempelPlus/commit/2b5ae63da659379091fd7ea1d0590d4d35ffc5fe  
1. (TEM-64) Location of logging output can be configured from two separate configuration files: Tempelplus/Tempelplus.conf, (parameter log_file) and Tempelplus/JDigiDoc/log4j.properties (parameter log4j.appender.file.file). In order to get all the logging output, both of the configuration parameters should point to the same value. 
1. (TEM-93) Creating an unsigned container with "container" command fails if the data file to be added to the container doesn't have a file extension (i.e. doesn't contain a '.' symbol in its name). 
1. (TEM-35) When using the "extract" command with optional "-verify" parameter (i.e. data file extraction should be done only if the container’s signature is valid) then extraction is done also in case of unsigned containers that do not have any signatures. 
1. 