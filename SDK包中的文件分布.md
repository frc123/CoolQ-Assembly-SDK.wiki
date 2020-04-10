#### 分布说明
- app.asm
	- stdafx.inc
	- sdk.asm
		- CQP.inc
		- CQP.lib
		- init.asm
		- tool.asm
		- CQ_unpack.asm
- app.def
- Makefile
- app.json

#### app.asm
这个文件是开发用的主文件，里面包含了我们制作的一些Demo
#### stdafx.inc
这个文件中放了include语句来包括Win32 API的头文件(.inc)和静态数据连接库(.lib)
#### sdk.asm
这个文件是SDK的主文件，里面有我们提供的一些对外接口（通过了封装了CQP.dll的接口得到的）
目前还没有封装所有的CQP.dll接口，所以还有部分功能需要通过调用CQP.dll提供的接口来实现，但是复杂的功能我们已经封装了并把对外接口放入了sdk.asm
#### CQP.inc
这个文件是CQP.dll的头文件，里面有一些常量的等值定义和CQP.dll中函数的声明
#### CQP.lib
这个文件是CQP.dll的静态数据连接库
#### init.asm
这个文件中包括了一个dll载入后的初始化函数和两个酷Q获取应用信息并放置AuthCode用的函数，请不要修改在这个函数
#### tool.asm
这个文件提供了一些实用的工具函数
#### CQ_unpack.asm
这个文件中有sdk.asm依赖的很多函数，用来解一些特殊的数据包用的（例如取群列表）
#### app.def
请将想要被酷Q调用的函数名放在这个文件中（事件/目录）
#### Makefile
nmake.exe使用的
#### app.json
用于储存应用名称、作者、事件（event）、菜单（menu）等元数据
