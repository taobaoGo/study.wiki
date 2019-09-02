golang.google.cn
go-zh.org

## tour
离线安装"go-tour-zh"
```shell
mkdir -p $GOPATH/src/golang.org/x/
cd $GOPATH/src/golang.org/x/
git clone http://github.com/golang/net
git clone  http://github.com/golang/tools

# install hg and clone code
sudo apt-get install mercurial python-nautilus tortoisehg
mkdir -p $GOPATH/src/bitbucket.org/mikespook
cd $GOPATH/src/bitbucket.org/mikespook
hg clone https://bitbucket.org/mikespook/go-tour-zh

cd $GOPATH/src/bitbucket.org/mikespook/go-tour-zh/gotour
go install 
nohup $GOPAHT/bin/gotour&
```

https://blog.csdn.net/zhang8058/article/details/42430543
http://golang.org/doc/articles/gos_declaration_syntax.html
