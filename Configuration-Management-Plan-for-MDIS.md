### <MDIS_ConfRules_0001>: 
The complete software packet MDIS shall be managed according to this plan.

### <MDIS_ConfRules_0002>: 
The location of the entire software shall be on https://github.com/MEN-Mikro-Elektronik with the top level repository 13MD05-90 and sub-modules for all low level drivers, tools and modules.

### <MDIS_ConfRules_0003>: 
Following structure shall be established or maintained:
* 13MD05-90 top level repository with revision scheme xx_yy_zz tagged in the master branch
* 	13xxxx sub-repositories of MDIS low-level drivers and other tools with revision scheme yy_zz tagged in the master branch
* 	xxxx sub-repositories of MDIS modules with revision scheme yy_zz tagged in the master branch
	
### <MDIS_ConfRules_0004>: 
Revision scheme Definition: Due to GIT does not support revisions like major.minor, the tags of GIT schall be used for this. Only the master branch shall have tags. Each release must have a tag.

Revision of 13MD05-90 (complete package) shall be xx_yy_zz
* 	xx represents MDIS 5 => 05
* 	yy represents major releases => current is 01, next would be 02
* 	zz represents feature commits

Revision of all other sub modules shall be xx_zz
* 	yy represents major releases => this is if module was reworked and completely tested with pass
* 	zz represents feature commits

### <MDIS_ConfRules_0005>: 
A release of the package 13MD05-90 requires following preconditions:
* 	All sub-modules shall have a released version with revision tag in the master branch
* 	The build process of the package was successful for all defined environments (no errors and no warnings)
* 	The source is presentable and has release quality (no debug stuff, correct comments, correct header…)
* 	functional tests for all drivers and modules are passed
* 	The master branch has a tag which represents the revision of the complete package
* 	A testreport documents this by using the MEN template

### <MDIS_ConfRules_0006>: 
A release of a sub-module requires following preconditions:
* 	All fixes and changes in development branches are merged into the master branch
* 	The source is presentable and has release quality (no debug stuff, correct comments, correct header…)
* 	The master branch has a tag which represents the revision of the sub-module

### <MDIS_ConfRules_0007>: 
Each change/commit message shall have following contents:

`R: <short description of the reason, e.g. PRxxx wrong timeout value for watchdog>`

If more reasons then

`R1: <…>`

`R2: <…>`

`…`

For each reason, a measure need to be described:

`M: <e.g. changed watchdog timeout value to 100ms>`

If more reasons then the corresponding measure shall be described

`M1: <…>`

`M2: <…>`	

It should be always a short description with link to PR/issue number, not a detailed description (details or test logs or descriptions should be in the PR/issue description).
	
### <MDIS_ConfRules_0008>: 
Each component of MDIS and related low level drivers need to be license GPL 2 or later with this header information:

> Copyright (c) 2016, MEN Mikro Elektronik GmbH
> This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 2 of the License, or (at your option) any later version.
> This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License for more details.
> You should have received a copy of the GNU General Public License along with this program.  If not, see <http://www.gnu.org/licenses/>.


### <MDIS_ConfRules_0009>: 
Folder structure for build under linux shall be done by skript / git structure as described above shall be maintained

### <MDIS_ConfRules_0010>: 
Acceptable Build of the system needs to have no errors or warnings

### <MDIS_ConfRules_0011>: 
In submodules shall be never a submodul be used because of possible version conflicts

### <MDIS_ConfRules_0012>: 
Old history entries in the files shall be removed

### <MDIS_ConfRules_0013>: 
Each repository shall have a readme which shortly describes the contents and other important informations (e.g. test tools usage, build parameters usage…)

### <MDIS_ConfRules_0014>: 
No binaries or executables shall be part of any repository

### <MDIS_ConfRules_0015>: 
Configuration of customer specific versions:

If a customer specific version is required, the corresponding sub-module shall have a customer branch with the modified functionality.

If a 13MD05-90 release with customer specific sub-modules is required, also a customer branch shall be established with identical rules as for standard edition of MDIS (testreport, release conditions, tagging, code quality…)

### <MDIS_ConfRules_0016>: 
[Linux Coding Guidelines](https://www.kernel.org/doc/html/v4.15/process/coding-style.html) shall be followed


