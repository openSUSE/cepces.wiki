# Overview

`cepces` is an application for enrolling certificates through CEP and CES. It currently requires [certmonger][certmonger] to operate.

It is supported on the following systems:

* [Enterprise Linux 8 (RHEL 8 / Rocky / Alma)][redhat]
* [Enterprise Linux 7 (CentOS 7)][centos]
* [Fedora 24][fedora]
* [Ubuntu 16.04 (Xenial Xerus)][ubuntu]
* [openSUSE Tumbleweed][opensuse]

Please see the pages regarding [[Installation]], [[Configuration]], and [[Usage]] on how to use this application, as well as the [[Scenarios]] for hints on how to use deploy it in a hypothetical environment.

## Features

* Integrates seamlessly with [certmonger][certmonger] for automatic certificate renewal.
* Supports unattended certificate enrollment from a [Microsoft Windows Server][windowsserver] running [Active Directory Certificate Services][adcs] through CEP and CES.
* Uses Kerberos for authentication.

## Limitations

* Only works with certificate templates that can be used without manual intervention (i.e. no approval is required)
* Only Kerberos is supported for authentication
* Has only been tested with [Microsoft Windows Server 2012 R2][windowsserver]

## Requirements

* An existing PKI with a [Microsoft Windows Server][windowsserver] as an issuing CA
* certmonger 
* [Python][python] 3.3 or greater
* Dependencies specified in `requirements.txt`, most notably:
    * [`cryptography`][python-cryptography]
    * [`requests`][python-requests]
    * [`requests_gssapi`][python-requests-kerberos]

[adcs]: https://technet.microsoft.com/en-us/windowsserver/dd448615.aspx
[centos]: https://centos.org/
[certmonger]: https://fedorahosted.org/certmonger/
[fedora]: https://getfedora.org/
[python]: https://www.python.org/
[python-cryptography]: https://pypi.org/project/cryptography/
[python-requests]: https://pypi.python.org/pypi/requests/
[python-requests-gssapi]: https://pypi.org/project/requests-gssapi/
[redhat]: https://access.redhat.com/products/red-hat-enterprise-linux
[ubuntu]: http://www.ubuntu.com/
[windowsserver]: https://www.microsoft.com/windowsserver/
[opensuse]: https://software.opensuse.org/package/cepces