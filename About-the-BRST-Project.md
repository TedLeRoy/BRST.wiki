Welcome to the BRST wiki!

The Border Router Security Tool requests some input from you. The input is used to generate a secure configuration file that can be copied, saved, and pasted into your router via a terminal connection.

It is web based. To use it, just visit <https://borderroutersec.org>, or download a .zip of all the files from  <https://github.com/TedLeRoy/BRST/archive/master.zip> and upload them to the web root on you own server. Browse to the web root of that server, and fill out the form then click submit as you would at the hosted site.

Some major features:

- Generated configuration addresses the following general areas of security concern:
    - Disabling unneeded global and interface services
    - Enabling helpful services
    - Handling of obviously false traffic
    - Controlling access to the router
    - Configuring logging and network time protocol
    - Logging administrator changes to the configuration

- Security of the tool itself:
    - Site is hosted on a server that supports HTTPS
    - A valid certificate from GoDaddy is applied to the site
    - Processing occurs on the browser side (on your computer), not on the server
    - If you're still concerned, you can download the files and run it on your own web server

Languages used in creating and maintaining the tool:

- Hypertext Markup Language - HTML - used for presentation of all the pages
- Cascading Style Sheets - CSS - used to format all pages
- Bootstrap - formats CSS to allow rapid deployment and multi-platform use
- Javascript - The work horse that controls the logic and flow on many pages and on the "back end"

Contributing to the project:

- The BRST is an open source project. You can download and modify the files. If you would like to share new functionality or a new feature, please test your changes and issue a pull request at <https://github.com/TedLeRoy/BRST/compare>
- Tell me about features you'd like to see at <https://github.com/TedLeRoy/BRST/issues>
- Report bugs at <https://github.com/TedLeRoy/BRST/issues>
- Tell people about the project