## Pre-requisites

* A valid TLS certificate and key, signed to point to a specific domain. 

## Set the env variables

* `P_TLS_CERT_PATH`: Path of the TLS Certificate file on the local file system.
* `P_TLS_KEY_PATH`: Path of TLS Private key file on the local file system. 

## Note

* Ensure to set the variables across all Parseable containers / services / pods. 
* Once the environment variables are set, restart the Parseable services for the changes to take effect.