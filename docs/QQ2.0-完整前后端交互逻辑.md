# QQ2.0 IM 应用 — 完整前后端交互逻辑文档

## 项目概述

一个类 QQ 风格的即时通讯（IM）应用，技术栈为 HarmonyOS ArkTS 前端 + Java Spring Boot 后端 + Netty WebSocket 实时通信。

| 层级 | 技术 | 端口 |
|------|------|------|
| 前端 | HarmonyOS ArkTS (API 21, Stage Model) | - |
| REST API | Spring Boot | 8080 |
| 实时通信 | Netty WebSocket (自研协议) | 9090 |
| 数据库 | MySQL (MyBatis-Plus) | 3306 |
| 缓存 | Redis | 6379 |
| 对象存储 | MinIO | 9000 |
| 消息队列 | RabbitMQ | 5672 |

---

## 一、应用启动与认证流程

### 1.1 启动流程

```
应用启动
  → Index.ets 显示 QQ 品牌闪屏
  → 500ms 后检查 AppStorage 中是否已有 token
    → 有 token → 自动跳转 MainPage
    → 无 token → 跳转 LoginPage
```

[Index.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/Index.ets)

### 1.2 登录流程

```
LoginPage
  → 用户输入账号 + 密码
  → POST /api/auth/login { account, password }
    → AuthController.login()
      → BCrypt 校验密码
      → JwtUtil 生成 token（24小时有效）
      → Redis 缓存 token（用于单设备登录检测）
      → UserMapper 查询用户信息（昵称、头像、QQ号）
    → 返回 { token, userId, qqNumber, nickname, avatar }
  → 前端保存到 AppStorage:
    │ token, userId, userQq, userNickname, userAvatar
  → WsManager.connect() 建立 WebSocket
  → router.replaceUrl('pages/MainPage')
```

[LoginPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/LoginPage.ets) | [AuthController.java](file:///f:/qq2.0/qq-backend/src/main/java/com/qq/controller/AuthController.java)

### 1.3 注册流程

```
RegisterPage
  → 输入手机号 → POST /api/auth/sms/send { phone, type=1 }（60s 倒计时）
  → 输入验证码 + 密码 + 昵称
  → POST /api/auth/register { phone, code, password, nickname }
    → 校验验证码 → BCrypt 加密 → 插入 t_user（默认头像 🐶）
    → 返回 token + 用户信息
  → 同登录流程保存状态
```

[RegisterPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/RegisterPage.ets)

### 1.4 退出登录

```
SettingsPage → 点击"退出当前账号"
  → 断开 WebSocket (WsManager.disconnect)
  → POST /api/auth/logout → 清除 Redis 中的 token
  → 清空 AppStorage 中所有用户状态
  → router.replaceUrl('pages/LoginPage')
```

### 1.5 异地登录检测

```
用户在设备A登录 → Redis 存储 token_A
用户在设备B登录 → Redis 覆盖为 token_B
设备A 下次请求 → AuthInterceptor 检测 token_A ≠ token_B
  → 返回 401 → 前端自动跳转登录页

WebSocket 层面:
  设备B WebSocket 认证 → 同号踢下线
  → 向设备A推送 FORCE_LOGOUT(type=99)
  → 设备A断开连接、清空状态、跳转登录页
```

[WebMvcConfig.java](file:///f:/qq2.0/qq-backend/src/main/java/com/qq/config/WebMvcConfig.java#L63-L88) | [WebSocketHandler.java](file:///f:/qq2.0/qq-backend/src/main/java/com/qq/im/handler/WebSocketHandler.java)

---

## 二、主框架导航

### 2.1 MainPage 结构

```
MainPage
├── Tabs (底部4个Tab)
│   ├── 消息 Tab (📨) → MessagePage
│   ├── 频道 Tab (📺) → ChannelPage
│   ├── 联系人 Tab (👥) → ContactPage
│   └── 动态 Tab (🎯) → DynamicPage
└── 右滑手势 → 打开 SidebarPage 侧边栏覆盖
```

[MainPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/MainPage.ets)

**初始化**：
- `aboutToAppear()` → `loadUserProfile()` 加载个人信息到 AppStorage
- `aboutToAppear()` → `WsManager.connect()` 建立 WebSocket
- `onPageShow()` → 触发 `msgPageRefresh` 和 `contactRefresh` 刷新数据

### 2.2 侧边栏

```
SidebarPage（覆盖式侧边栏，左滑或点击遮罩关闭）
├── 蓝色背景头部
│   ├── 用户头像 (AvatarComponent) → 点击跳转 UserProfileEditPage
│   ├── 用户昵称 + QQ号
│   └── 在线状态图标 → 点击跳转 StatusPage
├── "今天还没打卡哦" 按钮
├── 菜单项: 相册/收藏/文件/钱包/会员中心/个性装扮
├── 底部: 设置/夜间/天气
└── 点击设置 → SettingsPage
```

[SidebarPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/SidebarPage.ets)

### 2.3 状态设置

```
StatusPage → 16种在线状态可选
  选中后 → updateStatusToServer(icon, name)
    → PUT /api/user/status?status=1&statusIcon=🟢
    → 通过 WebSocket 广播 USER_STATUS 给所有在线好友
  → 300ms 后自动返回
```

[StatusPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/StatusPage.ets) | [GlobalState.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/GlobalState.ets#L70-L78)

---

## 三、消息与会话系统

### 3.1 会话列表 (MessagePage)

```
MessagePage.aboutToAppear()
  → GET /api/message/conversation/list
    → MessageServiceImpl.getConversationList()
      → 查询 conversation 表
      → 单聊：关联 Friend 表查询 remark（备注优先于昵称）
      → 群聊：关联 Group 表查询群名称和头像
      → 查询最后一条消息 → 截取摘要
      → 统计未读数
    → 返回 ConversationVO[] { id, targetId, targetType, avatar, name, displayName, lastMsg, unread, isPinned, isMuted }

  → 前端排序：置顶优先 > 时间倒序
  → 自动跳过 targetId <= 0 的无效会话
  → 统计总未读数 → 更新 messageBadge
```

[MessagePage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/MessagePage.ets) | [MessageServiceImpl.java](file:///f:/qq2.0/qq-backend/src/main/java/com/qq/service/impl/MessageServiceImpl.java)

**会话操作**（左滑展示按钮）：

| 操作 | 前端方法 | API |
|------|----------|-----|
| 置顶/取消 | `togglePin()` | `PUT /api/message/conversation/{id}/pin` |
| 标记已读 | `toggleRead()` | `PUT /api/message/conversation/{id}/read` |
| 删除会话 | `deleteMessage()` | `DELETE /api/message/conversation/{id}` |

### 3.2 聊天核心 (ChatPage)

**进入聊天**：

```
MessagePage / ContactPage 点击会话或好友
  → router.pushUrl('pages/ChatPage', { chatName, chatAvatar, isGroup, targetId, conversationId })

ChatPage.aboutToAppear()
  → loadMessages()     → GET /api/message/history?targetId=&targetType=&pageSize=50
  → markAsRead()       → PUT /api/message/read?targetId=&targetType=
  → loadMemberCount()  → 群聊时 GET /api/group/{id}/member
```

[ChatPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/ChatPage.ets)

**支持的 7 种消息类型**：

| 类型 | 气泡表现 | 发送 API |
|------|---------|----------|
| text | 圆角气泡（自己绿色/对方白色） | `POST /api/message/send` 或 `/send/group` |
| voice | 扬声器图标+时长，最长60秒 | 同上 |
| image | 120x120 图片 | 同上 |
| sticker | 64px 大 emoji | 同上 |
| file | 文件卡片（名称+大小+图标） | 同上 |
| link | 链接卡片（标题+URL） | 同上 |
| card | 名片卡片（封面+标题+作者） | 同上 |

**发送消息流程**：

```
用户输入文字 → 点击发送
  → sendMessage(text)
    → POST /api/message/send { targetId, targetType, content, messageType: TEXT }
    │ (群聊: POST /api/message/send/group { groupId, content, messageType })
    → MessageServiceImpl.sendMessage()
      → 存储到 message 表
      → WebSocket 推送给接收方 (C2C_MSG / C2G_MSG)
      → RabbitMQ 异步处理离线消息
    → 返回 MessageVO

  → 前端更新本地消息列表 → 滚动到底部
```

**WebSocket 收消息**：

```
WsManager.handleMessage()
  type=10 (C2C_MSG) / type=20 (C2G_MSG)
    → 解析 messageId, senderId, content, messageType, timestamp
    → AppStorage.setOrCreate('msgPageRefresh', Date.now())
    → MessagePage 监听 msgPageRefresh → 重新加载会话列表
    → 如果当前正在该聊天页 → ChatPage 刷新消息列表
```

**消息上下文菜单**（长按消息 → 6项）：
- 复制 → 剪贴板
- 转发 → `POST /api/message/forward/{id}?targetId=`
- 收藏 → `POST /api/message/favorite/{id}`
- 置顶 → 本地置顶
- 删除 → 本地删除
- 撤回 → `POST /api/message/recall/{id}` → 对方收到 C2C_RECALL 后显示"对方撤回了一条消息"

**功能面板**（底部 + 按钮）：
- 📷 图片面板 → 24张预设图片
- 😊 表情面板 → 最近/全部/表情包/收藏
- 📹 拍照面板 → 模拟取景框
- ➕ 更多功能 → 文件/红包/转账/位置/名片/音乐/投票/接龙/签到
- 🎤 语音输入 → 按住说话/转文字/取消

### 3.3 会话备注同步

**问题**：修改好友备注后，联系人列表已更新，但 MessagePage 会话列表仍显示原昵称。

**解决**：`MessageServiceImpl.getConversationList()` 查询单聊会话时，同时查询 Friend 表：

```java
if (targetType == 1) { // 单聊
    Friend friend = friendMapper.selectOne(
        new LambdaQueryWrapper<Friend>()
            .eq(Friend::getUserId, userId)
            .eq(Friend::getFriendId, targetId)
    );
    if (friend != null && friend.getRemark() != null) {
        displayName = friend.getRemark(); // 备注优先
    }
}
```

[MessageServiceImpl.java](file:///f:/qq2.0/qq-backend/src/main/java/com/qq/service/impl/MessageServiceImpl.java)

---

## 四、联系人/好友系统

### 4.1 联系人页 (ContactPage)

6 个子 Tab：**分组 | 好友 | 群聊 | 频道 | 机器人 | 设备**

[ContactPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/ContactPage.ets)

**好友列表加载**：

```
ContactPage.aboutToAppear()
  → loadFriendGroups()        → GET /api/friend/group/list
  → loadFriendRequests()      → GET /api/friend/requests
  → loadGroupInvites()        → GET /api/group/invite/list

  → 分组Tab: loadFriendsGrouped() → GET /api/friend/list/grouped
  → 好友Tab: loadFriends()        → GET /api/friend/list
  → 群聊Tab: loadGroups()         → GET /api/group/list
```

**好友请求处理**：

```
收到好友请求 → WebSocket FRIEND_REQUEST(type=40)
  → ContactPage.onPageShow()
  → loadFriendRequests()
    → GET /api/friend/requests → 返回 FriendRequest[]
      { id, fromUserId, fromNickname, fromAvatar, status, remark, createTime }

  同意: acceptRequest(id) → PUT /api/friend/request/{id}/accept
    → FriendServiceImpl.acceptRequest()
      → 插入 friend 表（双方）
      → WebSocket 推送 FRIEND_ACCEPT(type=41) 给请求方
      → 请求方收到后 → 500ms 延迟刷新好友列表

  拒绝: refuseRequest(id) → PUT /api/friend/request/{id}/reject
```

[ContactPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/ContactPage.ets) | [FriendController.java](file:///f:/qq2.0/qq-backend/src/main/java/com/qq/controller/FriendController.java)

### 4.2 添加好友 / 加群 (AddPage)

```
AddPage
  → 找人模式：输入QQ号/手机号
    → GET /api/user/search?keyword=xxx
      → 返回 User { id, qqNumber, nickname, avatar, online }
    → 点击"添加好友"
      → POST /api/friend/request { friendId, remark }
      → WebSocket 推送 FRIEND_REQUEST 给对方

  → 找群模式：输入群号
    → GET /api/group/{id}
      → 返回 Group { id, name, avatar, memberCount }
    → 点击"申请加群"
      → POST /api/group/{id}/join
```

[AddPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/AddPage.ets)

### 4.3 好友详情 (ContactDetailPage)

```
从联系人列表点击好友 → router.pushUrl('pages/ContactDetailPage', { friendId })

ContactDetailPage.aboutToAppear()
  → GET /api/friend/{id} → 好友信息 + 关系状态
  → 展示：头像、昵称、备注（可编辑）、在线状态圆点
  → 标签：分组、特别关心、屏蔽此人、隐藏会话
  → 操作：发消息、语音通话
```

[ContactDetailPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/ContactDetailPage.ets)

**好友操作**：

| 操作 | API |
|------|-----|
| 修改备注 | `PUT /api/friend/{id}/remark?remark=` |
| 移动分组 | `PUT /api/friend/{id}/group?groupId=` |
| 屏蔽/取消 | `PUT /api/friend/{id}/block` |
| 特别关心 | `PUT /api/friend/{id}/special` |
| 删除好友 | `DELETE /api/friend/{id}` → 删除双方记录 + 标记消息 |

### 4.4 好友分组管理

```
ContactPage 分组Tab
  → 创建分组: POST /api/friend/group/create?name=
  → 删除分组: DELETE /api/friend/group/{id}
  → 移动好友: 长按好友 → moveFriend()
    → PUT /api/friend/{id}/group?groupId=
    → 重新加载分组数据
```

### 4.5 删除好友的消息处理

```
A 删除 B 为好友
  → DELETE /api/friend/{id}
    → FriendServiceImpl.deleteFriend()
      → 删除双方 friend 记录
      → 标记消息：UPDATE message SET isDeleted=1 WHERE (senderId=A AND receiverId=B) OR (senderId=B AND receiverId=A)
      → WebSocket 推送 FRIEND_DELETE(type=43)

B 删除与 A 的会话
  → DELETE /api/message/conversation/{id}
    → 物理删除 conversation 记录
    → 物理删除相关 message 记录
```

### 4.6 聊天信息页 (ChatInfoPage)

```
从 ChatPage 右上角菜单进入 → router.pushUrl('pages/ChatInfoPage', { ... })

ChatInfoPage →
  ├── 单聊模式
  │   ├── 好友资料：头像、昵称、QQ号、性别、所在地、学校
  │   ├── 备注名编辑 → PUT /api/friend/{id}/remark
  │   ├── 查找聊天记录 → router.pushUrl('pages/SearchPage', { targetId, targetName })
  │   ├── 置顶聊天 → PUT /api/message/conversation/{id}/pin
  │   ├── 消息免打扰 → PUT /api/message/conversation/{id}/mute
  │   ├── 屏蔽此人 → PUT /api/friend/{id}/block
  │   ├── 举报 → POST /api/friend/report
  │   └── 删除好友（确认弹窗）
  │
  └── 群聊模式
      ├── 群成员网格 → 点击跳转好友详情
      ├── 邀请好友 → InviteFriendsPage → POST /api/group/{id}/invite
      ├── 群公告（可折叠/展开）
      ├── 群文件（图标、名称、大小、上传者、时间）
      ├── 群投票（问题、选项、票数、进度条）
      ├── 群管理：全员禁言、临时会话、成员管理（设/取消管理员）
      └── 退出/解散群聊
```

[ChatInfoPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/ChatInfoPage.ets)

**群聊四大数据加载**：

| 数据 | API | 展现 |
|------|-----|------|
| 群详情 | `GET /api/group/{id}` | 群名称、群号、描述、全员禁言状态 |
| 群成员 | `GET /api/group/{id}/member` | 成员头像网格 + 身份标签（群主/管理员） |
| 群公告 | `GET /api/group/{id}/announcement` | 标题+内容+发布者+时间，置顶优先 |
| 群文件 | `GET /api/group/{id}/file` | 文件图标+名称+大小+上传者+时间 |
| 群投票 | `GET /api/group/{id}/poll` | 问题+选项+票数进度条+截止时间 |

---

## 五、群聊系统

### 5.1 创建群聊

```
CreateGroupPage
  → 输入群名称（必填）+ 群描述（可选）
  → loadFriends() → GET /api/friend/list → 选择初始成员
  → 点击"创建"
    → POST /api/group/create { name, description, memberIds[] }
      → GroupServiceImpl.createGroup()
        → 插入 group 表
        → 创建者作为群主插入 group_member
        → 邀请成员插入 group_member
        → WebSocket 推送 GROUP_JOIN 给被邀请成员
    → 自动跳转到新群聊 ChatPage
```

[CreateGroupPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/CreateGroupPage.ets) | [GroupController.java](file:///f:/qq2.0/qq-backend/src/main/java/com/qq/controller/GroupController.java)

### 5.2 邀请好友入群

```
InviteFriendsPage
  → GET /api/friend/list → 加载好友列表
  → 已入群成员标注"已加入"，不可选中
  → 多选好友 → 点击"邀请"
    → POST /api/group/{id}/invite { memberIds[] }
      → 添加 group_member
      → WebSocket 推送 GROUP_JOIN 给新成员
```

[InviteFriendsPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/InviteFriendsPage.ets)

### 5.3 群聊 WebSocket 事件

| type | 事件 | 前端处理 |
|------|------|---------|
| 50 GROUP_JOIN | 有人加入群 | 刷新消息列表 |
| 51 GROUP_EXIT | 有人退出群 | 刷新消息列表 |
| 52 GROUP_KICK | 被踢出群 | 刷新 + Toast 提示 |
| 53 GROUP_MUTE | 禁言变更 | 刷新 + Toast（区分被禁/解禁） |
| 54 GROUP_ANNOUNCE | 新群公告 | 刷新 + Toast 提示公告内容 |

### 5.4 群成员管理（群主/管理员）

| 操作 | API | 说明 |
|------|-----|------|
| 设管理员 | `PUT /api/group/{id}/member/{memberId}/role?role=1` | 群主专有权限 |
| 取消管理员 | `PUT /api/group/{id}/member/{memberId}/role?role=0` | |
| 踢出成员 | `DELETE /api/group/{id}/member/{memberId}` | WebSocket 推送 GROUP_KICK |
| 禁言成员 | `PUT /api/group/{id}/member/{memberId}/mute` | |
| 全员禁言 | `PUT /api/group/{id}/mute-all` | |

---

## 六、空间/动态系统

### 6.1 动态入口

```
DynamicPage → 6个入口卡片
  ├── 空间动态 → DynamicSubPage
  ├── 脑洞秀
  ├── 游戏中心(热)
  ├── 小游戏(热)
  ├── QQ经典农场
  └── 小说与动漫(红点)
```

[DynamicPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/DynamicPage.ets)

### 6.2 动态详情页

```
DynamicSubPage.aboutToAppear()
  → loadPosts()       → GET /api/space/feed?pageSize=20
  → loadVisitors()    → GET /api/space/visitor
  → loadMemories()    → GET /api/space/memory

页面结构：
├── 最近访客（可展开列表）
├── 那年今日（1/2/3年前的今天）
└── 动态列表（上下滑加载更多）
    ├── 发帖人头像+昵称+时间
    ├── 内容文字
    ├── 操作栏：❤️ 点赞 | 💬 评论 | 📤 转发
    │   ├── 点赞: POST /api/space/post/{id}/like → 切换
    │   └── 评论: POST /api/space/post/{id}/comment?content=
    └── 评论区（可展开/收起）
```

[DynamicSubPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/DynamicSubPage.ets) | [SpaceController.java](file:///f:/qq2.0/qq-backend/src/main/java/com/qq/controller/SpaceController.java)

### 6.3 发布动态

```
底部输入框 → 输入内容
  → POST /api/space/post { content, images, location }
    → SpaceServiceImpl.createPost() → 插入 space_post 表
  → 刷新动态列表
```

---

## 七、搜索系统

```
SearchPage
  → 默认展示：群聊/聊天记录/文件 入口 + 热搜榜 6 条
  → 输入关键词 → 双通道搜索
    │
    ├── 本地消息搜索（硬编码数据模糊匹配）
    │
    └── 在线用户搜索 → GET /api/user/search?keyword=xxx
        → UserServiceImpl.searchUser()
          → 按 QQ 号或手机号匹配
          → 去重（与已显示结果不重复）
  → 搜索结果：
      ├── 头像 + 名称（群聊有标记）
      ├── 匹配文本高亮
      └── 点击 → 跳转 ChatPage
```

[SearchPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/SearchPage.ets)

---

## 八、文件系统（头像上传）

### 8.1 MinIO 存储架构

```
MinIO (localhost:9000)
  └── bucket: qq-files
      └── images/{userId}/{yyyy}/{MM}/{dd}/{uuid}.{ext}
      示例: images/123/2026/05/22/a1b2c3d4e5f6.png
```

### 8.2 头像上传完整流程

```
UserProfileEditPage → 点击头像
  ↓ 步骤1: 权限检查
  │   abilityAccessCtrl.requestPermissionsFromUser('ohos.permission.READ_IMAGEVIDEO')
  │   需要在 module.json5 中声明（user_grant 权限需要 reason + usedScene）
  │
  ↓ 步骤2: 相册选择
  │   picker.PhotoViewPicker.select({ MIMEType: IMAGE_TYPE, maxSelectNumber: 1 })
  │   → 返回 file://media/Photo/2/IMG_xxx.jpg（系统媒体 URI）
  │   ⚠️ fileIo.openSync() 不支持此 URI
  │
  ↓ 步骤3: HTTP multipart 上传
  │   http.MultiFormData { name:'file', filePath: fileUri }
  │   Content-Type: multipart/form-data
  │   token 通过 URL 参数 _auth 传递（避免 header 干扰 Content-Type）
  │   POST /api/file/upload/avatar?_auth=Bearer+xxx
  │
  │   ⚠️ HarmonyOS http 模块不自动生成 boundary
  │
  ↓ 步骤4: 后端 MultipartBoundaryFilter
  │   读取请求体第一行 → 提取 "--BoundaryValue" → boundary
  │   构造 HttpServletRequestWrapper
  │   getContentType() → "multipart/form-data; boundary=BoundaryValue"
  │   getInputStream() → ByteArrayInputStream(fullBody)
  │
  ↓ 步骤5: Spring MultipartResolver 正常解析
  │
  ↓ 步骤6: FileController.uploadAvatar()
  │   ├── fileService.uploadImage(userId, file)
  │   │   → MinIO: putObject("images/{userId}/2026/05/22/{uuid}.png")
  │   │   → 返回 { objectName, url(7天预签名), fileName, fileSize, contentType }
  │   │
  │   └── userService.updateProfile(userId, dto)
  │       → UPDATE t_user SET avatar='images/123/2026/05/22/xxx.png'
  │
  ↓ 步骤7: 前端处理
      this.avatar = uploadData.objectName
      AppStorage.setOrCreate('userAvatar', objectName)
      → SidebarPage 即时更新头像显示
```

[UserProfileEditPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/UserProfileEditPage.ets) | [HttpRequest.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/HttpRequest.ets#L144-L195) | [MultipartBoundaryFilter.java](file:///f:/qq2.0/qq-backend/src/main/java/com/qq/config/MultipartBoundaryFilter.java) | [FileController.java](file:///f:/qq2.0/qq-backend/src/main/java/com/qq/controller/FileController.java)

### 8.3 头像显示

```
AvatarComponent → 显示头像
  ├── src 以 'http' 开头 → Image(src) 直接加载
  └── src 是 objectName → 显示文字占位符
      后续可通过 GET /api/file/download?objectName=xxx
        → 获取 7 天有效的 presigned URL → Image(url)
```

[AvatarComponent.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/AvatarComponent.ets)

### 8.4 编辑个人资料

```
UserProfileEditPage
  → 头像上传（如上）
  → 编辑：昵称、性别（男/女/保密）、生日(YYYY-MM-DD)、所在地、学校、个性签名
  → 点击"保存"
    → PUT /api/user/profile { nickname, avatar, gender, birthday, location, school, signature }
    → AppStorage.setOrCreate: userNickname, userAvatar
    → router.back()
```

[UserProfileEditPage.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/UserProfileEditPage.ets#L114-L140)

---

## 九、WebSocket 实时通信协议

### 9.1 消息格式

```json
{
  "type": 10,              // 消息类型码
  "senderId": 123,         // 发送者ID
  "receiverId": 456,       // 接收者ID
  "content": "Hello",      // 消息内容
  "timestamp": 1700000000, // 时间戳
  "messageId": 789         // 消息ID
}
```

### 9.2 完整消息类型

| Code | 枚举 | 描述 | 触发方 |
|------|------|------|--------|
| 1 | AUTH | WebSocket 认证请求 | 客户端→服务端 |
| 2 | AUTH_ACK | 认证成功响应 | 服务端→客户端 |
| 3 | HEARTBEAT | 心跳（30秒间隔） | 双向 |
| 10 | C2C_MSG | 单聊消息推送 | 服务端 push |
| 11 | C2C_ACK | 消息确认 | 服务端→发送者 |
| 12 | C2C_READ | 已读回执 | 服务端 push |
| 13 | C2C_RECALL | 撤回通知 | 服务端 push |
| 20 | C2G_MSG | 群聊消息推送 | 服务端 push |
| 21 | C2G_ACK | 群消息确认 | 服务端→发送者 |
| 30 | USER_STATUS | 用户状态变更 | 服务端广播 |
| 31 | TYPING | 对方正在输入 | 服务端转发 |
| 40 | FRIEND_REQUEST | 收到好友请求 | 服务端 push |
| 41 | FRIEND_ACCEPT | 好友请求通过 | 服务端 push |
| 42 | FRIEND_REJECT | 好友请求拒绝 | 服务端 push |
| 43 | FRIEND_DELETE | 好友被删除 | 服务端 push |
| 50 | GROUP_JOIN | 有人加入群 | 服务端 push |
| 51 | GROUP_EXIT | 有人退出群 | 服务端 push |
| 52 | GROUP_KICK | 被踢出群 | 服务端 push |
| 53 | GROUP_MUTE | 禁言变更 | 服务端 push |
| 54 | GROUP_ANNOUNCE | 新群公告 | 服务端 push |
| 90 | SYSTEM_NOTIFY | 系统通知 | 服务端 push |
| 91 | OFFLINE_MSG | 离线消息推送 | 服务端 push |
| 99 | FORCE_LOGOUT | 异地登录强制下线 | 服务端 push |

[MessageType.java](file:///f:/qq2.0/qq-backend/src/main/java/com/qq/im/protocol/MessageType.java)

### 9.3 前端 WebSocket 生命周期

```
WsManager.connect()
  ↓ new WebSocket(WS_URL)
  ↓ onopen → 发送 AUTH { type:1, userId }
  ↓ onmessage → handleMessage() 按 type 分发处理
  ↓ 启动心跳定时器（30秒间隔 → HEARTBEAT）
  ↓ 断线自动重连（指数退避: 1s → 2s → 4s → 8s → 16s → 30s 封顶）
  ↓ 重连成功 → 重新发送 AUTH → 恢复心跳
  ↓ onclose → 根据 isManualClose 决定是否重连
  ↓ disconnect() → isManualClose = true → 清除定时器 → 关闭连接
```

[WsManager.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/WsManager.ets)

### 9.4 后端连接管理

```
WebSocketHandler
  ├── ONLINE_CHANNELS: ConcurrentHashMap<Long, Channel>
  │   userId → WebSocket 连接，用于 1v1 推送
  │
  ├── CHANNEL_TO_USER: ConcurrentHashMap<String, Long>
  │   连接ID → userId，用于反向查找
  │
  ├── 认证流程: handleAuth()
  │   ├── 解析 AUTH 消息 → 验证 token → 获取 userId
  │   ├── 存入 ONLINE_CHANNELS
  │   ├── 同号踢下线: 查找旧连接 → 推送 FORCE_LOGOUT → 关闭旧连接
  │   └── 发送 AUTH_ACK
  │
  ├── 消息路由: handleMessage()
  │   ├── C2C_MSG → handlePrivateMessage()
  │   │   ├── 存储消息到 message 表
  │   │   ├── 如果接收者在线 → pushToUser(receiverId, C2C_MSG)
  │   │   └── 如果接收者离线 → RabbitMQ 离线消息队列
  │   ├── C2G_MSG → handleGroupMessage()
  │   │   └── 群消息由 GroupServiceImpl 广播给所有群成员
  │   └── ...
  │
  └── 断线: channelInactive()
      └── 从 ONLINE_CHANNELS 移除 → 通知好友状态变更
```

[WebSocketHandler.java](file:///f:/qq2.0/qq-backend/src/main/java/com/qq/im/handler/WebSocketHandler.java)

---

## 十、全局状态同步 (AppStorage)

| Key | 类型 | 写入时机 | 消费者 |
|-----|------|----------|--------|
| `token` | string | 登录/注册成功 | HttpRequest（认证头） |
| `userId` | string | 登录/注册成功 | WsManager（WebSocket认证） |
| `userNickname` | string | 登录/加载个人信息/编辑资料 | SidebarPage, MessagePage |
| `userAvatar` | string | 登录/加载个人信息/上传头像 | SidebarPage, AvatarComponent |
| `userQq` | string | 登录/加载个人信息 | 多处显示 |
| `userStatusIcon` | string | 加载个人信息/设置状态 | SidebarPage |
| `messageBadge` | string | 会话列表统计未读数 | MainPage Tab 角标 |
| `msgPageRefresh` | number | WebSocket 收到新消息/会话变更 | MessagePage 重新加载 |
| `contactRefresh` | number | WebSocket 收到好友事件 | ContactPage 重新加载 |
| `chatReadConvId` | number | 进入聊天页标记已读 | MessagePage 清零未读数 |

[GlobalState.ets](file:///f:/qq2.0/qq2.0/entry/src/main/ets/pages/GlobalState.ets)

---

## 十一、完整 API 端点汇总

### 认证

```
POST /api/auth/sms/send      发送短信验证码
POST /api/auth/register      手机号注册
POST /api/auth/login         账号密码登录
POST /api/auth/logout        退出登录
POST /api/auth/refresh       刷新 token
```

### 用户

```
GET  /api/user/profile       获取当前用户信息
GET  /api/user/{id}          按 ID 查询用户
PUT  /api/user/profile       更新个人资料
PUT  /api/user/status        更新在线状态
GET  /api/user/search        按QQ号搜索用户
```

### 好友

```
GET    /api/friend/list              好友列表
GET    /api/friend/list/grouped      分组好友列表
POST   /api/friend/request           发送好友请求
GET    /api/friend/requests          好友请求列表
PUT    /api/friend/request/{id}/accept  同意
PUT    /api/friend/request/{id}/reject  拒绝
DELETE /api/friend/{id}              删除好友
PUT    /api/friend/{id}/remark       更新备注
PUT    /api/friend/{id}/block        切换屏蔽
PUT    /api/friend/{id}/special      特别关心
PUT    /api/friend/{id}/group        移动分组
GET    /api/friend/group/list        分组列表
POST   /api/friend/group             创建分组
PUT    /api/friend/group/{id}        更新分组
DELETE /api/friend/group/{id}        删除分组
POST   /api/friend/report            举报好友
```

### 消息

```
GET    /api/message/conversation/list      会话列表
PUT    /api/message/conversation/{id}/pin   置顶切换
PUT    /api/message/conversation/{id}/mute  免打扰切换
PUT    /api/message/conversation/{id}/read  已读切换
PUT    /api/message/read                    批量已读
DELETE /api/message/conversation/{id}       删除会话
GET    /api/message/history                 聊天历史
POST   /api/message/send                    发送单聊
POST   /api/message/send/group              发送群聊
POST   /api/message/recall/{id}             撤回消息
POST   /api/message/forward/{id}            转发消息
POST   /api/message/favorite/{id}           收藏消息
```

### 群聊

```
POST   /api/group/create                       创建群聊
GET    /api/group/list                         我的群列表
GET    /api/group/{id}                         群详情
PUT    /api/group/{id}                         更新群信息
DELETE /api/group/{id}                         解散群
POST   /api/group/{id}/join                    加入群
POST   /api/group/{id}/exit                    退出群
POST   /api/group/{id}/invite                  邀请成员
GET    /api/group/invite/list                  邀请列表
POST   /api/group/invite/{id}/accept           同意邀请
POST   /api/group/invite/{id}/reject           拒绝邀请
DELETE /api/group/{id}/member/{memberId}        踢出成员
PUT    /api/group/{id}/member/{memberId}/role   设置角色
PUT    /api/group/{id}/member/{memberId}/mute   禁言成员
PUT    /api/group/{id}/mute-all                 全员禁言
GET    /api/group/{id}/member                  成员列表
GET/POST/DELETE /api/group/{id}/announcement   群公告
GET/POST /api/group/{id}/file                  群文件
GET/POST /api/group/{id}/poll                  群投票
POST   /api/group/{id}/poll/{pid}/vote         投票
```

### 空间

```
GET    /api/space/feed             动态流
POST   /api/space/post             发布动态
DELETE /api/space/post/{id}        删除动态
POST   /api/space/post/{id}/like   点赞/取消
POST   /api/space/post/{id}/comment  评论
DELETE /api/space/comment/{id}     删除评论
GET    /api/space/visitor          访客列表
POST   /api/space/visitor/{id}     添加访客
GET    /api/space/memory           那年今日
```

### 文件

```
POST /api/file/upload              通用上传
POST /api/file/upload/image        上传图片
POST /api/file/upload/voice        上传语音
POST /api/file/upload/avatar       上传头像（自动更新资料）
GET  /api/file/download            获取下载链接（presigned URL）
```

---

## 十二、前端页面导航图

```
Index (闪屏)
  └→ LoginPage
      ├→ RegisterPage
      └→ MainPage (4 Tab 底部导航)
          ├── 消息 Tab → MessagePage（会话列表）
          │   ├→ ChatPage（聊天）
          │   │   ├→ ChatInfoPage（聊天设置）
          │   │   └→ SearchPage（搜索）
          │   └→ CreateGroupPage（创建群聊）
          │       └→ InviteFriendsPage（邀请好友）
          │
          ├── 频道 Tab → ChannelPage
          │
          ├── 联系人 Tab → ContactPage（分组/好友/群聊/频道/机器人/设备）
          │   ├→ ChatPage（发消息）
          │   ├→ ContactDetailPage（好友详情）
          │   └→ AddPage（添加好友/加群）
          │
          └── 动态 Tab → DynamicPage
              └→ DynamicSubPage（空间动态）
```

### 侧边栏导航

```
SidebarPage（右滑覆盖）
  ├→ UserProfileEditPage（编辑资料 + 头像上传）
  ├→ StatusPage（在线状态设置）
  └→ SettingsPage（设置 → 退出登录）
```

---

## 十三、项目文件索引

### 前端核心文件

| 文件 | 路径 | 用途 |
|------|------|------|
| Index | `entry/.../Index.ets` | 启动闪屏 |
| LoginPage | `entry/.../LoginPage.ets` | 登录页 |
| RegisterPage | `entry/.../RegisterPage.ets` | 注册页 |
| MainPage | `entry/.../MainPage.ets` | 主框架 4Tab |
| MessagePage | `entry/.../MessagePage.ets` | 会话列表 |
| ChatPage | `entry/.../ChatPage.ets` | 聊天核心（1900+行） |
| ChatInfoPage | `entry/.../ChatInfoPage.ets` | 聊天信息/设置 |
| ContactPage | `entry/.../ContactPage.ets` | 联系人/好友/群聊 |
| ContactDetailPage | `entry/.../ContactDetailPage.ets` | 好友详情 |
| AddPage | `entry/.../AddPage.ets` | 添加好友/加群 |
| DynamicPage | `entry/.../DynamicPage.ets` | 动态入口 |
| DynamicSubPage | `entry/.../DynamicSubPage.ets` | 空间动态详情 |
| SearchPage | `entry/.../SearchPage.ets` | 全局搜索 |
| SidebarPage | `entry/.../SidebarPage.ets` | 侧边栏 |
| SettingsPage | `entry/.../SettingsPage.ets` | 设置 |
| StatusPage | `entry/.../StatusPage.ets` | 在线状态 |
| CreateGroupPage | `entry/.../CreateGroupPage.ets` | 创建群聊 |
| InviteFriendsPage | `entry/.../InviteFriendsPage.ets` | 邀请好友入群 |
| UserProfileEditPage | `entry/.../UserProfileEditPage.ets` | 编辑资料+头像上传 |
| AvatarComponent | `entry/.../AvatarComponent.ets` | 头像显示组件 |
| GlobalState | `entry/.../GlobalState.ets` | 全局状态管理 |
| WsManager | `entry/.../WsManager.ets` | WebSocket 客户端 |
| HttpRequest | `entry/.../HttpRequest.ets` | HTTP 客户端封装 |
| ApiConfig | `entry/.../http/ApiConfig.ets` | API 端点配置 |

### 后端核心文件

| 文件 | 路径 | 用途 |
|------|------|------|
| QqApplication | `.../QqApplication.java` | Spring Boot 入口 |
| SecurityConfig | `.../config/SecurityConfig.java` | BCrypt 配置 |
| WebMvcConfig | `.../config/WebMvcConfig.java` | CORS + JWT 拦截器 |
| MultipartBoundaryFilter | `.../config/MultipartBoundaryFilter.java` | multipart boundary 修复 |
| AuthController | `.../controller/AuthController.java` | 认证接口 |
| UserController | `.../controller/UserController.java` | 用户接口 |
| FriendController | `.../controller/FriendController.java` | 好友接口 |
| MessageController | `.../controller/MessageController.java` | 消息接口 |
| GroupController | `.../controller/GroupController.java` | 群聊接口 |
| SpaceController | `.../controller/SpaceController.java` | 空间接口 |
| FileController | `.../controller/FileController.java` | 文件接口 |
| WebSocketHandler | `.../im/handler/WebSocketHandler.java` | WebSocket 服务端 |
| MessageType | `.../im/protocol/MessageType.java` | 协议类型枚举 |
| ImMessage | `.../im/protocol/ImMessage.java` | 协议消息体 |
| NettyServer | `.../im/NettyServer.java` | Netty 启动器 |
| MinioUtil | `.../common/utils/MinioUtil.java` | MinIO 工具 |
| JwtUtil | `.../common/utils/JwtUtil.java` | JWT 工具 |
| RedisUtil | `.../common/utils/RedisUtil.java` | Redis 工具 |
| UserContext | `.../common/utils/UserContext.java` | ThreadLocal 用户上下文 |

---

## 十四、排错指南

| 现象 | 可能原因 | 检查方法 |
|------|----------|----------|
| 登录失败 401 | 账号密码错误 | 检查数据库 t_user 表 |
| 登录成功但自动退出 | Redis 未启动或连接失败 | `redis-cli ping` |
| 消息发不出去 | WebSocket 未连接 | 检查 WsManager 日志 |
| 好友列表为空 | 未添加好友 | 先去 AddPage 搜索并添加 |
| 会话列表不更新备注 | MessageServiceImpl 未查 Friend 表 | 确认 FriendMapper 已注入 |
| 头像上传 400 | multipart boundary 缺失 | 确认 MultipartBoundaryFilter 生效 |
| 头像上传 500 | MinIO 未启动 | `curl http://localhost:9000` |
| 头像上传无权限 | READ_IMAGEVIDEO 未声明 | 卸载重装应用 |
| 图片无法显示 | objectName 需转换为 URL | 调用 GET /api/file/download |

---

## 十五、启动检查清单

```
□ MySQL    (localhost:3306) — 数据库 qq_backend 已创建
□ Redis    (localhost:6379) — redis-cli ping → PONG
□ MinIO    (localhost:9000) — 可登录控制台 + bucket qq-files 已创建
□ RabbitMQ (localhost:5672) — 管理界面可访问
□ Spring Boot (localhost:8080) — mvn spring-boot:run 无报错
□ Netty WS   (localhost:9090) — 随 Spring Boot 启动
```
