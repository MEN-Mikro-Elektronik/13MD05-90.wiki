# MEN internal tool "sw_release_maker"

This repository contains the MEN internal tool "sw_release_maker".

The tool is a PERL script, that:
1. Clears and checks a pre-existing release repository.
2. Checks the development environment repository for uncommited changes.
3. Acquires and stores all commit hashes (including submodules) in the release-logfile.
4. Executes configured commands to build the product, and stores the logs in the release-logifile.
5. Executes configured commands to document the product, and stores the logs in the release-logifile.
6. Executes configured commands to test the product, and stores the logs in the release-logifile.
7. Zips configured folders.
8. Copies configured files to the release repository.
9. Generates a SHA256 list for all files contained in the release repository.

## Git Submodules:
sha256_scripts.

## Folder structure (when deployed correctly):  
Dev_Env Repository
  └── tools
        └──release
              ├── sw_release_cfg.pl
              └── sw_release_maker
Release Repository
  ├── README.txt
  └── ReleaseNotes.txt

## How to Configure/Run:
- Integrate the "sw_release_maker" repository as a submodule in the dev_env repository.
- Place the release repository of your product next to the dev_env repository.
- The release maker needs to be configured using the file, sw_release_cfg.pl.
  A template of this file can be found within this repository.
  The template needs to be copied next to the folder of the "sw_release_maker" repository.
  Afterwards, it can be adapted to contain all commands needed for the release process.

- Run sw_release_packer.pl.

- Using the script "SHA256gen.pl", a set of SHA256s can be calculated.
  It scans the directory containing the script recursively for files and calculates a SHA256 for each file.
  Attention: ".git" folders are ignored!
  When run, the output "SHA256 generation SUCCESSFUL" shall show up.
  It will yield a file called "sha256.txt", which contains all found filenames (including relative paths) and the corresponding SHA256.

- The integrity of the release pack can be verified using the script "SHA256check.pl".
  It parses re-calculates and checks the SHA256 for all files listed in "sha256.txt".
  When run, the output "Package check SUCCESSFUL" shall show up.

## Additional information:
- An installation of Perl is needed to run the script.
- All used Perl Modules are part of the core components of Strawberry Perl 5.24.1.1.