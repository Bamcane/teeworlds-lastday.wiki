# Building
You need [libpqxx](https://github.com/jtv/libpqxx)(PostgreSQL in C++)
## on Ubuntu / Mint / Debian
```bash
git clone https://github.com/jtv/libpqxx.git
cd libpqxx
./configure
make
make install

cd ../
git clone https://github.com/RemakePower/teeworlds-lastday.git
cd teeworlds-lastday
cmake .
make
./teeworlds_srv
```

## on MacOS
Sorry, we doesn't know.

## on Windows
Maybe not support