.. raw:: latex

    \newpage

Working with Data from the JPSS AWS Marketplace
-----------------------------------------------

Polar2Grid now supports basic image creation using data directly from the
JPSS Amazon Web Services (AWS) Marketplace as input. Please note
that these examples are supported when using the Bourne-Again Shell (bash).

Creating JPSS AWS VIIRS SDR Images
**********************************

One of the ways that NOAA distributes satellite data is through the
`JPSS AWS Marketplace <https://registry.opendata.aws/noaa-jpss/>`_.
Polar2Grid is able to access this freely available data allowing
users the capability to make images from the archive without downloading data. The
basic `polar2grid.sh` commands are the same; users can just
point to the input data from an external location. The
following examples demonstrate how to make VIIRS SDR images from
JPSS AWS data.

Polar2Grid includes a helper script, ``search_noaa_s3_viirs.sh``, in
``$POLAR2GRID_HOME/bin/`` to query the public NOAA S3 buckets and return the
matching ``s3://`` URIs for a given satellite, set of bands, and time range.

A helpful tool for determining when a satellite is observing a region
of interest for a certain date and time are satellite overpass schedules.
The University of Wisconsin-Madison `Space Science and Engineering
Center (SSEC) <https://www.ssec.wisc.edu/>`_ maintains orbit track
archives for many LEO meteorological satellites at this
`website <https://www.ssec.wisc.edu/datacenter/polar_orbit_tracks/>`_.
The orbit tracks are overlaid on a global map as well as higher resolution
maps of the different continents for a given day. In our example, we want to
identify the time range of data needed to make a NOAA-21 VIIRS image that
includes coverage of the entire Western United States on 1 December 2026. `The North American overpass schedule for
that day <https://www.ssec.wisc.edu/datacenter/polar_orbit_tracks/data/NOAA21/2026/2026_12_01_335/NA.gif>`_
is overlaid on a map as shown below.

.. raw:: latex

    \newpage

.. figure:: ../_static/example_images/NOAA21_NA_orbit_track_2026_12_01.gif
    :width: 80%
    :align: center

    NOAA21 satellite overpass locations and times over North America for December 1, 2026, in Universal Time Coordinated (UTC).

Looking at the orbit track map, I can see that I will need to choose a data time range between
20:44 to 20:49 UTC for complete Western US coverage for this day. Remember that the
orbit tracks represent the sub-satellite point on the earth; the actual swath
width of the VIIRS observations is approximately 3000 km. Using this information
I can first optionally execute the helper script by itself to verify the matching
SDR radiance and geolocation files on S3:

   .. code-block:: bash

      search_noaa_s3_viirs.sh -s n21 -b I01 -b M03 -b M04 -b M05 -b GITCO -b GMTCO \
          --start-time 2026-12-01T20:44 --end-time 2026-12-01T20:49

Then execute ``polar2grid.sh`` with ``search_noaa_s3_viirs.sh`` passed via command
substitution to generate the true color GeoTIFF:

   .. code-block:: bash

      polar2grid.sh -r viirs_sdr -w geotiff -p true_color --num-workers 8 -vvv \
          -f $(search_noaa_s3_viirs.sh -s n21 -b I01 -b M03 -b M04 -b M05 -b GITCO -b GMTCO \
          --start-time 2026-12-01T20:44 --end-time 2026-12-01T20:49)

The outcome is a 5 granule true color GeoTIFF image starting at 20:43 UTC 
and ending at 20:50 UTC. The image is shown below 
(``noaa21_viirs_true_color_20261201_204314_wgs84_fit.tif``) with 
added border and grid overlays.

.. raw:: latex

    \newpage

.. figure:: ../_static/example_images/NOAA21_VIIRS_Aggregated_AWS_example.png
    :width: 100%
    :align: center

    NOAA-21 VIIRS true color 5 granule aggregated image created using AWS data from the JPSS Marketplace. The image spans the time range 20:43 - 20:50 UTC on December 1, 2026.
