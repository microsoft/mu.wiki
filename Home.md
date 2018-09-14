# Welcome to the Project Mu wiki
***
Project Mu is a modular adaptation of TianoCore's [edk2](https://github.com/tianocore/edk2) tuned for building modern devices in a scalable, maintainable, and reusable way.  Mu acknowledges that shipping a UEFI product is a collaboration between partners.  Mu provides each contributing partner a home in the tree and applies dependency validation to enforce separation of layers.  Mu is already shipping in Microsoft Surface devices as well as Windows Hyper-V release 1809.  

## Getting Started

### Project Organization

This wiki is hosted on the main repository for Project Mu, which is used as a central collection point for community interaction and documentation. The bulk of the code for the project is hosted in a number of other repositories, grouped/divided by function and dependencies. Several of these repositories are brought together by the build system to create a FW project, but we'll get into those details later. ;)

For now, an overview of the repositories and what code you'll find there...

#### Mu Basecore [[Link]](https://github.com/Microsoft/mu_basecore)

This repository is considered foundational and fundamental to Project Mu. The guiding philosophy is that this code should be one or more of the following:

* Part of the build system
* Common to any silicon architecture
* Part of the "API layer" that contains protocol and library definitions including
  * Industry Standards
  * UEFI Specifications
  * ACPI Specifications
* Part of the "PI" layer that contains driver dispatch logic, event/signaling logic, or memory management logic
  * This can also include central technologies like variable services

#### Mu Common Plus [[Link]](https://github.com/Microsoft/mu_plus)

The packages found in this repository are contributed entirely by Project Mu. They should be common to all silicon architectures and only depend on Mu Basecore. These packages provide features and functionality that are entirely optional, but may be recommended for PC platform FW.

#### Mu Tiano Plus [[Link]](https://github.com/Microsoft/mu_tiano_plus)

This repository contains only modules that were originally sourced from TianoCore. They are not essential for any particular platform, but are likely useful to many platforms. The versions contained in this repo are modified and/or improved to work with the rest of Project Mu.

## Build & Test

### Build

The central build component for Project Mu is found in Mu Basecore. It is in the UefiBuild Python module in the UefiBuild directory. The easiest way to invoke the builder for testing is the leverage the CoreBuild script located in the same directory (NOTE: This functionality is being restored to work with the new structure of Project Mu. Stay tuned for updates.)

More info to come. We hope to soon release a reference project that will provide a more concrete example of how to integrate the Project Mu build system with any UEFI project.

### Test

Project Mu testing infrastructure has a few main components:

* The MsUnitTestPkg in Mu Basecore contains all of the libraries and business logic to build a unit test app leveraging the Mu unit test framework.
* The UefiTestingPkg in Mu Common Plus contains several types of tests for existing technologies. We strive to add more all the time.
* The XmlSupportPkg in Mu Common Plus contains helper libraries for formatting test results to be viewed on host systems.

More info to come.

## Having trouble?

Skim the [FAQ](https://github.com/Microsoft/mu/wiki/FAQ)

Contact info to come.

## Release Process


## Reporting Issues

For non-security issues, use GitHub Issues

Contact info to come.

## Contributing

Refer to https://github.com/Microsoft/mu/blob/master/CONTRIBUTING.md


## License

See the [LICENSE](https://github.com/Microsoft/mu/blob/master/LICENSE) file.
