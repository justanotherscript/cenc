### How to compile

Linux:

Dependency: libwolfssl-dev 
```
gcc cenc.c -o cenc -lwolfssl
```

OpenBSD:

information: In OpenBSD these instructions are only to get the binary compiled without missing with the systems own crypto lib.

Of course you can also get it from github this is just an example:


Download wolfssl-5.8.4.zip from https://www.wolfssl.com/download/.

```
mkdir ~/wolfssl
```