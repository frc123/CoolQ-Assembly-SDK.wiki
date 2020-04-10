sdk.asm是酷Q汇编语言SDK的主文件，里面有我们提供的一些对外接口（通过了封装了CQP.dll的接口得到的）
目前还没有封装所有的CQP.dll接口，所以还有部分功能需要通过调用CQP.dll提供的接口来实现，但是复杂的功能我们已经封装了并把对外接口放入了sdk.asm
## 结构
#### GROUPSTRUCT
包含了一个群的基本信息
通常用于存放取群列表的返回值
```
GROUPSTRUCT 			STRUCT
	dwGroupIDHigh		DWORD		?		;群号高32位
	dwGroupIDLow		DWORD		?		;群号低32位
	lpGroupName			DWORD		?		;指向群名的指针
GROUPSTRUCT 			ENDS
```
#### GROUPMEMBERSTRUCT
包含了一个群成员的基本信息
通常用于存放区群成员列表/信息的返回值
```
GROUPMEMBERSTRUCT 		STRUCT
	dwGroupIDHigh		DWORD		?		;群号高32位
	dwGroupIDLow		DWORD		?		;群号低32位
	dwQQIDHigh			DWORD		?		;账号（QQ号）高32位
	dwQQIDLow			DWORD		?		;账号（QQ号）低32位
	lpQQName			DWORD		?		;指向昵称的指针
	lpGroupCard			DWORD		?		;指向群名片的指针
	dwGender			DWORD		?		;0/男 1/女
	dwAge				DWORD		?		;年龄
	lpRegion			DWORD		?		;地区
	dwJoinTime			DWORD		?		;入群时间（时间戳）
	dwLastTime			DWORD		?		;最后发言时间（时间戳）
	lpTitle				DWORD		?		;指向头衔_名称的指针
	dwAdmin				DWORD		?		;管理权限：1/群员 2/管理员 3/群主
	dwBadRecord			DWORD		?		;不良记录：1/TRUE
	lpExcluTitle		DWORD		?		;指向专属头衔的指针
	dwExcluTitleExp		DWORD		?		;专属头衔有效期：-1/永久
	dwAllowModCard		DWORD		?		;允许修改群名片：1/TRUE
GROUPMEMBERSTRUCT 		ENDS
```

## 等值定义
```
INTERRUPT_RETRIEVE_LIST			equ		1	;检索列表的回调函数中用于终止检索（打断）
```

## 数据段
```
		.data?
szBuffer		db	512 dup (?)				;一个512字节的临时缓存区
hProcessHeap	dd	?						;默认堆的句柄
		.data
dwAuthCode		dd	-1						;AuthCode
```

## 子程序
#### _CQ_getGroupList
取群列表
检索群列表，然后将每个群的数据放入`GROUPSTRUCT`结构中按顺序依次调用回调函数
##### 参数
- `lpCallback`
回调函数的指针

##### 回调函数
- 参数
 - 指向`GROUPSTRUCT`结构的指针
- 返回值
 - `0`：使_CQ_getGroupList继续检索
 - `INTERRUPT_RETRIEVE_LIST`：使_CQ_getGroupList终止检索（打断）

##### 返回值
- 成功：`1`
- 失败：`0`
通常由Base64解码失败所导致

##### 错误定位
“内存非法读取”通常是由unpack时申请内存失败导致的

##### 释放内存责任
_CQ_getGroupList申请的全部内存都会由_CQ_getGroupList负责释放

##### Demo
###### 说明
检索群列表并将群信息依次添加到日志
###### 数据段
```
		.const
szCaption		db	'CoolQ Assembly SDK by 疯如初',0
szOutputGroupList			db	'GroupID:%u(low 32-bit)(Do not worry about high 32-bit unless ID which is bigger than 4294967295‬‬ appear)',0ah,0dh
							db	'GroupName:%s',0
```
###### 代码段
```
		.code
_CQ_getGroupListCallback	proc	,lpstrGroupInfo					;取群列表-回调函数
		local	@stGroupStruct:GROUPSTRUCT
		invoke	_copyData,lpstrGroupInfo,12,addr @stGroupStruct
		invoke	wsprintf,addr szBuffer,addr szOutputGroupList,@stGroupStruct.dwGroupIDLow,@stGroupStruct.lpGroupName
		invoke	CQ_addLog,dwAuthCode,10,addr szCaption,addr szBuffer
		xor		eax,eax
		; mov		eax,INTERRUPT_RETRIEVE_LIST			;interrupt _CQ_getGroupList
		ret
_CQ_getGroupListCallback	endp

_retrieveGroupList			proc		uses esi ecx				;取群列表
		invoke	_CQ_getGroupList,addr _CQ_getGroupListCallback
		xor		eax,eax
		ret
_retrieveGroupList			endp
```
###### 结果截图
![](http://180.76.168.165/doc/server/../Public/Uploads/2020-04-10/5e8fe52b60c45.png)


## 子程序
#### _CQ_getGroupMemberInfo
取群成员信息并将数据放入`GROUPMEMBERSTRUCT`结构
##### 参数
- `dwGroupIDLow`
目标群号低32位
- `dwGroupIDHigh`
目标群号高32位
- `dwQQIDLow`
目标账号（QQ号）低32位
- `dwQQIDHigh`
目标账号（QQ号）高32位
- `lpstGroupMemberStruct`
接收返回数据用的指针（指向`GROUPMEMBERSTRUCT`结构）
- `dwDoNotUseBuffer`
（Boolean）不使用缓存\TRUE 使用缓存\FALSE

##### 返回值
- 成功：`1`
- 失败：`0`
通常由Base64解码失败所导致

##### 错误定位
“内存非法读取”通常是由unpack时申请内存失败导致的

##### 释放内存责任
_CQ_getGroupMemberInfo申请的部分内存由调用者负责释放
###### 需要调用者负责释放的内存
用于接收群成员信息数据的`GROUPMEMBERSTRUCT`结构中设计指针的字段
- lpQQName
- lpGroupCard
- lpRegion
- lpTitle
- lpExcluTitle

##### Demo
###### 说明
取群成员（群885904258，QQ2093003592）的信息并添加到日志
###### 数据段
```
		.const
szCaption		db	'CoolQ Assembly SDK by 疯如初',0
szOutputGroupSingleMember1	db	'GroupID:%u(low 32-bit)(Do not worry about high 32-bit unless ID which is bigger than 4294967295 appear)',0ah,0dh
	db	'QQID:%u(low 32-bit)(Do not worry about high 32-bit unless ID which is bigger than 4294967295 appear)',0ah,0dh
	db	'QQName:%s',0ah,0dh
	db	'GroupCard:%s',0ah,0dh
	db	'Gender:%d(0/Male 1/Female)',0ah,0dh
	db	'Age:%d',0ah,0dh
	db	'Region:%s',0ah,0dh
	db	'JoinTime:%d',0ah,0dh
	db	'LastTime:%d',0ah,0dh
	db	'Title:%s',0ah,0dh
	db	'Admin:%d(1/Member 2/Admin 3/Master)',0ah,0dh
	db	'BadRecord:%d(1/TRUE)',0ah,0dh
	db	'ExcluTitle:%s',0ah,0dh
	db	'ExcluTitleExp:%d(-1/Permanent)',0
szOutputGroupSingleMember2	db	'AllowModCard:%d(1/TRUE)',0
```
###### 代码段
```
		.code
_retrieveGroupSingleMember	proc									;取群成员信息
		local	@stGroupMemberStruct:GROUPMEMBERSTRUCT
		invoke	_CQ_getGroupMemberInfo,885904258,0,2093003592,0,addr @stGroupMemberStruct,FALSE
		invoke	wsprintf,addr szBuffer,addr szOutputGroupSingleMember1,@stGroupMemberStruct.dwGroupIDLow,@stGroupMemberStruct.dwQQIDLow,@stGroupMemberStruct.lpQQName,@stGroupMemberStruct.lpGroupCard,@stGroupMemberStruct.dwGender,@stGroupMemberStruct.dwAge,@stGroupMemberStruct.lpRegion,@stGroupMemberStruct.dwJoinTime,@stGroupMemberStruct.dwLastTime,@stGroupMemberStruct.lpTitle,@stGroupMemberStruct.dwAdmin,@stGroupMemberStruct.dwBadRecord,@stGroupMemberStruct.lpExcluTitle,@stGroupMemberStruct.dwExcluTitleExp
		invoke	CQ_addLog,dwAuthCode,10,addr szCaption,addr szBuffer
		invoke	wsprintf,addr szBuffer,addr szOutputGroupSingleMember2,@stGroupMemberStruct.dwAllowModCard
		invoke	CQ_addLog,dwAuthCode,10,addr szCaption,addr szBuffer		
		invoke	_processHeapFree,@stGroupMemberStruct.lpQQName			;Free @stGroupMemberStruct.*
		invoke	_processHeapFree,@stGroupMemberStruct.lpGroupCard
		invoke	_processHeapFree,@stGroupMemberStruct.lpRegion
		invoke	_processHeapFree,@stGroupMemberStruct.lpTitle
		invoke	_processHeapFree,@stGroupMemberStruct.lpExcluTitle
		xor		eax,eax
		ret
_retrieveGroupSingleMember	endp
```
###### 结果截图
![](http://180.76.168.165/doc/server/../Public/Uploads/2020-04-10/5e8fe9a3af35f.png)


#### _CQ_getGroupMemberList
取群成员列表
检索指定群的群成员列表，然后将每个群成员的数据放入`GROUPMEMBERSTRUCT`结构中按顺序依次调用回调函数
##### 参数
- `lpCallback`
回调函数的指针

##### 回调函数
- 参数
 - 指向`GROUPMEMBERSTRUCT`结构的指针
- 返回值
 - `0`：使_CQ_getGroupMemberList继续检索
 - `INTERRUPT_RETRIEVE_LIST`：使_CQ_getGroupMemberList终止检索（打断）

##### 返回值
- 成功：`1`
- 失败：`0`
通常由Base64解码失败所导致

##### 错误定位
“内存非法读取”通常是由unpack时申请内存失败导致的

##### 释放内存责任
_CQ_getGroupMemberList申请的全部内存都会由_CQ_getGroupMemberList负责释放

##### Demo
###### 说明
检索指定群（885904258）的群成员列表并将群成员信息依次添加到日志
###### 数据段
```
		.const
szCaption		db	'CoolQ Assembly SDK by 疯如初',0
szOutputGroupSingleMember1	db	'GroupID:%u(low 32-bit)(Do not worry about high 32-bit unless ID which is bigger than 4294967295 appear)',0ah,0dh
	db	'QQID:%u(low 32-bit)(Do not worry about high 32-bit unless ID which is bigger than 4294967295 appear)',0ah,0dh
	db	'QQName:%s',0ah,0dh
	db	'GroupCard:%s',0ah,0dh
	db	'Gender:%d(0/Male 1/Female)',0ah,0dh
	db	'Age:%d',0ah,0dh
	db	'Region:%s',0ah,0dh
	db	'JoinTime:%d',0ah,0dh
	db	'LastTime:%d',0ah,0dh
	db	'Title:%s',0ah,0dh
	db	'Admin:%d(1/Member 2/Admin 3/Master)',0ah,0dh
	db	'BadRecord:%d(1/TRUE)',0ah,0dh
	db	'ExcluTitle:%s',0ah,0dh
	db	'ExcluTitleExp:%d(-1/Permanent)',0
szOutputGroupSingleMember2	db	'AllowModCard:%d(1/TRUE)',0
```
###### 代码段
```
		.code
_CQ_getGroupMemberListCallback	proc	,lpstrGroupInfo				;取群成员列表-回调函数
		local	@stGroupMemberStruct:GROUPMEMBERSTRUCT
		invoke	_copyData,lpstrGroupInfo,68,addr @stGroupMemberStruct
		invoke	wsprintf,addr szBuffer,addr szOutputGroupSingleMember1,@stGroupMemberStruct.dwGroupIDLow,@stGroupMemberStruct.dwQQIDLow,@stGroupMemberStruct.lpQQName,@stGroupMemberStruct.lpGroupCard,@stGroupMemberStruct.dwGender,@stGroupMemberStruct.dwAge,@stGroupMemberStruct.lpRegion,@stGroupMemberStruct.dwJoinTime,@stGroupMemberStruct.dwLastTime,@stGroupMemberStruct.lpTitle,@stGroupMemberStruct.dwAdmin,@stGroupMemberStruct.dwBadRecord,@stGroupMemberStruct.lpExcluTitle,@stGroupMemberStruct.dwExcluTitleExp
		invoke	CQ_addLog,dwAuthCode,10,addr szCaption,addr szBuffer
		invoke	wsprintf,addr szBuffer,addr szOutputGroupSingleMember2,@stGroupMemberStruct.dwAllowModCard
		invoke	CQ_addLog,dwAuthCode,10,addr szCaption,addr szBuffer
		xor		eax,eax
		; mov		eax,INTERRUPT_RETRIEVE_LIST			;interrupt _CQ_getGroupMemberList
		ret
_CQ_getGroupMemberListCallback	endp

_retrieveGroupMemberList	proc									;取群成员列表
		invoke	_CQ_getGroupMemberList,885904258,0,addr _CQ_getGroupMemberListCallback
		xor		eax,eax
		ret
_retrieveGroupMemberList	endp
```
###### 结果截图
![](http://180.76.168.165/doc/server/../Public/Uploads/2020-04-10/5e8ff44c7ea16.png)
由于全部截图过长，所以只放部分截图

