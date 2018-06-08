Welcome to the Beiwe-Analysis wiki!

## Environment Setup

Some of the Beiwe-Analysis code references **`Python`** or **`C`**-related code for speed, but most of this code is in **`R`**, so we suggest running the code in **`Rstudio`**. If you already have **`Rstudio`** installed, we suggest updating it to the latest version.

The following steps explain how to install necessary packages including **Rcpp** which facilitates interfacing with **`C`** code in R Packages. 

- **Rcpp requires gcc and gfortran installed**
    - **For macOS users**:
        - Open the terminal console, and check if you already installed Xcode Command Line Tools by typing:
            ```
            $ xcode-select -p
            ```
         	If you see the following returns then the full Xcode package is already installed
	     	```
	      	/Applications/Xcode.app/Contents/Developer
	     	```
			If not, enter the following to install
			```
			$xcode-select --install
			```
			The following can be used to verify **`gcc`** is installed:
			```
			$gcc --version
			```
		- The next step is to install **`gfortran`**. Follow the steps in [How to install gfortran on Mac OS X](http://skipperkongen.dk/2012/04/27/how-to-install-gfortran-on-mac-os-x/).
    - **For windows users**, ...

- **Install/Load Required R Packages and Set Directories in Rstudio**


    - Open **Rstudio** and run the following code to install/load all the R packages needed for Beiwe-Analysis:
        ```
        list.of.packages = c(
          "Rcpp",
          "RcppArmadillo",
          "mvtnorm",
          "Matrix",
          "MCMCpack",
          "VGAM",
          "stringr",
          "plyr",
          "pryr",
          "dplyr",
          "tidyr",
          "purrr",
          "tibble",
          "lme4",
          'lmerTest',
          'glmmLasso'
        )

        new.packages <- list.of.packages[!(list.of.packages %in% installed.packages()[,"Package"])]
        if(length(new.packages)) install.packages(new.packages)
        lapply(list.of.packages, require, character.only = TRUE)


        detach("package:plyr", unload=TRUE)

        ```
    - Set filepaths for code source, patient data and analysis output in Rstudio. Below is an example to set these filepaths:
    	
	   ```
	   source_filepath    = "/Users/OnnelaLab/Beiwe-Analysis"
	   data_filepath      = "/Users/OnnelaLab/Sample-Data"
	   output_filepath    = "/Users/OnnelaLab/output"
	   root_filepath      = "/Users/OnnelaLab/"
	   ```
## Introduction to the functions involved in Beiwe-Analysis
### Preprocessing
=== Signup Safeguards ===
In order for a participant to use the Beiwe app, a study administrator must create a participant ID and temporary password for that participant. Anyone can install the Beiwe app by downloading it from http://studies.beiwe.org/download for Android devices or from the Apple app store for iOS devices, '''but the app does nothing unless the user registers it with a valid participant ID and password provided by the study coordinators to register the app in a particular study.'''

A participant ID can only be connected to one phone at a time; if someone tries to register a second phone with a participant ID that is already registered to an existing phone, the second phone will not be able to register.v

In order to upload data, a phone must have a valid username, password, and phone ID number. This is to prevent unauthorized phones from spoofing data.

== Data Encryption ==
All data on phones, on the server, and in-transit use industry-standard encryption techniques. The phone also uses asymmetric encryption, meaning that even the phone cannot read its own data; data recorded on the phone can only be read on the server.vi

During registration the device is provided with the public half of a 2048 bit RSA encryption key. With this key the device can encrypt data, but only the server, which has the private key, can decrypt it. The RSA key is then used to encrypt a symmetric AES key for bulk encryption. These keys are generated as needed by the app, are not stored, and must be decrypted by the server before any data can be recovered. Data received by the server are then re-encrypted with a master key provided for that study, and then stored on Amazon S3, an industry-standard secure storage platform housed in data centers that are protected by armed guards.

Amazon Web Services has released a whitepaper<ref>(<nowiki>http://media.amazonwebservices.com/AWS_HIPAA_Whitepaper_Final.pdf</nowiki>)</ref> describing how EC2 and S3, the two Amazon services Beiwe uses, meet HIPAA compliance standards. Encrypted Beiwe data is stored on the Onnela Lab AWS account, which only Jukka-Pekka Onnela and authorized Onnela Lab staff has login credentials to access. All data connections to the web service hosting the study are negotiated on industry-standard SSL/TLS connections, removing the vulnerability of man-in-the-middle attacks or packet-sniffing data leaks.