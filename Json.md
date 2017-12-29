JSON(JavaScript Object Notation)是一种轻量级的数据交换格式。本文将着重说明json数据格式．

## Json结构 ##
Json构建于两种结构:    
* "Key/Value"对的集合(A collection of name/value pairs).不同的语言中，它被理解为对象(object),记录(record),结构(struct),字典(dictionary),哈希表(hash table),有键列表(keyed list)或是关联数组(associative array).
* 值的有序列表(An ordered list of values).在大部分语言中，它被理解为数据(array).
这些都是常见的数据结构.事实上大部分现在计算机语言都以某种形式支持它们.这使得一种数据格式在同样基于这些结构的编程语言之间的交换成为可能.   

Json具有以下形式: 
+ object    
对象是一个无序的"Key/Value"对集合.一个对象以"{"开始,"}"结束。每个Key后跟一个":"；“Key/Value”对之间使用","分隔.
```json
{
    "string":"value",
    "object":"value"
}
```
+ array
数组是值(value)的有序集合.一个数组以"["开始,"]"结束.值之间使用","分隔.
```json
{
    "s":[ "value","value1" ]
}
```
+ value
值(value)可以是双引号括起来的字符串(string),数值(number),true,false,null,对象(object)或是数组(array).这些结构可以嵌套.
```json
{
    "object1":"string",
    "object2":1,//number
    "object3":true,
    "object4":false,
    "object5":null,
    "object6":{
        "subobject":"string"
    },
    "object7":["array","array"],
}
```
