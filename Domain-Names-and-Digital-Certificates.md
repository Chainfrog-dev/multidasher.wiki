# Domain Names and Digital Certificates

HTTPS provides secure encrypted communication between your web browser and the web server. It is enabled by obtaining a digital certificate for your domain name. This is why you need to have a domain name, or domain sub-name for your MultiDasher installation, and to edit or add an "A Record" for your domain name so it points to your MultiDasher machine's IP address.

The validity of digital certificates is ensured by the Certificate Authorities (CAs) that issue them, and for your browser to accept a digital certificate from a web site, a copy of the "root certificate" owned by the Certificate Authority needs to be pre-loaded into your web browser. If your certificate isn't signed by a known CA, your site visitors will see red warning pages popping up.

Digital certificates are also used to provide proof of identity. Unfortunately, because of this there are plenty of companies out there that charge you for your certificate on the implication that they will perform some kind of identity check. But for the purposes of web browser/server communications identity is not that important. 

Fortunately [Let's Encrypt](https://letsencrypt.org/) is a free, automated, and open Certificate Authority and their root certificate is present in all major browser releases.

The MultiDasher installation script includes a section that walks you through obtaining a Let's Encrypt signed certificate and verifies that it is installed and works correctly. All you have to do is ensure that your domain's "A Record" is set up correctly, usually by logging in to your domain registrar's site and following the instructions there.

