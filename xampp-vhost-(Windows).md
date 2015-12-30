# Creating vhost configuration on Windows (XAMPP) server #

1. Edit `C:\xampp\apache\conf\extra\httpd-vhosts.conf`
2. Add following lines at the end of the file:
```
<VirtualHost *:80>

    ServerName framework.localhost
    ServerAlias framework.localhost
	
	DocumentRoot "D:/localhost/alien-framework/public"
	
	php_flag magic_quotes_gpc off
	php_flag register_globals off
	php_flag html_errors on
	php_flag display_errors on
	php_value short_open_tag 1
	
	php_value xdebug.remote_enable on
    php_value xdebug.remote_handler dbgp
    php_value xdebug.remote_host framework.localhost
    php_value xdebug.remote_port 9000
    php_value xdebug.remote_log D:/localhost/echelon.xdebug.log
	
	<Directory "D:/localhost/alien-framework/public">
		DirectoryIndex index.php
		Options All
		AllowOverride All
        Require all granted
        Order Allow,Deny
        Allow from all
	</Directory>
	
</VirtualHost>
```

**Note**: Assuming project is in `D:/localhost/alien-framework` directory

Do not forget to edit Windows hosts file: add following line into `C:\Windows\System32\drivers\etc\hosts`:

`127.0.0.1 framework.localhost` (same as *ServerName* or *ServerAlias*)