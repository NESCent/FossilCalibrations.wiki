The Fossil Calibrations website is built using a typical LAMP stack (Linux, Apache, MySQL, PHP). Here are the versions of each that we've used in development:

- [CentOS](http://www.centos.org/download/) 5.10 (32-bit)
- [Apache](http://httpd.apache.org/download.cgi) 2.2.3
- [MySQL](http://dev.mysql.com/downloads/mysql/) 5.5.8
- [PHP](http://php.net/downloads.php) 5.3

These should be considered _minimum_ versions in all cases. Newer versions should work as well or better, but may require tweaks to configuration or (rarely) source code.

Once these are in place, you'll need to:

X. Secure a domain name and install a matching SSL cert (possibly self-signed, for admins only)

X. Clone the [FossilCalibrations](https://github.com/NESCent/FossilCalibrations) repository
```bash
cd /path/to/local
git clone git@github.com:NESCent/FossilCalibrations.git
```

X. Configure Apache to read the website from the *root folder* of the local repo
```bash
<VirtualHost *:80> 
   ServerAdmin admin@mysite.com 
   DocumentRoot /path/to/local/FossilCalibrations 
   ServerName fossils.mysite.com  
</VirtualHost>
```

X. Configure Apache to support secure (HTTPS) access to the website
```bash
<VirtualHost _default_:443>
  DocumentRoot "/opt/lampp/htdocs/fossil-calibration"
  ServerName fossils.mysite.com:443
  ...
```

X. Configure MySQL to support recursive stored procedures with [**thread_stack**](http://dev.mysql.com/doc/refman/5.0/en/server-system-variables.html#sysvar_thread_stack), and possibly [**max_sp_recursion_depth**](http://dev.mysql.com/doc/refman/5.0/en/server-system-variables.html#sysvar_max_sp_recursion_depth) in more recent versions.
```config
[mysqld]
thread_stack = 1920K
```

X. Configure PHP to support automatic session init for each request
```config
session.auto_start = 1
```
