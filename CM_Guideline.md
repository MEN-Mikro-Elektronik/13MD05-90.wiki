# Guideline for SW Configuration Management (SW-CM)

This guideline describes how to use the Version Control System **Git** and the Repository Management System **GitLab** for SW development at *duagon Germany*. It defines the SW configuration management roles and worksflows.  

Notes:

* The term **SW development** includes also IC/FPGA development!
* **SW-EC** stands for SW Export Control and must be considered in some SW-CM tasks (explicitely noted in this document). For more informations about SW-EC, see related *duagon Germany* Standard *MEN_S000077_en* or Wiki https://wiki.dev.men.de/menwiki/doku.php?id=dev:sw:export_control:start.

If there are any questions or remarks regarding this guideline, please contact the SW-CM Workgroup, which is maintaining this guideline: SW-Code-Management@duagon.com

# Git Setup
## Git Installation
It is recommended to use a recent git version (at least version 2.22).
See https://en.wikipedia.org/wiki/Git#History for the current maintained git versions.

For specific projects (especially safety related), other fixed versions may be used. In that case, please refer to the CMP (Configuration Management Plan) of the product.

**Windows**

Git can be installed from the Matrix42 Software Depot. Open the software depot by right click on the Matrix42 software depot symbol and select the Git package.

**Linux**

If not already installed, install the current git version with the installer of your distribution (apt-get, yum, zypper etc.).

For further details and installation resources, see https://git-scm.com/

## Mandatory Git Configuration
Before using git, your installation shall be setup properly by performing the steps listed within this chapter. This basic configuration is done via **command line** interface.

### Basic Git Configuration
| Action                               | Command                                                     | Notes                                |
| ------------------------------------ | :---------------------------------------------------------- | ------------------------------------ |
| Configure username                   | `$ git config --global user.name "Doe,John"`                | Enter your first and last name here. |
| Configure email address              | `$ git config --global user.email "john.doe@duagon.com"` | Enter your email address here.       |
| View all configured settings         | `$git config --list`                                        |       |

For further customization, useful aliases or git tips & tricks visit the official [git documentation](https://git-scm.com/doc) or [git_advanced.txt](resources/git_advanced.txt).

### Setup SSH Access
For reasons of security, it is recommended to use ssh for authentication. The first thing that needs to be done is the creation of an ssh key pair (private/public).

From git bash, run this command:
`$ ssh-keygen.exe -t rsa -C "john.doe@men.de"`

Firstly you will be prompted to give a location, where the generated keys are to be stored. The generated keys are stored in a file each: "id_rsa.pub" (public key) / id_rsa (private key).
Secondly you will be prompted to give a pass-phrase.

Alternatively, putty can also be used to create an SSH key pair.

**Important:** 

**1. You should treat your private key as if it were a file that contains a very important password. Do not store your private key(s) on a public location!**

**2. It is recommended to use a pass-phrase for your ssh-key (two factor authentication).**

When using a web UI (like GitLab, GitHub or bitBucket), you then need to add your **public** key to your user account. Refer to the appendix for more information.

# Git Usage
This chapter does not give a description of the git commands and their general usage. It lists best practices and details about the specific usage of Git at *duagon Germany*.  
In order to understand and learn the basic concept of git, visit https://git-scm.com/. A command reference is also given at this location.

## Git ignore files
You can explicitly ignore files in your local repository so that they are not listed as untracked files and you don't have to stash or delete them. Therefore a `.gitignore` file lies besides the `.git` folder and it can list any file or folder (even subfolders) which shall be ignored. The `.gitignore` file itself shall be checked in with the rest of the repository contents.

**Example .gitignore file**  

```tcl
# +---------------------------------------------------------------------------+
# | general ignore setup                                                      |
# +---------------------------------------------------------------------------+
# ignore temporary files from editor
*.bak
*.elc
*.swp
*.s
*.tmp
*.vhd.~y.yy~
*.vhd.~

# ignore editor configuration settings
Session.vim
tags

# ignore CVS directories if present
/**/CVS

# ignore all files in simulator work
Simulation/work/

# ignore Riviera-PRO files
Simulation/library.cfg
Simulation/work.acdb
Simulation/dataset.asdb

# ignore ModelSim files
*.wlf
Simulation/modelsim.ini

# ignore all compiled simulation libraries
Simulation/altera/
[...]

# ignore all files in synthesis database folders
Synthesis/db/
Synthesis/incremental_db/

# +---------------------------------------------------------------------------+
# | project specific ignore setup                                             |
# +---------------------------------------------------------------------------+
# add all your specific ignores here
```

## Git attributes file
Git allows you to specify certain attributes for files which are listed in a `.gitattributes` file. For FPGA designs it shall be used to denote binary programming files which shall not be touched by Git in any way (e.g. line endings). Files declared as binary will be default be discarded from `git show` and `git diff`.

**Example .gitattributes file**

```tcl
# +---------------------------------------------------------------------------+
# | general attributes setup                                                  |
# +---------------------------------------------------------------------------+
*.rbf binary
# add other settings here
```

## Git LFS
Git LFS (large file storage) allows storage of large files such as graphics ressources in a location outside the repository.
This may significantly speed up git operations such as clone.
GitLab supports LFS.
More information on the topic can be found here:
https://docs.gitlab.com/ee/topics/git/lfs/
https://git-lfs.github.com/

## Git commit message layout
A well-crafted Git commit message is the best way to communicate context about a change to fellow developers. A diff will tell you _what_ changed, but only the commit message can properly tell you _why_. Well formatted commit messages also greatly increase the effectiveness of certain git commands related to history browsing, e.g. `blame`, `revert`, `rebase`, `log`, `shortlog`.
> Re-establishing the context of a piece of code is wasteful. We can't avoid it completely, so our efforts should go to reducing it [as much] as possible (Peter Hutterer).

### The seven rules of a great Git commit message
There are seven rules which are considered best practice when it comes to commit messages:

1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how

Rule 1:  
Commands like `shortlog` or `log --oneline` will just show the subject line but can't work properly if the blank line is ommitted. Sometimes there is no need for a body because the change is so small that a subject line is sufficient.

Rule 2:  
50 characters should be enough to summarize the change and it is designed to be short for commands like `shortlog` or `log --oneline`. Even more authors shall think about the most concise way to explain what's going on.  
**Tip:** If you're having a hard time summarizing your changes then you might be committing too many changes at once. Try to split them into seperate commits.

Rule 3:  
Begin all subject lines with a capital letter.

Rule 4:  
Omit trailing punctuation in subject lines because it is unnecessary and space is precious.

Rule 5:  
This means that you are supposed to write your messages as if you would give a command or instruction. You can relax this restriction when you write the body of the commit message!  
**Tip:** A properly formed Git commit subject line should always be able to complete the following sentence: If applied, this commit will \<your subject line\>, e.g. "If applied, this commit will refactor subsystem X for readability"

Rule 6:  
Git never wraps text automatically. The recommendation is 72 characters because Git then can indent the commit message while still keeping it within 80 charakters.  
`git log` for example indents the commit message contents to distinguish it from commit SHA1 number, author and date.

Rule 7:  
Code changes can be diffed easily and code explanations are typically done by code comments. Therefore it is worth focusing on clearly explaining the reasons for the change, the way things worked before the change and what was wrong with that as well as how the code works now and why you decided to solve it the way you did. And don't assume that a reviewer understands what the original problem was, so explain it in more detail. It shall be possible to understand the reason for a change without reading bug tickets thus commit messages shall be fully self-contained. If the code being changed still has future scope for improvements or any known limitations then mention these in the commit message. This even demonstrates that a broader picture has been considered and what tradeoffs have been done in terms of short term goals vs. long term wishes. Furthermore don't include patch set-specific comments because they will be irrelevant after the changes have been merged. Instead describe what changed between patch sets.


### Example Git commit message

    Summarize changes in around 50 characters or less
    
    More detailed explanatory text, if necessary. Wrap it to about 72
    characters or so. In some contexts, the first line is treated as the
    subject of the commit and the rest of the text as the body. The
    blank line separating the summary from the body is critical (unless
    you omit the body entirely); various tools like `log`, `shortlog`
    and `rebase` can get confused if you run the two together.
    
    Explain the problem that this commit is solving. Focus on why you
    are making this change as opposed to how (the code explains that).
    Are there side effects or other unintuitive consequences of this
    change? Here's the place to explain them.
    
    Further paragraphs come after blank lines.
    
     - Bullet points are okay, too
    
     - Typically a hyphen (-) or asterisk (*) is used for the bullet, preceded
       by a single space, with blank lines in between, but conventions
       vary here
    
    Put references to issue tracker items at the bottom, like this:
    
    Resolves: #123
    See also: #456, #789, MAIN_PR000012

**More information:**
This chapter was mainly inspired by this article: https://chris.beams.io/posts/git-commit/ and https://wiki.openstack.org/wiki/GitCommitMessages#Information\_in\_commit\_messages. You can see some examples on good practice and bad practice for commit messages there.

## Submodule Usage

### General

It often happens that while working on one project, you need to use another project from within it. Perhaps it's library that a third party developed or that you're developing separately and using in multiple parent projects. A common issue arises in these scenarios: you want to be able to treat the two projects as separate yet still be able to use one from within the other.

Another scenario: You would like to share some C header files from different projects.

Git addresses these issues using submodules. Submodules allow you to keep a Git repository as a subdirectory of another Git repository. This lets you clone another repository into your project and keep your commits separate.

### Working with Submodules

If submodules are used, they shall be defined using **relative** paths only.

So instead of using

    git submodule add -b master
    https://swdev-git1.dev.men.de/IC16AF31-00/16af31-00_src.git
use  

    git submodule add -b master ../../IC16AF31-00/16af31-00_src.git

If you checkout an existing project which uses submodules, you can fetch the submodule contents right away

    git clone --recurse-submodules <URL>

Submodules are defined in the .gitmodules file of a repository.

**Example .gitmodules:**

    [submodule "dev/FSOE_MST/13y035-06-fsoe_hdlr_src"]
    	path = dev/FSOE_MST/13y035-06-fsoe_hdlr_src
    	url = ../../d13y035-06/13y035-06-fsoe_hdlr_src.git
    [submodule "tools/Doxygen/template"]
    	path = tools/Doxygen/template
    	url = ../../men/doxygen_template.git

**More information:**

https://git-scm.com/book/en/v2/Git-Tools-Submodules

### Searching for Submodules

If you have a project which uses one or more submodules and you need to make a change to one of the submodules, it may be interesting to know which other projects also include the corresponding submodule. This is important because this project may need to be updated too or the planned change must not be applied to that project. Another case could be, that you would like to move a project and want to check if the project is used as a submodule by another project. So, moving it would cause problems.

For these scenarios a tool was implemented to search our internal GitLab server (currently swdev-git1.dev.men.de) for projects which include a given (Submodule-)Project as a submodule. Search is done on all projects on the server, in their default branch (normally master). Additionally, the version (hash) in which the submodule is included by the project is listed. The tool is installed and pre-configured on SWSERVER1. To use the tool just login to SWSERVER1 via ssh with your own account.
The following shows how the tool is called:
    
    GitLabSubmoduleSearch <project_name>

      <project_name>: Name of submodule (project/repo) to search for

    OR

    GitLabSubmoduleSearch --listall

    Lists all projects which include submodules
    
As shown above the tool can also be used to generate a list of all projects on the server which include submodules. In this mode the projects are listed together with their submodules. Additionally, the version (hash) in which each submodule is include in the project is printed out. This call is automatically done on SWSERVER1 on a daily basis. The output is stored on SWSERVER1 in the following location:

`/disc/GitLab/list_of_all_submodules.txt`

The date and time when the list was created can be found in the list header.

## Merging Branches
Git offers several ways to merge commits from one branch into another. Please read the Git documentation about merge and rebase with its many options.

The right merge strategy depends on the used git workflow and what you want to achieve. Here are some general rules to follow.

In this paragraph, we use the terms:

- *source branch* and *target branch*,
  which reflects the merge from one branch into another (*source*-->*target*).
- *base branch*,
  which is the branch that was the current branch at the time  when we created a new branch.  
  *Note: The base branch could be the target branch, but does not have to be.*  
  *Note: In reality, there is no such thing in Git as a base branch of a branch. Instead, there is only a current commit, which Git calls the tip of the branch.*

### Prepare the Merge with Rebase

Rebasing is re-basing, that is, choosing a new base (parent commit) for a tree by replaying your commits on top of the new base. This results in a cleaner, linear and simplified history.

**Attention: Once you have pushed commits, you should not rebase them later on.**
The reason why this is important, is that other people might pull in your commits and base their work on your contribution to the code base, and if you later on decide to move that content from one place to another (rebase it) and push those changes, then other people will get problems and have to rebase their code.

**Rebase your source branch:**

1. Update your local *base branch* with the the newest commits from origin.
2. Rebase your local *source branch* (replay your commits on top of the newest commits of the *base branch* (`git rebase`).
3. Provide your *source branch* to the person who is responsible for the source-->target merge (e.g. push the *source branch* to origin).

### Squash Merge

This provides a clean repository history by avoiding unnecessary commits in the *target branch* by squashing all commits of the *source branch* into a single, meaningful commit.

**Could be used for temporarily *source branches* (feature, hotfix, release):**

* feature --> development
* hotfix --> development
* hotfix --> release
* hotfix --> master
* release --> master

**Could be used for long-term *source branches* (development):**

- development --> release
- development --> master

**Squash Merge:**

1. Use a squash merge (`git merge --squash`) to add all changes from the *source branch* to the staging area of the *target branch*.
2. Perform a single commit with a meaningful message for all changes stored in the staging area.
3. Push the *target branch* to origin.
4. For long-term *source branches* it is important to merge the target branch back to the *source branch* after a squash merge. (This needs to be done to join up the histories of both branches again, because a squash merge doesn't do this automatically.)
5. For long-term *source branches* push the source branch to origin.

The command sequence is shown below:

    git checkout <target>
    git merge --squash <source>
    git commit
    git push origin <target>
    git checkout <source>
    git merge <target>
    git push origin <source>

### Explicit Merge (aka non fast-forward)

This provides a great traceability and context on the *source branch* being merged. It avoids losing information about the historical existence of the *source branch* and groups together all commits to a single merge commit with two parents.

**Could be used  for long-term *source branches* (development):**

- development --> release

- development --> master

**Non fast-forward Merge:**

1. Use an explicit merge (`git merge --no-ff`) to create a new commit object, even if the merge could be performed fast-forward. The commit object stores the two parents involved in the merge.
2. Provide a meaningful commit message for the merge commit.
3. Push the *target branch* to origin.

## Git Tags
Only annotated tags shall be used. They contain the following information:

- Who created the tag.
- When the Tag was created.
- Additional information can be given in the annotation.

Additionally, git describe works properly on annotated tags - leightweight tags causes a strange representation when using this command.

For safety developments, signing a tag should be considered.

**Release Tag**

The following convention should be used for release tags, if no other tags already exist or if it is applicable:

``<project/repo-name>_<MM>_<mm>``

MM = Major revision number
mm = Minor revision number

Example:
Revision 1.12 of the A021 U-boot gets tagged `14A021-00_01_12` and the resulting binary programming file is `14A021-00_01_12.bin`.

**For repos with existing tags, it may be necessary to stick to the naming scheme already in use in order to be consistent.**

**Beta Tag**

A beta tag has the same layout as the release tag of the next release, plus the suffix `_b<1..9>`, example: `14A021-00_01_12_b1`

# GitLab Usage

This section describes the basic GitLab server structure we use, basic GitLab terms/functionality and defines conventions for the GitLab usage. It also explains how to use the GitLab WebUI for our daily work.

## GitLab Terminology

* **GitLab Project**: May comprises repository, issues, wiki, users and permissions.

* **GitLab Group**: A collection of subgroups, projects and users with permissions. GitLab groups resides at the top level of the GitLab tree.

* **GitLab Subgroup**: A collection of projects and users with permissions. GitLab Subgroups resides beneath a GitLab group or other subgroup.

* **GitLab Namespace**: Unique name and URL for:
  * User:
    <gitlab-server>/<user-name>
    e.g. https://swdev-git1.dev.men.de/DPfeuffer
    Note: A user namespace can only contain projects but no subgroups.
  
  * Group:
    <gitlab-server>/<group-name>
    e.g. https://swdev-git1.dev.men.de/f14f229
  
  * Subgroup:
    <gitlab-server>/<group-name>/<subgroup-name>
    e.g. https://swdev-git1.dev.men.de/tools/docker
  
* **GitLab Project Slug**: The last part of an URL that references to a GitLab project:
  <gitlab-server>/.../<project-slug>
  e.g. swdev-git1.dev.men.de/f14f229/**14f229**


## Git Servers used by *duagon Germany*

| Server     | WebUI URL                               | Description               | Usage                                                        |
| ---------- | --------------------------------------- | ------------------------- | ------------------------------------------------------------ |
| swdev-git1 | https://swdev-git1.dev.men.de/          | Internal SW GitLab Server | SW Development                                               |
| men-git1   | https://men-git1.intra.men.de/          | Internal NPI GitLabServer | NPI Software                                                 |
| GitLab.com | https://gitlab.com/duagon               | External GitLab Server    | External accessible Git repos (e.g. mirrored from *swdev-git1*) |
| GitHub.com | https://github.com/MEN-Mikro-Elektronik | External GitHub Server    | External accessible Git repos (deprecated/EOL)               |

***GitLab.com* Notes**:

* In the future, the *GitLab.com* server shall be used to provide access to git repos from third parties (customers, contributors) either by storing repos there or by mirroring content from *swdev-git1*. For details see chapter GitLab Mirroring.
* For the content provided from *duagon Germany* we use currently the group duagon (URL: https://gitlab.com/duagon). However, the name *men* shall be ommitted in the future so we have to think about using another group name.

***GitHub.com* Notes**:

* In the future, the *GitHub.com* server shall be no longer used. The MDIS content shall be moved to *swdev-git1* and from there mirrored to *GitLab.com* OR the content shall be moved to *GitLab.com*.

### GitLab User Groups

GitLab User Groups are used to group users together. A GitLab User Group are just an ordinary GitLab group with several users, but mostly without any GitLab project.

We use the following GitLab User Groups for *swdev-git1* and *GitLab.com*:

* Location specific user groups, according this schema:

  \<company indication\>-\<role\>
  The acronyms of the table under chapter *GitLab.com Account Rules* will be used as company indication. Currently, only the following user groups are defined:

  - NBG-Developers : SW developers of *duagon Germany*
  - DTK-Developers : SW developers of *duagon Swizerland*
  - MAD-Developers: SW developers of *duagon Spain*
  - GLD-Developers: SW developers of *duagon Gaillard*

  Note the old **IntDevelopers** group at *swdev-git*1 is deprecated and will be replaced by the group NBG-Developers.

* User groups for external companies, according this schema:

  EXT-\<company name\>

  **Example**

  Company: SafeinTrain GmbH  

  Name of user group: EXT-SafeInTrain

### *GitLab.com* Account Rules

*GitLab.com* account names of duagon employees shall be named according this schema:

\<company indication\>-\<first letter of first name\>\<surname\>

All lower case!

The following *Legal Entity Acronyms* (defined in d-044590-064336) shall be used as company indication:

| Company                          | BU                   | Land        | Location       | Acronym |
| -------------------------------- | -------------------- | ----------- | -------------- | ------- |
| MEN Mikro Elektronik GmbH        | Computing Systems    | Germany     | Nuremberg      | NBG/nbg |
| duagon AG                        | Network & Control    | Switzerland | Dietikon       | DTK/dtk |
| ToR Madrid                       | Engineering Services | Spain       | Madrid         | MAD/mad |
| MEN Gaillard                     |                      | France      | Gaillard       | GLD/gld |
| duagon India Pvt Ltd             |                      | India       | New Dehli      | DEL/del |
| duagon International GmbH        |                      | China       | Shanghai       | SHN/shn |
| OEM Technology Solutions Pty Ltd |                      | Australia   | Sydney         | SYD/syd |
| MEN Micro, Inc.                  |                      | USA         | Blue Bell Pike | BBL/bbl |

These accounts shall be company related accounts with e-mail address *@duagon.com but no private accounts!

**Example**

Dieter Pfeuffer from BU-CS Germany:

GitLab User: **nbg-dpfeuffer**

E-Mail Address: dieter.pfeuffer@duagon.com


## GitLab Permissions

### Role Permissions

Overview of basic role permissions:

* GitLab provides five role permissions (*Guest*, *Reporter*, *Developer*, *Maintainer*, *Owner*).
* Normally, members of *NBG-Developers* (or the user group itself) will be added with *Maintainer* role permission to projects/subgroups.
* Per default, only a *Maintainer* and *Owner* can:
  * create (sub)groups
  * push to protected branches
* Per default, *Developer*, *Maintainer* and *Owner* can:
  * create projects
  * create branches
  * create and operate merge requests
  * push to unprotected branches
* A user with *Maintainer* role permission who creates a new subgroup will get *Owner* role permission for the new created subgroup. This does not apply to newly created projects.

For a detailed description of permissions, see https://docs.gitlab.com/ee/user/permissions.html#permissions.

### Permission Inheritance

GitLab inherits members/(sub)goups in the following manner:

* All **members** with access to a (sub)group (=parent group) **are inherited** by the child (sub)group/project below it with the same role permission.
* All **user (sub)groups** with access to a (sub)group (=parent group) **are NOT inherited** by the child (sub)group/project below it.
* Inherited members can not be removed from a (sub)group/project nor their role permission can be changed.
  => Only direct members of a  (sub)group/project can be removed or their role permissions be changed.

### *swdev-git1* Standard Users

For a consistent structure, standard users (e.g. NBG-Developers) have restricted rights to create projects and (sub)groups:

* No groups can be created at top level.
* Technically, projects can be created at top level by a standard user,
  however **this is not desired, please don't do it!**
* Projects and subgroups can only be created within subgroups where the standard user is a direct or inherited member or belongs to a direct added user group.
* Normally, standard users have *maintainer* role permission in projects/subgroups.

### *swdev-git1* Administrators

* Administrators have the rights to create projects and (sub)groups at any location, however nobody shall create any project at top level.
* All members of the SW Config Management work group from development department have administrator rights.

## GitLab Structure
We are currently restructuring the content on *swdev-git1* to improve the usability. In the past, many content was migrated from our old Bitbucket Git server as it was, other content was added without clear regulations how to do it properly. This led to a confusing structure in which it was difficult to find one's way around.

### *swdev-git1* Restructuring Rules

1. In the long term, it would be nice to have all old content moved into the new structure under the ***Project*** group (for details of the structure see below) but because of the large number of projects, there is no plan to do this immediately.

2. Anyone can move their projects into the new structure when they make changes to a project.

3. Before a repo is moved, it must be checked whether it is used as a submodule.

4. You have two possibilities to change the location of a submodule repo, but in any case all references to the submodule must be adapted to the new submodule repo location!

   **a) Move the submodule repo to a new location:**
   Caution: Checking out older commits from a parent repo of the submodule can lead to problems if the submodule no longer exists in the old location!
   OR

   **b) Make the submodule repo read-only and store a copy of it in the new structure:**
   To set a project read-only, use the GitLab archieve functionality:
   *Settings --> General --> Advanced --> Archive project*
   This causes the project to be marked with the red note *Archived project! Repository and other project resources are read-only* and the project is hidden from search.

### Structure Rules

1. All (sub)groups and projects which are uncritical according to SW-EC, shall be created with the visibility level *internal* (or *private* if it is just for you).
   **Critical SW according SW-EC must not be stored in projects with the visibility level *internal* to prevent unouthorized access!**
2. The *NBG-Developers* user group shall be invited as *Maintainer* to all subgroups below a certain structure subgroup level to allow the creation of subgroups beneth this subgroup level. This user group will not be assigned above this subgroup level to keep the structure consistent.
3. Observe the descriptions of the subgroups for their intented use!
4. **If you need a new subgroup, please send an e-mail to SW-Config-Management@duagon.com with the following group details:**
   - Group name
   - Group description
   - Group avatar
     Note: See chapter *How To Create a GitLab Group* for more information about these group details!

5. All user groups shall be created below the ***User*** group.
6. All GitLab projects (repos) shall be created under the ***Project*** tree within a suitable subgroup. Existing subgroups shall be used (if suitable).
7. All general, not SW product specific content shall reside under the ***Project/General*** tree. The following subgroups are already defined:
   * ***Project/General/Tools/***(*USB*, *Network*, *Memory*, ...):
     Tools for querying, configuring, testing HW-related interfaces/devices.
   * ***Project/General/DevOps/***(CfgMgmt, Playground, ...):
     DevOps stuff (this CM guideline and other config management things, CI tools, ...).
   * ***Project/General/Templates/***(C, Icons, ...):
     Templates for programmers.

8. All SW product specific content shall reside in a SW product specific article subgroup within the corresponding article base number subgroup.  Example: ***Project/13/13Y061-90***

   Note: In the past, we used a SW product specific key as prefix (e.g. *L* for Linux) in the subgroup name (e.g. *L13Y062-90*). The prefix was introduced for structuring under *Bitbucket* where no hierarchies were possible. For new subgroups, the prefix should no longer be used! For old subgroups, the table of keys can be found in the appendix.

**If you have doubts where to store your GitLab Projects/Subgroups, please ask SW-Config-Management@duagon.com for assistance!**

### Conventions for GitLab (Sub)Groups

* The GitLab (sub)group name:
  * shall beginn with an uppercase letter (or a number)
  * shall be uppercase for article and abbrevation names (e.g. *13Y061-90*, FPGA)
  * may contain upercases as word seperator (e.g. *DevOps*)
  * must not contain any blanks
* Each (sub)group shall have a meaningful description.
* If suitable, a (sub)group should have a meaningful avatar. Observe the rights of use!
  Note: https://uxwing.com/ Provides icons free to download and use in personal and commercial projects without any attribution.

### Conventions for GitLab Projects

* The GitLab project name:
  * shall be lower case
  * must not contain any blanks
  * shall be an individual name that reflects the content of the repo (e.g. ***eeprod***)
    OR
    shall repeat the name of the subgroup, but lower case (e.g. ***13z196-90*** in subgroup *13Z196-90*)
  * can be suffixed with further keywords (e.g. *16z139-00**_src***, *16z139-00**_tb***) 
* The project slug shall not be manually modified (take over the automatically created entry)
* Each project shall have a meaningful description.

### Conventions for Git Repos

* A SW project can comprise multiple repos. However, for smaller projects it is legit to have a single repo hosting all content.
* Re-usable code should be stored in a seperate repo and included as a [submodule](#Submodule-Usage).
* The MEN standard for Configuration Management Plans "MEN_S000032_en.docx" gives proposals for repository structures.

## HowTo Create a GitLab (Sub)Group

**1. Open the new (sub)group page**

a) For new **group**:
Note: You require special rights for creating groups in GitLab (see above).

* View groups (*GitLab* -> *Groups* -> *Explore Groups*)
* Press the *New group* button

b) For new **subgroup**:
* Navigate into group
* Pull-down *New project* then select and press *New subgroup* button

**2. Fill in the new group page**

- Group name: Specify name according chapter *Conventions for GitLab (Sub)Groups*
- Group URL: Take over automatically created entry
- Group description: Specify a meaningful description for the group
- Group avatar: Provide a meaningful picture, related to the group. Observe the rights of use!
- Visibility Level:
  - *Internal* for uncritical SW according SW-EC
  - ***Private* for critical SW according SW-EC**
- Press *Create group* button

**3. Add NBG-Developers to the new created group**

- Open *Members* configuration page from the new created group
- Switch to *Invite group* tab
- Specify *NBG-Developers* in the *Select a group to invite* field
- Specify *Maintainer* as *Max access level*
- Press *Invite* button

## HowTo Create a GitLab Project

**1. Open the new project page**

* Navigate to the group to which the project should belong
* Press *New project* button

**2. Fill in the new project page**

- Project name: Specify name according chapter *Conventions for GitLab Projects* above
- Project URL: Take over default entry
- Project slug: Take over automatically created entry
- Project description: Specify a meaningful description for the project
- Visibility Level:
  - *Internal* for uncritical SW according SW-EC
  - ***Private* for critical SW according SW-EC**
- Press *Create project* button

## GitLab Merge Requests

A Merge Request (*MR*) is a *request* to *merge* one branch into another.

This section describes just the used MR handling at *duagon Germany*. For a detailed description of MRs, please refer to https://docs.gitlab.com/ee/user/project/merge_requests/getting_started.html .

### Nomenklatur

* Source Branch: The branch you added your changes into.
* Target Branch: The branch you request to merge your changes into.

 ### HowTo submit a Merge Request

**Prerequisites**

- [x] Your Source Branch is ready (all changes commited, branch pushed) for a merge into the Target branch
- [x] You have the permissions to initiate a MR

**1. Initiate the MR**

* From the WebUI, navigate to your Source Branch and press the "Create merge request" button

**2. Fill out the MR form**

* Adjust Source/Target Branch if necessary
* Title
* Description
* Assignee
* Merge options: Delete source branch when merge request is accepted.

**3. Submit the MR**

* Press *Submit merge request* button

Note: An e-mail will be sent to the assignee about the open merge request. 

### HowTo process a Merge Request

The open MRs assigned to you are shown in your *Merge request* list and *To-Do list*.  

**Prerequisites**

- [x] You have an open MR assigned to you

**1. Open the MR**

* With the MR link from the e-mail notification

OR

* From your *Merge request* list or *To-Do list*

**2. Evaluate the MR**

* Press the *Open in Web IDE* button to view the changes

**3. Do the Merge or reject it**

* To do the merge: Press the *Merge* button to perform the merge (and to delete the Source Branch if requested)
* To reject the merge: Add a meaningful comment then press the "Close merge request" button to close (reject) the MR

## GitLab Mirroring

This chapter describes the mirroring of repos between the internal *swdev-git1* GitLab server and the external *GitLab.com* server.

We distinguish between Push Mirroring and Pull Mirroring from the *swdev-git1* view:

* Push Mirroring: *swdev-git1* --> *GitLab.com*
* Pull Mirroring: *swdev-git1* <-- *GitLab.com*

### Nomenklatur

* O-Repo: Original repo, the repo that will be mirrored (mirrored repo).
* C-Repo: Clone repo, the reflection of the O-Repo (mirror repo).

### Push Mirroring

For mirroring of repos from *swdev-git1* to *GitLab.com* we use the GitLab built-in mirroring functionality.

**Our Use Case**

We use a self-managed GitLab instance closed to the public, but we have certain software we have to provide accessible for third parties. To achieve this, we use our internal GItLab instance *swdev-git1* to store O-Repos, and using push mirroring to *GitLab.com* accessible from outside. The C-Repos at *GitLab.com* can be created as public or private repository.

**GitLab Push Mirroring Features**

* A repository mirror at *GitLab.com* will be updated automatically.
* You can also manually trigger an update at most once every 5 minutes on *GitLab.com*.
* When push mirroring is enabled, only push commits directly to the mirrored repository (O-Repo) to prevent the mirror (C-Repo) diverging.
* No other project content (project topics, description, avatar, issues, wiki) but repos with branches, tags, and commits are mirrored.

#### HowTo Setup Push Mirroring

Note: We are using the GitLab Push Mirroring support with Deploy Key usage.

**Prerequisites**

- [x] You are a maintainer of the O-Repo at *swdev-git1*
- [x] You have an account at *GitLab.com*
- [x] You are a maintainer of the group at *gitlab.com/duagon/\<subgroup\>* where the C-Repo shall resides

**1. C-Repo at *GitLab.com*: Create new GitLab Project**
Example:

* Project URL: gitlab.com/duagon/project/13y061-90
* Project slug: cpu-info
  Note: Use the same name as of the O-Repo.
* Project description: Display CPU related information (Linux) **[mirror]**
  Note: Use the same description as of the O-Repo and add the suffix *[mirror]* to the description to indicate that this is a C-Repo.
* Visibility Level: Private

**2. O-Repo at *swdev-git1*: Configure mirroring in the GitLab Project**

Example: https://swdev-git1.dev.men.de/project/general/tools/cpu/cpu-info

Navigate to your project’s **Settings > Repository** and expand the **Mirroring repositories** section and configure the following parameter:

* Git repository URL:
  Input the remote repo SSH URL for the C-Repo, e.g. for:
  	**https://**gitlab.com/duagon/project/13y061-90/cpu-info
  you have to enter:
  	**ssh://**gitlab.com/duagon/project/13y061-90/cpu-info**.git**
* Mirror direction:
  - Push
  - Press *Detect host keys* button (shown only when URL is specified), then Fingerprints should be shown
* Authentication method: SSH public key
* Select *Only mirror protected branches* (if you want to restrict mirroring to certain branches of the O-Repo). The *master* branch is protected per default, so without any further configuration, only the *master* branch will be mirrored.
* Click the *Mirror repository* button to save the configuration
* In the *Mirrored repositories* list: Click the *Copy SSH public key* button to copy the *Deploy Key* into your clipboard

**3. C-Repo at *GitLab.com*: Add the Deploy Key to the GitLab Project**

Navigate to your project’s **Settings > Repository** and expand the **Deploy keys** section and configure the following parameter:

* Key: Paste from the clipboard the copied  *Deploy Key*
* Title: Use the last part of the  *Deploy Key*, e.g. git@swdev-git1.dev.men.de
* Select *Grant write permissions to this key*
* Press the *Add key* button

**4. O-Repo at *swdev-git1*: Force Mirroring**

Navigate to your project’s **Settings > Repository** and expand the **Mirroring repositories** section and force mirroring to test the settings:

* In the *Mirrored repositories* list: Click the *Update now* button

**5. C-Repo at *GitLab.com*: Check the repo content**

Verify that the O-Repo is sucessfully mirrored to the C-Repo

**6. C-Repo at *GitLab.com*: Assign permissions**

Navigate to the **Members** page of the project or of the parent subgroup and use the **Invite member** or **Invite group** tab to grant access to the private repo with **role permission *Reporter***.

**Caution:**

* The role permission *Guest* is not sufficient to view/clone the repo.
* The role permission Developer and higher allows e.g. to create branches or to push commits. This must be prevented in any case to a C-Repo to prevent mirroring conflicts!

### Pull Mirroring

For mirroring of repos from *GitLab.com* to *swdev-git1* we plan to use the GitLab API and a script in the future. However, push mirroring is not yet defined in detail, so this chapter is subject to change.

**Our Use Case**

For the outsourcing of SW projects, we need an external GitLab instance opened to third parties for collaboration. But to guarantee data availability and to have data backups, the SW shall also be stored at an internal GitLab instance. To achieve this, we use *GitLab.com* as our primary repository, and using pull mirroring to *swdev-git1*.

**Pull Mirroring Features**

tbd.

#### HowTo Setup Pull Mirroring

tbd.

## GitLab Issues

In general, GitLab Issues can be used to report bugs, tasks or ideas to be discussed. Also, issues are searchable and filterable. The issues can be created for a project but not a group/subgroup.

For us: Bugs/concerns found during development can be tracked as issues in the associated Gitlab project.

**However, bugs dicovered in released SW articles (and problems within complete systems with HW) shall be reported as a Problem Report (PR) in in-STEP. **

# Git Workflow at *duagon Germany*

*This chapter assumes that the reader has a basic understanding of the Git SCM.*

This chapter gives general recommendations for the Git workflow. Projects shall consider these recommendations but may extend or modify them.

## Software Configuration Management Plan

For SW projects with third-party companies (e.g. outsourced projects, collaboration projects) or cross-team projects with many developers, a Software Configuration Management Plan shall be created.

A Software Configuration Management Plan describes the configuration management for a project in detail. It defines the CM workflow for the project, assigns persons to the Git workflow roles and describes e.g. the issue and milestone handling.

You can use the *01Axxx-_SwConfMgmtPlan.md* template, stored in the in-STEP database under *_IMS\Vorlagen - Document Templates\Documents SW"*.

## Branching Model
The branching model is derived from the Gitflow workflow (see: https://nvie.com/posts/a-successful-git-branching-model/). Gitflow defines a strict branching model designed around the project release. This provides a robust framework for managing larger projects. 

The following diagram shows the branching model:

![resource](resources/branching_model.png)

**The main branches**

The central repo holds two main branches with an infinite lifetime:

- `master`
- `development` (or the short form `dev`)

The `master` branch at `origin`  should be familiar to every Git user. Parallel to the `master` branch, another branch exists called `development`.

We consider `origin/master` to be the main branch where the source code of `HEAD` always reflects a production-ready state.

We consider `origin/development` to be the main branch where the source code of `HEAD` always reflects a state with the latest delivered development changes for the next release. Some would call this the "integration branch". This is where any automatic nightly builds are built from.

When the source code in the `development` branch reaches a stable point and is ready to be released, all of the changes should be merged back into `master` somehow and then tagged with a release number. How this is done in detail will be discussed further on.

Therefore, each time when changes are merged back into `master`, this is a new production release by definition. We tend to be very strict at this, so that theoretically, we could use a Git hook script to automatically build and roll-out our software to our production servers everytime there was a commit on `master`.

**Supporting Branches**

Next to the main branches `master` and `development`, our development model uses a variety of supporting branches to aid parallel development between team members, ease tracking of features, prepare for production releases and to assist in quickly fixing live production problems. Unlike the main branches, these branches always have a limited lifetime, since they will be removed eventually.

The different types of branches we may use are:
- Feature branches
- Release branches
- Hotfix branches

Each of these branches have a specific purpose and are bound to strict rules as to which branches may be their originating branch and which branches must be their merge targets. We will walk through them in a minute.

By no means are these branches "special" from a technical perspective. The branch types are categorized by how we use them. They are of course plain old Git branches.

Supporting branches at `origin` shall be deleted if they are no longer required (e.g. after a supporting branch was merged) to prevent stale branches at `origin`. So best practice is to set the merge request option *Delete source branch when merge request is accepted*.

Supporting branches can be prefixed with the name initials of the branch owner, e.g. *dp_hotfix_errhandling*. This is paractical if several developers work together on one SW project (especially on outsourced projects).

**Feature Branches**

- May branch off from: `development`
- Must merge back into: `development`
- Branch naming convention: anything except `master`, `development`, `release-*`, or `hotfix-*`

Feature branches (or sometimes called topic branches) are used to develop new features for the upcoming or a distant future release. When starting development of a feature, the target release in which this feature will be incorporated may well be unknown at that point. The essence of a feature branch is that it exists as long as the feature is in development, but will eventually be merged back into `development` (to definitely add the new feature to the upcoming release) or discarded (in case of a disappointing experiment).

Feature branches typically exist in local repos only (and temporarily at `origin` to handle merge requests).

**Release branches**

- May branch off from: `development`
- Must merge back into: `development` and `master`
- Branch naming convention: `release-*`

Release branches support preparation of a new production release. They allow for last-minute cosmetics. Furthermore, they allow for minor bug fixes and preparing meta-data for a release (version number, build dates, etc.). By doing all of this work on a `release-*` branch, the `development` branch is cleared to receive features for the next big release.

The key moment to branch off a new `release-*` branch from `development` is when `development` (almost) reflects the desired state of the new release. At least all features that are targeted for the release-to-be-built must be merged in to `development` at this point in time. All features targeted at future releases may not - they must wait until after the `release-*` branch is branched off.

It is exactly at the start of a `release-*` branch that the upcoming release gets assigned a version number -  not any earlier. Up until that moment, the `development` branch reflected changes for the "next release", but it is unclear whether that "next release" will eventually become 0.3 or 1.0, until the `release-*` branch is started. That decision is made on the start of the `release-*` branch and is carried out by the project's rules on version number bumping.

This new branch may exist there for a while, until the release may be rolled out definitely. During that time, bug fixes may be applied in this branch (rather than on the `development` branch). Adding large new features here is strictly prohibited. They must be merged into `development`, and therefore, wait for the next big release.

When the state of the `release-*` branch is ready to become a real release, some actions need to be carried out. First, the `release-*` branch is merged into `master` (since every commit on `master` is a new release by definition, remember). Next, that commit on `master` must be tagged for easy future reference to this historical version. Finally, the changes made on the `release-*` branch need to be merged back into `development`, so that future releases also contain these bug fixes (merge `release-*`->`master`->`development`).

**Hotfix branches**

Note: This figure shows the usage of a hotfix branch when no release branch exists.

![resource](resources/hotfix.png)

- May branch off from: `master`
- Must merge back into: `development` and `master`
- Branch naming convention: `hotfix-*`

Hotfix branches are very much like `release-*` branches in that they are also meant to prepare for a new production release, albeit unplanned. They arise from the necessity to act immediately upon an undesired state of a live production version. When a critical bug in a production version must be resolved immediately, a `hotfix-*` branch may be branched off from the corresponding tag on the `master` branch that marks the production version.

The essence is that work of team members (on the `development` branch) can continue, while another person is preparing a quick production fix.

When finished, the bugfix needs to be merged back into `master`, but also needs to be merged back into `development`, in order to safeguard that the bugfix is included in the next release as well. This is completely similar to how `release-*` branches are finished.

***Hotfix branches - usage when release branch exists***

The one exception to the rule here is that, when a `release-*` branch currently exists, the hotfix changes need to be merged into that `release-*` branch, instead of `development`. Back-merging the bugfix into the `release-*` branch will eventually result in the bugfix being merged into `development` too, when the `release-*` branch is finished. (If work in `development` immediately requires this bugfix and cannot wait for the `release-*` branch to be finished, you may safely merge the bugfix into `development` now already as well.)

![resource](resources/hotfix_with_relbr.png)

## Roles

The following roles are involved in the Git workflow.

For each project, the roles shall be assigned to the project members in the project documentation (e.g configuration management plan).

*Note: These roles require different permissions in the SCM. The permissions shall be reduced to the minimum required level for the individual roles via the SCM web UI.*

**Owner**

The person who owns the SCM project and the belonging repositories. The *Owner* creates the project at a SCM system (e.g. GitLab) and has authority over the entire project.
*Note: The Owner should have a deputy to represent him in his absence.*

**Maintainer**

The person(s) who maintains the SCM project and the belonging repositories. The *Maintainer* is responsible for all commits performed on the `master`/`development` branches of a repository. Furthermore, only the maintainer is allowed to commit to `master`/`development` or to delete these branches.
Repository specific *Maintainers* could be named. If no *Maintainer* is named, then the *Owner* takes over the role of *Maintainer*. The exact demarcation between maintainer and owner is project specific.
*Note: The Maintainer should have a deputy to represent him in his absence.*

**Developer**

The person who is responsible for the coding/implementation of the product.

**Tester**

The person who is responsible for the testing as part of the product verification.

**Reviewer**

The person who is responsible for the code reviews as part of the product verification.

**Acceptance Tester**

The person who is responsible for the acceptance test. This role is required for outsourced projects.

**Contributor**

The person who contributes code to a project, but who is not responsible for the project like a developer. This role is required for collaboration projects.

## Tasks

This chapter clarifies the terminology of some important tasks, that are necessary for the further understanding of the following chapters.

**Clone**

Copy an existing git repository, normally from some remote location to your local environment.

**Commit**

Submitting files to the local repository. In other VCS it is often referred to as "checkin".

**Fetch or Pull**

"Update" or "get latest" in other VCS. The difference between fetch and pull is that pull combines both, fetching the latest code from a remote repo as well as performs the merging.

**Fork**

Create a copy of a git repo located at a remote server, to a new repo, located at a remote server.
Instead of using a single server-side repository to act as the "central" codebase, forking gives every developer a server-side repository. This means that each contributor has not one, but two Git repositories: a private local one and a public server-side one.

**Merge**

Taking the changes from one branch and adding them into another branch.

**Merge Request**

Request someone (e.g. the repository owner) to merge your private branch into an official branch (e.g. `master`/`development` branch).

*Note: A Merge Request is called Pull Request in Bitbucket/GitHub. Because our focus is on GitLab, we use the GitLab terminology Merge Request in the following chapters.*

**Push**

Submit the code to a remote repository.

**Rebase**

Rebase integrates changes from one branch into another. It is an alternative to merge. Most visibly, rebase differs from merge by rewriting the commit history in order to produce a straight, linear succession of commits.

## Workflow A - Small projects
### When to use?
For projects with only a small team size (1-3).

### Roles
| Role      | Person | Note          |
| --------- | ------ | ------------- |
| Owner     | A      | (=Maintainer) |
| Developer | A/B/C  |               |
| Tester    | A/B/C  |               |
| Reviewer  | A/B/C  |               |

### Workflow Description

1. The *Owner* creates the SCM project and all necessary repositories on the Git server (=`origin`).
2. The *Developer* clones the repositories from `origin` to their local environment and perform commits directly on the `development` branch.
   Optional, new created feature branches could be used for new commits, but these feature branches must be merged into `development` before pushing the new commits to `origin`.
3. Before a release, a code review may be performed. Findings need to be handled by the *Developer* before a release can be made.
4. The *Tester* tests the software in the `development` branch. Findings (e.g. failed test cases) need to be handled by the *Developer* before a release can be made.
5. The *Owner* creates a `release-*` branch and is responsible to merge the commits from `development` into `release-*`.  
   Note: If not needed, the `release-*` branch can be omitted.
6. When a hotfix will be merged into a  `release-*` branch, the *Owner* must decide if the *Tester* has to perform an additional test on the `release-*` branch or if an already performed hotfix specific test is sufficient.
7. After all release related tasks have been performed, the *Owner* has to merge `release-*`->`master`->`development`.
8. The *Owner* tags the latest commit of the `master` branch with a release tag.

## Workflow B - Large projects

### When to use?

For projects with a greater team size (3+).

### Roles

| Role       | Person | Note                                                         |
| ---------- | ------ | ------------------------------------------------------------ |
| Owner      | A      | The Owner could take the role of the Maintainer.             |
| Maintainer | A/B/C  | Repository specific Maintainers could be named.              |
| Developer  | A/B/C  |                                                              |
| Tester     | D/E    | A Tester should not be a developer of the same repository.   |
| Reviewer   | A/B/C  | Developers may mutually review their feature branches and may participate in the code review before a release. |

### Workflow Description

1. The *Owner* creates the SCM project and all necessary repositories on the Git server (=`origin`).
   The *Owner* shall configure the SCM Git server to receive notification e-mails about important activities in the project (e.g. issues, merge requests).
2. The *Developer* clones the repositories from `origin` to their local environment and perform commits on separate feature branches. Developers may work in forked repositories.
3. When a *Developer* has finished a feature, he pushes the feature branch to `origin` and creates a merge request via the SCM web UI.
   The merge request shall be assigned to the *Repository Maintainer* (`Assignee` in GitLab/GitHub), who is responsible to merge the feature branch into the `development` branch (and to delete the feature branch from `origin`, if the *Developer* works not in a forked repository).
   Optional, one or more *Reviewer* (`Approvers` in GitLab, `Reviewers` in GitHub)  can be assigned to the merge request, who can consequently reject the merge request.
4. Before a release, a code review of the `development` branch may be performed. Findings need to be handled by the *Developer* before a release can be made.
5. The *Tester* tests the software in the `development` branch. Findings (e.g. failed test cases) need to be handled by the *Developer* before a release can be made.
6. The *Repository Maintainer* creates a `release-*` branch and is responsible for the merge process from `development` into `release-*`.  
   Note: If not needed, the `release-*` branch can be omitted.
7. When a hotfix will be merged into a  `release-*` branch, the *Repository Maintainer* must decide if the *Tester* has to perform an additional test on the `release-*` branch or if an already performed hotfix specific test is sufficient.
8. After all release related tasks have been performed, the *Repository Maintainer* has to merge `release-*`->`master`->`development`.
9. The *Repository Maintainer* tags the latest commit of the `master` branch with a release tag.

## Workflow C - Outsourced projects

The following diagram shows the tasks of the different roles, the handling of a merge request and the beta tagging for the acceptance test.

![resource](resources/workflow_outsourced.png)

### When to use?

For projects outsourced to a third-party company.

### Roles

**For an outsourced project, it is essential that the roles are exact defined. Not only which person inherits with role is important, but also the borders of responsibilities must be defined and when optional steps shall be applied (e.g. if and who have to review a commit).**

For an outsourced project, a Configuration Management Plan with an exact role definition and assignment shall be provided.

| Role              | Person                | Note                                                         |
| ----------------- | --------------------- | ------------------------------------------------------------ |
| Owner             | duagon_A              | The Owner is always a duagon employee.                       |
| Maintainer        | TP_A                  | The Maintainer is usually a third-party employee. Repository specific Maintainers could be named. |
| Developer         | duagon_A/B TP_A/B     |                                                              |
| Tester            | TP_C/D                | A Tester should not be a developer of the same repository.   |
| Reviewer          | duagon_A/B/C TP_A/B/C | Developers may mutually review their feature branches and may participate in the code review before a release. |
| Acceptance Tester | duagon_B              | The Acceptance Tester is always a duagon employee.           |

*Note: TP_X stands for a person of the Third-Party company.*

### Workflow Description

1. The *Owner* creates the SCM project and the basic repositories on a remote accessible Git server (=`origin`).
    The *Owner* shall configure the SCM Git server to receive notification e-mails about important activities in the project (e.g. issues, merge requests).
2. The *Maintainer* creates the `development` branches and may create additional required repositories.
3. The *Developer* clones the repositories from `origin` to their local environment and perform commits on separate feature branches. Developers may work in forked repositories.
4. When a *Developer* has finished a feature, he pushes the feature branch to `origin` and creates a merge request via the SCM web UI.
    The merge request shall be assigned to the *Repository Maintainer* (`Assignee` in GitLab/GitHub), who is responsible to merge the feature branch into the `development` branch (and to delete the feature branch from `origin`, if the *Developer* works not in a forked repository).
    Optional, one or more *Reviewer* (`Approvers` in GitLab, `Reviewers` in GitHub) can be assigned to the merge request, who can consequently reject the merge request.
5. Before a release, a code review of the `development` branch may be performed. Findings need to be handled by the *Developer* before a release can be made.
6. The *Tester* tests the software in the `development` branch. Findings (e.g. failed test cases) need to be handled by the *Developer* before a release can be made.
7. The *Repository Maintainer* creates a `release-*` branch and is responsible for the merge process from `development` into `release-*`. Then all the release preparation tasks shall be performed.
8. If the repo references submodules: All referenced submodules shall be released (last commit tagged with release tag at master branch) before creating a (beta-)release of the parent repo.
9. When a hotfix will be merged into a  `release-*` branch, the *Repository Maintainer* must decide if the *Tester* has to perform an additional test on the `release-*` branch or if an already performed hotfix specific test is sufficient.
10. The *Repository Maintainer* tags the latest commit of the `release-*` branch with a beta tag.
   The beta tag has the same layout as the release tag of the next release, plus the suffix `_b<1..9>`, example: `13MD05-90_02_04_b1`
11. The *Repository Maintainer* informs the *Owner* that a new release is prepared for the acceptance test. This shall be done with a new issue, assigned to the  *Owner* (and optional to the *Acceptance Tester*, if he is known). The issue title shall include the beta tag name and the issue body shall contain a link to the beta tag.
12. The *Acceptance Tester* performs the acceptance test and should discuss the result with the *Owner*. The *Acceptance Tester* provides the pass/fail result to the *Repository Maintainer* within the issue and then closes the issue.
13. If the acceptance test result was failed, the *Developer* must fix the problems within the `release-*` branch and steps 9..12 must be repeated.
      If the acceptance test result was pass, the *Repository Maintainer* has to merge `release-*`->`master`->`development`.
14. The *Repository Maintainer* tags the latest commit of the `master` branch with a release tag and provides usually a release package (compressed archive), that is downloadable via the SCM web UI.


## Workflow D - Collaboration projects

The focus in the following diagram is at the different repositories instead of the branches. It shows at which repositories the role owners perform their tasks. 

![resource](resources/workflow_collaboration.png)

### When to use?

For projects that are initiated from *duagon Germany* and are open for third-party developers (e.g. customers) to contribute to the project.

### Roles

| Role        | Person       | Note                                                         |
| ----------- | ------------ | ------------------------------------------------------------ |
| Owner       | duagon_A     | The Owner is always a duagon employee.                       |
| Maintainer  | duagon_A     | The Maintainer is always a duagon employee. Repository specific Maintainers could be named. |
| Developer   | duagon_A/B   | duagon developer                                             |
| Contributor | C_A/B        | Outside developer                                            |
| Tester      | duagon_C/D   | A Tester should not be a developer of the same repository.   |
| Reviewer    | duagon_A/B/C | Developers may mutually review their feature branches and may participate in the code review before a release. |

*Note: C_X stands for a collaborating person (e.g. customer).*

### Workflow Description

We distinguish between duagon developer (*Developer*) and outside developer (*Contributor*).

Because `origin` of the *Developer's* local repo (cloned from the original repo) points to the original repo but `origin` of the *Contributor's* local repo (cloned from the forked repo) points to the forked repo, we use in this paragraph the terms `Original` (for the original repo) and `Fork` (for the forked repo).

1. The *Owner* creates the SCM project and all necessary repositories on a remote accessible Git server (=`Original `).
   The *Owner* shall configure the SCM Git server to receive notification e-mails about important activities in the project (e.g. issues, merge requests).

2. Cloning the repository.

   * The *Developer* clones the repositories from `Original` to their local environment and perform commits on separate feature branches. Developers may work in forked repositories (as `Contributors` do).
   * The *Contributor* must fork the repository from `Original` to a public accessible SCM Git server (e.g. GitLab).  Then, the *Contributor* clone the `Fork` to their local environment and perform commits on separate feature branches.

3. Initiating a merge request:
   * When a *Developer* has finished a feature, he pushes the feature branch to `Original` and creates a merge request via the SCM web UI.
   * When a *Contributor* has finished a feature, he pushes the feature branch to the `Fork`  and creates a merge request via the SCM web UI.

   The merge request shall be assigned to the *Repository Maintainer* (`Assignee` in GitLab/GitHub). Optional, one or more *Reviewer* (`Approvers` in GitLab, `Reviewers` in GitHub) can be assigned to the merge request, who can consequently reject the merge request.

4. The *Repository Maintainer* is responsible to merge the feature branch into the `development` branch of `Original`.

   * If the merge request came from a *Developer* and the source branch is located at `Original`, the *Repository Maintainer* hast to delete the feature branch from `Original` after the merge.
   * If the merge request came from a *Contributor*, the *Repository Maintainer* is responsible, that the code from the *Contributor* is reviewed and tested, before the merge request is accepted.

5. Before a release, a code review of the `development` branch may be performed. Findings need to be handled by the *Developer* before a release can be made.

6. The *Tester* tests the software in the `development` branch. Findings (e.g. failed test cases) need to be handled by the *Developer* before a release can be made.

7. The *Repository Maintainer* creates a `release-*` branch at `Original`and is responsible for the merge process from `development` into `release-*`.  
   Note: If not needed, the `release-*` branch can be omitted.

8. When a hotfix will be merged into a  `release-*` branch, the *Repository Maintainer* must decide if the *Tester* has to perform an additional test on the `release-*` branch or if an already performed hotfix specific test is sufficient.

9. After all release related tasks have been performed, the *Repository Maintainer* has to merge `release-*`->`master`->`development` at `Original`.

10. The *Repository Maintainer* tags the latest commit of the `master` branch with a release tag.

# Release Contents
This chapter lists additional contents of a release. Depending on the product, more or less of the listed items need to be included in a release.

## Readme

A readme file should **always** be included in a release with the following basic information:

- General description of the product.
- How to build / run the product.
- A link to relevant resources (Documents in In-Step, a Wiki-Entry etc.).

**Why keep a readme?**

To enable everyone who has an interest in using/maintaining the product, to understand the basic purpose of the product and give a starting point that gives the location of further information.

**Readme format**

The markdown language (https://en.wikipedia.org/wiki/Markdown) shall be used and the file shall be named README.md. Alternatively, plain text can be used (then the file shall be named README.txt).

Readme example: [example_readme.md](resources/example_readme.md)

### **Readme IC Design Specifics**
README.md files for <IP core/top level>_src shall contain:
- the general description of the IP core or top level
- for IP cores: integration advice for top levels
- how generics shall be connected
- details if special clocks are needed or if a specific reset structure has to be used
- special settings for synthesis (e.g. weak pull-up)

README.md files for <IP core/top level>_tb shall contain:
- the general description of the test bench and simulation scripts
- special script settings
- how test cases can be run or re-run
- how test cases or test settings can be added

README.md files for <IP core/top level>_hw shall contain:
- which operating system was used for testing
- how (if at all) the operating system has to be configured for special needs
- how tests can be run or re-run
- description of test scripts and how special test settings can be applied

## Changelog
Should **always** be included in a release. MEN_S000049_en.docx covers this topic in detail.

**What is a changelog?**

A changelog is a file which contains a curated, chronologically ordered list of notable changes for each version of a product.

**Why keep a changelog?**

To make it easier for users and contributors to see precisely what notable changes have been made between each version of the product.

**Who needs a changelog?**

People do. Whether consumers or developers, the end users of software are human beings who care about what's in the software. When the software changes, people want to know why and how.

**What the changelog is not**

It is not a blind copy of the commit logs: Using commit log diffs as changelogs is a bad idea: they're full of noise. Things like merge commits, commits with obscure titles, documentation changes, etc. The purpose of a commit is to document a step in the evolution of the source code.  
The purpose of a changelog entry is to document the noteworthy difference, often across multiple commits, to communicate them clearly to end users.  
Don't include use restrictions (e.g. this version is not certified): Document this in other places (e.g. user manuals).

**Changelog Format**

The changelog is structured using the markdown language (https://en.wikipedia.org/wiki/Markdown).

**Changelog Example**

[example_change_log.md](resources/example_change_log.md)

**Changelog Rules**

- The changelog shall be named "product-number"_changelog.md.
- The changelog shall be included in the delivery package and shall be stored either:
    -	In top level folder of package.
    -	In a /doc subdirectory.
- The changelog shall contain english ASCII text only.
- The changelog shall have a section with the version of the product, where:
    - The latest version comes first.
    - The section should start with the section header: a double hash followed by version and date. (## [1.07] - 2017-08-09).
- The changes of a version shall identify the differences to the previous version mentioned in this changelog.
- The changes shall be grouped into the following groups (starting with a triple hash "###"):
    - Added - for new features.
    - Changed - for changes in existing functionality.
    - Deprecated - for once-stable features removed in upcoming releases.
    - Removed - for now removed features.
    - Fixed - for problem fixes: The related Problem Report must be named.
- A section "known issues" at release date can be added to tell users about issues in the version.
- If a Problem Report is referenced, the PR title should be added.
- For safety related products, the Problem Report must be named for ALL types of changes.

## Releaselog
**Optionally** included in a release.

**What is a release log?**

A release log contains detailled information about what was used to build the product for the current release.

It contains:

- The hashes and tags of all Git submodules used.
- A build log (containing the build date and the output of all build tools involved).
- Additional logs (e.g. automated test results, code generator logs, static code analysis logs etc.).
  There is a perl script at swdev-git1 that can assist in this task.  (search for *sw_release _maker*).

**Why keep a release log?**

If there is the need to know how the product was built, a release log can be handy.
It enables the reader to check:

- Which sourcefiles were used during the build.
- Which toolchain options were used during the build.
- If there were any warnings/errors during the build.

**Who needs a release log?**

Developers who need to know exactly how the product was built. This can help to find errors or reproduce a build.

**Releaselog format**

The release log is a plain .txt file, UTF-8 encoded.

**Releaselog example**

[example_release_log.md](resources/example_release_log.md)

## User Documentation
**Optionally** included in a release.

For automated generation of user documentation, we use doxygen. See: www.doxygen.org

There is a doxygen style template stored at swdev-git1 (search for *doxygen_template*).

## Checksums
**Optionally** included in a release. Mainly relevant for safety developments.

**Why include checksums?**

They enable the user to check if a delivered binary has been unaltered.
This is important to make sure the binary is consistent and does not contain any malicious manipulations.
Especially for safety related products, it is important to check the consistency of binaries before integration.

**Checksums format**

Depends on the checksums being used.  
We use MD5 and SHA256 checksums.

For SHA256 checksums there are perl scripts that can assist in this task stored at swdev-git1 (search for *sha256_scripts*). 
The scripts generate/parse a *sha256.txt* file that contains a list of files with their SHA256 checksum.

## Tagging
A [tag](#git-tags) shall be created for every release.

# Appendix
## File Header Templates

Note: The C/Perl/Tcl/VHDL file header templates have been moved to https://swdev-git1.dev.men.de/project/general/templates.

## Table of keys for GitLab Group Names (EOL)

The following table specifies the key, used in the past for SW article subgroup names according  the convention  `<KEY><ARTICLE-NUMBER>` (e.g. IP16Z037-01):

| SW Product                                       | Key  | Article Number |
| :----------------------------------------------- | ---- | :------------- |
|IC - Top Level Design (e.g.  onboard FPGA)        | IC   | 16*            |
|IC - IP Core (e.g. GPIO or UART)                  | IP   | 16*            |
|IC - Test Test Bench/Simulation/Tool              | TB   | 16*            |
|Linux BSP                                         | L    | 10XXXX-9X      |
|Linux Driver                                      | L    | 13XXXX-9X      |
|MDIS Driver, ... - OS Independent                 | M    | 13XXXX-06/-07  |
|MDIS Driver, ... - OS Specific                    | M    | 13XXXX-XX      |
|VxWorks BSP                                       | V    | 10XXXX-6X      |
|VxWorks Driver                                    | V    | 13XXXX-6X      |
|Windows BSP                                       | W    | 10XXXX-7X      |
|Windows Driver or InstallSet                      | W    | 13XXXX-7X      |
|QNX BSP                                           | Q    | 10XXXX-4X      |
|QNX Driver                                        | Q    | 13XXXX-4X      |
|Integrity BSP                                     | INT  | 10XXXX-2X      |
|Integrity Driver                                  | INT  | 13XXXX-2X      |
|Firmware (e.g. BIOS, U-boot)                      | F    | 14XXXX         |
|Board/System SW                                   | B    | \<HW-article\> |
|PT - Test software and tools (No disc images!)    | PT   | *              |

