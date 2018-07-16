1. Activate your mod_header : 
`a2enmod headers`

2. Config you virtual host

`<VirtualHost dummy.com:80>`

        DocumentRoot /var/www/html

        ServerAdmin webmaster@dummy.com

        ServerName dummy.com

        RequestHeader set Host 'dummy.com'

        RequestHeader unset X-Forwarded-Host

        ServerAlias dummy.com

        UseCanonicalName On

`</VirtualHost>`