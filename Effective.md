## names
- 变量和函数参数入参类型在后面.
```go
var i, j int = 1, 2
```
- 变量初始值,不同类型的可以一次声明和赋值.
```go
func main() {
       // 不同类型的可以一次声明和赋值.
	var c, python, java = true, false, "no!"
	fmt.Println(i, j, c, python, java)
}
```
- 包外是否可见:首字母大写字母可见,小写不可见.
- package
  - 小写**单个**单词(禁止用驼峰或蛇型命名).
  - 多个单词应该转为多层目录.eg: "src/pkg/encoding_base64"==>" src/pkg/encoding/base64".
  - 包中可导出名称(首字母大写)不应包含包名.eg:bufio包中不应出现BufReader.使用时用bufio.Reader不会与io.Reader冲突.长命名并不会使其更具可读性,完全是画蛇添足.
  - 若没包名重复,引用时不要给包起别名,用相同的名称来引用其内容，这将大有裨益. 
- Getters Setters
  - 未导出字段的Getter方法禁止前缀"Get",应该首字母大写.
  - 设置器方法加前缀"Set"
- 函数外的每个语句都必须以关键字开始（var 、 func 、等等）， := 结构不能使用在函数外。
```go
owner := obj.Owner()
if owner != user {
    obj.SetOwner(user)
}
```
- 接口:
单个方法的接口在方法后面➕er

- 方法:
多应用众所周知的单词，若出现包冲突，可以在导入时用包别名。

- 代码中多单词用驼峰命名规则

- 变量重命名:在不同的作用域声明(:=或var)同名变量,是变量重新声明,这些变量都是独立变量.

- 变量重赋值:同一作用域下多次声明同名变量,还是一个变量.

# Control Structures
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

## function
- 返回值可命名,给返回值赋值后可以直接返回
```go
func split(sum int) (x, y int) {
	x = sum * 4 / 9
	y = sum - x
	return
}
```
## memory
多GO程共享变量V时，变量V要确保W在R之前，并且W后R之前无其它W'写入操作，才能保证R读到的值是W。

https://bingohuang.gitbooks.io/effective-go-zh-en/content/04_Names.html