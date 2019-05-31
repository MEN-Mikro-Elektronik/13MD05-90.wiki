# Configuration Management Plan for MDIS

## <MDIS_ConfRule_0001> Scope => Identification

## <MDIS_ConfRule_0002> Repo Location => SA

## <MDIS_ConfRule_0003> Repo Organisation => SA

## <MDIS_ConfRule_0004> Revision Scheme => SA

## <MDIS_ConfRule_0005> 13MD05-90 Release => deleted

A release of the package 13MD05-90 requires the following preconditions:

* All submodules shall have a released version with revision tag in the master branch.
* The build process of the package was successful for all defined environments (no errors and no warnings).
* The source is presentable and has release quality (no debug stuff, correct comments, correct header, ...).
* The master branch has a tag which represents the revision of the complete package.
* The 13MD05-90 package (including submodules) must be successfully tested and a testreport must be provided with the test results.

## <MDIS_ConfRule_0006> Submodule Release => SA, deleted

A release of a submodule requires the following preconditions:

* The documentation of the submodule is up to date.
Most Low-Level drivers and some other submodules have a Doxygen generated user documentation.
This documentation must be updated after any changes at the sources to be consistent.
* All fixes and changes in development branches are merged into the master branch.
* The source is presentable and has release quality (no debug stuff, correct comments, correct header, ...).
* The master branch has a tag which represents the revision of the submodule.

## <MDIS_ConfRule_0007> Commit Messages => SA

## <MDIS_ConfRule_0008> License and Copyright => SA


## <MDIS_ConfRule_0009> Build Folder Structure => deleted

Folder structure for build under linux shall be done by skript / git structure as described above shall be maintained.

## <MDIS_ConfRule_0010> Build Constrain => SA

## <MDIS_ConfRule_0011> Submodule Constrain => deleted

In submodules shall be never a submodul be used because of possible version conflicts.

## <MDIS_ConfRule_0012> Outdated History => SA

## <MDIS_ConfRule_0013> Readme File => SA

## <MDIS_ConfRule_0014> Binary Constrain => SA

## <MDIS_ConfRule_0015> Customer Version => SA

## <MDIS_ConfRule_0016> Coding Standard => SA

## <MDIS_ConfRule_0017> Changelog => SA

## <MDIS_ConfRule_0018> Delivery Package => SA
