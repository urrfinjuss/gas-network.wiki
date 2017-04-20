# Windows Installation:

1. Install Cygwin with minimal set of components:

 * wget
 * gcc
 * make
 * git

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


