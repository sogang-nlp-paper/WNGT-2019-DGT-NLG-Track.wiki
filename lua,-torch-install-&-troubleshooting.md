## Requirements
1. Download Lua from [the official website](https://www.lua.org/download.html) and build.
```bash
curl -R -O http://www.lua.org/ftp/lua-5.3.5.tar.gz
tar zxf lua-5.3.5.tar.gz
cd lua-5.3.5
make linux test
sudo make install
```

2. Download torch from [the official website](http://torch.ch/docs/getting-started.html) and install.
```bash
git clone https://github.com/torch/distro.git ~/torch --recursive
cd ~/torch; bash install-deps;
./install.sh
```
  
## Trouble shooting
### Torch 설치
`./install.sh`로 torch 설치시 아래와 같은 에러가 났다.
```bash
CMake Error: The following variables are used in this project, but they are set to NOTFOUND.
Please set them or make sure they are set and tested correctly in the CMake files:
CUDA_cublas_device_LIBRARY (ADVANCED)
linked by target "THC" in directory /home/hwijeen/Downloads/distro/extra/cutorch/lib/THC
```
CuBLAS는 basic linear algebra를 담당하는 라이브러리인데, CUDA 10.1부터는 빠져있다.
서버에 CUDA 10.0을 설치하고 PATH, LD_LIBRARY_PATH를 잡아줬다.
이후에 `./install.sh`을 다시 했는데 같은 에러가 났고, 에러 메시지에 `-- got cuda version 10.1`가 있었다.
어느 경로로 CUDA 10.1이 잡히는 건지 모르겠어서 서버에서 아예 CUDA 10.1을 지워버렸다. apt를 이용한 제거 후 `/usr/local`에 있는 거까지 직접 지웠다.
```bash
apt --installed list | grep cuda # 확인
sudo apt-get --purge remove cuda-10.1
sudo apt-get --purge remove cuda-toolkit-10-1
suro rm -rf /usr/local/cuda-10.1 
```

---
(여기서부터 로컬은 포기하고 Docker로 넘어옴)
에러는 아래와 같았는데, gcc 버전 문제였다. [Github issue](https://github.com/torch/distro/issues/219#issuecomment-312391202) 조언을 따라 gcc version을 4.9로 바꿔줬다.
```bash
jopts=$(getconf _NPROCESSORS_CONF) # 오류 메시지 중 일부

sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc-4.9 g++-4.9
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.9 60 --slave /usr/bin/g++ g++ /usr/bin/g++-4.9
```
그러나 gcc4.9버전을 바꿔주니 에러. [검색](https://github.com/xianyi/OpenBLAS/issues/1020#issuecomment-262715104)해보니 gfortran과 버전이 달라져서 오류가 난단다
```bash
/usr/bin/ld: cannot find -lgfortran
collect2: error: ld returned 1 exit status
Makefile:157: recipe for target '../libopenblas_haswellp-r0.3.7.dev.so' failed
make[1]: Leaving directory '/tmp/tmp.KmVvu8PjfI/OpenBLAS/exports'
make[1]: *** [../libopenblas_haswellp-r0.3.7.dev.so] Error 1
make: *** [shared] Error 2
Makefile:101: recipe for target 'shared' failed
Error. OpenBLAS could not be compiled
```

그래서 gfortran-4.9 설치해주고 uptate-alternatives 사용해서 기본 gfortran으로 잡아주기
```bash
sudo apt-get update
sudo apt-get install gfortran-4.9
sudo update-alternatives --install /usr/bin/gfortran gfortran /usr/bin/gfortran-4.9
```
[여기](https://github.com/torch/cutorch/issues/797#issuecomment-324219217)에 나온 cutorh 관련 에러도 꼭 잡아주자
```bash
export TORCH_NVCC_FLAGS="-D__CUDA_NO_HALF_OPERATORS__"
```

### cutorch만 따로 설치시도
luarocks를 통해 cutorch 패키지를 설치하려니 아래와 같은 오류가 났다
```bash
luarocks install cutorch # 설치
CMake Error at /home/hwijeen/Downloads/distro/install/share/cmake/torch/FindCUDA.cmake:643 (message):
  Specify CUDA_TOOLKIT_ROOT_DIR
```
[Stackoverflow](https://stackoverflow.com/a/19981506)답변을 따라 cmake CUDA_TOOLKIT_ROOT_DIR을 직접 잡아줬다.
```
cmake -D CUDA_TOOLKIT_ROOT_DIR=/usr/local/cuda # torch가 설치된 디렉토리에서
```