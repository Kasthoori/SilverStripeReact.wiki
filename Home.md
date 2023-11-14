# **Project Setup**
SilverStirpe is php based CMS. It require Apache web server, PHP and MySQL. In this project, I have created virtual hosts with specific URL.
VirtualHost configurations done in seperate file httpd-vhosts.conf. 

## Configure Homebrew httpd in Mac 

Open up httpd.conf file resides in /usr/local/etc/httpd. Uncomment following lines
01. LoadModule vhost_alias_module lib/httpd/modules/mod_vhost_alias.so
02. Include /usr/local/etc/httpd/extra/httpd-vhosts.conf

After navigating to the http-vhosts.conf file add following codes
```
<VirtualHost *:80>
   DocumentRoot "/usr/local/var/www/silverstripe/testone"
   ServerName www.testone.com
</VirtualHost>

<VirtualHost *:80>
   DocumentRoot "/usr/local/var/www/silverstripe/testtwo/SilverStripeReact"
   ServerName www.testtwo.com
</VirtualHost>
```

As a last step add following lines to the /etc/hosts file
```
127.0.0.1	localhost
255.255.255.255	broadcasthost
::1             localhost
127.0.0.1       www.testone.com
127.0.0.1       www.testtwo.com
```

## Create SilverStripe Project

To create SilverStripe project, navigate to /usr/local/var/www/silverstripe/testtwo and create project by following command

composer create-project silverstripe/installer SilverStripeReact

## Integrate React with SilverStripe

First, to install npm issue following command
01. npm init -> This will generate package.json file
After install package.json now install webpack and webpack-cli by issuing following command
02. npm i --save-dev webpack webpack-cli
03. npm i --save-dev babel-loader @babel/polyfill @babel/core

After successfully installing webpack and babel, it needs to create entry point by issuing following command to create folder
mkdir themes/simple/javascript/react

create index.jsx file inside react folder and enter following code for testing purposes
```
const Cool = () => {
   console.log('Cool');
}
Cool();
```

Before testing this it needs to create webpack.config.js file in root directory. 
```
const path = require('path')

const webpack = require('webpack')

module.exports = {

    entry: [
        '@babel/polyfill',
        path.resolve(__dirname, 'themes/simple/javascript/react/index.jsx')
    ],
    output: {
        filename: 'javascript/bundle.js',
        path: path.resolve(__dirname, 'themes/simple')
    },
    mode: 'development',
    module: {
        rules: [
            {
                test: /\.jsx$/,
                use: {
                    loader: 'babel-loader'
                }
            }         
        ]
    }
}
```

Finally need to add `build: 'webpack'` to the script section of package.json file

Add following line to Page.ss file located inside template/Layout folder. 

In Page.ss file insert following line. Change the script to bundle. 

```
<% require themedJavascript('bundle') %>
```

In index.jsx create the callback function and log COOL 

```
const Cool = () => {
    console.log("COOL");
}
```

run `npm run watch`

then COOL display in console

### Installing React

`npm i react react-dom`

install babel preset

```
npm i --save-dev @babel/preset-env @babel/preset-react
```

Now create .babelrc in root directory

```
{ "preset": [ "@babel/preset-evn", "@babel/preset-react"]}
```

Create components folder under themes/simple/javascript/react 

Create Page.jsx inside components

Finally, in main Page.ss add following codes

```
         <div class="inner typography line">
		<div id="react-entry"></div>
		$Layout
         </div>
```
To avoid duplication remove $Layout and add $Title to show title of each page

