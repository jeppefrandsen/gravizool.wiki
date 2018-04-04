## Setup

* Install go: `sudo apt install golang-go`
* Export GOPATH in e.g. .bashrc (add e.g. `export GOPATH=~/go`)
* Install goxc: `go get github.com/laher/goxc`
* Install gravizool: `go get github.com/jeppefrandsen/gravizool`

## Running the code

* Change to the gravizool directory: `cd $GOPATH/src/github.com/jeppefrandsen/gravizool`
* Run `go run gravizool.go`

## Creating a new release

* Change to the gravizool directory: `cd $GOPATH/src/github.com/jeppefrandsen/gravizool`
* Run `$GOPATH/bin/goxc -pv=<version>`