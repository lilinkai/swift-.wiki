
常量与变量
常量的定义：关键字 let 初始定义不需要有明确的值，但是只能赋值一次，多次使用。
变量定义：关键字 var   赋值N次，可以更改。如果没有赋值，编译器判断不了变量类型，需要var floatNum:Float 指定类型。

关于类型转换

var name = "arvin"
var age = 25
var people = name + String(age)
var people = "\(name)\(age)"  
print "arvin25"

数组与字典创建

表明类型
var dicStr = [String:Float]();
var arrStr = [String];

编译器自动判断类型
var dicStr = [:];
var arrStr = [];

设置变量可选值
var name:String? = "无昵称"
var people = ""
if let people = name{
    
}

元组：多个值组合成一个复合值。元组内的值可以是任意类型，并不要求是相同类型。
var yuanZu = (codeStr:"not fount", codeNum:404);
yuanZu.codeStr

空合运算符
var color:String?
var str = "red"
var c = color ?? red
print red

var color:String?
color = "blue"
var str = "red"
var c = color ?? red
print blue

作业：计算器   2015-12-06 - 2015-12-08




