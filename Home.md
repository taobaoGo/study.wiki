## names
- 包外是否可见:首字母大写字母可见,小写不可见.
- package
  - 小写**单个**单词(禁止用驼峰或蛇型命名).
  - 多个单词应该转为多层目录.eg: "src/pkg/encoding_base64"==>" src/pkg/encoding/base64".
  - 包中可导出名称(首字母大写)不应包含包名.eg:bufio包中不应出现BufReader.使用时用bufio.Reader不会与io.Reader冲突.长命名并不会使其更具可读性,完全是画蛇添足.
- Getters Setters
  - 未导出字段的Getter方法禁止前缀"Get",应该首字母大写.
  - 设置器方法加前缀"Set"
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

- 代码中多单词用驼峰

https://bingohuang.gitbooks.io/effective-go-zh-en/content/04_Names.html