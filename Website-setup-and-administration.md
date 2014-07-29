Here are general instructions for deploying the **Fossil Calibrations** website and database...
```bash
# ...with brief command-line tests for most steps
```

_TODO: Discuss XAMPP (+ security lockdown) as an easier alternative?_

## System requirements for the webserver

The FCD website is not expected to see heavy traffic, but some of the database operations (esp. taxonomic search queries) are demanding. The current development server has these specs, which should serve as a minimum for system requirements:
- 1024MB RAM
- 1024MB VSwap
 ```bash
 $ free -m
              total       used       free     shared    buffers     cached
 Mem:          1024         87        936          0          0         21
 -/+ buffers/cache:         66        957
 Swap:         1024          0       1024
 ```

- 4 CPU Core Access (may not be fully used)
- 150GB SSD-Cached HDD Space
- 1Gbps Port
- 3000GB Bandwidth
- OS/version: CentOS 5 32-bit
 ```bash
 $ cat /etc/*release*
 CentOS release 5.10 (Final)
 
 $ uname -a
 Linux fossils.ibang.com 2.6.32-042stab090.5 #1 SMP Sat Jun 21 00:15:09 MSK 2014 i686 i686 i386 GNU/Linux
 ```

## Apache webserver
- version 2.2.3 (this should not be too precise)
 ```bash
 $ apachectl -v
 Server version: Apache/2.2.3
 ```

- configuration (typical modules, far more than we need but possibly useful for troubleshooting):
 ```bash
 $ apachectl -M
 Loaded Modules:
  core_module (static)
   mpm_prefork_module (static)
   http_module (static)
   so_module (static)
   auth_basic_module (shared)
   auth_digest_module (shared)
   authn_file_module (shared)
   authn_alias_module (shared)
   authn_anon_module (shared)
   authn_dbm_module (shared)
   authn_default_module (shared)
   authz_host_module (shared)
   authz_user_module (shared)
   authz_owner_module (shared)
   authz_groupfile_module (shared)
   authz_dbm_module (shared)
   authz_default_module (shared)
   ldap_module (shared)
   authnz_ldap_module (shared)
   include_module (shared)
   log_config_module (shared)
   logio_module (shared)
   env_module (shared)
   ext_filter_module (shared)
   mime_magic_module (shared)
   expires_module (shared)
   deflate_module (shared)
   headers_module (shared)
   usertrack_module (shared)
   setenvif_module (shared)
   mime_module (shared)
   dav_module (shared)
   status_module (shared)
   autoindex_module (shared)
   info_module (shared)
   dav_fs_module (shared)
   vhost_alias_module (shared)
   negotiation_module (shared)
   dir_module (shared)
   actions_module (shared)
   speling_module (shared)
   userdir_module (shared)
   alias_module (shared)
   rewrite_module (shared)
   proxy_module (shared)
   proxy_balancer_module (shared)
   proxy_ftp_module (shared)
   proxy_http_module (shared)
   proxy_connect_module (shared)
   cache_module (shared)
   suexec_module (shared)
   disk_cache_module (shared)
   file_cache_module (shared)
   mem_cache_module (shared)
   cgi_module (shared)
   version_module (shared)
   proxy_ajp_module (shared)
 ```

- ports and SSL (typical webserver, firewall **must** allow access on port :80 and :443)

#### Quick test


## Support for HTTPS and secure logins
- secure a domain name and set up DNS
- create and install certs (possibly self-signed, if just for admin users)
- configure apache to support SSL on standard port

#### Quick test

## MySQL database
- version: MySQL v 5.0.7 [client version: mysqlnd 5.0.7-dev] _[TODO: confirm on current machine]_
- location
- configuration tweaks
- installing the latest database
  - schema, logic and stored procedures
  - latest FCD data

_Note that MySQL v5.6 introduced full-text search for InnoDB tables, which would allow us to search all text in calibration records. Currently we search a wide variety of metadata, which works well enough._

#### Quick test


## PHP

- PHP configuration tweaks
  - `session.auto_start = 1`
  - tweaks to `my.cnf`
 ```conf
    [mysqld]
     ...
    # DEFAULT: thread_stack = 192K
    ## jimA: boosting this to support recursion in FCD!
    thread_stack = 1920K
 ```

#### Quick test

## Setting up the FCD website
- install files in proper location
- adjust paths or credentials to db
- configure apache to recognize and serve the site
  -  Force HTTPS for some pages
     YES, see these URLs to experience the bounce to HTTPS:
      - http://fossils.ibang.com/protected/addpub.php
      - https://fossils.ibang.com:643/protected/addpub.php
  - Edit these files (not in git!) for security and Apache config
      - /opt/lampp/etc/httpd.conf      // un-comment the Include statement for vhosts.conf below
      - /opt/lampp/etc/extra/httpd-vhosts.conf  // add entry for vhost fossils.ibang.com
      - /opt/lampp/etc/extra/httpd-ssl.conf     // modify vhost info for _default_:443
  - Modify iptables (in webmin control panel: Networking > Linux Firewall)
    ```bash
    ... in the main Packet Filtering table:
    Accept :: If protocol is TCP and input interface is eth0 and destination port is 643 :: secure browsing to VE 106 (fossils.ibang.com)
    ... in the NAT table:
    Destination NAT :: If protocol is TCP and source and destination ports are 643 :: forward HTTPS on port 643 to VE106:443
    ```

#### Quick test
- Test all site features (with old data, if necessary)
    - browsing/search studies
    - login as admin
    - login as reviewer
    - editing an existing study
    - creating a study
    - deleting a study
    - admin tools (all)
        - rebuild all calibration trees
          This seemed to work pretty quickly, monitoring with
          ```bash
          $ top -u nobody
          ```
        - update searchable multitrees, ~3 min
        - update calibrations-by-clade table, ~9 min
        - update auto-complete lists, ~8 min


## Site monitoring and administration
- start and stop the servers
- start automatically on (re)boot
- include phpmyadmin?
- monitoring tools?
- where to find error logs (OLD locations in Xampp installation):
  - /opt/lampp/var/mysql/fossils.ibang.com.err
  - /opt/lampp/var/mysql/fossils.log
  - /opt/lampp/var/mysql/fossils-slow.log
- responding to email and contact forms (new/shared mailbox?)
- using the site's "broadcast message" feature
- periodic updates to NCBI taxonomy

#### Quick test
