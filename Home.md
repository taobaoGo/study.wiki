golang.google.cn
go-zh.org

## tour
离线安装"go-tour-zh"
```shell
sudo apt-get install mercurial python-nautilus tortoisehg
mkdir -p $GOPATH/src/bitbucket.org/mikiespook
cd $GOPATH/src/bitbucket.org/mikiespook
hg clone https://bitbucket.org/mikespook/go-tour-zh
mkdir -p $GOPATH/src/golang.org/x/
cd $GOPATH/src/golang.org/x/
git clone http://github.com/golang/net
git clone  http://github.com/golang/tools
cd $GOPATH/src/bitbucket.org/mikespook/go-tour-zh/gotour
go install 
nohup ./bin/gotour&
```
