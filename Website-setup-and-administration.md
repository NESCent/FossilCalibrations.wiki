_Step by step instructions for installing the **Fossil Calibrations** website and database, with mini-tests along the way..._

_TODO: Discuss XAMPP (+ security lockdown) as an easier alternative?_

## System requirements for the application server

The FCD website is not expected to see heavy traffic, but some of the database operations (esp. taxonomic search queries) are demanding. The current development server has these specs, which should serve as a minimum for system requirements:
- RAM: 
- disk space: 
- OS/version: 
- port and firewall settings: 

#### Quick test

## Apache webserver
- version
- configuration
- ports and SSL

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
      ```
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
