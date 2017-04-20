Welcome to the gas-network wiki!
A. The program compiles and runs under Linux. 
Additional Requirements:
1. FFTW 3+

2. GNU Scientific Library

3. Python 2.7+ (for Optional Visualization)

B. Compiles and runs on Windows.

1. Download and install Cygwin64:

Mandatory components: 
wget, gcc, make, ?

2. Download and compile FFTW 3:

wget ftp://ftp.fftw.org/pub/fftw/fftw-3.3.6-pl2.tar.gz

tar -xzf ./fftw-3.3.6-pl2.tar.gz

cd fftw-3.3.6-pl2

./configure --prefix=/home/<UserName>/usr/

make

make install


C. The program does not compile under Windows with MinGW. 
Requires:
1. MinGW + MSYS ()

2. FFTW3+ for Windows (using precompiled libraries available at FFTW.org).
   Note:

   dlltool.exe --def libfftw3-3.def --dllname libfftw3-3.dll --output-lib libfftw3.a

3. Compile GNU GSL by downloading GSL and executing in MSYS (bash):

   configure --build=x86_64-linux-gnu --host=mingw32 --prefix=/mingw

   make

   make install

in MinGW Shell.

Issues: the getline() function is not available in MinGW because stdio.h requires libc, which is not used 
by MinGW. 

