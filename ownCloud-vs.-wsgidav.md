This is a quick and dirty performance comparison between the ownCloud WebDav server and wsgidav.

A few tests are run:
* a recursive copy of a directory that mostly includes source files
* large file copies
* deletion of the directory in the first step

Both ownCloud and wsgidav are run on plain HTTP and locally. Data is stored on an SSD. ownCloud is configured with Redis caching, with Redis running locally and the connection being through a UNIX socket. Redis is also used for 'memcache.locking'. These are recommended performance settings for ownCloud (see https://doc.owncloud.org/server/10.0/admin_manual/configuration/server/caching_configuration.html). Wsgidav is run with its own HTTP server.

The "many files" used in the tests consist of a structure with 50 sub-directories. There are a total of 680 files adding up to 5.1MB.

The results:

## ownCloud

    time cp -r -v swift-k/src ~/work/wt/davfs/
    real    5m15.600s

    time cp 256M.dat ~/work/wt/davfs/
    real    0m1.877s

    time cp 1G.dat ~/work/wt/davfs/
    real    0m12.603s

    time rm -rf ~/work/wt/davfs/src
    real    3m28.880s

## wsgidav

    time cp -r -v swift-k/src ~/work/wt/davfs/
    real    0m5.657s

    time cp 256M.dat ~/work/wt/davfs/
    real    0m1.339s

    time cp 1G.dat ~/work/wt/davfs/
    real    0m12.469s

    time rm -rf ~/work/wt/davfs/src
    real    0m0.975s

