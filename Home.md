[English document](https://github.com/op200/Tag-Replace_for_Aegisub/wiki/Wiki)  
[中文使用文档](https://github.com/op200/Tag-Replace_for_Aegisub/wiki/%E4%B8%AD%E6%96%87%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)  

***目前仅可使用mode0，即`#0`或`#`***  
***Currently, only mode0, i.e.`#0`or`#`***  
```
    usage:
        Effect:
            template@<class>[;<class>...]#[<mode>[;<mode>...]]
                Template Replacement Execution Statement
                模板替换执行声明
                将根据mode执行具有交集class的被执行行
                该行为注释行时才会执行
            retagvar@
                全局变量声明
                该行为注释行时才会执行
            retagvar@<class>[;<class>...]
                局部变量声明
                该行为注释行时才会执行
        Text:
            {<be replaced>}{<tag>}<text>
                The content of the template
                模板内容声明
                <be replaced>被替换成<tag>，并在这个{}后追加<text>
                该行非注释行时才会执行
			
    mode(string):
        根据单词判断replace模式对应的整数值，代码执行中使用int判断replace模式
        <Empty string>:
            default mode
        rmtag:
            与被替换tag处于同一{}内的tag会被移除
        rmalltag:
            与被替换tag处于同一行内的所有tag会被移除
            启用后忽略"rmtag"
        lossematch:
            宽松的<be replaced tag>匹配模式，{}中的样式不需要顺序一致
        notag:
            将<be replaced>匹配整行文本，而不是tag
        strictstyle:
            严格匹配样式名，仅对同样式名的行执行替换
        strictname:
            严格匹配说话人，仅对同说话人的行执行替换
        mode(int):
		   0:default mode
		   1:rmtag
		   2:rmalltag
		  10:lossematch
		 100:notag
		1000:strictstyle
		2000:strictname
```