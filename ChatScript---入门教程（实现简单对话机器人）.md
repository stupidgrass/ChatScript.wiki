# ChatScript - 入门教程（实现简单对话机器人）

这个教程会介绍如何构建一个简单的对话机器人。。用来帮助用户安排旅行行程。

首先下载ChatScript，阅读base manual以及overivew，确保能够和默认的bot进行对话。

为了从零开始构建一个新的chat-script：首先在RAWDATA文件夹下面创建TEST目录。在里面创建一个新的空的文件`tutorial.top`。

将`RAWDATA/filesHarry.txt`拷贝到新的文件`RAWDATA/filesmine.txt`。

在`filesmine.txt`文件中，插入需要用到的文件路径，如下：

```
RAWDATA/HARRY/simplecontrol.top # default bot control
RAWDATA/TEST/tutorial.top # tutorial bot data
```

现在我们可以针对`tutorial.top`进行编辑了。

注意：该教程仅仅覆盖了ChatScript很小一部分的特征。你可以在文档找到更多的特征。

> 在[ChatScript - 如何支持多语言](https://zhuanlan.zhihu.com/p/95491675)一文中已经提出，需要支持不同的语言的话，需要提供词性标注，拼写检查等。因此，为了使得示例能够支持中文，需要对simplecontrol.top文件中的cs_token进行更改，原始内容：
>
> ```
> $cs_token = #DO_INTERJECTION_SPLITTING  | #DO_SUBSTITUTE_SYSTEM   | #DO_NUMBER_MERGE | #DO_DATE_MERGE  | #DO_PROPERNAME_MERGE  | #DO_SPELLCHECK  | #DO_PARSE 
> $cs_token += #SPLIT_QUOTE | #NO_WITHIN | #STRICT_CASING
> $cs_token -= #DO_INTERJECTIONS
> ```
>
> 对上面的flag进行说明：
>
> - #DO_INTERJECTION_SPLITTING   把前导的interjections，变成独立的句子，（正如[基本用户手册](https://zhuanlan.zhihu.com/p/95199903)中提到的，(~yes, i do)这样的模式，在这种情况下是无法匹配到 i do的，因为~yes对应的interjection会变成独立的句子。
> - #DO_SUBSTITUTE_SYSTEM   执行所有的LIVEDATA文件扩展
> - #DO_NUMBER_MERGE  将多个数字单词合并成一个
> - #DO_DATE_MERGE  将年，月，日单词进行合并
> - #DO_PROPERNAME_MERGE 将姓名进行合并
> - #DO_SPELLCHECK 进行拼写检查
> - #DO_PARSE 单词解析
> - #SPLIT_QUOTE 发现句子在引号内，会去除引号
> - #NO_WITHIN 不匹配组合词中的片段，（添加：这个flag是需要的，否则没法正确使用变量）
> - #STRICT_CASING 除了句子的第一个单词外，假设用户在单词上使用正确的大小写
> - #DO_INTERJECTIONS 执行`LIVEDATA/interjections`，改变短语
>
> 从上面flag的解析可以看，我们使用中文的时候，可以先默认`$sc_token = #NO_WITHIN`

## Speaking (`topic:`,`t:`)

最简单的chat-script应该包括一个话题和要说的一个句子，比如：

```
topic: ~introdcutions []

t: 你好，请问有什么需要帮助的吗？
```

这里：

- 关键词topic，定义了对话的话题。我们称为`~introductions`（话题的名字总是以~开头）
- 关键字`t:`，定义话题中需要说的话（叫做'gambit'，bot不需要用户输入直接说的话）

将上面的内容添加到`tutorial.top`，然后在客户端的提示框中输入`:build mine`。运行完最后会输出：

```
HARRY:  你好，请问有什么需要帮助吗？
grassofsky: >
```

然后可以开始进行对话：

```
HARRY:  你好，请问有什么需要帮助吗？
grassofsky: > 你好
HARRY:  I don't know what to say.
grassofsky: > 你叫什么名字
HARRY:  I don't know what to say.
grassofsky: >
```

机器人只是说了我们让它说的话，然后就卡住了，因为它没有别的话要说。

如果您厌倦了与BOT对话，您可以使用“:quit”命令退出客户端。

## Saying more （^keep, random selection [], ^repeat）

让我们让机器人变得更加有趣点：

```
topic: ~introdcutions []

t: ^keep() [主人][我的宇宙第一的主人]，[你和我说说话吧][我想和你聊会天]
```

这里：

- 我们调用了`^keep()`函数，它告诉bot在使用规则后不要删除它（通常，规则只使用一次，然后被丢弃）。
- 我们还在括号中添加了一些选项，机器人可以从中随机选择。在任何连续的括号短语序列中，bot可以随机选择一个。

构建chatbot，然后进行对话，类似如下：

```
HARRY:  I don't know what to say.
grassofsky: >  :reset
HARRY:  我的宇宙第一的主人 ， 你和我说说话吧
grassofsky: > 好的
HARRY:  主人 ， 我想和你聊会天
grassofsky: > 说什么
HARRY:  我的宇宙第一的主人 ， 我想和你聊会天
grassofsky: > 什么
HARRY:  I don't know what to say.     # 理论上这里不应该先出现这个回复的，因为还有可能的组合没有出现，问题先放这里了
grassofsky: > 什么
HARRY:  主人 ， 你和我说说话吧
grassofsky: > 说
HARRY:  I don't know what to say.
grassofsky: > 说
HARRY:  I don't know what to say.
```

机器人从我们的输出模式中尝试一些随机组合，然后在开始重复自身时再次陷入困境。机器人通常不喜欢重复自身，除非我们使用^repeat（）宏明确告诉它：

```
topic: ~introdcutions []

t: ^keep() ^repeat() [主人][我的宇宙第一的主人]，[你和我说说话吧][我想和你聊会天]
```

这样bot能够一直重复会话。

```
HARRY:  主人 ， 你和我说说话吧
grassofsky: > 好的
HARRY:  主人 ， 我想和你聊会天
grassofsky: > ok
HARRY:  我的宇宙第一的主人 ， 你和我说说话吧
grassofsky: > 说吧
HARRY:  主人 ， 我想和你聊会天
grassofsky: > 什么事
HARRY:  我的宇宙第一的主人 ， 我想和你聊会天
grassofsky: > 哎
HARRY:  我的宇宙第一的主人 ， 你和我说说话吧
grassofsky: > 你还重复呀
HARRY:  主人 ， 我想和你聊会天
grassofsky: > 再见
HARRY:  我的宇宙第一的主人 ， 你和我说说话吧
```

## Listening (u:, ^reuse)

上面建立的bot只会说，不会听。现在让我们对bot进行改进。

```
topic: ~introductions []

t: ^keep() ^repeat() [主人][我的宇宙第一的主人]，[你和我说说话吧][我想和你聊会天]
u: ( 你是谁 ) ^keep() ^repeat() 我是你的小仆人。
u: ( 你生活在哪里 ) ^keep() ^repeat() 我的家在网络的海洋中。
u: ( [ 什么 哪里 ] ) ^keep() ^repeat() 主人，你的问题问得真好！
```

这里：

- `u:`关键词告诉bot对用户的输入根据括号中的内容进行匹配
- 匹配模板中的`[]`表示，其内的信息是可选的，上例中，表示如果用户的输入中出现了“什么”或是“哪里”，就会回复：“主人，你的问题问得真好！”

下面是对话示例：

```
HARRY:  我的宇宙第一的主人 ， 你和我说说话吧
grassofsky: > 你是谁
HARRY:  我是你的小仆人。
grassofsky: > 你生活在哪里
HARRY:  我的家在网络的海洋中。
grassofsky: > 哪里有好吃的？
HARRY:  我的宇宙第一的主人 ， 你和我说说话吧
grassofsky: > 哪里 有好吃的
HARRY:  主人，你的问题问得真好！
grassofsky: > 什么 地方能够见到你
HARRY:  主人，你的问题问得真好！
```

> 此处需要注意的是，chatscript使用空格进行分词，不支持针对非空格隔开的语言。因此在输入语句之前需要对它进行分词。这就是为什么问：“哪里有好吃的？”的时候，并不会匹配“[ 什么 哪里 ]”，只有问“哪里 有好吃的”的时候才会匹配到内容。这样会增加匹配模板书写的难度，比如，输入为“你生活在哪里”，进行分词后可能有多种组合“你 生活 在 哪里”或“你 生活 在哪里”，那么pattern定制可能需要考虑两种情况。那么假如不使用分词的话，可以将模板改成：`u: ( [ *什么* *哪里* ] ) ^keep() ^repeat() 主人，你的问题问得真好！`，但是后面针对变量的时候又需要以空格符空开，这个时候先进行分词更加合理。
>
> 总结：对输入的语言进行分词，然后在对pattern进行设计的时候需要更多的考虑分词结果。

bot选择生成输出的第一行，打印输出，并停止匹配（结论：将模式从更具体的排序到更一般的排序）。如果找不到任何匹配项，它只会用默认值回复*I don't know what to say*.

针对英文的情况，匹配是不区分大小写的（’what‘ 匹配 ’What‘），而且使用动词名词的标准形态（‘do’匹配'did'）。引擎使用POS标记来检测名词、动词和其他类型的词，并将它们转换为规范形式。

如果想要匹配确切形式，使用撇号，使用如下模板` (Where 'do you live)`，测试结果如下：

```
grassofsky: > :testpattern (Where 'do you live) where do you live
( Where+ 'do+ you+ live+ )+
 Matched

HARRY:
grassofsky: > :testpattern (Where 'do you live) where did you live
( Where+ 'do-
------ Try pattern matching again, after word 1 (where) ------
Where-         Remaining pattern: 'do you live )
 Failed
    Original Input:  :testpattern (Where 'do you live) where did you live                Adjusted Input: where did you live
    Canonical Input: where do you live
HARRY:
```

如果使用非标准形式，那么只会匹配确切形式。"(Where 'did you live)"和 "(Where did you live)" 是一样的。都不会匹配"where do you live".

如果我们想使用完全不同的输入模式，但仍然得到相同的输出，那会怎么样？当然，我们可以用不同的输出重复同一行，但我们也可以使用`^reuse`

```
topic: ~introductions keep repeat []

t: HI () [主人][我的宇宙第一的主人]，[你和我说说话吧][我想和你聊会天]
u: WHAT ( 你是谁 ) 我是你的小仆人。
u: ( *介绍下你自己* ) ^reuse(WHAT) ^reuse(HI)
u: ( 你生活在哪里 ) 我的家在网络的海洋中。
u: ( [ *什么* *哪里* ] ) 主人，你的问题问得真好！
```

这里：

- 将`keep repeat`移到了话题定义中，因此对于每个statement不用再重复添加
- 给前两个规则附上了label
- 第三个规则中重用了前两个规则

对话示例如下：

```
HARRY:  我的宇宙第一的主人 ， 我想和你聊会天
grassofsky: > 介绍下你自己
HARRY:  我是你的小仆人。 我的宇宙第一的主人 ， 我想和你聊会天
grassofsky: > 你是谁
HARRY:  我是你的小仆人。
grassofsky: > 什么是什么
HARRY:  主人，你的问题问得真好！
```

## Short-term memory (*_)

我们以前的机器人可以听和说。机器人应该做的第三件事是记住。在ChatScript中，bot的内存包含在变量中。

使用变量，我们可以开始建立我们的行程安排机器人。我们的机器人将试图了解用户在哪里，他想在哪里，并将试图提供有用的信息。

```
topic: ~introductions keep repeat []

t: 您好，接下来我会对您的旅游行程进行安排。请问，你想要去哪里？
u: ( 我想要去 _* ) 好的，你想要去 '_0
```

> 此处需要注意的是，中文不需要考虑词形，因此在取变量的时候，前面需要加上一撇，结果输出的时候会有空格分隔，对于输出中的空格会在后面给出解决方法。

这里：

- 我们使用`*`作为通配符，意思是‘0个或更多的单词’，因为我们想要匹配用户说的关于目的地的所有语句；
- 在输入模式中，我们在通配符之前使用`_，`用来捕获用户说的内容；
- 在输出中，我们使用`_0`用来引用第一个捕获的内容（如果匹配模式中还有更多捕获的内容，可以使用`_1,_2,_3`等）

结果如下：

```
HARRY:  您好，接下来我会对您的旅游行程进行安排。请问，你想要去哪里？
grassofsky: > 我想要去 上海
HARRY:  好的，你想要去 上海
```

## Long-term memory ($)

`_0,_1,_2,_3`被称为短期记忆，因为它们只存在于创建它们的模式旁边的输出行中。我们可以创建“长期记忆”，通过使用`$`-变量：

```
topic: ~introductions keep repeat []

t: 您好，接下来我会对您的旅游行程进行安排。请问，你在哪里，去哪里？
u: ( *在 _* )
   $source = '_0
   ^"好的，你的出发地点是：$source"
   
u: ( *去 _* )
   $target = '_0
   ^"好的，你的目的是：$target"
   
u: ( 告诉我结果 ) ^"你想要从$source\出发到$target\去"
```

注意：我们可以将规则的不同部分（输入模式、输出模式、更新命令）放在不同的行中，使其更具可读性。聊天脚本不关心这个。

样例对话：

```
HARRY:  您好，接下来我会对您的旅游行程进行安排。请问，你在哪里，去哪里？
grassofsky: > 我 在 武汉
HARRY:  好的，你的出发地点是：武汉
grassofsky: > 不对，我在 上海
HARRY:  好的，你的出发地点是：上海
grassofsky: > 去 北京
HARRY:  好的，你的目的是：北京
grassofsky: > 告诉我结果
HARRY:  你想要从上海出发到北京去
```

## Dialog Management (conditions)

到目前为止，我们构建的机器人仅根据用户的输入来决定该怎么做。但是假设我们需要做一个更复杂的决定，例如，检查用户是否已经说过他想去哪里，如果没有，请具体询问他。对于这种任务，我们可以使用条件判断。

最基本的条件是测试是否设置了变量。这只需将变量放入输入模式的parens中即可完成。

```
topic: ~introductions keep repeat []

t: 您好，接下来我会对您的旅游行程进行安排。请问，你在哪里，去哪里？

u: ( *在 _* )
   $source = '_0
   
u: ( *去 _* )
   $target = '_0
   
u: (!$source)
   你在哪里？
   
u: (!$target)
   你想要去哪里？
   
u: ($target $source)
   ^"你想要从$source\出发到$target\去"
```

最后一条规则只有`$source`和`$target`两个变量都有值的时候，才会触发。只有在未定义$target的情况下才会选择上一个规则，前面的规则也会选择类似的规则。

此脚本允许用户以任何顺序指定所需内容。它将填充适当的变量，并在尚未设置时提出适当的问题：

```
HARRY:  您好，接下来我会对您的旅游行程进行安排。请问，你在哪里，去哪里？
grassofsky: > 太棒了
HARRY:  你在哪里？
grassofsky: > 在 武汉
HARRY:  你想要去哪里？
grassofsky: > 去 上海
HARRY:  你想要从武汉出发到上海去
grassofsky: > 真的？
HARRY:  你想要从武汉出发到上海去
grassofsky: > 其实我在 台湾
HARRY:  你想要从台湾出发到上海去
```

熟悉对话框系统术语的人可能会注意到，我们实现了一个信息状态更新对话框管理器。信息状态由变量定义。在每次截击中，系统首先尝试理解用户所说的话，然后更新当前状态，然后生成输出给用户。

我们以前的机器人没有注意上下文-它只是寻找输入模式，因此如果直接回答“武汉”，它不知道是对“你在哪里”的回答。

解决这个问题的一个办法是添加另一个变量来记住最后一个问题的主题。下面是修改后的脚本，我们在符号后面添加了一些注释：

```
topic: ~introductions keep repeat []

t: 您好，接下来我会对您的旅游行程进行安排。请问，你在哪里，去哪里？
   $issue = null # 初始化当前issue

u: SOURCE ( *在 _* )
   $source = '_0
   $issue = null
   
u: TARGET ( *去 _* )
   $target = '_0
   $issue = null
 
u: ($issue=source _*) ^reuse(SOURCE)
   # 如果当前的issue是source，那么假设当前的回答是对在哪里的答复
   
u: ($issue=target _*) ^reuse(TARGET)

u: (!$source)
   $issue = source # 记住我们在问source
   你在哪里？
   
u: (!$target)
   $issue = target
   去哪里？
   
u: ($target $source)
   ^"你想要从$source\出发到$target\去"
```

注意在pattern中对变量进行比较的时候，=两边不能有空格。如`$issue=source`。

```
HARRY:  您好，接下来我会对您的旅游行程进行安排。请问，你在哪里，去哪里？
grassofsky: > 太棒了
HARRY:  你在哪里？
grassofsky: > 武汉
HARRY:  去哪里？
grassofsky: > 北京
HARRY:  你想要从武汉出发到北京去
grassofsky: > 不对，我是在 上海
HARRY:  你想要从上海出发到北京去
```

## Implicit Confirmations (^respond)

我们以前的机器人完全理解用户，但通常情况下不是这样，我们希望我们的机器人确认它正确理解用户。有两种类型的确认：

- 隐式确认 - 仅告诉用户我们理解的
- 显示确认 - 告诉用户我们理解了什么，并要求用户进行确认

让我们从隐式确认开始。为了简单起见，我们将在“对话管理”一章（无上下文）的开头使用bot启动本节，并在“长期内存”一章中添加bot的确认语句：

```
topic: ~introductions keep repeat []

t: 您好，接下来我会对您的旅游行程进行安排。请问，你在哪里，去哪里？

u: ( *在 _* )
   $source = '_0
   
u: ( *去 _* )
   $target = '_0
   
u: (!$source)
   你在哪里？
   
u: (!$target)
   你想要去哪里？
   
u: ($target $source)
   ^"你想要从$source\出发到$target\去"
```

对话：

```
HARRY:  您好，接下来我会对您的旅游行程进行安排。请问，你在哪里，去哪里？
grassofsky: > 太棒了
HARRY:  你在哪里？
grassofsky: > 在 武汉
HARRY:  你想要去哪里？
grassofsky: > 去 上海
HARRY:  你想要从武汉出发到上海去
grassofsky: > 真的？
HARRY:  你想要从武汉出发到上海去
grassofsky: > 其实我在 台湾
HARRY:  你想要从台湾出发到上海去
```

默认情况下，bot在找到生成输出的规则时停止处理规则，因此当机器获取你想要从武汉出发以后，就不会再为“你在哪里”。我们可以通过创建新的话题，使用`^respond`命令。

```
topic: ~introductions []

t: 你好，我将帮助你安排你的行程。
   ^respond(~question)
   
u: SOURCE ( *在 _* )
   $source = '_0
   ^"好的，你想要从$source\出发"
   ^respond(~question)
   
u: TARGET ( *去 _* )
   $target = '_0
   ^"好的，你想要去$target"
   ^respond(~question)

u: DEFAULT () ^respond(~question)

topic: ~question repeat keep nostay []

u: (!$source)
   你在哪里？
   
u: (!$target)
   你去哪里？
   
u: ($source $target)
   ^"你想要从$source\出发到$target\去"
```

`^respond` 告诉bot使用`~question` 子话题，将从中获取的任何文本添加到当前语句中。

注意：

- 在4个规则之后，我们使用了`^respond` - 在初始的gambit，在用户使用源或目标进行回复之后，在默认情况下，也就是我们不了解用户的情况下。
- 我们在`~question`话题添加了`nostay`。默认情况下，如果bot从某个主题获取回复后，他会`停留`在这个话题，直到话题中的规则都执行完毕。在这个示例中，我们不需要停留在话题中。因此，我们修改了这种行为。

对话：

```
HARRY:  你好，我将帮助你安排你的行程。 你在哪里？
grassofsky: > 我在 上海
HARRY:  好的，你想要从上海出发 你去哪里？
grassofsky: > 不知道
HARRY:  你去哪里？
grassofsky: > 去 北京
HARRY:  好的，你想要去北京 你想要从上海出发到北京去
```

## Explicit Confirmation （rejoinders: a: b: c: ...）

有时我们想明确地问用户他是什么意思。在这种情况下，我们希望得到肯定/否定的答案，但答案的含义显然取决于上下文——我们刚才问的问题。处理这个问题的一种方法是使用rejoinder。具体如下：

```
topic: ~introductions repeat keep []

t: 你好，我将帮助你安排你的行程。
   ^respond(~question)
   
u: SOURCE ( *在 _* )
   ^"你现在在'_0"？
   a: ( [ 是的 对 ] )
       $source = '_0
       ^respond(~question)
   a: ( [ 不是 不对 ] )
   	   好的，那么你现在在哪里？
   	   
u: TARGET ( *去 _* )
    ^"你要去'_0"
    a: ()
    	$target = '_0
    	^respond(~question)
    a: ()
    	好的，那么你要去哪里？
    	
u: DEFAULT () ^respond(~question)

topic: ~question repeat keep nostay []

u: (!$source)
   你在哪里？
   
u: (!$target)
   你去哪里？
   
u: ($source $target)
   ^"你想要从$source\出发到$target\去"
```

这时，每次用户回答你的问题的时候，我们需要用户进行再次确认。

对话：

```
HARRY:  你好，我将帮助你安排你的行程。 你去哪里？
grassofsky: > 在 武汉
HARRY:  你现在在武汉 ？
grassofsky: > 不是
HARRY:  好的，那么你现在在哪里？
grassofsky: > 在 上海
HARRY:  你现在在上海 ？
grassofsky: > 对
HARRY:  你去哪里？
grassofsky: > 去 北京
HARRY:  你要去北京
grassofsky: > 对
HARRY:  你想要从上海出发到北京去
```

TODO 使用 Knowledge

## 参考

https://github.com/ChatScript/ChatScript/blob/master/WIKI/OVERVIEWS-AND-TUTORIALS/ChatScript-Tutorial.md

