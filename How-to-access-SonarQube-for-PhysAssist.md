From your machine:
`ssh -D 1080 username@unix[insert your favorite number].csc.calpoly.edu`

Setup a SOCKS5 proxy in your web browser.

Instructions for Firefox: https://drive.google.com/open?id=0B4UZ1ufvKJWJaGxqaUdGSGFvNHc

Now all web requests from Firefox are tunneled through the SSH connection and originate from the CSL machines.

Enter this in the address bar of your browser: http://129.65.158.174:9000/

Note: SonarQube analysis may be a little unreliable based on a few factors:
* If any source files do not compile (because of error(s)), SonarQube will not have them available for analysis.
* For some reason I get slightly different metrics (bugs, code smells, vulnerabilities, etc.) when I run SonarQube on my own machine.