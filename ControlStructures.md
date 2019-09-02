控制结构只有if/switch/for/select,没有do/while,没有(),必须用{}包住主体.

## if
- 初始化语句:初始化放到if中,与条件表达式用分号隔开,这样可以改变变量的作用域.
```go
// if 和 switch 可接受初始化语句,
if err:=file.Chmod(0664);err!=null{
  log.Print(err)
  return err
}
```
- 控制流防范错误:代码必须防范一系列的错误条件。
```go
// 若控制流成功继续,不成功用break、continue、goto、return终止了程序继续向下执行,无需**else**.
f, err := os.Open(name)
if err != nil {
    return err
}
d, err := f.Stat()
if err != nil {
    f.Close()
    return err
}
codeUsing(f, d)
```
