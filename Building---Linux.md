# Cloning the repository

```
git clone https://github.com/as-iotex/iotex-arduino
cd iotex-arduino
```

# Building the library
Requires Cmake 3.1.0 or higher

```
mkdir build && cd build
cmake ..
make
```

If successful, build files are placed in the `build` directory 

# Building and running the unit tests

## Building the unit tests

```
mkdir build && cd build
cmake -DUNIT_TEST=ON ..
make
```
Unit tests build files are placed in `build/tests`

## Running the unit tests
```
cd build
./tests/iotex_unit_tests
```

# Debug logs

Debug logs are disabled by default. Follow the instructions below to enable them

## Setting debug log level at compile time

This can be done by setting the `LOG_LEVEL` cmake variable before building. Eg:  

`cmake -DUNIT_TEST=ON -DLOG_LEVEL=DEBUG ..`

The possible values for `LOG_LEVEL` are:
- NONE (default)
- ERROR
- WARNING
- INFO
- DEBUG
- TRACE
