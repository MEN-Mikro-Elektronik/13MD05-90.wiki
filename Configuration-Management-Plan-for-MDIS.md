# Configuration Management Plan for MDIS

## <MDIS_ConfRule_0001> Scope

The complete software packet MDIS shall be managed according to this plan.

## <MDIS_ConfRule_0002> Repo Location

All MDIS repos shall be located on https://github.com/MEN-Mikro-Elektronik.

## <MDIS_ConfRule_0003> Repo Organisation

13MD05-90 shall be the top level MDIS repository that contains the complete MDIS delivery. The top level repo includes low level drivers, libraries, tools and other software modules as submodules.  
Submodules shall be named with the belonging article number (e.g. 13Y008-90) if any exist or with the name of the software module (e.g. mdis_tools_mdis_api).

## <MDIS_ConfRule_0004> Revision Scheme

Git tags with the following scheme shall be used to identify release commits in the master branch.

### 13MD05-90 repo (complete package)

Layout: ```13MD05-90_<major-rev>_<minor_rev>```

* major-rev: represents major releases (current is 01, next would be 02)
* minor-rev: represents feature release
* Example: 13MD05-90_01_21

### Submodules

Layout: ```<name>_<major-rev>_<minor_rev>```

* name: submodule name (e.g. 13M066-06)
* major-rev: represents major releases (current is 01, next would be 02)
* minor-rev: represents feature release
* Examples: 13M066-06_01_02, mdis_tools_mdis_api_01_01

## <MDIS_ConfRule_0005> 13MD05-90 Release

A release of the package 13MD05-90 requires the following preconditions:

* All submodules shall have a released version with revision tag in the master branch.
* The build process of the package was successful for all defined environments (no errors and no warnings).
* The source is presentable and has release quality (no debug stuff, correct comments, correct header, ...).
* The master branch has a tag which represents the revision of the complete package.
* The 13MD05-90 package (including submodules) must be successfully tested and a testreport must be provided with the test results.

## <MDIS_ConfRule_0006> Submodule Release

A release of a submodule requires the following preconditions:

* The documentation of the submodule is up to date.
Most Low-Level drivers and some other submodules have a Doxygen generated user documentation.
This documentation must be updated after any changes at the sources to be consistent.
* All fixes and changes in development branches are merged into the master branch.
* The source is presentable and has release quality (no debug stuff, correct comments, correct header, ...).
* The master branch has a tag which represents the revision of the submodule.

## <MDIS_ConfRule_0007> Commit Messages

Git commit messages shall be according to common git rules. Consider the following:

### First line

* Summary of the commit
* Imperative mood
* Up to maximum 50 characters
* No issue number

### Further lines

* Detailed description of the commit
* Second line must be blank
* Up to maximum 72 characters
* If the commit is related to an issue, the issue title and a link to the issue must be added and the summary of the issue should be described. The issue reference number is not sufficient because MEN plan to migrate from GitHub to GitLab.
* The detailed discription in further lines can be omitted, if the summary/first line is meaningful enough and the commit refers to none issue.

Example commit:  
```
Add F26L to mdiswiz scan script

Fix issue "MAIN_PR004032 13MD05-90 F26L missing in mdiswiz"
https://github.com/MEN-Mikro-Elektronik/13MD05-90/issues/32

This modification is neccessary to ....
```

Remark: The old R:/M: log format is outdated and deprecated.

## <MDIS_ConfRule_0008> License and Copyright

Each MDIS software module shall contain a MEN copyright note and shall be licensed under GPL 2.  

At least each .c and .h file shall contain the following license text in the header information:
```
/*
* This program is free software: you can redistribute it and/or modify
* it under the terms of the GNU General Public License as published by
* the Free Software Foundation, either version 2 of the License, or
* (at your option) any later version.
*
* This program is distributed in the hope that it will be useful,
* but WITHOUT ANY WARRANTY; without even the implied warranty of
* MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
* GNU General Public License for more details.
*
* You should have received a copy of the GNU General Public License
* along with this program.  If not, see <http://www.gnu.org/licenses/>.
*/
```

At least each .c and .h file shall contain a MEN copyright like "Copyright (c) 2018, MEN Mikro Elektronik GmbH".
~~Because the exact format of the MEN copyright note is tbd. there is currently no need to change any existing copyright.~~


## <MDIS_ConfRule_0009> Build Folder Structure

Folder structure for build under linux shall be done by skript / git structure as described above shall be maintained.

## <MDIS_ConfRule_0010> Build Constrain

Acceptable Build of the system needs to have no errors or warnings.

## <MDIS_ConfRule_0011> Submodule Constrain

In submodules shall be never a submodul be used because of possible version conflicts.

## <MDIS_ConfRule_0012> Outdated History

* Old history entries in the files shall be removed
* Old \*history.txt and \*tree.txt files shall be removed

## <MDIS_ConfRule_0013> Readme File

Each repository shall have a readme which shortly describes the contents and other important informations (e.g. test tools usage, build parameters usage…).  
The prefered format of readme files shall be markdown and the prefered name shall be "README.md".
The README.md of the 13MD05-90 repo shall list the tested Linux distributions and kernel versions.

## <MDIS_ConfRule_0014> Binary Constrain

For all included binaries of any repository, the belonging sources must be available publicly.

## <MDIS_ConfRule_0015> Customer Version

If a customer specific MDIS version is required, a customer specific branch shall be created in the 13MD05-90 repo. If the customer specific modifications affects any submodule, then for each affected submodule a customer specific branch shall be created.

For customer specific releases, all MDIS_ConfRules_XXXX must be considered, with the following exceptions:

* The customer specific release shall only be stored in a customer specific branch but not in the master branch.
* The customer specific release must be tagged with a tag that indicates a custom specific release (e.g. no_mmod_01_01).

Note: Consider for choosing a branch and tag name for a customer specific version, that the branches and tags are publicly visible but the customer may not want to be named.

## <MDIS_ConfRule_0016> Coding Standard

For all added or modified source code, the *MEN Guideline for C programming* version 5.0 must be considered.

## <MDIS_ConfRule_0017> Changelog

Each 13MD05-90 release must include a changelog according to *MEN Standard for Changelogs MEN_S000049_en* version 1.0.

## <MDIS_ConfRule_0018> Delivery Package

A delivery package shall be provided for each 13MD05-90 release.

The package shall:

* Contain the complete MDIS delivery including all submodule content
* Provided as compresses tar archive
* Named 13MD05-90_\<major-rev\>_\<minor_rev\>.tar.gz
* Publicly downloadable from https://github.com/MEN-Mikro-Elektronik/13MD05-90/releases
