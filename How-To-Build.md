# Building
You need [libpqxx](https://github.com/jtv/libpqxx)(PostgreSQL in C++)

(The minimum g++ version is g++9)
## on Ubuntu / Mint / Debian
```bash
sudo apt install libpqxx-dev libpq-dev cmake g++ curl 

cd ../
git clone https://github.com/RemakePower/teeworlds-lastday.git
cd teeworlds-lastday
cmake .
make
./teeworlds_srv
```

## on MacOS
Sorry, we don't know.

## on Windows
Maybe not support