1. **Setup go**

   Visit https://golang.org/dl/ and make note of the latest stable release (v1.8 or later):

* **Mac os**

   `$ cd ~`

   `$ sudo curl -O https://storage.googleapis.com/golang/go1.10.3.darwin-amd64.pkg`

   `$ open go1.10.3.darwin-amd64.pkg`

   After completing the installation, go will have been installed at /usr/local/bin/go. You can check by running:

   `$ which go`

* **Linux**

  `$ sudo apt update`

  `$ sudo curl -O https://storage.googleapis.com/golang/go1.10.3.linux-amd64.tar.gz `

   Note: Switch out the black portion of the URL with the correct filename.
  
  `$ sudo tar -xvf go1.10.3.linux-amd64.tar.gz`
 
  `$ sudo mv go /usr/local`

  `$ echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.profile`

  `$ source ~/.profile`

  Check that the Go version is v1.8 or later:

  `$ go version`


2.**Setup GOPATH**
  
   `$ echo "export GOPATH=/usr/local/go" >>~/.profile`

   `$ source ~/.profile`

3.**Setup go dep management tools**

[https://github.com/golang/dep](https://github.com/golang/dep)