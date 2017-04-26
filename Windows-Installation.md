# Windows Installation:

1. Install Cygwin with minimal set of components:

 * wget
 * gcc
 * make
 * git
 * freetype-devel (for GUI)
 * png (for GUI)

2. Start Cygwin terminal and follow the steps:

A. Download and compile [FFTW](http://www.fftw.org/download.html) library (version 3+)

* wget ftp://ftp.fftw.org/pub/fftw/fftw-3.3.6-pl2.tar.gz
* tar -xzf ./fftw-3.3.6-pl2.tar.gz
* cd fftw-3.3.6-pl2
* ./configure --prefix=/home/_USER_/usr/
* make 
* make install


B. Download and compile [GNU Scientific Library](https://www.gnu.org/software/gsl/):

* wget ftp://ftp.gnu.org/gnu/gsl/gsl-2.3.tar.gz
* tar -xzf gsl-2.3.tar.gz
* cd gsl-2.3
* ./configure --prefix=/home/_USER_/usr/
* make 
* make install


## (Optional) Setting-up the Visualization:
* To use GUI interface it is necessary to set-up Python:

Install Python by running Cygwin setup and adding python to installation (search for python and tick python-2.7). Add [Pip](https://bootstrap.pypa.io/get-pip.py) so you can easily add packages to Python.


