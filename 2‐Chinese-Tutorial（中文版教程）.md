# 教学视频
[![Tutorial video](https://img.youtube.com/vi/CyKJDBXJxGE/0.jpg)](https://www.youtube.com/watch?v=CyKJDBXJxGE)

备用网址: https://cqb.pku.edu.cn/zyli/info/1017/1176.htm

# 单个页面
每个铁载体有一个单独的页面包含了详细的信息。

单独页面的网址是与SIDERITE ID相关的。

例如对于Piscibactin (SID00095)，它的网址是```http://siderite.bdainformatics.org/database?conditions=%5B%5D&query=&sid=SID00095```。

对于详细信息内容的解释见下文。

# 索引界面
SIDERITE数据库的[索引界面](http://siderite.bdainformatics.org/sidertmap)可以快速引导使用者找到期望的铁载体。这是用[TMAP](https://tmap.gdb.tools/index.html)实现的铁载体分子可视化。

索引界面构建的源代码：https://github.com/RuolinHe/SIDERITE/tree/main/TAMP/SIDERITE

## 用法
通过鼠标悬停和点击节点来探索铁载体的化学空间。

你可以通过选定右下角的图例中特定的性质来改变铁载体的颜色标签。

可以用“ctrl”+鼠标滚轮来调整树的大小。

### 支持的性质

| 性质  | 描述  | 可能的值或值的类型 |
| :----: | :----: | :----: |
| 生物合成类型(Biosynthetic Type) | 铁载体的生物合成类型 | Hybrid NRPS/NIS, Hybrid NRPS/PKS, NIS, NRPS, PKS |
| 来源的界(Kingdom of Source) | 铁载体生产者物种来源的界水平的分类 | Animal, Bacteria, Bacteria/Fungi, Fungi, Plant |
| 铁载体大类(Siderophore Large Class) | 铁载体分类的大类 | 整数 |
| 前体(Precursor) | 铁载体的前体 | 字符串 |
| 门(Phylum) | 铁载体生产者物种来源的门水平的分类 | 字符串  |
| 铁载体小类(Siderophore Small Class) | 铁载体分类的小类 | 浮点数 |
| 理论齿数(Theoretical denticity) | 铁载体的理论齿数 | 整数 |
| 计数(Count) | 铁载体在所有铁载体记录中的计数 | 整数 |
| 单体的数量(Number of Monomers) | 组成铁载体的单体数量 | 整数 |
| 单体的覆盖率(Coverage of Monomers) | [rBAN](https://bitbucket.org/sib-pig/rban/downloads/)计算的单体的覆盖率 | 浮点数 |
| 分子量(Molecular Weight) | 铁载体的分子量 | 浮点数 |
| 配体中异羟肟酸的数量(Number of Hydroxamate) | 铁载体的配体中异羟肟酸的数量 | 整数 |
| 配体中儿茶酚的数量(Number of Catecholate) | 铁载体的配体中儿茶酚的数量 | 整数 |
| 配体中酚的数量(Number of Phenolate) | 铁载体的配体中酚的数量 (除了儿茶酚中的) | 整数 |
| 配体中羧酸的数量(Number of Carboxylate) | 铁载体的配体中羧酸的数量 (除了α羟基羧酸和柠檬酸中的羧酸) | 整数 |
| 配体中柠檬酸中的羧酸的数量(Number of Carboxylate in Citrate) |  铁载体的配体中柠檬酸中的羧酸的数量 | 整数 |
| 配体中α羟基羧酸的数量(Number of Alpha-Hydroxycarboxylate) | 铁载体的配体中α羟基羧酸的数量 | 整数 |
| 配体中羟基苯基噁唑啉的数量(Number of Hydroxyphenyloxazoline) | 铁载体的配体中羟基苯基噁唑啉的数量 | 整数 |
| 配体中羟基苯基噻唑啉的数量(Number of Hydroxyphenylthiazoline) | 铁载体的配体中羟基苯基噻唑啉的数量 | 整数 |
| 配体中α氨基羧酸的数量(Number of Alpha-Aminocarboxylate) | 铁载体的配体中α氨基羧酸的数量 | 整数 |
| 配体中α羟基咪唑的数量(Number of Alpha-Hydroxyimidazole) |  铁载体的配体中α羟基咪唑的数量 | 整数 |
| 配体中柠檬酸中的α羟基羧酸的数量(Number of Alpha-Hydroxycarboxylate in Citrate) | 配体中柠檬酸中的α羟基羧酸的数量 | 整数 |
| 配体中重氮二醇酸盐的数量(Number of Diazeniumdiolate) | 铁载体的配体中重氮二醇酸盐的数量 | 整数 |
| 配体中2-硝基苯酚的数量(Number of 2-Nitrosophenol) | 铁载体的配体中重氮二醇酸盐的数量 | 整数 |
| 预测的logS(Predicted logS) | 通过[SolTranNet](https://github.com/gnina/SolTranNet)预测的铁载体的logS。S是水溶液中的溶解度，单位是mol/L (或M). | 浮点数 |
| 预测的扩算系数(Predicted diffusion coefficient) | 通过[SEGWE calculator](https://www.nmr.chemistry.manchester.ac.uk/?q=node/432)预测的铁载体的扩散系数 | 浮点数 |

***

**索引界面使用的例子：**

![Indexing_Interface_Usage1](https://github.com/RuolinHe/SIDERITE/assets/76482251/28a70b7e-26ea-4d95-843e-60af7f3a68c7)

# 搜索
SIDERITE支持[快速搜索](https://github.com/RuolinHe/SIDERITE/wiki/Tutorial#fast-search)， [高级搜索](https://github.com/RuolinHe/SIDERITE/wiki/Tutorial#advanced-search) 和 [相似度搜索](https://github.com/RuolinHe/SIDERITE/wiki/Tutorial#similarity-search).

## 快速搜索
SIDERITE提供[快速模糊搜索](http://siderite.bdainformatics.org/database)功能，用户可以只输入铁载体名字的部分来进行搜索. 如果铁载体有多个名字，任何一个都可以被用于搜索。

例子: Madurastatin C1或MBJ-0034都指向SID00582

<img src="https://github.com/RuolinHe/SIDERITE/assets/76482251/6a2c7201-ef58-4d2a-8fdd-1bc2891f1069" alt="Example1" width="814" height="800">

不用输入完整的铁载体名字。

<img src="https://github.com/RuolinHe/SIDERITE/assets/76482251/80c6565b-baf5-4291-99ce-8a8228d1dce2" alt="Example2" width="814" height="554">

## 高级搜索
[高级搜索](http://siderite.bdainformatics.org/database)可以使用多种条件进行筛选。允许的条件包括铁载体ID(siderophore ID), 铁载体名字(siderophore name), 铁载体配体/功能基团(function group), 生物合成类型(biosynthetic type), 单体名字(monomer name), 单体数量(number of monomers), 单体覆盖率(monomer coverage), 理论齿数(theoretical denticity), 分子量(molecular weight), 物种(species), 界水平的生产者来源(source (kingdom)), 门水平的生产者来源(source (phylum)), and 铁载体分类(class).

<img src="https://github.com/RuolinHe/SIDERITE/assets/76482251/ae9d1cca-c8d4-4cbe-83b7-cbc16160ed8a" alt="Example31" width="867" height="360.7">

铁载体ID(siderophore ID)是以"SID"开头的唯一ID，例如SID00001.

铁载体分类(class)是铁载体聚类的类别。阅读[原始文献](https://www.biorxiv.org/content/10.1101/2023.08.31.555687.abstract)以获得对分类的准确定义。总体上来说，相似的铁载体会在同一类当中。

每一个铁载体会被分配一个x.y.z格式的唯一分类ID。这里z的意思是这个组中的第z个记录。例如，enterobactin的ID是1.22.2。在这个ID里，“1”代表第1大类，“22”代表第1大类中的第22个组。“2”代表它是1.22类中的第2个记录。

铁载体名字(siderophore name) 已经在[快速搜索](https://github.com/RuolinHe/SIDERITE/wiki/Tutorial#fast-search)中描述了。

其他条件已经在索引界面[支持的性质](https://github.com/RuolinHe/SIDERITE/wiki/Tutorial#supported-properties)中被描述了。

多个条件可以通过"+Add Condition"按钮来组合。

###  支持的逻辑操作
| 逻辑操作 | 描述 |
| :----: | :----: |
| = | 相等 |
| <> | 不相等 |
| > | 大于 |
| >= | 不小于 |
| < | 小于 |
| <= | 不大于 |
| LIKE (%) | 模糊匹配 |
| NOT LIKE | 精确匹配 |
| IN | 包含 |
| NOT IN | 不包含 |
| FIND IN SET | 在输入列表中能找到 |

**注意**: 必须点搜索("Search")按钮来开始搜索。回车没用。

## 相似度搜索
[相似度搜索](http://siderite.bdainformatics.org/similaritysearch) 是另一个重要的访问SIDERITE数据库中铁载体资源的方法。它用于帮助用户找到在SIDERITE数据库中与用户期望的分子相似的分子。并且它也可以用于判断输入的分子是否具有螯合铁潜力。

<img src="https://github.com/RuolinHe/SIDERITE/assets/76482251/f4bee4f9-50e4-4a76-9807-8428eb45215b" alt="Example41" width="600" height="406.9">

<img src="https://github.com/RuolinHe/SIDERITE/assets/76482251/45b3bfce-cedc-4e60-93b0-5b5aca32db83" alt="Example51" width="859.4" height="533">

用户可以键入分子的SMILES或者在SMILES编辑器中画出分子的结构。如果这个分子被我们基于功能基团搜索的方法预测具有潜在的螯合铁能力并且不存在SIDERITE数据库当中，这个分子将会被报告成新的。用户可以选择上传这个分子到SIDERITE数据库。另外结果也会返回与输入分子相似的SIDERITE中的铁载体分子。

相似度搜索支持Tanimoto, Dice和Tversky相似度。用户也可以自定义阈值来过渡掉较低相似度的结果。

**注意**:SIDERITE数据库不会记录用户输入的分子，除非用户自己选择上传至数据库。经过人工审核，新分子将会收录在SIDERITE当中，并记录贡献者。