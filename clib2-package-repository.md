clib2 now has a working in progress ubuntu package repository.

To use it you have to:

1) Download the [public key](https://clib2pkg.amigasoft.net/ubuntu/clib2.pgp) and save it into `/etc/apt/trusted.gpg.d/`
2) Add repository using: `echo "deb https://clib2pkg.amigasoft.net/ubuntu/ stable main" | sudo tee /etc/apt/sources.list.d/clib2.list`.
3) Execute `apt update`