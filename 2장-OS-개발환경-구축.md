## 설치

### 2.1 GCC 설치

* Command Line Tools for Xcode 설치
  * https://developer.apple.com/downloads/
    * Release Date (Mar 8, 2012)
    * 참조사이트에 나온대로 설치하려 하였으나 아래 에러로 실패
      * ```Install Mac OS X 10.7 - This software can only be installed on Mac OS X 10.7```
    * http://macnews.tistory.com/4243 를 참고하여 Terminal로 설치 재시도
      * ```$ xcode-select --install```
  * nasm도 포함
    * ``` $ nasm -version ``` --> ``` NASM version 0.98.40 (Apple Computer, Inc. build 11) compiled on Nov 15 2016 ```


### 2.2 크로스 컴파일러 만들기
* 32/64bit 컴파일이 지원되므로, 아래 과정이 필요없음

* GNU Binutils 설치
  * https://www.gnu.org/software/binutils/
  * binutils-2.27.tar.gz
  * binutils-2.27 디렉토리로 이동 후 아래 명령 실행
    * ``` $ export TARGET=x86_64-pc-linux ```
    * ``` $ export PREFIX=/Volumes/Data/Denux/cross ```
    * ``` $ ./configure --target=$TARGET --prefix=$PREFIX --enable-64-bit-bfd --disable-shared --disable-nls ```
    * ``` $ make configure-host ```
    * ``` $ make LDFLAGS="-all-static" ```
    * ``` $ make install ```
  * 설치 후 확인
    * ``` $ /Volumes/Data/Denux/cross/bin/x86_64-pc-linux-ld --help | grep "supported " ```

#### GCC 크로스 컴파일하기
* gcc 다운로드
** https://gcc.gnu.org/releases.html
** Release Version 4.9.4
  * gcc-4.9.4 디렉토리로 이동 후 아래 명령 실행
    * ``` $ export TARGET=x86_64-pc-linux ```
    * ``` $ export PREFIX=/Volumes/Data/Denux/cross ```
    * ``` $ export PATH=$PREFIX/bin:$PATH ```
    * ``` $ ./configure --target=$TARGET --prefix=$PREFIX --disable-nls --enable-languages=c --without-headers --disable-shared --enable-multilib ```
      * Error ```configure: error: Building GCC requires GMP 4.2+, MPFR 2.4.0+ and MPC 0.8.0+.```
      * https://github.com/runtimejs/runtime/issues/19 참고
        * ```$ brew install gmp ```, ```$ brew install mpfr ```, ```$ brew install libmpc ```
           * http://wiki.osdev.org/GCC_Cross-Compiler (Mac OS X Users section)
           * http://apple.stackexchange.com/questions/38222/how-do-i-install-gcc-via-homebrew/38247#38247
    * ``` $ make configure-host ```
    * ``` $ make all-gcc ```
    * ``` $ make install-gcc ```
      * 실행시 에러
        * ...
  * 설치 확인
    * ``` $ /Volumes/Data/Denux/cross/bin/x86_64-pc-linux-gcc -dumpspecs | grep -A1 multilib_options ```

### 2.5 QEMU 설치
* https://github.com/psema4/pine/wiki/Installing-QEMU-on-OS-X
* ``` $ sudo port install qemu ```
  * ``` $ qemu-system-x86_64 -version ``` . -> ``` QEMU emulator version 2.8.0 ```

## 참고자료

* http://osdevlog.tistory.com/1