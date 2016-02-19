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
TODO: Batch Script

### User Environment Variables
In windows if you would like these environment variables to be set for your user profile so you do not have to launch Visual Studio via a batch script, you can set them by going to...

1. Open My PC (Or Computer)

2. Right click and click on Properties

3. Click on the option for Advanced System Settings (You will need elevation)

4. Click on the Environment Variables button

5. Click the New... button under User variables for USERNAME

6. Enter these combinations

* Variable: BOOST160_DIR Value: P:\boost_1_60

* Variable: CEF3_DIR Value: P:\cef3\cef_binary_3.2526.1366.g8617e7c_windows32

* Variable: CPPNETLIB_DIR Value: P:\netcpplib

## Compiling the dependencies
Run cmake-gui and it should have two text boxes near the top, one for location of source code, and output for build.

### Statically compiling CEF
Set the source location to where you extracted CEF source code too. (Ex. P:\cef3\cef_binary_3.2526.1366.g8617e7c_windows32)

Set the build path to the location where you extracted the CEF source code to while adding "/build" without quotes. If a message comes up asking if you would like to create the directory if it doesn't exist, click yes. Click configure, when you do that a box should pop up. Select Visual Studio 2015 or MSVC14 (They are the same thing). If no errors happen click the generate button.