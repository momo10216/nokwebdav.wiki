# Welcome to NoK-WebDAV
This is a Joomla component (tested on Joomla 3.x) for providing WebDAV support from Joomla.

## Benefits
* Your Joomla users can use WebDAV (Cloud space) with their username / password
* You can provide multiple shares/containers with different permissions for read, create, change and delete

## Hints
* For CGI/FastCGI you need to add a .htaccess (see below)
* If your shared directory are accessable from internet, disable access

### CGI/FastCGI
Add a new file called .htaccess to components/com_nokwebdav
#### 1. Solution
    <IfModule mod_rewrite.c>
    	RewriteEngine on
    	RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization},L]
    </IfModule>
#### 2. Solution
    <IfModule mod_rewrite.c>
     	RewriteEngine on
    	RewriteCond %{HTTP:Authorization} ^Basic.*
    	RewriteRule ^(.*) $1?Authorization=%{HTTP:Authorization} [QSA,C]
    	RequestHeader unset Authorization
    </IfModule>
#### 3. Solution (Apache 2.4)
    CGIPassAuth on
### Disable direct access
Add a new file called .htaccess to your shared directory:

    AuthType Basic
    AuthName "Test"
    Require valid-user