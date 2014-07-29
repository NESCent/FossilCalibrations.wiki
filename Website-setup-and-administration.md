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
- version(s)?
- location
- configuration tweaks
- installing the latest database
  - schema, logic and stored procedures
  - latest FCD data

#### Quick test

## Setting up the FCD website
- install files in proper location
- adjust paths or credentials to db
- configure apache to recognize and serve the site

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
- start automatically on (re)boot
- include phpmyadmin?
- monitoring tools?
- where to find error logs (OLD locations in Xampp installation):
  - /opt/lampp/var/mysql/fossils.ibang.com.err
  - /opt/lampp/var/mysql/fossils.log
  - /opt/lampp/var/mysql/fossils-slow.log
- responding to email and contact forms (new/shared mailbox?)
- using the site's "broadcast message" feature

#### Quick test
