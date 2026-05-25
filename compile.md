### How to compile

### Linux:

Dependency: libwolfssl-dev 
```
gcc cenc.c -o cenc -lwolfssl --static
```

### FreeBSD/HardenedBSD and NetBSD/OpenBSD:

information: On OpenBSD these instructions are only to get the binary compiled without messing with the systems own crypto lib.

Of course you can also get it from github this is just an example:


Download wolfssl-5.8.4.zip from https://www.wolfssl.com/download/ and optional check the integrity by verifying the SHA256 checksum.

Lets say we create ~/wolfssl only to build the binary and after that we can move it to another place and just delete the folder.

```
mkdir ~/wolfssl
```

```
mv wolfssl-5.8.4 ~/wolfssl/
```

```
mv cenc.c ~/wolfssl/
```

```
cd ~/wolfssl
```

```
mkdir -p src build install
```

```
mv wolfssl-5.8.4 ~/wolfssl/src/wolfssl
```

```
cd ~/wolfssl/src/wolfssl
```

### Now configure should exist
```
./configure --prefix=$HOME/wolfssl/install \
    --enable-camellia \
    --enable-pwdbased \
    --enable-sha256 \
    --enable-static \
    --enable-shared
```

```
gmake
```

```
gmake install
```


The binary gets compiled from ~/wolfssl
```
cd ..
```

```
cd ..
```

Compile it staticly (recommended)
```
cc -o cenc cenc.c \
    -I$HOME/wolfssl/install/include \
    -L$HOME/wolfssl/install/lib \
    -static \
    -lwolfssl \
    -lpthread \
    -lm
```

compile it dynamicly
```
cc -o cenc cenc.c \
    -I$HOME/wolfssl/install/include \
    -L$HOME/wolfssl/install/lib \
    -lwolfssl \
    -Wl,-rpath,$HOME/wolfssl/install/lib
```

### MacOS/Darwin:
Same steps as FreeBSD/OpenBSD but before cc can be invoked a popup appears to install the necessary devolopment tools.