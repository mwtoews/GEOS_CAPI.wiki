# Steps to update
```
# remove previous files
rm geos_c.h NEWS

# extract new files, move them
tar xfj .downloads/geos-3.6.1.tar.bz2
mv geos-3.6.1/NEWS .
mv geos-3.6.1/capi/geos_c.h .
rm -rf geos-3.6.1

# git things
git add NEWS geos_c.h
git commit --author "GEOS <geos@osgeo.gov>" --date "2016-12-24 00:00:00.000000000 +1200" --message "GEOS 3.6.1 with C API 1.10.1"
git push
```