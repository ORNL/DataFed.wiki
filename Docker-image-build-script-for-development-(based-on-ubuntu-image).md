```
apt-get update
apt-get -y install vim
apt-get -y install python3
apt-get -y install python3-pip
apt-get -y install libboost-all-dev
apt-get -y install cmake
apt-get -y install curl
apt-get -y install libcurl4-openssl-dev
apt-get -y install libssl-dev
apt-get -y install git
apt-get -y install rapidjson-dev
apt-get -y install libprotobuf-dev
apt-get -y install protobuf-c-compiler
apt-get -y install protobuf-compiler
apt-get -y install libzmq3-dev
apt-get -y install libfuse-dev
apt-get -y install libglobus-gssapi-gsi-dev

export ZMQ_INC_DIR=/usr/include
export ZMQ_LIB_DIR=/usr/lib/x86_64-linux-gnu

git clone https://github.com/ORNL/DataFed.git
# switch over to development branch:
git checkout devel

cd DataFed
mkdir build_dir
cd build_dir
cmake ..
make 

# Now work on fixing the python installer
cd python/datafed_pkg/
```