## # Overview
This document shows the tests performed on WordPress Translation Filler addon. The tests are taken on a standard WordPress installation with Chrome

## # Environment
* Hardware - Laptop/Desktop
* Database - WordPress mysql
* Extension Version - v1.1.0

## # Test Cases
## Installation
### Test Case 1
* Action: Download the addon and install it as temporary addon
* Expectation: Addon can be installed without warnings, no warnings in console
* Result: 
### Test Case 2
* Action: Open addon options and check if that does work without errors
* Expectation: Options can be opened and default values present
* Result: 
### Test Case 3
* Action: Set default locale option and save it, after that refresh the screen and check if the option is populated
* Expectation: Option set and after refresh still present
* Result: 
### Test Case 4
* Action: After installation and setting options check if the database is present
* Expectation: Tables “KeyStore” and “My-trans” present

* Result: 
### Test Case 5
* Action: 
* Expectation: 
* Result: 