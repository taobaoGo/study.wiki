''' go
type Dog struct {
	name string
}

func (dog *Dog) SetName(name string) {
	dog.name = name
}
'''
- 基本类型：Dog

- 指针类型：*Dog

- 指针值：&dog,可以通过指针值无缝访问其字段值和函数。

- 指针函数：接收器为*Dog的方法。叫做基本类型Dog的指针方法