# Developer Environment Setup

This document outlines the various steps used to setup a development environment for working with the Caring Calendar code.

## Ubuntu Linux

1. Ensure python3.8 is installed
   ```
   sudo apt update
   sudo apt- install python3.8 python3.8-dev python3.8-distutils python3.8-venv
   ```
2. Install git
   ```
   sudo apt install git
   ```
3. Install Node Version Manager (nvm) using the installation steps listed on [here](https://github.com/nvm-sh/nvm)
4. Close terminal and reopen
5. Install the latest Node LTS 12.x version using nvm
6. Install PyCharm
   ```
   sudo apt install snapd
   sudo snap install pycharm-community --classic
   ```
7. Clone the [Caring Calendar API](https://github.com/CivicTechFredericton/caring-fredericton-api) project
8. Change into the 'develop' branch if not already there
9. Follow the steps outlined in the README file to install the required packages and libraries

## Windows

Due to the limitations in the way python3 is setup the project cannot be run natively in Windows.  The recommended solution is to setup the code using a virtual machine image with all of the dev tools pre-installed.  The steps for this can be found below:

1. Install the latest version of [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
1. Download the base image from [here](https://ct-fred-images.s3.ca-central-1.amazonaws.com/Ubuntu.ova)
1. Open Virtual Box and click _Import_ and select the location of the downloaded OVA file
   * Ensure you uncheck the USB option
1. Once imported start the VM
1. Login with the 'CT User'
   * You should be prompted to change the user's password 
   * The old password is _**Ch8ngeMe!**_
1. Clone the [Caring Calendar API](https://github.com/CivicTechFredericton/caring-fredericton-api) project
1. Change into the 'develop' branch if not already there
1. Run the project locally using the AWS credentials profile name called 'civic-tech'

## Mac OSX

Content coming...
