# ChatScript - 基本用户手册

## Overview

ChatScript是一个脚本语言，用来接收用户输入并产生响应。

像网球一样，聊天以回合的方式进行（in volleys）。程序从用户中获取一条或多条输入，返回一条或多条输出。

在最常见的用法中，您构建的是一个聊天机器人（chatbot），一个从人输入并输出响应的程序。它和你交谈。但我也建立了一个聊天机器人，专门用来阅读文档。在这种情况下，输入是整个文档。

如果有的话，它产生的输出取决于它的程序。我的程序是用来查找目录，每个章节的边界，以及后面索引的位置。

因此，更广泛地说，ChatScript是一个用于操纵自然语言的系统，而不仅仅是用于构建chatbot。

本文档是关于如何编写脚本的。在本文中，有一个关于如何在文档中编写聊天机器人的更一般的讨论。见：[ChatScript - Writing a Chatbot](https://zhuanlan.zhihu.com/p/94444596)

### 输入和输出句子

ChatScript（CS）从用户获取一个或多个输入语句。CS中的句子名义上是指直到某个句子结束符字符为止的单词序列。默认情况下，这些字符以句子结尾：

```
dot .
question mark ?
exclamation point !
semi colon ;
colon :
hyphen -
```

如下面的话会被分割成三个句子。

```
What's your name? My is Alfred; I'm from London. 
```

你也可以disable句子ending。

ChatScript返回一个或多个句子给用户。

```
My name is Harry!
I'm a chatbot demo, from California (USA).
```

### 规则

简单的来说，脚本就是一系列的规则。

完整的规则有`a kind, a label, a pattern, an output`。简单的完全规则如：

```
?: MEAT ( you like meat ) I do
```

规则中的*kind*是`?:`，表示仅对问题进行响应。*label*是`MEAT`。*pattern*是`(`和`)`之间的内容。在输入的任何地方，按顺序查找您喜欢吃肉的单词，如，`do you like meat`。输出为`I do`。

> 译者添加，对于pattern，可以用一下命令测试：
>
> ```
> > :testpattern ( you like meat ) do you like meat
> ( you+ like+ meat+ )+
> Matched
> ```

kind用来限制什么时候规则能够被用来尝试。你可以限制规则为`statement`输入，`question`输入，或者当机器人控制了对话，想自愿做些什么（gambits）。kinds都是一个字符，字符后面跟着冒号。

label是可选的，部分是文档和调试辅助工具，允许此规则被其他规则操纵。

pattern是允许或不允许这一规则的一组更具体的条件，通常尝试匹配当前输入句子的单词，但有时会考虑会话的先前历史、一天中的时间或其他因素。

如果允许执行，则输出就是此规则的作用。由于chatbot的总体目标是生成一个响应，所以最简单的输出仅仅是要说的话。更复杂的输出可以做条件执行、循环、函数调用等。

系统通常按指定的顺序执行规则，直到一个规则不仅通过种类和模式限制，而且还实际生成要到达用户的输出。一旦有了输出，系统就完成了（除非您明确地想做更多）。

### 话题

一系列的rule集合形成了topics（话题）。

您告诉系统执行一个主题，它开始执行该主题中的规则，直到生成输出。

主题可以调用其他主题。确切地说，如何处理输入是由控制脚本控制的，而控制脚本本身就是一个主题。它调用引擎函数并有条件地执行其他主题。

### Code Script Syntax

**CharSet Encoding**

支持ascii和UTF-8文件。

**空格**

ChatScript通常情况下会忽略多余的空格。你可以有多余的tabs，spaces和newlines。

如，规则：

```
?: (When will you die) I don’t know. 
```

和

```
   ?:  ( When   will you    die ) 
        I don’t know  . 
```

是一样的。

但是，你必须使用空格对tokens进行划分。

**Case**

ChatScript对代码脚本不区分大小写。显然大小写在文本输出中很重要。

模式中的单词应该是小写，除非它们是专有名称或“I”。

注意：不要仅仅因为你认为一个小写的单词是一个句子的开头，就让它成为一个模式中的大写。

**Comments**

注释以`#`开头。

普通注释后面必须至少有一个空格，以便系统将注释与数字常量（如名词）区分开来，如：

```
# this line is a comment 
s: (I hate meat) So do I. # a comment at the end of an output statement
```

有一些特别的文档注释以`#!`其他地方描述的。

```
#! I hated meats 
s: (I hate meat) really? 
```

**Legal declaration names**

一个topic或function，必须只包含数字或字母，下划线(`_`)，连字符(`-`)，和点(`.`)。必须以波浪符开头（`~`)。然后以字符开始。

变量必须以`$`或`$$`或`$_`开头，然后继续使用开始的字母字符，然后继续使用字母数字、下划线或连字符。

### Hello World Demo

启动ChatScript运行程序之后，会要求输入name，如下：

```
Enter user name:
```

输入名字后，会响应：

```
Welcome to ChatScript
```

现在输入`What is your name?`，你会得到`My name is Harry`。你也可以问`How was your childhood?或者what are you afraid of 或者 what is your history.`。

事实上，你可以说或问任何事情，并得到一个几乎合理的回应，因为哈利有矛盾。如果他对你的话题一无所知（这几乎是普遍的事实），他就可以拖延时间，挑三拣四。这样你就可以谈论任何事情了。

现在您已经运行了预安装的程序。

如果你想了解简单的哈利机器人并尝试改变它，请阅读BOTHARRY文档。如果你想建立自己的机器人（从克隆哈利开始），也是一样的。让我们快速调查一下内置的功能。

### 快速看一下主题文件（sample: `RAWDATA/HARRY/childhood.top`）

聊天脚本是如此简单，一个孩子可以在几秒钟内掌握它。为了是你能够快速的对于ChatScript有个基本的认识，所以这里提供了一个关于主题文件的快速指南。

规则以 `t:` or `?:` or `u:` or `s:`开头：

- `s:` 表示*statements*.
- `?:` 表示 *questions*.
- `u:` 表示 the union of both.
- `t:` 表示提供 a topic *gambit* ，chatbot能够进行更好的控制对话流程。

规则也可以以`a:` `b:` 等的形式出现。但是，他们并不是顶层的规则，而是对话流程中后续的规则。它们用于预测用户可能如何响应输出，并根据该响应给出直接反馈。

rules的分类如下：

| rule type  | syntax                                                       | description                                                  |
| ---------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| responders | `s:`,`?:`,`u:`                                               | 这些规则试图对来自用户输入做出反应。也就是说，他可能会突然问你什么或说什么，而这些都是试图应付的。 |
| rejoinders | `a:`<br/>`b:`<br/>`c:`<br/>`d:`<br/>`e:`<br/>`f:`<br/>`g:`<br/>`h:`<br/>`i:`<br/>`j:`<br/>`k:`<br/>`l:`<br/>`m:`<br/>`n:`<br/>`o:`<br/>`p:`<br/>`q:` | 试图预测用户对聊天机器人所说的话的即时反应。它们不能被触发，除非它们遵循的规则发出输出后立即输入。 |
| gambits    | `r:`,`t:`                                                    | 是聊天机器人想要讲述的关于某个主题的故事，还是聊天机器人试图引导用户进入的对话。r:是随机的 |

规则经常把pattern包含在括号中（只有针对，`t:`，pattern是可选的）。它们通常试图在用户的输入中找到特定的单词或单词序列。在规则中：

```
u: (run away) 
```

引擎将查看是否可以在句子中的任何位置找到run这个词，如果可以，它是否立即后跟away这个词。当你在匹配语句中看到`[...]`的时候，这意味着选择其中的一个。因此：

```
u: ([scare afraid])
```

意思是在句子的任何地方找到一个单词“afraid”或“scare”。恐惧可以有任何相关的形式：*scared*, *scare*, *scaring*, *scares*.

在示例文件中，你将会看到重建的单词和`~words`，带波浪线的单词表示很多单词集合的概念，这些集合中的单词被表示成`~word`的形式。如

`~like`表示任意含义为喜欢的单词。

`~animals`是指一大串动物的名字。

这些是可共享标识`[``]`的简单形式。可以用`~animals`替代`[elephant tiger leopard alligator ...]`。

规则总是集合成一个话题，类似`~childhood`。话题会有与其对应的关键字。在这之后会有一系列的规则。gambits，`t:`行，提供一个故事，或期望有特定的对话流程。

如果你在对话中询问信息，你希望能够得到相应的回应。例如，如果你问某人有什么爱好，你期望得到的回复是针对你的问题的。如：

```
topic: school [school university learn]

t: Where do you go to school?
t: I go to Harvard.
t: What is your major?
t: I am studying finance.
```

你的主题必须准备好处理用户提出的与学校有关的任意问题。

如，他说*I go to Yale. What was your shool mascot?*，你想在你去哈佛之前，增加一些能回答吉祥物问题的回复。

这是关于childhood话题视图做的事情的介绍。提问gambit问题，对他们的回答做出适当的评论，给出chatbot对gambit的回答，然后继续，处理一些关于这个话题的简单问题。

注释以`#`开始。

`#!` 提供满足规则的用户输入样例。这两个文档都记录了期望与下面的规则匹配的输入，并允许引擎自动测试它。

特殊注释只给出了一个匹配输入的示例，而不是所有可能匹配的输入。它有助于你理解回应者或回应者应该对什么做出反应。它对聊天中的用户没有任何影响。

### 文件结构以及内容说明

| Directory          | Files                                                        |
| ------------------ | ------------------------------------------------------------ |
| BINARIES           | 可执行文件                                                   |
| USERS              | 历史文件。每个用户的对话都会被记录保存到这个文件夹中，用户可以在几天后返回聊天室，系统知道在以前的对话中发生了什么，这是一个新对话的开始。系统为每个用户保存一个日志文件，记录他们与作者的对话（CS不使用此文件，它只是记录它），为每个用户chatbot配对保存一个主题文件，其中存储引擎的当前对话状态。如果脚本在对话期间记录有关用户的事实，则这些事实也存储在主题文件中。 |
| DICT               | 字典文件。DICT文件夹是系统的基础字典。你可能不会修改它。它有一个子文件夹ENGLISH，这是它通常使用的完整字典。如果您试图在移动设备上运行，您可能希望将BASIC的内容复制到英语中，以便使用较小的字典 |
| LIVEDATA           | 字典扩展文件。LIVEDATA文件夹包含字典和运行时系统的扩展，您可以作为高级用户进行更改。 |
| RAWDATA            | 知识文件。RAWDATA文件夹存储用来支持会话的数据（尽管你可以放到任何地方，编译的时候并不会用到带文件夹中的内容）。里面有HARRY, ONTOLOGY, WORLDDATA, STOCKPILE, NLTK, POSTGRES and QUIBBLES文件夹。通常在定义chatbot时，会添加一个名为chatbot的文件夹。这样，只要创建一个新版本，就可以将更新吞入主系统。 |
| TOPIC              | 脚本编译后产生的输出保存在TOPIC目录下面                      |
| VERIFY             | 如果脚本中嵌入了验证数据(#! sample inputs)，它允许系统证明您的模式是按照你的要求执行的，这些数据在编译后会存储在VERIFY目录中。 |
| SRC                | 源文件。用来重建引擎。有个文件dictionarySystem.h，里面包含了脚本会使用到的一些常量 |
| WIKI               | 文档文件。                                                   |
| LOGS               | 如果在执行中检测到bugs，会将其存储到bugs.txt中。服务也会将日志存储到这个文件夹中 |
| Compilation Files  | LINUX，MAC，VS2010文件夹用来rebuild可执行引擎。LOEBNERVS2010构建了Loebner竞赛版本 |
| Top Level Files    | 除了chatscript.exe，下面是一些顶层的文件：<br /> `authorizedIP.txt` - 作为服务，允许一些用户输入命令 <br /> `changes.txt` - 不同版本的变化<br /> `version.txt` - 当前版本 <br /> `talk.vbs` - 支持windows下面的声音输出 |
| REGRESS            | 用于执行各种回归测试的文件                                   |
| Server Batch Files | 可作为本地服务器或本地客户端运行引擎的windows文件            |
| Third Party Tools  | 参考一些ChatScript第三方工具                                 |
| TMP                | 用于支持调试的临时文件保存在这里                             |

## Simple Topics

系统并不执行所有的规则。也不直接选择要执行的规则。相反，你将规则集合组织到主题中，系统会随时选择要执行的主题。随后，执行它的规则。

下面是一个简单的topic的声明：

```
topic: ~death [dead corpse death die body]

t: I don’t want to die
?: (When will you die) I don’t know. 
```

主题声明了名字，关键词，以及它的规则。它以文件结尾或新的顶级声明（包括`topic:`,`concept:`,`table:`，`tablemacro:`，`outputmacro:`，`patternmacro:`，`dualmacro:`,`bot:`,`data:`,`canon:`,`query:`,`plan:`,`describe:`,`replace:`）。

主题的名字必须以`~`开头，字母，然后标准的合法名字（只包含数字，字母，下划线，连接符，periods）

### 关键词

关键词有助于系统基于用户的输入匹配来考虑适合哪个话题。

如果用户的输入中没有匹配到对应的关键词，那么这个话题和话题中的所有的规则都不会被考虑。

用户输入中匹配到的关键词触发最接近的话题（基于关键词的数量和长度）。

如果引擎能够找到匹配的响应程序，那么它会转移到该主题并进行响应。否则，引擎将尝试其他匹配主题。最后，如果它找不到合适的回应者，它可以回到最相关的话题上，仅仅给出一个策略（t: 规则）。

新主题的响应程序是否和其他主题的响应程序重叠并不重要（都可以和输入进行匹配）。你有个主题关于`~burial_customs`，另一个主题是`~death`。输入句子是*I don't believe in death*可能会匹配两个主题中的任意一个，这都是合理的。

如果你位于一个主题中间，用户说了一些不相关的话，那么系统会按照输入寻找匹配关键词的话题，然后选中匹配的话题作为响应者，那么系统会跳转到对应的话题中。

此时，新的话题成为了active话题，旧的话题变成了pending，当新的话题运行结束后，会返回到之前的话题。这种行为是默认的行为，你可以创建控制脚本更改这种行为（advanced）。

话题使得将逻辑相关的规则集合起来变得更加的容易。话题关键词意味着作者可以构建与之前存在的脚本不相关的独立领域的对话，系统将会在恰当的时候找到并触发它。

话题并不是一定需要含有关键词。但是如果话题中的规则需要被考虑，或有关键词的话题能够以规则匹配的方式被找到，或者，话题已经是当前的话题（有一些其他的规则的关键词也是话题的关键词，使得你进入了话题），或者，话题直接被控制脚本或其他脚本调用。

### Gambit Rules

除了对用户输入进行响应（`s:` `?:` `u:`），话题能够主动提供消息（`t:`）。

Gambits创建了由机器控制对话流程的话题，比如连贯的故事。

然而，如果用户提出问题，系统可以使用响应器直接响应或重用它本来要自愿的策略。这完全取决于你的反应和游戏的顺序。你可以把s:和?:从u:分离或混合他们。

你可以在gambits中间插入responders。

chatbot控制对话流程到底是什么意思呢？

当一个用户输入一句陈述或一句问句，系统将会看到针对该输入是否有直接匹配的responders或rejoinder。如有，则进行响应。这个过程意味着用户控制了对话流程。如果chatbot找不到合适的response，那么chatbot可以自由的控制自己的行为。这时就是chatbot控制了。

也许它会从上次的话题中发出一个策略。也许它会从一个与用户输入密切相关的主题中做出一个策略。也许它会把谈话引向一个特定的新话题。所有这些都由控制脚本的逻辑控制（ChatScript提供了一个默认的控制脚本，但您可以自己编写）。

标准的gambit不会有lable或pattern组件。它可以拥有这些组件。通常情况下是rule类型和输出结果。

### 执行顺序

话题以gambit模式（`t:`）执行，或以responder模式执行（`s:`，`?:`，`u:`）。rules根据你想要他们执行的顺序放置。

对于gambits，这个顺序就是讲故事的顺序。

对于responders，规则通常是按最具体到最不具体的顺序排列的，可能由一个主题组成。因此，对于*what color is your hair*应该放到任何与hair相关的规则之前。

默认情况下，系统避免重复自身，将与生成输出匹配的规则标记为已用完。主题故事就是这样讲的。它输出第一个gambit，标记它所使用的，然后下次它将输出第二个gambit并标记它所使用的，依此类推。

类似地，对输入做出反应的响应程序将给出其消息，然后擦除自身。如果用户重复输入，则该规则将无法再次响应，而其他规则将必须响应。

如果你用规则为不同的主题创建了.top文件，并将你的文件放入HARRY文件夹并重建了bot（：rebuild HARRY），那么你将拥有一个聊天机器人。

### rejoinders

如果您希望用户以特定的方式响应chatbot的最后一个输出，那么可以编写脚本规则来检查他的下一个输入，并查看它是否匹配。当它工作时，它会让你的聊天机器人看起来理解用户。这些被称为rejoinders，所有规则都可以拥有它们。

```
s: ( I like spinach ) Are you a fan of the Popeye cartoons?
    
    a: ( yes ) I used to watch him as a child. Did you want to date Olive Oyl?
        
        b: ( no ) Me neither. 
        b: ( yes ) She was tall for a woman.
    
    a: ( no ) What cartoons do you watch?
        
        b: ( none ) You lead a deprived life.
        b: ( Mickey Mouse ) The Disney icon. 
```

rejoinders使用`a:`到`q:`来表示nesting depth。

同一级别的所有rejoinders有相同的字符，他们会一次进行检测。因此，当chatbot问*are you a fun*，它将会对输入测试，是yes还是no。一旦找到对应的匹配的rejoinders，它将执行。如果没有找到，那么系统会继续运行到正常的行为。

rejoinders可以嵌套包含rejoinders。通过indent的形式区分是一种比较好的格式。这样看起来就很明显。

### rule labels

所有的规则（responders，gambits，rejoinders）都可以拥有标签。标签有很多用处。其他规则可以使用针对特定label规则的函数。您可以使用调试功能来测试该规则，并且可以在跟踪中更容易地看到该规则。你会得到一种文件告诉你你的规则是什么。

标签是放置在规则类型和模式之间的单个单词。如果规则是一个gambit，并且您想要添加一个标签，那么您必须添加一个模式，即使它只是空的parens。

```
t: MY_EYES () My eyes are blue
?: EYECOLOR (color * eyes) I have blue eyes
u: GLASSES ([glasses contacts]) I don't wear glasses, but I do have contacts.
?: BLIND (you * blind) I am not blind.
?: COLORBLIND (you * [color-blind "color blind"]) I am not color blind. 
```

注意，ChatScript是一种面向token的语言（token通常是没有空格的字符集合）.您需要在：后和标签前放置一个或多个空格。?:EYECOLOR是单个token，并不是规则和标签的声明。

此外，虽然您可以在规则标签中使用任意大小写，但内部ChatScript会将其转换为全大写。处理规则标签的例程知道这一点，所以您不必在意。所有大写规则标签在跟踪和脚本源代码中更容易突出，被认为是良好的形式。

childhood.top文件，有一个示例话题，叫做~childhood，可以进行详细阅读。

## Simple Patterns

如前所述，除非规则的模式匹配，否则规则不能触发，规则中的模式封装在parens中（这意味着按顺序查找其中的项）。

书写模式是一种微妙的平衡行为。如果你太过具体，这个模式就会错过各种机会来回应类似的意思。如果你的模式是：

```
?: (when will you go home) I go home tomorrow 
```

如果输入是When will you be going home。机器就不会对这个输入进行回复，但是你的pattern太宽泛，如：

```
s: (home) I go home tomorrow.
```

*He slid home*会触发该规则。

### In sequence （）

我说过parens的意思是序列，输入中的任何地方。因此：

```
s: (I love you) Do you really?
```

会匹配*How I love you！*和*I love you and your kind*和*Everyone knows I love you*。你甚至可以在括号中使用括号，并不是说它有任何实用功能。

```
s: (I (love you)) Do you really? 
```

这个pattern和之前的pattern是一致的。而外部paren可以在句子中的任何地方开始它们的第一个元素匹配，在第一个I被匹配后，开始匹配内部括号内的内容，接下去匹配的内容必须紧跟在I之后。

请求一个序列匹配的方式是在两边加上引号，如下：

```
s: ( "I love you" ) Do you really? 
```

这里有两个使用双引号的原因。第一个是，如果你想把一个短语硬塞进一个需要一个单词的地方。比如，话题关键词，你可以这么做：

```
topic: ~death ["to die" "cross over"] 
```

第二个原因是：当您不确定系统将如何标记它以及它是一个单词还是一系列单词时。

涉及标点符号的Tokenization可能很棘手，比如，单词*Bob's*可以分为两个词，*Bob*和*'s*。以及在Wordnet中，*New_Year's_Eve*是单个词。

你可能不知道，但当你把某件事想成多个词的时候，你可以将其引用起来（*"New Year’s Eve"*），让chatscript来决定在内部怎么进行管理。特别对于人的名字以及书名，或者多个单词组成的名字的时候更加有用。

把有标点符号的东西用双引号引起来，以确保安全。模式匹配一个序列被限制在5个字的行，将做原始和规范形式。

### sentence boundaries < and >

有时，为了在模式中获得正确的含义，您需要知道输入的开始或结束位置。例如：

```
u: ( what is an elephant ) An elephant is a pachyderm. 
```

匹配*Tell me what is an elephant*和 *what is an elephant* 和*what is an elephant doing in the room*.最后一个不是一个合适的匹配。

可以使用`>`标记句子的末尾。这样就可以正确地管理上述句子，如下所示：

```
u: ( what is an elephant > ) An elephant is a pachyderm. 
```

`<`并不是匹配句子的开端，而是将当前的位置设置到句子的开头。因此：

```
u: ( roses < I like ) I like roses too.
```

能够匹配 *I like roses* ，因为它先找到roses，然后再从句子的开头寻找*I like* 。当然，这的pattern并不会匹配：*You know I like roses* ，因为这句话开头并不是*I like*。

### Simple Indefinite Wildcards `*`

`*`表示序列中有0个或更多个单词。这个可以用来泛化pattern：

```
?: (when * you * home) I go home tomorrow
```

能够匹配。*When will you go home?* and *When Roger is with you, will there be anyone at home?*

### Precise Wildcards `*n`

正如您可能注意到的，不确定的通配符可以让各种各样的恶作剧潜入到匹配中。一个过度保护的方法是使用通配符来告诉你到底有多少单词可以被吞掉。`*`后面跟个数字，可以限制有多少个单词可以忽略。

```
?: (when *1 you *1 home) I went home yesterday
```

会匹配*When did you go home?* 。对于 *When Roger is with you, will there be anyone at home?* 不会匹配。也不会匹配 *when you went home* 。

### Range-restricted Wildcards `*~n`

管理以前的通配符过多的常用方法是使用受范围限制的通配符。在`*`后面跟`~`加数字，如`*~3`。用来标识最多忽略限定数量的单词。

常用的是`*~2`。这就为一些填充词（比如限定词和形容词，或者副词）留出了空间，而不需要它们或者让句子偏离。

```
?: (you *~2 go *~2 home) I often go to that home.
```

可以匹配*You can go home* and *you should not go to your home*.

### Unordered Matching `<<` `>>`

通常情况下，您对匹配多个关键字感兴趣，但您明确希望它们可以以任何顺序出现。比如 *I love birds* 和 *Birds are what I love* 表达的是一个意思，但是主语和宾语的位置变了而已。一个解决方法是：

```
s: ( I < * love < * birds ) I love birds too.
```

这是通过返回到句子的开头，并允许任意数量的单词与通配符匹配，直到找到下一个关键字。很难看。更干净的方法是使用无序的标记。

```
s: ( << I birds love >> ) I love birds too.
```

在`<<` `>>`之间出现的单词可以出现在任何位置。

```
u: ( I * like << really >> photos)
```

可以匹配*photos I really like* 。

### Choices `[` `]`

你可以用方括号中的某个单词进行匹配。

```
?: (you [swim ride fish ]) I do.
```

这个可以匹配 *Do you swim* and *Do you fish* and *do you ride*.选择可能是重要的选择，也可能是同义词。

```
?: (you [eat ingest "binge and purge" ( feed my face ) ] *~2 meat) I love meat
```

共选择的元素可以是单词序列，或双引号内的序列，或括号括起来的序列。

### `~`Concepts

同义词的选择很方便，但你必须在不同的规则中一遍又一遍地重复它们。在这种情况下，能够在一个地方声明一个选项列表并在其他地方使用它们就变得很方便了。这是一套概念。在书写与意义相符的模式时，这一点非常重要。

```
concept: ~eat [eat ingest "binge and purge"]
```

概念是一个顶级声明，由以~开头的名称组成，仅由字母数字字符和下划线组成。一个概念有它定义的单词列表。您可以在任何模式或主题关键字列表中使用集合名称来代替单词。

```
s: (I ~eat meat) Do you really? I am a vegan. 
```

可以将`~`视为近似的含义。主题名也是概念名，主题的关键字是选项。

ChatScript可以表示上面的同义词或下面的附属词。

```
concept: ~baseball [strike umpire ball bat base ]
# some topic declaration
s: (~baseball) I’m not that into sports like baseball. 
```

概念还可以表示高级脚本可以使用的单词的自然顺序。下面的有序概念显示了在扑克中手动排序的开始。

```
concept: ~pokerhand [ "royal flush" "straight flush" "4 of a kind" "full house" ] 
```

pattern:

```
?: ( which * better * ~pokerhand * or * ~pokerhand ) … 
```

匹配*which is better, a full house or a royal flush*。系统具有利用有序概念提供正确答案的功能。

也可以将概念nest。

```
concept: ~food [ ~meat ~dessert lasagna ~vegetables ~fruit ] 
```

层次继承在模式综合中具有重要意义。概念可以用来创建动词、名词、形容词和副词的完整本体，从而使一个概念能够匹配一般意义或习语意义。

这个系统已经定义好了，你只需要激活它。如果使用命令`:build 0`您将构建系统的底层本体和世界知识。然后你可以探索现有的集合。

除了固定集合（超过1600），系统会自动定义一组基于字典的集合。这些词类包括`~noun`，以及像`~number`的通用开放概念。

对于完整的列表可以参见：[ChatScript System Variables and Engine-defined Concepts](https://github.com/ChatScript/ChatScript/blob/master/WIKI/ChatScript-System-Variables-and-Engine-defined-Concepts.md)

### Capitalization

不管你输入什么，不管有没有大写字母，系统都会试图找出你真正的意思。

如果你写 *Can I go back*，你不是说 *Can* 是个专有名词。你的意思是 *can I go back*,，这就是系统所看到的。

这意味着当你写模式时，你不会在句子的第一个单词上写大写字母。你只写专有名词的时候使用大写。所以这个模式：

```
u: ( Can I go back )
```

是错的，应该使用

```
u: ( can I go back ) 
```

### Contractions

ChatScript会自动将缩写展开。不要把缩写放在你的pattern中。

### Proper names

您应该始终将多个单词的专有名称放在双引号中，特别是带有嵌入标点符号的您希望CS知道整个短语被视为单个实体。所以：

```
u: ( "Dr. Watson" )
u: ( "The Beatles" )
```

### Interjections, "discourse acts", and concept sets

有些短语在句子的开头和不是在句子的开头有不同的含义，如 *good day, mate* and *It is a good day* 和*good day*.是不一样的意思。*sure* 和 *I am sure* 是不同的意思。

这种不一致的行为称为：interjections.

英语的这种不一致行为定义在：`LIVEDATA/ENGLISH/SUBSTITUTES/interjections.txt`文件中。

此外，该文件还增加了这一概念的话语行为，短语，就像一个interjections。所有interjections和discourse映射到概念集，这些概念集要么作为用户输入而不是他们所写的，要么仅仅标记为interjections，而不改变单词。

举个例子，*yes*，*sure*，和 *of course*都是同意的概念。如果你不阻止interjections单词remapping，你不会看到*yes, I will go*从引擎中产生，interjections文件会将这句话映射成`~yes`。将其分解为自己的句子，然后 *I will go* 作为一个新的句子。

常见的interjections，列举在 [ChatScript System Variables and Engine-defined Concepts](https://github.com/ChatScript/ChatScript/blob/master/WIKI/ChatScript-System-Variables-and-Engine-defined-Concepts.md) 文档中。

如果句子开头的interjections，被分解成自己的句子（因为它们是默认的--您可以阻止）：

```
u: ( ~yes _* )
```

你不能在这里抓住句子的其余部分，因为它将是下一个句子的一部分.

这意味着interjections的作用可能与其他概念有所不同。如果您在模式中使用的单词可能在输入时重新映射，脚本编译器将发出警告。可能应该改用重新映射的名称。

**但是你可以关闭这种行为，那么上面的pattern将会正常工作。默认情况下是关闭的。**

### Canonization

系统会帮助你泛化你的pattern。如果你的pattern词是规范形式的，则能够同时匹配原始词和他的规范形式。它会检查你的单词的小写大写形式。对于名词，规范形式是单数。如果你的pattern是：

```
?: (dog) I have a cat
```

这会匹配 *I like dogs* 和 *I have a dog*。然而pattern是：

```
?: (dogs) I have a cat 
```

这时只会匹配 *I like dogs* ，不会匹配 *I have a dog*.

动词的标准形式是不定式。如果你的pattern是：

```
?: (be *1 correct) Yes.
```

这会匹配 *Was it correct?* and *Are you correct?* and *Is she correct?*.

- 后缀，*'s*会被转换为单词`'s`。
- 形容词和副词恢复到他们的基本形式
- `a`,`an`,类似的词可以被转变成`a`
- 文本形式的数字会被转换成数字形式的格式
- 如果浮点数与值完全匹配，则它们将迁移到整数，而货币值将变为浮点数
- *me my myself mine*这类的人称代词会变成*I*。*whom，whomever，whoever，whose*会变成*who*，*anyone，somebody，anybody*会变成*someone*，*whatever*变成*what*，*whenever*变成*when*，*whichever*变成*which*。

LIVEDATA中的canonical.txt可以控制这些概念。

你可以在单词前面添加`'`，来说明不使用单词的规范形式，如下：

```
u: ( I 'like you ) This matches I like you but not I liked you.
s: ( I was ) This matches I was and Me was but not I am
```

对于concepts也是一样的。

```
u: ( '~extent_adverbs ) 
```

### Not `!` And NotNot `!!`

使用`!`指在当前匹配位置之后的任何位置都不能找到它。当放在句型的开头时，它的意思是在句子的任何地方都不能找到它。

```
u: ( ![ not never rarely ] I * ~ingest * ~meat ) You eat meat.
u: ( !~negativeWords I * ~like * ~meat ) You like meat. 
```

`!`针对整个句子的范围，而`!!`针对的是检查下一个单词。因此：

```
u: ( test !!this)  I win
```

匹配 *test that this works* ，而不会匹配 *test this works*

### Optional Words `{` `}`

有时你可以期待一个词可能被提供，也可能不被提供。你的模式可以反映这一点，并在出现时将其吞下。`{}`的功能和`[]`类似，只是匹配是可选的。它允许没有匹配到：

```
?: ( how hot is ~number {degree deg} Farenheit ) Sounds hot.
s: ( define {(the word) (the meaning of) } *1 > ) Sorry. I don’t know it.
```

对于序列可选的单词可以使用：

```
u: ( {are} {you}{going} home ) 
```

或

```
u: ( {"be you go"} home )
```

使用引号短语的时候，**最多四个单词长，不能更长了**。

### Commands

您可以向系统发出命令（前缀是冒号）来查询、控制、调试等。在这个简单的部分中，我们将查看用于检查单词及其与自身和概念的关系的命令。所有命令对正常聊天都是不可见的，因为它们不会影响用户处理聊天的状态。所有命令的列表都可以通过键入`:commands`

大多数命令在文档[ChatScript Debugging Manual](https://github.com/ChatScript/ChatScript/blob/master/WIKI/ChatScript-Debugging-Manual.md).中有介绍。

```
:word word
```

dumps有关word的词典、事实和概念信息。它显示了系统所知道的关于给定单词的所有信息——它的词性、属性，比如它是一个单数名词、它在词典中的含义以及它直接参与的集合和事实。只需要输入类似`:word tennis`的命令。

```
:up word
```

尽管`:word`很有趣，但是对于匹配，`:up`命令更加有用。因为它告诉你这个单词是如何在概念和Wordnet的继承层次结构中参与集合的，所以如果使用作为参数给定的单词，那么它列出的任何集合都将被识别。

假设你创建了`~buildings`的概念。想象一下你想要引入一个单词，如`template`

```
>>:up temple

For temple:
 Set hierarchy:
    ~religious_buildings
       ~building
          ~tool
          ~locatedentity
             ~there
          ~immovable
             ~functions
          ~enterable
          ~artifacts
             ~objects
                ~nounlist
             ~human_data
 Wordnet hierarchy:
  temple~1:N    the place of worship for a Jewish congregation
    is house_of_worship~1  any building where congregations gather for prayer
       is building~3 a structure that has a roof and walls and stands more or less permanently in one place
          is structure~1 a thing constructed
             is artifact~1 a man-made object taken as a whole
                is whole~1 an assemblage of parts that is regarded as a single entity
                ~entirety_words
                ~goodness
                   is object~1 a tangible and visible entity
                   ~verbal_disagree
                      is physical_entity~1 an entity that has physical existence
                         is entity~1 that which is perceived or known or inferred to have its own distinct existence
                         ~nounroot
  temple~2:N    place of worship consisting of an edifice for the worship of a deity
    is house_of_worship~1  any building where congregations gather for prayer
  temple~3:N    an edifice devoted to special or exalted purposes
    is building~3  a structure that has a roof and walls and stands more or less permanently in one place
  temple~4:N    the flat area on either side of the forehead
    is feature~2  the characteristic parts of a person's face: eyes and nose and mouth and chin
    ~focus
       is body_part~1 any part of an organism such as an organ or extremity
          is piece~11 a portion of a natural object
          ~unitmeasure
             is thing~1 a separate and self-contained entity
                is physical_entity~1 an entity that has physical existence
```

如果我们想要构建building的概念，`temple~1`, `temple~2`, and `temple~3` 的定义看上去是这么回事的。但请注意，这些定义都来自于`building~3`，这样的使用是有意义的，它包含了Wordnet所认为的那种意义上的建筑。

```
:down word limit
```

获取一个单词并向下搜索它的层次结构，显示从中继承的内容。限制是要降低多少层(默认是2)，因为向下可以扩展成许多单词的选择。如果单词是概念或主题名，则显示其顶级成员。`:down entity 1` or `:down ~animals 2`.

## Simple Output

引擎的目标是生成要显示给用户的输出。当规则这样做时，它就完成了主题的目标。

### Direct Output

要生成简单的输出，只需将要显示的文本放在规则的模式组件之后。gambit不必有模式组件，在这种情况下，它们的输出会立即开始

```
t: This is output for the user.
?: ( hello ) How are you? Do you have a life? Are you going to die soon? 
```

### AutoFormat

您可以传递单词和标点符号以供显示。系统会自动设置格式，所以逗号和句点前面是否有空格，或者单词之间有多少空格或制表符都无关紧要。系统自动重新格式化。 *I like you?* and *I like you ?* 输出相同的结果。

如果您确实需要控制空格，请参阅[ChatScript Advanced Output Manual](https://github.com/ChatScript/ChatScript/blob/master/WIKI/ChatScript-Advanced-Output-Manual.md#formatted-double-quotes-activeformat-stringd).（注：对于中文需要进一步查阅该Manual）

### Literal Output `\`

要输出对引擎有保留意义的字符，如`[`，`]`，需要在前面加上反斜杠，如`\[`，`\]`.

### Randomized Output `[` `]`

您可以使用输出选项在一系列选项中进行选择。每个选项都包含在[]中，并且一组相邻的选项构成一个区域，系统将在其中随机选取。当括号中的项目不连续时，将得到一个新的随机区域。

```
?: (hi) [hello.][hi][hey] Are you going to [dance][swim][eat] anytime soon?
```

上面有两个随机组合。因此可能输出：

*hello. Are you going to dance anytime soon?*

或者：

*hey Are you going to eat anytime soon?*.

## Variables

一个没有记忆能力的聊天机器人，即使是在关注用户输入的那一瞬间，也确实是一个穷困潦倒的人。ChatScript支持多个级别的记忆。最终的变量是fact，但这有它自己的文档，见：[ChatScript Fact Manual](https://github.com/ChatScript/ChatScript/blob/master/WIKI/ChatScript-Fact-Manual.md) 

### `_` Match Variables

当您在模式中使用通配符和集合时，您可以要求系统简短地记住它匹配的单词。只要在你想记住的东西前面加下划线就行了。

记忆的目的是为了在输出的时候能够使用它。记忆的结果存储在名为`_0`,`_1`等变量上，取决于在模式中使用了多少下划线。

```
?: ( do you eat _~meat ) No, I hate _0.
```

如果输入*do you eat ham*,输出会是*No, I hate ham*。当然，`_0`只会在这个规则触发的时候起效。执行另一个规则时，匹配变量可能会被删除。或者可以持续一段时间。

最多只能持续当前volley的时间（可能几句话），之后应该被认为是垃圾。无论何时开始volley，都应该假设匹配变量都包含未知的垃圾。

允许使用`_0`到`_30`。

我通常使用`_10`以上的变量作为安全变量，用于整个volley过程，因为在单个句子中，不会匹配这么多的变量。通常情况下不会超过5个。所以我可以用任何时候决定使用他们。

当系统记住您的下划线匹配时，它会同时存储原始单词、其规范形式和文本位置。在输出时，默认情况下会得到规范形式。如果你想要原形，你必须在引用之前加上撇号。

```
?: ( do you eat _ [ ham eggs bacon] ) I eat '_0.
```

如果输入是*do you eat eggs* ，输出是 *I eat eggs.*。如果没有使用撇号，输出会是 *I eat egg.*

你很少会想要那种记忆无限间隙的标准形式。

```
?: ( do you like _* or _* ) I don’t like '_0 so I guess that means I prefer '_1.
```

如果输入是*do you like eating green eggs or swimming on the beach*,，输出将会是*I don’t like eating green eggs so I guess that means I prefer swimming on the beach*。如果需要记忆可选区域，如`{test, me}`，那么你会匹配到其中一个单词或是null。`null`变量在输出的时候不会输出任何东西。

如果使用匹配变量，则按模式的顺序分配它们。如：

```
s: ( _~fruit [_~animal _bear] _~like )
```

`_0`是fruit，`_2`是like，`_1`是`_~animal`或`_bear`。

如果在bear前面没有添加波浪符哈，`~like`对应的可能是`_1`或者是`_2`，这会是很让人头疼的一件事。

需要注意下面的表达式。

```
u: (_1)
```

这是用来匹配1.如果你想要判断匹配的是不是1，可以这么做：

```
u: ( _~number _0=1 )
```

### ### User_Variables

如果你想要在当前输入之外的地方适用匹配到的变量，可以使用用户变量。变量名称以一个美元符或两个美元符开头，然后是字母，然后是字母或数字或下划线，或hyphen。您可以在输出中使用C样式的赋值来初始化它。

=赋值运算符必须与变量和值至少分隔一个空格，否则系统无法告诉您不希望它只是输出一些奇怪的单词。

与匹配变量不同，用户变量只保存一个值。

```
s: ( I eat _*1 > ) $food = '_0 I eat oysters.
```

这个变量会一致存在，或直到你改变它。如果你想要变量在volley结束的时候释放，你可以使用双美元符号。除了简单的=，还支持`+=,-=,*=,/=,%=,|=,&=,^=,|^=`。

```
$$myvar += 100.
```

`|^=` 用来关闭位，`$x |^= 2`与`$x &= (-1 ^ 2)`相同。

变量赋值也可以扩展到算术运算，但不能使用parens来控制运算符优先级。

```
$myvalue = $foo + 20 * 5 / 59  This is normal output after the assignment.
```

你也可以设置facts（关于facts见：[ChatScript Fact Manual](https://github.com/ChatScript/ChatScript/blob/master/WIKI/ChatScript-Fact-Manual.md)）

```
@2 = @3 # put all facts in 3 into 2
@2 += @3 # augment 2 with facts of 3 (allows duplicates)
@2 -= @3 # remove facts of 3 from 2
@2 = $$factid # take a fact id and put it as the only content of 2
@2 += $$factid # add fact id to 2
@2 -= $$factid # remove factid from 2
```

**Warning**

小心使用扩展算法。每个操作都适用于最后一个操作的结果。

```
$myvalue += 2 * 4 means ($myvalue + 2) * 4.
$tmp = %hour + $tmp means (2 * %hour)
```

下面的写法更加清晰：

```
$myvalue = $foo + 20 * 5 / 59
This is normal output after the assignment. 
```

您不应该在右侧使用要分配给的变量的名称，因为算术是在各个术语之间逐步执行的，因此变量会在第一个术语上被覆盖。同样，你可能会惊讶于这样的事情：

```
$myvar -= $articlesize * 10
```

因为它会首先从`$myvar`中减去`$articlesize`，然后再乘以10.

您可以用多种方式测试模式中的变量。某些这样的测试不影响匹配的当前位置指针。仅仅输入变量名就会问"does it have a value"?

```
?: ( what is my name $firstname ) Your name is $firstname.
```

与匹配变量一样，可以在输出中使用用户变量。在这里，如果输入的是what is my name，并且$firstname以前被分配到，那么模式匹配。否则就失败了。您可以自由引用不存在的变量。这种模式将彻底失败。

您还可以使用模式中的关系测试直接测试变量，以查看它是否具有特定的值。关系测试不使用空格，都是大token。这样的关系是 `=`，可以写做`==`。

```
?: ( $gender=male I like boys ) Oh, dear.
```

这里，规则只有当一开始匹配到`$gender=male`的时候才会开始。如果它没有被定义，或有其他的值，那么这个规则将会失败。关系测试的两边不能有空格。

```
?: ( $gender =male ) 
```

针对这种规则，是用来检测`$gender`是否被赋值了，然后检测是否能够匹配到`=male`。

其他的关系如`<`和`>`，需要将变量中的文本转换成数字：

```
?: ( I am _~number years old _0<10 ) You are a child.
```

你可以对关系比较的结果取反:

```
?: ( I am ~number years old !_0<10 ) You are not a child.
```

或者直接用不等式比较：

```
?: ( $var!=5 ) OK.
```

您可以手动分配匹配变量，但是除非您是从匹配变量分配的，否则您不会得到任何规范数据或匹配的位置。

```
s: ( my life ) _8 = hello
s: ( my _*1 ) _8 = _0
```

在第一个例子中`_8`获得了值hello，第二个例子，如果匹配的话，会进行更改。

### Clearing variables

将变量设置成null，可以用来清空变量:

```
$myvar = null
_3 = null
```

### Long-term variables

系统通常按用户存储变量。您可以在bot的登录功能中设置bot特定的fact，如果您有希望在所有bot中成为全局的fact，并且作为基本系统的一部分，那么可以将这些赋值放入表中，并在`:build`命令下读取它。

参加：[ChatScript Fact Manual](https://github.com/ChatScript/ChatScript/blob/master/WIKI/ChatScript-Fact-Manual.md) 

### `%` System Variables

系统有一些预定义的变量，您通常可以测试和使用这些变量，但通常不分配给它们。以`%`开始，包括： `%hour`, `%bot`, 以及其他。

参见：[ChatScript System Variables and Engine-defined Concepts](https://github.com/ChatScript/ChatScript/blob/master/WIKI/ChatScript-System-Variables-and-Engine-defined-Concepts.md).

## Summary

并没有你想想的这么简单。毫无疑问，在这个阶段，我告诉你的比你真正想知道的要多得多，但是这样你将会了解到有很多能力（尽管没有很深入的进行介绍）。请记住，首先，您只需要编写一个主题，其中包含关键字、琐碎的技巧、简单模式的响应者和响应者，以及您希望机器人说出的简单输出。

