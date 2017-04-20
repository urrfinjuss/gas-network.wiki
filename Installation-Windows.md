# Windows Installation:

1. Install Cygwin with minimal set of components:

 * wget
 * gcc
 * make

2. Start Cygwin terminal and install:
 Download and compile [FFTW](http://www.fftw.org/download.html) library (version 3+)

* wget ftp://ftp.fftw.org/pub/fftw/fftw-3.3.6-pl2.tar.gz
* tar -xzf ./fftw-3.3.6-pl2.tar.gz
* cd fftw-3.3.6-pl2
* ./configure --prefix=/home/_USER_/usr/
* make 
* make install


 Download and compile [GNU Scientific Library](https://www.gnu.org/software/gsl/)


