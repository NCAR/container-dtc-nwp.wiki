Welcome to the container-dtc-nwp wiki!

The MET and METViewer components are defined as sub-trees of the respective Git repositories for those tools using the commands listed below:<br>
* git subtree pull --prefix components/met       https://github.com/NCAR/container-dtc-met       v6.1
* git subtree pull --prefix components/metviewer https://github.com/NCAR/container-dtc-metviewer v2.3

Run the following command to save docker images to tarballs:<br>
* docker save -o dtc-nwp-software.tar.gz centos dtc-nwp dtc-ncl dtc-met dtc-metviewer
* docker save -o dtc-nwp-wps_geog.tar.gz dtc-nwp-wps_geog 
* docker save -o dtc-nwp-derecho.tar.gz  dtc-nwp-derecho
* docker save -o dtc-nwp-sandy.tar.gz    dtc-nwp-sandy 
