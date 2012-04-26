[[resources/nb_architecture_half_size.png|border]]

NB is packaged as a Django project and is designed for use with Postgres and Apache. In a simple single-server setup, Apache handles requests, serving static content directly from disk and sending all other requests to the NB django application over mod_wsgi. Other web servers may be substituted for Apache -- we only provide documentation for Apache installations.

Installing NB, you will configure the following services:
* Apache
* Postgres
* Nb Application Settings


### NB Directory Structure
NB Application Files
* Static Content (JS, icons, etc)
* Django Application Files

Media Files
* Uploaded PDFs
* Image cache (converted pngs)
The typical installation places NB application files in the home directory of the Apache/Django user (www-data on Ubuntu/Debian) and the media files in /var/local/nb

## Warning: config files, makefile in transition
The following instructions require the makefile and config file naming from branch colin_play. This will be merged into the Master branch, shortly, making this notice irrelevant.

## 1. Obtain NB
Download a packaged archive (link)
``` bash
cd ~
tar xvzf nb-lksjfdsd.tar.gz
export NB_INSTALL_DIR=`pwd`
or pull from revision control (requires the Git client)
cd ~
git clone http://todo..
```
You may install NB in a user home directory (perhaps of server user such as www-data) or a more general location such as /opt . Take a moment and move NB to its final install location. The install scripts assume NB is located in the directory from which it will be run.

Ready? For convenience, store you location (not required).
``` bash
cd nb
export NB_INSTALL_DIR=`pwd`
```

## 2. Dependencies
On a typical Debian-like (Ubuntu etc...) distribution, NB requires the following packages: (packages in square brackets are optional)
* python (>= 2.6)
* python-psycopg2
* postgresql (>= 8.4)
* imagemagick
* [pdfedit]
* postgresql-plpython-8.4
* python-pypdf
* context (for rich, i.e. annotated pdf generation)
* apache (>= 2)
* apache mod-wsgi

On Ubuntu/Debian systems, you can check whether you have these installed by running: 
`make check_prereqs`

On Ubuntu/Debian systems, install all prereqs by running: 
`make install_prereqs`

