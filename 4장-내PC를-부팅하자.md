## 4. Booting, Boot Loader

### Booting

-  PC 켜지고, OS가 실행되기 전까지 수행되는 작업
-  booting 과정
   1. 전원 켜짐
      - 부팅과정 중 하드웨어와 관련된 작업을 BIOS가 담당 
         - (Basic Input/Output System)
   2. POST (Power On Self Test:: BIOS에서 수행하는 테스트, 초기화)
      - 프로세서 초기화
      - 메모리 검사 / 초기화
      - 주변장치 검사 / 초기화
   3. Boot Loader 이미지를 메모리 (Ox7C00) 에 복사
      - BIOS는 POST 완료 후, 각종 장치를 검사해 앞부분에 부트로더가 있는지 검사 후, 존재시 메모리에 복사
   4. Boot Loader (= Bootstrap 코드)
      - BIOS에서 처음 제어를 넘겨받음 
      - OS 이미지를 1MB 이하의 메모리로 복사
      - 보호모드 전화
   5. 32비트 커널
      - 64비트 커널을 2MB 이상의 메모리로 복사
      - IA-32E 모드로 전환
   6. 64비트 커널
      - 멀티코어 설정 / 초기화
      - 멀티테스킹 모듈 초기화
      - 메모리 관리 모듈 초기화
      - 주변장치 초기화
      - 그래픽 모드로 전환
      - 응용프로그램 실행

### Boot Loader

- 외부 저장매체에서 가장 첫번째 섹터 MBR (Master Boot Record) 에 있는 작은 프로그램
   - MBR
      - 이 영역에 부트로더 외에 디스크 파티션 정보도 있음
   - Sector
      - 디스크를 구성하는 데이터 단위 (512바이트)
   - Partition
      - 디스크 영역을 논리적으로 구성하는 단위

#### 역할

1. OS 실행에 필요한 환경 설정
2. OS 이미지를 메모리에 복사

#### 찾는 방법

- 디스크를 부팅할 용도로 사용하지 않을 경우, 첫번째 섹터는 데이터가 저장
- BIOS는 읽은 512바이트 중, 가장 마지막 2바이트 값이 Ox55, OxAA 인지 검사하여 부트로더 인지 확인


### QUEM 실행결과

- command
   - ```$ qemu-system-x86_64 -L -m64 -fda ~/Documents/workspaces/denux/DENUX/Disk.img -localtime -M pc```

- 실행결과
   - 4.3.2 부트로더 실행성공
      - https://github.com/cocagolau/Dec7_Study_Denux/commit/ce07a9d7922d43e6bf0490c3c8bb91243601f028
      - ![](https://github.com/cocagolau/static/blob/master/images/denux/4%EC%9E%A5/4.3.2%20%EC%8B%A4%ED%96%89-%EC%84%B1%EA%B3%B5.png?raw=true)

   - 4.3.2 부트로더 실행실패
      - https://github.com/cocagolau/Dec7_Study_Denux/commit/ce07a9d7922d43e6bf0490c3c8bb91243601f028
      - ![](https://github.com/cocagolau/static/blob/master/images/denux/4%EC%9E%A5/4.3.2%20%EC%8B%A4%ED%96%89-%EC%8B%A4%ED%8C%A81.png?raw=true) 
      - ![](https://github.com/cocagolau/static/blob/master/images/denux/4%EC%9E%A5/4.3.2%20%EC%8B%A4%ED%96%89-%EC%8B%A4%ED%8C%A82.png?raw=true) 

   - 4.3.3 화면제어
      - https://github.com/cocagolau/Dec7_Study_Denux/commit/9885c90030a91f3a86f0c71db58fea0d98a46103
      - ![](https://github.com/cocagolau/static/blob/master/images/denux/4%EC%9E%A5/4.3.3%20%ED%99%94%EB%A9%B4%EC%A0%9C%EC%96%B4.png?raw=true) 

   - 4.3.4 세그먼트 레지스터 초기화
      - https://github.com/cocagolau/Dec7_Study_Denux/commit/4123a7abd114faf1c81dd2d07fac9f5581292463
      - https://github.com/cocagolau/Dec7_Study_Denux/commit/aacf1e769f685b6a96a484a903be1d3e9ffccdad
      - ![](https://github.com/cocagolau/static/blob/master/images/denux/4%EC%9E%A5/4.3.4%20BootLoader.png?raw=true) 
 




