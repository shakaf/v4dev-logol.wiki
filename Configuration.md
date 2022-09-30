### Configuration

- [Nginx](#nginx-configuration)
- [Apache/httpd](#apache-httpd-configuration)


#### Nginx Configuration

Open and edit the nginx.conf file (depending on the installation path by default it is in the /etc/nginx/nginx.conf folder), add the following line of code:

```
add_header X-Frame-Options SAMEORIGIN;
add_header X-Content-Type-Options nosniff;
add_header X-XSS-Protection "1; mode=block";
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header 'Referrer-Policy' 'origin';
add_header 'Feature-Policy' "vibrate 'none';";
```

When finished, then restart the nginx service

```
service nginx restart
```

#### Apache Httpd Configuration

Open and edit the httpd.conf file (by default the installation is in the /etc/conf/http/http.conf folder), then add the following line of code at the end of the file

```
#Separate Users & Groups
Apache users
Apache groups
ServerSignature Off
ServerTokens Prod
RewriteEngine On
RewriteCond %{THE_REQUEST} !HTTP/1\.1$
RewriteRule .* - [F]
Timeout 40
KeepAlive Off
```

When finished, then restart the httpd service

```
service httpd restart
```