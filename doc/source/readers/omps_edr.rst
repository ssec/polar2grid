OMPS EDR Reader
===============

.. automodule:: polar2grid.readers.omps_edr
    :noindex:

Command Line Arguments
----------------------

.. argparse::
    :module: polar2grid.readers.omps_edr
    :func: add_reader_argument_groups
    :prog: polar2grid.sh -r omps_edr -w <writer>
    :passparser:

Execution Examples
-----------------------

.. raw:: latex

    \begin{minipage}{\linewidth}

Examples:

.. code-block:: bash

    polar2grid.sh -r omps_edr -w geotiff -f <path to files>/<list of files>

    polar2grid.sh -r omps_edr -w geotiff -h

    polar2grid.sh -r omps_edr -w geotiff --list-products -f ../edr/V8TOZ-EDR_v4r3_j01_s202604071737340_e202604071738115_c202604071754350.nc

    polar2grid.sh -r omps_edr -w geotiff -p ColumnAmountO3 AerosolIndex Reflectivity331 -f omps/V8TOZ-EDR*.nc

    polar2grid.sh -r omps_edr -w geotiff -g polar_alaska -p s_ColumnamountSO2_TRL s_ColumnamountSO2_STL --no-filter-negative-so2 -f V8TOS-EDR_v4r5_n21_s202606221748558_e202606221749333_c202606222024346.nc

    polar2grid.sh -r omps_edr -w hdf5 --add-geolocation --dtype float32 --no-filter-ozone-by-error-flag -f V8TOZ-EDR_*.nc

    polar2grid.sh -r omps_edr -w awips_tiled -p ColumnAmountO3 s_ColumnamountSO2_STL -g lcc_conus_1km --sector-id LCC --letters --compress -f /omps/V8TOS*.nc

.. raw:: latex

    \end{minipage}
