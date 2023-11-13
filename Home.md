# **Project Setup**
SilverStirpe is php based CMS. It require Apache web server, PHP and MySQL. In this project, I have created virtual hosts with specific URL.
VirtualHost configurations done in seperate file httpd-vhosts.conf. 

## Configure Homebrew httpd in Mac 

Open up httpd.conf file resides in /usr/local/etc/httpd. Uncomment following lines
01. LoadModule vhost_alias_module lib/httpd/modules/mod_vhost_alias.so
02. Include /usr/local/etc/httpd/extra/httpd-vhosts.conf
