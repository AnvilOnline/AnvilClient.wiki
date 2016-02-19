# Getting Started
In order to get started with building AnvilClient it had a few dependencies that have to be pre-compiled first. Normally once these dependencies are compiled one time, you will no longer need to rebuild them, just keep them in the assigned directories and Anvil will rebuild using generated binaries.

## Downloading Everything
In order to speed up the process, here are links to all of the websites for the various builds.
* [Boost 1.60 Precompiled Windows Libraries](https://sourceforge.net/projects/boost/files/boost-binaries/1.60.0/boost_1_60_0-msvc-14.0-32.exe/download)
* [CEF Source](https://cefbuilds.com/)
* You will need to download all CEF 3.2526.1366.g8617e7c (79MB), Debug Symbols (144MB), Release Symbols (128MB)
* [CPP-NetLib](http://cpp-netlib.org/)
* [CMake](https://cmake.org/download/)

Extract these to a directory of your choice for these examples the directories are listed below as an example, you will have to change the directory most likely in your case.

1. P:\boost_1_60
2. P:\cef3
3. P:\netcpplib
4. P:\cmake

## Development Environment
Before we begin compiling, we should get a few environment variables set up. You can either do this via a batch script or via the gui. We will cover both.
### Batch Script
