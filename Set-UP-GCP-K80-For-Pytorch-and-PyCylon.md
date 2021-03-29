- sudo apt-get update
- sudo apt-get install net-tools
- mkdir source
- cd source/
- mkdir cylon_source
cd ..
mkdir software
cd software/
cd source/
cd cylon_source/
git clone https://github.com/vibhatha/cylon.git
cd software/
wget https://download.open-mpi.org/release/open-mpi/v4.0/openmpi-4.0.1.tar.gz
tar xzf openmpi-4.0.1.tar.gz
cd openmpi-4.0.1/
vim ~/.bashrc
mkdir build
vim ~/.bashrc
source ~/.bashrc
gcc --version
sudo apt-get install gcc
gcc --version
sudo apt-get install g++
./configure --prefix=$BUILD
sudo apt-get install make
make -j 32;make install
echo $LD_LIBRARY_PATH 
mpirun
mpirun --version
mkdir venv
cd venv/
python3 -m venv ENVCYLON
sudo apt-get install python3-venv
python3 -m venv ENVCYLON
source ENVCYLON/bin/activate
pip install mpi4py
sudo apt-get install python-dev
pip install mpi4py
sudo apt-get install python3-dev
pip install mpi4py
echo $LD_LIBRARY_PATH 
ls /home/vlabeyko/software/openmpi-4.0.1/build/lib
pip install mpi4py
vim ~/.bashrc
source ~/.bashrc
echo $LD_LIBRARY_PATH 
sudo apt install libopenmpi-dev
source ~/venv/ENVCYLON/bin/activate
clear
pip install mpi4py
sudo apt install linux-headers-$(uname -r)
curl -O https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-ubuntu2004.pin
sudo mv cuda-ubuntu2004.pin /etc/apt/preferences.d/cuda-repository-pin-600
sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/7fa2af80.pub
sudo add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/ /"
sudo apt update
sudo apt -y install cuda
wget https://gist.githubusercontent.com/vibhatha/015ce9c58ec2618aaf9d329b2c92b1f7/raw/8d49d1ec1048cbc1feefd23ea3dbce256f42d17d/split_data.py
nvcc --version
cat /usr/local/cuda/version.txt
cat /usr/local/cuda/version.json 
pip install torch==1.6.0 torchvision==0.7.0