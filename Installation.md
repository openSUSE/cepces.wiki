# Installation   
                                             
`cepces` can be installed manually by obtaining the source and installing, or by
using your distribution's package manager. This page describes the different    
strategies.                                                                               

For more up-to-date information and further documentation, please visit the
project's home page at: https://github.com/openSUSE/cepces
                                                                                          
## Requirements
                                             
`cepces` requires Python 3.10 or later and [certmonger][certmonger] to operate.
                                             
### Optional Dependencies                                                                 
                                             
For credential management and secure password storage, `cepces` can use:
                                                                                          
- **keyutils** - Provides the `keyctl` utility for storing credentials in the
  Linux kernel keyring (recommended for production use)
- **pinentry** - Provides secure password prompting functionality. Falls back to
  `kdialog` or `zenity` if not available.

## Installing on RHEL / CentOS / Fedora based distributions

RHEL, CentOS, and Fedora provide `cepces` in their repositories. Install it with:

```sh
sudo dnf install cepces-certmonger
```

This will install `cepces` along with certmonger integration.

## Installing on openSUSE based distributions

The application is provided through the [default repositories][os-tw]:

```sh
sudo zypper in cepces-certmonger
```

## Manual Installation

To install the application manually, follow these steps:

1. Obtain the latest source tarball from the [releases][releases] page.

2. Extract the source and change your working directory into the extracted
   source directory (e.g. `cepces-X.Y.Z`).

3. Install development requirements:

   ```sh
   sudo dnf install krb5-devel gcc python3-devel
   ```

4. Install `cepces`:

   ```sh
   pip3 install .
   ```

`cepces` should now be installed on your system. The Python library should be in
the system's default package location, with the following extra files outside:

- `/usr/local/etc/cepces/cepces.conf.dist`
- `/usr/local/etc/cepces/logging.conf.dist`
- `/usr/local/libexec/certmonger/cepces-submit`

5. Add the provider to `certmonger`:

   ```sh
   getcert add-ca -c cepces -e /usr/local/libexec/certmonger/cepces-submit
   ```

Please consult the [[Configuration]] page for information on how to proceed.

[certmonger]: https://pagure.io/certmonger/
[releases]: https://github.com/openSUSE/cepces/releases
[os-tw]: https://software.opensuse.org/package/cepces