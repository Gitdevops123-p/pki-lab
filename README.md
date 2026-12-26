# PKI Lab: Securing a Website with My Own CA

A three-tier PKI built in a VMware lab to serve a website over HTTPS.

![Chain of trust](images/chain-of-trust.png)

## Setup
| Component | Details |
|---|---|
| Certificate tool | XCA |
| Web server | Apache on Debian |
| Client | Windows 10 |

## Certificate hierarchy
| Certificate | Role | Expires (MM/DD/YYYY) |
|---|---|---|
| PS | Root CA | 11/28/2036 |
| subca | Subordinate CA | 11/20/2036 |
| www.lab.local | Server certificate | 11/29/2027 |

![XCA hierarchy](images/xca-hierarchy.jpg)

## Steps
1. Created the root CA in XCA.
2. Created a subordinate CA signed by the root CA.
3. Issued a server certificate for www.lab.local from the subordinate CA.
4. Configured HTTPS on Apache with the server certificate.
5. Imported the root CA certificate on the Windows 10 client.

## Result
![Certificate seen in the browser](images/browser-certificate.jpg)

## What I learned
- How a chain of trust works.
- Why a browser must trust the root CA before it trusts a website.

*Private keys and the XCA database are not included in this repository.*
