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

#### GCC 크로스 컴파일

* gcc 다운로드
** https://gcc.gnu.org/releases.html
** Release Version 4.9.4



## 참고자료

* http://osdevlog.tistory.com/1