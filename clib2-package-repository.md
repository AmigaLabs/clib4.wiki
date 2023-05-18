clib2 now has a working in progress ubuntu package repository.

To use it you have to:

1) Download the [public key](https://clib2pkg.amigasoft.net/ubuntu/clib2.gpg) using this command `curl -fsSL https://clib2pkg.amigasoft.net/ubuntu/clib2.gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/clib2.gpg`
2) Add repository using: `echo "deb https://clib2pkg.amigasoft.net/ubuntu/ stable main" | sudo tee /etc/apt/sources.list.d/clib2.list`.
3) Execute `apt update`