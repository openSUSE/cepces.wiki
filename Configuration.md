# Configuration

Once the application is installed, there are two configuration files that need to be modified in order for certificate enrollment to function properly.

Both configuration files should be located in `/etc/cepces` or, if you installed manually, in `/usr/local/etc/cepces`. In the latter case, these files also have an extra suffix of `.dist`. In this case, remove the suffix by renaming the files, or make copies of them without the suffix (i.e. `cepces.conf.dist` should be named `cepces.conf`, and `cepces-submit.conf.dist` should be named `cepces-submit.conf`).

## cepces.conf

This is the main configuration file. It is fairly small and only requires two settings to be changed (`endpoint` and `cas`).

`endpoint` should be set to the CEP endpoint. The default should be sane enough, with the exception of the host name which has to be modified to suit your needs.

`cas` should point to a directory containing all CA certificates in your chain (if the version of the python-requests package is recent enough), or preferably a bundle file containing all CA certificates in the chain.

## cepces-submit.conf

This configuration file is used by the certmonger helper. The defaults should be sane enough, with the exception of `KINIT_REALM`. If no default realm is set in `/etc/krb5.conf`, this value has to be set in `cepces-submit.conf`, or the application may fail when obtaining a ticket-granting ticket (TGT).

All required configuration should now be complete. Please consult the [[Usage]] page for information on how to proceed.