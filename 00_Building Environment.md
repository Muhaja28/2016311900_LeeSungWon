# 수행 환경 구축 및 예제 실행 1 (2026-12-11)

우선 제일 먼저, 프로젝트의 실행을 위한 환경 구성을 수행한다. 구성해야 할 환경은 아래와 같다.

|필요한 작업 또는 환경|사용 목적|
|-|-|
|1. git init 및 repository(repo) 연결|프로젝트 수행 과정을 기록하기 위함|
|2. Windows Subsystem for Linux(WSL) 설치|작업 환경인 Windows 에서 Linux 개발 툴을 사용하기 위함|
|3. Docker Desktop 설치|가상화 컨테이너를 통해 KLEE 설치 및 사용하기 위함|
|4. 설치된 Docker Desktop을 활용하여, KLEE 설치|실제 사용할 기호 실행 툴|

## git 초기화, repo 연결과 Docker Desktop 설치 및 확인
**git init 및 repo 연결**은 이미 완료되었으며, WSL 및 Docker Desktop은 이전 개인 웹서버 개발에서 사용하였기에 이미 설치되어있다. 설치된 WSL과 Docker의 버전 확인 결과는 아래와 같다.

|환경|버전|확인용 터미널 명령어|
|-|-|-|
|WSL 소프트웨어 버전|2.7.13.0|wsl --version|
|Docker CLI|29.7.2|docker version|
|Docker Server Engine|29.7.2|docker version|
|docker-desktop 배포판의 WSL 실행 버전|2|wsl --list --verbose|
|Docker 컨테이너 타입|linux x86_64|docker info --format '{{.OSType}} {{.Architecture}}'|

*Windows에서 Linux container를 관리하기 위해 Docker Desktop을 채택하였다. 이후 과정은 VScode의 터미널을 이용한 CLI로 진행하고, 컨테이너의 시각적 확인에 Desktop UI를 활용한다.*

## KLEE 이미지 다운로드

KLEE 공식 설치 가이드에 따라 KLEE 3.0 이미지를 다운로드받는다. 이후 다운로드 받은 이미지를 container로 생성하여 실행한다.

```text
명령어 : docker pull klee/klee:3.0
결과 : 
Digest: sha256:8f76ff8a820e255b5b6503eb84dfb2e9e48dae52f46b6d82d1e67e492f63f2d2
Status: Downloaded newer image for klee/klee:3.0
docker.io/klee/klee:3.0
```

다운로드한 이미지의 태그를 확인한다. 

```text
명령어 : docker image ls klee/klee
결과 :
IMAGE           ID             DISK USAGE   CONTENT SIZE   EXTRA
klee/klee:3.0   8f76ff8a820e       13.8GB         2.92GB        
```

## KLEE 이미지로 컨테이너 생성 및 실행

다운로드한 이미지를 실행하여, linux bash shell로 KLEE 컨테이너를 실행한다. 이번 단계에서는 실행 후 버전 확인이 주 목적이기에, ```--rm``` 옵션을 넣어 임시 container로 생성한다.

```text
명령어 : docker run --rm -it --ulimit "stack=-1:-1" klee/klee:3.0 /bin/bash
결과 : 
klee@523d24979620:~$ # KLEE bash shell 진입
```

이후 실행된 컨테이너 내의 KLEE 및 clang 컴파일러, 커버리지 도구의 버전을 확인하여 모두 같은 LLVM 버전을 공유하는지 점검한다.

```bash
klee --version                  # KLEE 엔진
clang --version                 # 컴파일러
llvm-cov --version              # 커버리지 분석 도구
llvm-profdata merge --version   # 테스트 결과 종합 도구
```
|확인 대상|버전|
|-|-|
|KLEE|3.0|
|전 명령어의 LLVM 버전|13.0.1|

명령어들의 전체 수행 결과는 아래와 같다.
```text
klee@523d24979620:~$ klee --version
KLEE 3.0 (https://klee.github.io)
  Build mode: RelWithDebInfo (Asserts: TRUE)
  Build revision: dfa53ed4f5711ee2d378abb267bff1da8623f7e7

LLVM (http://llvm.org/):
  LLVM version 13.0.1
  Optimized build with assertions.
  Default target: x86_64-unknown-linux-gnu
  Host CPU: (unknown)
klee@523d24979620:~$ clang --version
clang version 13.0.1 (https://github.com/llvm/llvm-project.git 75e33f71c2dae584b13a7d1186ae0a038ba98838)
Target: x86_64-unknown-linux-gnu
Thread model: posix
InstalledDir: /tmp/llvm-130-install_O_D_A/bin
klee@523d24979620:~$ llvm-cov --version
LLVM (http://llvm.org/):
  LLVM version 13.0.1
  Optimized build with assertions.
  Default target: x86_64-unknown-linux-gnu
  Host CPU: (unknown)
klee@523d24979620:~$ llvm-profdata merge --version
LLVM (http://llvm.org/):
  LLVM version 13.0.1
  Optimized build with assertions.
  Default target: x86_64-unknown-linux-gnu
  Host CPU: (unknown)
klee@523d24979620:~$ 
```

환경 테스트가 정상적으로 종료되었으니, ```exit``` 하여 컨테이너를 정상 종료한다.

```text
명령어 : exit
결과 :
PS C:\Users\*\201631190_LeeSungWon> # powershell로 귀환. 내부 경로는 마스킹 처리
```

## KLEE 예제 실행

이제 실습용 container를 만들고, 간단한 예제를 만들어 결과를 확인한다.

```text
명령어 : docker run -it --name klee-practice --ulimit "stack=-1:-1" klee/klee:3.0 /bin/bash
결과 : 
klee@92d12ae3322d:~$ # bash shell 진입
```

이후, 컨테이너 내에서 실습 예제를 저장할 디렉터리를 생성한다.

```text
명령어 :
mkdir -p ~/example/sign_determinator
cd  ~/example/sign_determinator
pwd

결과 :
/home/klee/example/sign_determinator
```

해당 디렉터리에 실습용 C 언어 예제 코드를 생성한다. 다만, docker container 내부에 파일을 생성해야 하기에, 여러 방법을 물색해보았고, nano 등 터미널 편집기나 cat 명령어를 불편하게 사용하는 것보다는 VScode를 활용한 컨테이너 내부 편집을 선택하기로 했다. 환경 구축 과정은 아래와 같다.

1. VScode의 "Dev Containers" Extension 설치
2. VScode에서 "Dev Containers: Attach to Running Container..." 실행
3. Open Folder에서 /home/klee 선택 후 내부 browse

더 깊은 디렉터리로 들어가지 않은 이유는 상위 디렉터리의 다른 파일 접근의 가능성을 열어두었기 때문이다.

이후 실습 대상 예제 코드를 작성한다. 코드는 아래와 같다.

```c
#include <klee/klee.h>

int get_sign(int x){
    // 정수 x의 부호를 -1/0/1로 반환
    if(x==0) return 0;
    if(x<0) return -1;
    return 1;
}

int main(){
    int x;
    // 변수 x를 기호 실행의 변수(기호)로 선언
    // 이후 x에 값을 넣어, 기호 실행에 사용
    klee_make_symbolic(&x, sizeof(x), "x");
    return get_sign(x);
}
```

코드 저장 후, 성공적으로 저장되었는지, klee bash shell에서 아래 명령어로 확인한다. 

```text
명령어 : cat -n sign_determinator.c
결과 :
klee@92d12ae3322d:~/example/sign_determinator$ cat -n sign_determinator.c
     1  #include <klee/klee.h>
     2
     3  int get_sign(int x){
     4      // 정수 x의 부호를 -1/0/1로 반환
     5      if(x==0) return 0;
     6      if(x<0) return -1;
     7      return 1;
     8  }
     9
    10  int main(){
    11      int x;
    12      // 변수 x를 기호 실행의 변수(기호)로 선언
    13      // 이후 x에 값을 넣어, 기호 실행에 사용
    14      klee_make_symbolic(&x, sizeof(x), "x");
    15      return get_sign(x);
    16  }
```

이제 이 소스 코드를 clang compiler로 컴파일한다.

```bash
clang -I /home/klee/klee_src/include \
  -emit-llvm -c -g -O0 \
  -Xclang -disable-O0-optnone \
  sign_determinator.c -o sign_determinator.bc
```

표준입출력 헤더 외의 헤더가 사용되므로 헤더의 경로를 지정해주고, 컴파일 단계의 최적화를 비활성화 하여 LLVM bitcode를 생성한다.
결과 bitcode의 이름은 sign_determinator.bc로 하였다.

결과 bitcode가 정상적으로 생성되었는지 확인한다.

```text
명령어 : ls -lh sign_determinator.bc
결과 : -rw-r--r-- 1 klee klee 3.3K Dec 11 09:28 sign_determinator.bc

명령어 : file sign_determinator.bc
결과 : sign_determinator.bc: LLVM IR bitcode
```

이제 KLEE를 통해, 이 bitcode를 대상으로 한 기호 실행을 시행한다.

```text
명령어 : klee --max-time=30s --max-memory=1024 sign_determinator.bc
결과 :
KLEE: output directory is "/home/klee/example/sign_determinator/klee-out-0"
KLEE: Using STP solver backend
KLEE: SAT solver: MiniSat

KLEE: done: total instructions = 33
KLEE: done: completed paths = 3
KLEE: done: partially completed paths = 0
KLEE: done: generated tests = 3
```

탐색시간은 최대 30초로 제한하고, 메모리는 최대 1024MiB로 제한하였다.
순식간에 테스트가 진행되었고, 3개의 경로를 발견했다는 결과를 받았다.

이후 2개의 폴더가 생성된 것을 보았고, 내부를 출력해 보았다.

```text
명령어 : ls klee-out-0
결과 :
assembly.ll  messages.txt  run.stats         test000002.ktest  warnings.txt
info         run.istats    test000001.ktest  test000003.ktest

명령어 : ls klee-last
결과 :
assembly.ll  messages.txt  run.stats         test000002.ktest  warnings.txt
info         run.istats    test000001.ktest  test000003.ktest
```
두 개의 폴더가 출력되었고, 조사 결과, 이는 시행 횟수에 따른 넘버링으로 누적 저장되는 out-#과 가장 최근 생성한 디렉터리를 참조하는 last로 나뉜 것으로 이해하여, 다시 실행해보았다.

실제로 동일한 터미널 출력을 확인하였고, out-1 디렉터리가 생성된 것을 확인하였다.

다만 내용을 확인할 수 없어, ktest-tool을 활용하여 바이너리 테스트 내용을 읽을 수 있는 형태로 출력하기로 하였다.

```text
명령어 : 
ktest-tool klee-last/test000001.ktest
ktest-tool klee-last/test000002.ktest
ktest-tool klee-last/test000003.ktest

결과 : # 대표로 test000003
ktest-tool klee-last/test000003.ktest
ktest file : 'klee-last/test000003.ktest'
args       : ['sign_determinator.bc']
num objects: 1
object 0: name: 'x'
object 0: size: 4
object 0: data: b'\x00\x00\x00\x80'
object 0: hex : 0x00000080
object 0: int : -2147483648
object 0: uint: 2147483648
object 0: text: ....
```

출력 결과는 기호 입력 x, 기호 크기 4바이트를 명시하고 있다. 

변수 x는 코드에서 int 타입으로 선언되었고, ```klee_make_symbolic()``` 에서 기호 입력의 크기를 4byte로 지정하였기 때문에, 4byte signed int값인 -2147483648가 KLEE가 선택한 입력값이 되는 것이다. 확인 결과, test1, test2는 각각 0, 16843009을 선택하여, 생성된 입력이 각각 0, 양수, 음수로 예상 반환값인 0, 1, -1에 대응하는 입력임을 확인하였다. 추후 실제로 코드가 올바르게 작동하는지, 네이티브 재생으로 확인할 예정이다.

다만, 모든 상황에서 이렇게 눈으로 직접 검증할 수 없다고 예상되므로, 재생 라이브러리 ```libkleeRuntest```를 사용하기로 한다.

```text
명령어 : ls /home/klee/klee_build/lib/libkleeRuntest*
결과 : /home/klee/klee_build/lib/libkleeRuntest.so.1.0
```

라이브러리의 존재를 확인하였으니, 이제 결과물을 실행하여 테스트한다. 우선 예제  C 소스 코드의 Linux 네이티브 실행 파일을 생성한다.

```bash
clang -g \
  -I /home/klee/klee_src/include \
  sign_determinator.c \
  -L /home/klee/klee_build/lib \
  -Wl,-rpath,/home/klee/klee_build/lib \
  -lkleeRuntest \
  -o sign_determinator_native
```

결과, 디렉터리 내에 sign_determinator_native가 생성된 것을 볼 수 있다.

이후, 각 테스트에 대한 실행 결과를 보기위해, 생성된 실행 파일을 실행한다.

```bash
./sign_determinator_native
```

실행 시, ```KLEE-RUNTIME: KTEST_FILE not set, please enter .ktest path:```라는 런타임 메세지가 출력되고, path를 요구하는데, 여기에 디렉터리 내 .ktest 파일의 경로를 입력해주면, 해당 테스트 값을 통해 실행해주며, 그 결과는 ```echo $?``` 명령어로 알 수 있다.

```text
KLEE-RUNTIME: KTEST_FILE not set, please enter .ktest path: klee-last/test000001.ktest

명령어 : echo $?
결과 :
0 # test000001은 입력 0을 생성하였으므로 결과는 0이 맞다.
```

같은 테스트를 나머지 테스트에도 적용하여 수행 결과를 확인한다. 위의 과정을 압축하여, 아래 명령어를 활용한다.

```text
KTEST_FILE=klee-last/test000002.ktest ./sign_determinator_native
echo $?
결과 : 1

KTEST_FILE=klee-last/test000003.ktest ./sign_determinator_native
echo $?
결과 : 255
```

여기서 test3은 기대 결과가 -1이나 255가 출력되는 것은 메인 함수의 리턴값이 하위 8비트만 반환하므로, 2의 보수법에 따른 -1의 표기인 32개의 1비트 $111...1111_{(2)}$ 가 하위 8개의 1비트 $11111111_{(2)}$ 인 255로 처리되었기 때문이다. 즉, 테스트 결과는 의도된대로 작동한다 볼 수 있다.

이 단계까지 수행 후, 이제 각 테스트의 커버리지를 비교한다. 추후 이어서 진행할 예정이다.

# 수행 환경 구축 및 예제 실행 2 


참고 문헌
- [KLEE 공식 Docker 안내](https://klee-se.org/docker/)
- [KLEE 공식 함수 실습, 재생 안내](https://klee-se.org/tutorials/testing-function/)