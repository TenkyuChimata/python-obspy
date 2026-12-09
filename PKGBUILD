# Maintainer:  cucullus <cucullus AT mail . ru>
pkgname=python-obspy
pkgver=1.5.2
pkgrel=1
pkgdesc='A Python framework for processing seismological data'
arch=(x86_64)
url='https://www.obspy.org/'
license=('LGPL-3.0-only AND LGPL-3.0-or-later AND Spencer-86 AND LicenseRef-Pivotal-Gmtime-R')
depends=(
    'glibc'
    'python'
    'python-dateutil'
    'python-decorator'
    'python-lxml'
    'python-matplotlib'
    'python-numpy'
    'python-requests'
    'python-scipy'
    'python-setuptools'
    'python-sqlalchemy'
)
makedepends=('python-build' 'python-installer')
checkdepends=(
    'python-geographiclib'
    'python-jsonschema'
    'python-packaging'
    'python-pyproj'
    'python-pytest'
)
optdepends=(
    'mseedindex: build MiniSEED time series indexes'
    'python-cartopy: map plotting'
    'python-geographiclib: geodetic distance and geographic TauP calculations'
    'python-jsonschema: validate MiniSEED quality control metrics'
    'python-odrpack: particle motion regression with SciPy 1.19 or later'
    'python-pyshp: ESRI shapefile export'
    'python-pytest: obspy-runtests'
    'python-pytest-json-report: obspy-runtests'
)
conflicts=('python-obspy-git')
source=(
    "obspy-$pkgver-source.tar.gz::https://github.com/obspy/obspy/archive/refs/tags/$pkgver.tar.gz"
    'csv-doctests-use-temporary-files.patch'
)
sha256sums=(
    'b4cead0a7de8d6d63f571b2c7585dc0ba44c1cca65ac8f332ccc58953b11895f'
    'ade4e116fc755355843d3bd43005bcda6b6c0574d238718335dfa9df9f0419af'
)

prepare() {
    cd "$srcdir/obspy-$pkgver"
    # obspy-runtests runs doctests in the installed package directory.
    patch -Np1 -i "$srcdir/csv-doctests-use-temporary-files.patch"
    # The tag archive has no Git metadata or generated release version file.
    printf '%s\n' "$pkgver" > obspy/RELEASE-VERSION
}

build() {
    cd "$srcdir/obspy-$pkgver"
    python -m build --wheel --no-isolation
}

check() {
    cd "$srcdir/obspy-$pkgver"
    python -m venv --clear --system-site-packages --without-pip "$srcdir/test-env"
    "$srcdir/test-env/bin/python" -m installer dist/*.whl

    cd "$srcdir"
    local obspy_dir
    obspy_dir=$("$srcdir/test-env/bin/python" -P -c 'import obspy; print(obspy.__path__[0])')
    cd "$obspy_dir"

    # Use the installed suite without the optional JSON reporting plugin.
    # These two doctests access examples.obspy.org and lack the network mark.
    PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 "$srcdir/test-env/bin/python" -P -m pytest \
        -o addopts= --doctest-modules --strict-markers -ra \
        --deselect=core/stream.py::obspy.core.stream.read \
        --deselect=signal/tf_misfit.py::obspy.signal.tf_misfit.plot_tfr
}

package() {
    cd "$srcdir/obspy-$pkgver"
    python -m installer --destdir="$pkgdir" dist/*.whl

    install -Dm644 obspy/signal/src/evalresp/README \
        "$pkgdir/usr/share/licenses/$pkgname/evalresp-README"
    install -Dm644 obspy/io/mseed/src/libmseed/README.md \
        "$pkgdir/usr/share/licenses/$pkgname/libmseed-README.md"
    sed -n '/^\/\* pivotal_gmtime_r /,/^\*\//p' obspy/io/mseed/src/libmseed/genutils.c \
        > "$pkgdir/usr/share/licenses/$pkgname/pivotal-gmtime-r"
    test -s "$pkgdir/usr/share/licenses/$pkgname/pivotal-gmtime-r"
}
