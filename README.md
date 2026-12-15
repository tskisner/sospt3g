# sospt3g

SPT3G Software Customized for Simons Observatory

See [the upstream spt3g repository for source and documentation](https://github.com/CMB-S4/spt3g_software).

## Typical Build

If you are using a conda environment for all dependencies then:

    CMAKE_ARGS="-DCMAKE_INSTALL_PREFIX=${CONDA_PREFIX}" \
    CMAKE_BUILD_PARALLEL_LEVEL=4 pip install -v --prefix=${CONDA_PREFIX} .

## Upstream Version

The last sync from the upstream spt3g_software repository was at git hash:
```
3825e265afdfbfe8fe73313e6bb650c506aaaecc
```
