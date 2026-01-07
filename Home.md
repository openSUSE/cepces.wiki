# Overview
                                                                                          
`cepces` is an application for enrolling certificates through CEP and CES. It
requires [certmonger][certmonger] to operate.
                                                                                          
Only simple deployments using Microsoft Active Directory Certificate Services
have been tested.                                                                         
                                                                                          
For more up-to-date information and further documentation, please visit the
project's home page at: https://github.com/openSUSE/cepces

It is supported on the following systems:

- [RHEL / CentOS / Fedora][redhat]
- [openSUSE Tumbleweed][opensuse]

Please see the pages regarding [[Installation]], [[Configuration]], and
[[Usage]] on how to use this application, as well as the [[Scenarios]] for
hints on how to deploy it in a hypothetical environment.

## Features

- Integrates seamlessly with [certmonger][certmonger] for automatic certificate
  renewal.
- Supports unattended certificate enrollment from a [Microsoft Windows
  Server][windowsserver] running [Active Directory Certificate Services][adcs]
  through CEP and CES.
- Multiple authentication methods supported:
  - **Kerberos (GSSAPI)** - Requires the client to be a Windows Domain Member
    with a valid Kerberos keytab
  - **Username and Password** - Allows authentication using domain credentials
  - **Certificate** - Uses client certificates for authentication
  - **Anonymous** - No authentication (for testing or specific deployments)

## Limitations

- Only works with certificate templates that can be used without manual
  intervention (i.e. no approval is required)

## Requirements

- An existing PKI with a [Microsoft Windows Server][windowsserver] as an
  issuing CA
- [certmonger][certmonger]
- [Python][python] 3.10 or later
- Dependencies specified in `pyproject.toml`, most notably:
  - [`cryptography`][python-cryptography]
  - [`requests`][python-requests]
  - [`requests_gssapi`][python-requests-gssapi]

### Optional Dependencies

For credential management and secure password storage:

- **keyutils** - Provides the `keyctl` utility for storing credentials in the
  Linux kernel keyring (recommended for production use)
- **pinentry** - Provides secure password prompting functionality. Falls back
  to `kdialog` or `zenity` if not available.

[adcs]: https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/
[certmonger]: https://pagure.io/certmonger/
[python]: https://www.python.org/
[python-cryptography]: https://pypi.org/project/cryptography/
[python-requests]: https://pypi.org/project/requests/
[python-requests-gssapi]: https://pypi.org/project/requests-gssapi/
[redhat]: https://access.redhat.com/products/red-hat-enterprise-linux
[windowsserver]: https://www.microsoft.com/windows-server/
[opensuse]: https://software.opensuse.org/package/cepces
