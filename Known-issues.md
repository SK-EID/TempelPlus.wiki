# Known issues of TempelPlus software

1. (TEM-90) When at first creating an unsigned container with "container" command and later adding a signature to the container with "sign" command then the signature is erroneously created without an OCSP confirmation (BES profile).
1. (TEM-64) Location of logging output can be configured from two separate configuration files: Tempelplus/Tempelplus.conf, (parameter log_file) and Tempelplus/JDigiDoc/log4j.properties (parameter log4j.appender.file.file). In order to get all the logging output, both of the configuration parameters should point to the same value. 
