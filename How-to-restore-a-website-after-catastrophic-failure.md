# Requirements

* access to website GIT repository where One.NET installation and all of the custom code reside (e.g. https://github.com/yourhandle/onenetproject)
* access to SQL server database backup files. (typically that means at least two files: one for main One.NET database and another one for all of the custom tables)
* if applicable: SSL certificate public and private key (typically catastrophic failure will require reissue of the SSL certificate from the original issuer)
* properly configured IIS server and SQL server according to One.NET [hardware and software requirements](Hardware-and-software-requirements)

# Procedure

1. clone the repository 
2. open Visual studio project file
3. compile and build the project (*Build -> Build solution*)
4. restore database to new server
5. add SQL username with access to new database (required access rights are described in two SQL roles: *One.NET.Backend* for preview website and *One.NET.Frontend* for production, publically visible website). See appendix below
6. update the configuration of the One.NET website project with the new SQL credentials (username and password is typically stored in config transform files. See appendix below
7. create new IIS website (see appendix below)
8. publish the website to the new IIS server (*Build -> Publish*) See appendix below

# Appendix
## Adding SQL roles 
[[images/sql-add-roles.jpg]]
## Editing config transform
[[images/editing-config-transform.jpg]]
## Adding IIS website
[[images/adding-iis-website.jpg]]
[[ images/adding-iis-website-2.jpg]]
## Publishing via Visual Studio
[[images/publish-dialog.jpg]]



