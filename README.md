# KSP2 modding - claude setup

This is a repository that holds the Claude setup I use for KSP2 modding.
This makes all project repositories free of all shared instructions, with only mod specific instructions commited, which minimizes the risk of drift.

## CLAUDE.md
- this goes into the parent directory of all project repositories, i.e _"E:\GitHub\KSP2\CLAUDE.md"_
- all repositories are one level above this, so _"E:\GitHub\KSP2\<repository_folder>\ "_
- when starting a new claude code session, claude goes up the directory hierarchy and finds this shared CLAUDE.md instruction file

## .claude directory
- contains all shared information for all projects
- claude will read those if it finds them relevant
