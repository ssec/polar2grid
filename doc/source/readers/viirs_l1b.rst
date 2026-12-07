VIIRS L1B Reader
================

.. automodule:: polar2grid.readers.viirs_l1b
    :noindex:

Command Line Arguments
----------------------

.. argparse::
    :module: polar2grid.readers.viirs_l1b
    :func: add_reader_argument_groups
    :prog: polar2grid.sh -r viirs_l1b -w <writer>
    :passparser:

Examples:

.. code-block:: bash

    $POLAR2GRID_HOME/bin/polar2grid.sh -r viirs_l1b -w geotiff -h

    polar2grid.sh -r viirs_l1b -w geotiff --list-products -f ../data/*.nc

    polar2grid.sh -r viirs_l1b -w geotiff -p m01 -f /l1b/VJ102MOD.A2022257.1748.001.2022258055009.nc l1b/VJ103MOD.A2022257.1748.001.2022258054957.nc

    polar2grid.sh -r viirs_l1b -w hdf5 -p i01 i02 -g lcc_fit --add-geolocation -f VJ202IMG.A2026333.2118.021.2026334025347.nc VJ203IMG.A2026333.2118.021.2026334024117.nc 

    polar2grid.sh -r viirs_l1b -w geotiff -p true_color false_color -f VJ202*.A2026333.2118*.nc VJ203*.A2026333.2118*.nc
