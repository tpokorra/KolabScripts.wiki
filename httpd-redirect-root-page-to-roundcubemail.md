on a clean CentOS installation:

`/etc/httpd/conf.d/welcome.conf`

add at the bottom:
```
<VirtualHost *:80>
   Servername localhost
   RedirectMatch ^/$ https://mykolab.example.com/roundcubemail
</VirtualHost>
```