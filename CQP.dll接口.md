## 介绍
CQP.dll是酷q提供给插件的接口。
我们封装了部分复杂的功能在sdk.asm中，所以剩余的子程序麻烦直接通过CQP.dll来调用，下面会说清楚哪些子程序被封装了并提供了什么接口，哪些没有。
封装了的子程序会在sdk.asm的文档中提供Demo。

#### AuthCode
CQP.dll中子程序的调用都需要参数AuthCode，这个数据会在插件被载入的时候由酷Q传递给插件。接收这个数据的功能已经被封装在init.asm中了，接收到数据后，Authcode会被存入sdk.asm中的.data段中的`dwAuthCode`中，当作全局变量来使用。`dwAuthCode`是DWORD类型的~~（废话）~~。

#### 调用方式
众所周知，StdCall调用约定是通过栈来传递参数的，且入栈顺序是从右至左。清除堆栈的责任是子程序的。参数类型全都是DWORD类型的，返回值也是DWORD类型的~~（废话X2）~~。

## CQP.dll中的子程序
#### CQ_sendPrivateMsg
发送好友消息
##### 参数
- AuthCode
- 目标账号低32位
- 目标账号高32位
- 消息内容

##### 返回值
失败返回负值,成功返回消息ID


#### CQ_sendGroupMsg
发送群消息
##### 参数
- AuthCode
- 目标群号低32位
- 目标群号高32位
- 消息内容

##### 返回值
失败返回负值,成功返回消息ID


#### CQ_sendDiscussMsg
发送讨论组消息
##### 参数
- AuthCode
- 目标讨论组号低32位
- 目标讨论组号高32位
- 消息内容

##### 返回值
失败返回负值,成功返回消息ID


#### CQ_deleteMsg
撤回消息
##### 参数
- AuthCode
- 消息ID低32位
- 消息ID高32位

##### 返回值
~~不重要~~ 未知


#### CQ_sendLikeV2
发送赞
##### 参数
- AuthCode
- 目标账号低32位
- 目标账号高32位
- 赞的次数，最多10次

##### 返回值
~~不重要~~ 未知


#### CQ_getCookies
取Cookies
##### 参数
- AuthCode

##### 返回值
指向cookies的指针


#### CQ_getRecord
接收语音
##### 参数
- AuthCode
- 收到消息中的语音文件名(file)
- 应用所需的语音文件格式，目前支持 mp3,amr,wma,m4a,spx,ogg,wav,flac

##### 返回值
语音文件的绝对路径


#### CQ_getCsrfToken
取CsrfToken
即网页用到的bkn/g_tk等
##### 参数
- AuthCode

##### 返回值
CsrfToken


####CQ_getAppDirectory
取应用目录
##### 参数
- AuthCode

##### 返回值
指向应用目录的指针


#### CQ_getLoginQQ
取登录账号
##### 参数
- AuthCode

##### 返回值
登录账号（QQ号）


#### CQ_getLoginNick
取登录昵称
##### 参数
- AuthCode

##### 返回值
指向登录昵称的指针


#### CQ_setGroupKick
置群员移除
##### 参数
- Authcode
- 目标群号低32位
- 目标群号高32位
- 目标帐号低32位
- 目标帐号高32位
- （Boolean）不再接收此人加群申请

##### 返回值
~~不重要~~ 未知

#### CQ_setGroupBan
置群员禁言
##### 参数
- AuthCode
- 目标群号低32位
- 目标群号高32位
- 目标帐号低32位
- 目标帐号高32位
- 禁言时间低32位（禁言的时间，单位为秒。如果要解禁，这里填写0）
- 禁言时间高32位（禁言的时间，单位为秒。如果要解禁，这里填写0）

##### 返回值
~~不重要~~ 未知


#### CQ_setGroupAdmin
置群管理员
##### 参数
- AuthCode
- 目标群号低32位
- 目标群号高32位
- 目标帐号低32位
- 目标帐号高32位
- （Boolean）TRUE/设置管理员 FALSE/取消管理员

##### 返回值
~~不重要~~ 未知


#### CQ_setGroupSpecialTitle
置群成员专属头衔
##### 参数
- AuthCode
- 目标群号低32位
- 目标群号高32位
- 目标帐号低32位
- 目标帐号高32位
- 指向头衔的指针
- 过期时间低32位
- 过期时间高32位

##### 返回值
~~不重要~~ 未知


#### CQ_setGroupWholeBan
置全群禁言
##### 参数
- AuthCode
- 目标群号低32位
- 目标群号高32位
- （Boolean）TRUE/开启 FALSE/关闭

##### 返回值
~~不重要~~ 未知



#### CQ_setGroupAnonymousBan
置匿名群员禁言
##### 参数
- AuthCode
- 目标群号低32位
- 目标群号高32位
- 指向来源匿名者（群消息事件收到的`lpszFromAnonymous`参数）的指针
- 禁言时间低32位（禁言的时间，单位为秒。不支持解禁）
- 禁言时间高32位（禁言的时间，单位为秒。不支持解禁）

##### 返回值
~~不重要~~ 未知


#### CQ_setGroupAnonymous
置群匿名设置
##### 参数
- AuthCode
- 目标群号低32位
- 目标群号高32位
- （Boolean）开启匿名

##### 返回值
~~不重要~~ 未知


#### CQ_setGroupCard
置群成员名片
##### 参数
- AuthCode
- 目标群号低32位
- 目标群号高32位
- 目标帐号低32位
- 目标帐号高32位
- 指向新名片的指针

##### 返回值
~~不重要~~ 未知


#### CQ_setGroupLeave
置群退出
##### 参数
- AuthCode
- 目标群号低32位
- 目标群号高32位
- （Boolean）是否解散：TRUE/解散本群(群主) FALSE/退出本群(管理、群成员)

##### 返回值
~~不重要~~ 未知


#### CQ_setDiscussLeave
置讨论组退出
##### 参数
- AuthCode
- 讨论组号低32位
- 讨论组号高32位

##### 返回值
~~不重要~~ 未知


#### CQ_setFriendAddRequest
置好友添加请求
##### 参数
- AuthCode
- 指向反馈标识的指针（请求事件收到的`lpResponseFlag`参数）
- 反馈类型（REQUEST_ALLOW/通过 REQUEST_DENY/拒绝）
```
;EQU等值定义
REQUEST_ALLOW	equ		1
REQUEST_DENY	equ		2
```
- 指向备注（添加后的好友备注）的指针

##### 返回值
~~不重要~~ 未知


#### CQ_setGroupAddRequestV2
置群添加请求
##### 参数
- AuthCode
- 指向反馈标识的指针（请求事件收到的`lpResponseFlag`参数）
- 请求类型：根据请求事件的子类型区分（REQUEST_GROUPADD/群添加 REQUEST_GROUPINVITE/群邀请）
```
;Equ等值定义
REQUEST_GROUPADD		equ		1
REQUEST_GROUPINVITE		equ		2
```
- 反馈类型（REQUEST_ALLOW/通过 REQUEST_DENY/拒绝）
```
;EQU等值定义
REQUEST_ALLOW	equ		1
REQUEST_DENY	equ		2
```
- 指向操作理由的指针（仅REQUEST_GROUPADD且REQUEST_DENY时可用）

##### 返回值
~~不重要~~ 未知


#### CQ_addLog
添加日志
##### 参数
- AuthCode
- 优先级：
    调试-灰色/CQLOG_DEBUG
    信息-黑色/CQLOG_INFO
    信息（成功）-紫色/CQLOG_INFO
    信息（接收）-蓝色/CQLOG_INFORECV
    信息（发送）-绿色/CQLOG_INFOSEND
    警告-橙色/CQLOG_WARNING
    错误-红色/CQLOG_ERROR
    致命错误-深红/CQLOG_FATAL
```
;Equ等值定义
CQLOG_DEBUG		equ		0
CQLOG_INFO		equ		10
CQLOG_INFOSUCCESS		equ		11
CQLOG_INFORECV	equ		12
CQLOG_INFOSEND	equ		13
CQLOG_WARNING	equ		20
CQLOG_ERROR		equ		30
CQLOG_FATAL		equ		40
```
- 指向类型的指针
- 指向内容的指针

##### 返回值
~~不重要~~ 未知


#### CQ_setFatal
置致命错误提示
##### 参数
- AuthCode
- 指向错误信息的指针

##### 返回值
~~不重要~~ 未知


#### CQ_getGroupMemberInfoV2
取群成员信息
##### 参数
- AuthCode
- 目标群号低32位
- 目标群号高32位
- 目标账号低32位
- 目标账号高32位
- （Boolean）不使用缓存

##### 返回值
指向群成员信息数据（打包加密）的指针
##### 封装后的子程序
sdk.asm中的`_CQ_getGroupMemberInfo`
该子程序会解密群成员信息数据并解包放入`GROUPMEMBERSTRUCT`结构中


#### CQ_getGroupMemberList
取群成员列表
##### 参数
- AuthCode
- 目标群号低32位
- 目标群号高32位

##### 返回值
指向群成员列表数据（打包加密）的指针
##### 封装后的子程序
sdk.asm中的`_CQ_getGroupMemberList`
该子程序会解密群成员列表数据并解包，然后将每个群成员的数据放入`GROUPMEMBERSTRUCT`结构中按顺序依次调用回调函数


#### CQ_getGroupList
取群列表
#####参数
- AuthCode

##### 返回值
指向群列表数据（打包加密）的指针
##### 封装后的子程序
sdk.asm中的`_CQ_getGroupList`
该子程序会解密群列表数据并解包，然后将每个群的数据放入`GROUPSTRUCT`结构中按顺序依次调用回调函数


#### CQ_getStrangerInfo
取陌生人信息
##### 参数
- AuthCode
- 目标账号低32位
- 目标账号高32位
- （Boolean）不使用缓存

##### 返回值
指向陌生人信息数据（打包加密）的指针
