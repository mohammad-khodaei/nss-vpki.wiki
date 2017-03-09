# Introduction
Here, some of the questions asked by other students are provided to facilitate your progress if you encounter the same problem.


# Which libraries to install?
For the **Java developers**, there might be a mismatch on using different jar files. Based on the feedback from other users, these libraries work perfectly fine:
  * apache-xmlrpc-3.1.3 (included xmlrpc-client and xmlrpc-common)
  * apache common codec 1.9 [only use the Base64 library

You can download them from [here](http://grepcode.com/snapshot/repo1.maven.org/maven2/org.apache.xmlrpc/xmlrpc-client/3.1.3).



# Hints on different steps
Here, you can find some hints on different steps.



## Obtaining Voucher
Normally, the vouchers are sent immediately to your emails. Accepted domains are: "gmail.com", "kth.se", and "yahoo.com". Apparently, some of email providers regulated new policies to prevent spammers. Emails from GMAIL and YAHOO work fine; KTH seems to drop such emails since they are not encrypted. If it takes more than the usual time, contact us to figure out the problem.


## Obtaining X.509 Certificate
Include your email address into the CSR as: "emailAddress"
Make sure the CSR is properly generated. It starts with "-----BEGIN CERTIFICATE REQUEST-----" and ends with "-----END CERTIFICATE REQUEST-----".


## Obtaining Ticket


## Obtaining Pseudonym


## Revocation
The PKI does not provide CRL or OCSP for X.509 certificates. It only provides them for anonymous credentials (the pseudonyms).


# ERRORS
NSS-VPKI returns appropriate errors for incorrect requests. Here, you can figure out some hints in case of receiving different errors.

## How to check if the servers are working
The following message shows that the LTCA server is properly running if you click on [https://172.31.212.119/cgi-bin/ltca](https://172.31.212.119/cgi-bin/ltca):

**405 Method must be POST**

The Xmlrpc-c CGI server was unable to process your request. It could not process it even enough to generate an XML-RPC fault response.

## What does ERR_CODE_DESERIALIZATION_FAILED_USING_PROTO_BUFF error mean?
This error indicates that at least one of the required fields is not fulfilled. Check the request to see if all the required fields are properly fulfilled.
