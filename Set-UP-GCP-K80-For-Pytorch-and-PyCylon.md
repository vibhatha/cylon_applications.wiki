    1  sudo apt-get update
    2  sudo apt-get install net-tools
    3  mkdir source
    8  cd source/
   10   mkdir cylon_source
   13  cd ..
   14  mkdir software
   15  cd software/
   20  cd source/
   22  cd cylon_source/
   23  git clone https://github.com/vibhatha/cylon.git
   33  cd software/
   38  wget https://download.open-mpi.org/release/open-mpi/v4.0/openmpi-4.0.1.tar.gz
   41  tar xzf openmpi-4.0.1.tar.gz    
   43  cd openmpi-4.0.1/
   46  vim ~/.bashrc
   48  mkdir build
   50  vim ~/.bashrc
   51  source ~/.bashrc
   60  gcc --version
   61  sudo apt-get install gcc
   62  gcc --version
   66  sudo apt-get install g++
   67  ./configure --prefix=$BUILD
   69  sudo apt-get install make
   70  make -j 32;make install
   71  echo $LD_LIBRARY_PATH 
   72  mpirun
   73  mpirun --version
   88  mkdir venv
   89  cd venv/
   90  python3 -m venv ENVCYLON
   91  sudo apt-get install python3-venv
   92  python3 -m venv ENVCYLON
   93  source ENVCYLON/bin/activate
  104  pip install mpi4py
  105  sudo apt-get install python-dev
  106  pip install mpi4py
  107  sudo apt-get install python3-dev
  108  pip install mpi4py
  109  echo $LD_LIBRARY_PATH 
  110  ls /home/vlabeyko/software/openmpi-4.0.1/build/lib
  111  pip install mpi4py
  112  vim ~/.bashrc
  113  source ~/.bashrc
  114  echo $LD_LIBRARY_PATH 
  126  sudo apt install libopenmpi-dev
  127  source ~/venv/ENVCYLON/bin/activate
  128  clear
  129  pip install mpi4py
  192  sudo apt install linux-headers-$(uname -r)
  193  curl -O https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-ubuntu2004.pin
  194  sudo mv cuda-ubuntu2004.pin /etc/apt/preferences.d/cuda-repository-pin-600
  195  sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/7fa2af80.pub
  196  sudo add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/ /"
  197  sudo apt update
  198  sudo apt -y install cuda
  236  wget https://gist.githubusercontent.com/vibhatha/015ce9c58ec2618aaf9d329b2c92b1f7/raw/8d49d1ec1048cbc1feefd23ea3dbce256f42d17d/split_data.py
  321  nvcc --version
  322  cat /usr/local/cuda/version.txt
  323  cat /usr/local/cuda/version.json 
  324  pip install torch==1.6.0 torchvision==0.7.0