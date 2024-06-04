## 功能介绍

UIKit 内部 state 据全部存储在 rootStore，rootStore 数据更新会驱动各个组件更新 UI。你可以使用 rootStore 上的数据，也可以调用 UIKit 提供的方法来更新数据。

rootStore 包含以下数据模块:

- initConfig：UIKit 初始化数据。
- client：即时通讯 IM SDK 实例。
- conversationStore: 会话列表相关数据。
- messageStore： 消息相关数据。
- addressStore：通讯录相关数据。

<table>
    <tr>
        <td>store</td>
        <td>属性</td>
        <td>描述</td>
    </tr> 
    <tr>
      <td rowspan="4" >conversationStore</td>
    </tr>
    <tr>
        <td>currentCvs</td>
        <td style=font-size:10px>当前的会话。</td>
    </tr> 
    <tr>
        <td>conversationList</td>
        <td style=font-size:10px>全部会话。</td>
    </tr> 
    <tr>
        <td>searchList</td>
        <td style=font-size:10px>搜索到的会话。</td>
    </tr> 
     <tr>
      <td rowspan="6" >messageStore</td>
    </tr>
   <tr>
        <td>message</td>
        <td style=font-size:10px>整个 app 的消息，里面包含单聊（`singleChat`）和群聊（`groupChat`）的消息以及根据消息 ID 存储的消息（`byId`）。</td style=font-size:10px>
    </tr> 
   <tr>
        <td>selectedMessage</td>
        <td style=font-size:10px>多选选中的消息</td>
    </tr>
    <tr>
        <td>repliedMessage</td>
        <td style=font-size:10px>被引用的消息</td>
    </tr>
    <tr>
        <td>typing</td>
        <td style=font-size:10px>是否正在输入</td>
    </tr>
    <tr>
        <td>unreadMessageCount</td>
        <td style=font-size:10px>当前会话中未读的消息数</td>
    </tr>
    <tr>
      <td rowspan="6" >addressStore</td>
    </tr>
    <tr>
        <td>appUsersInfo</td>
        <td style=font-size:10px>所有用户的用户属性，展示头像昵称时用到</td>
    </tr>
    <tr>
        <td>contacts</td>
        <td style=font-size:10px>所有的联系人</td>
    </tr>
    <tr>
        <td>groups</td>
        <td style=font-size:10px>所有加入的群组</td>
    </tr>
    <tr>
        <td>searchList</td>
        <td style=font-size:10px>搜索到的联系人或群组</td>
    </tr>
    <tr>
        <td>requests</td>
        <td style=font-size:10px>好友请求</td>
    </tr>
</table>

## 使用示例

```javascript
import { rootStore } from "easemob-chat-uikit";
```

## 调用 API 更改 state

聊天 UIKit 提供了 `useChatContext`、`useConversationContext`、`useAddressContext` 三个自定义 hooks 来获取改变 state 的 api。

### useConversationContext

这个自定义 hook 可以返回会话相关的 state 和管理 state 的方法。

#### 使用示例

```javascript
import React from "react";
import { useConversationContext } from "easemob-chat-uikit";

const ChatAPP = () => {
  const { conversationList, setCurrentConversation } = useConversationContext();
  const setCurrentCvs = () => {
    setCurrentConversation({
      chatType: "singleChat",
      conversationId: "userId",
    });
  };
  return (
    <div>
      <button onClick={setCurrentCvs}>setCurrentConversation</button>
    </div>
  );
};
```

#### useConversationContext 属性和方法概览

<table>
    <tr>
        <td>Attribute/Method</td>
        <td>Type</td>
        <td>Description</td>
    </tr> 
    <tr>
        <td>currentConversation</td>
        <td style=font-size:10px>CurrentConversation</td>
        <td style=font-size:10px>Current Conversation.</td>
    </tr> 
    <tr>
        <td>conversationList</td>
        <td style=font-size:10px>Conversation[]</td>
        <td style=font-size:10px>Collection of all conversations.</td>
    </tr> 
    <tr>
        <td style=color:blue>setCurrentConversation</td>
        <td style=font-size:10px>(currentCvs: CurrentConversation) => void</td>
        <td style=font-size:10px>Method of setting the current conversation.</td>
    </tr>
    <tr>
        <td style=color:blue>deleteConversation</td>
        <td style=font-size:10px>(conversation: CurrentConversation) => void</td>
        <td style=font-size:10px>Method of removing a conversation from the conversation list.</td>
    </tr>
    <tr>
        <td style=color:blue>topConversation</td>
        <td style=font-size:10px> (conversation: Conversation) => void</td>
        <td style=font-size:10px>Method of move a conversation to the top of the conversation list.</td>
    </tr>
    <tr>
        <td style=color:blue>addConversation</td>
        <td style=font-size:10px> (conversation: Conversation) => void</td>
        <td style=font-size:10px>Method of adding a conversation to the conversation list.</td>
    </tr>
    <tr>
        <td style=color:blue>modifyConversation</td>
        <td style=font-size:10px> (conversation: Conversation) => void</td>
        <td style=font-size:10px>Method of modifying a conversation.</td>
    </tr>
</table>

### useChatContext

这个自定义 hook 可以返回消息相关的 state 和管理 state 的方法。

#### 使用示例

```javascript
import React from "react";
import { useChatContext, useSDK } from "easemob-chat-uikit";

const ChatAPP = () => {
  const { easemobChat } = useSDK(); // get Chat SDK
  const { messages, sendMessage } = useChatContext();
  const sendCustomMessage = () => {
    const customMsg = easemobChat.message.create({
      type: "custom",
      to: "targetId", // The user ID of the peer user for one-to-one chat or the current group ID for group chat.
      chatType: "singleChat",
      customEvent: "CARD",
      customExts: {
        id: "userId",
      },
    });
    sendMessage(customMsg);
  };

  return (
    <div>
      <button onClick={sendCustomMessage}>sendMessage</button>
    </div>
  );
};
```

#### useChatContext 属性和方法概览

<table>
    <tr>
        <td>Attribute/Method</td>
        <td>Type</td>
        <td>Description</td>
    </tr> 
    <tr>
        <td>messages</td>
        <td style=font-size:10px>Message</td>
        <td style=font-size:10px>All message data in UIKit.</td>
    </tr> 
    <tr>
        <td>repliedMessage</td>
        <td style=font-size:10px>easemobChat.MessagesType</td>
        <td style=font-size:10px>Message being replied to.</td>
    </tr> 
    <tr>
        <td>typing</td>
        <td style=font-size:10px>Typing</td>
        <td style=font-size:10px>A object of users in the typing state.</td>
    </tr> 
    <tr>
        <td style=color:blue>sendMessage</td>
        <td style=font-size:10px>(message: easemobChat.MessageBody) => Promise&lt;void&gt;</td>
        <td style=font-size:10px>Method of sending messages.</td>
    </tr>
    <tr>
        <td style=color:blue>deleteMessage</td>
        <td style=font-size:10px>deleteMessage: (cvs: CurrentConversation, messageId: string | string[]) => void | Promise&lt;void&gt;</td>
        <td style=font-size:10px>Method of deleting messages.</td>
    </tr>
    <tr>
        <td style=color:blue>recallMessage</td>
        <td style=font-size:10px>(cvs: CurrentConversation, messageId: string, isChatThread?: boolean) => Promise&lt;void&gt;</td>
        <td style=font-size:10px>Method of recalling a message.</td>
    </tr>
    <tr>
        <td style=color:blue>translateMessage</td>
        <td style=font-size:10px>(cvs: CurrentConversation, messageId: string, language: string) => Promise&lt;boolean&gt;</td>
        <td style=font-size:10px>Method of translating a text message.</td>
    </tr>
    <tr>
        <td style=color:blue>modifyMessage</td>
        <td style=font-size:10px>(messageId: string, msg: easemobChat.TextMsgBody) => Promise&lt;void&gt;</td>
        <td style=font-size:10px>Method of Modifying a message on the server, and the other party will display the modified message, which is only valid for text messages.</td>
    </tr>
    <tr>
        <td style=color:blue>modifyLocalMessage</td>
        <td style=font-size:10px>(id: string, message: easemobChat.MessageBody | RecallMessage) => void</td>
        <td style=font-size:10px>Method of modifying messages locally is valid for any type of message.</td>
    </tr>
    <tr>
        <td style=color:blue>updateMessageStatus</td>
        <td style=font-size:10px>(msgId: string, status: 'received' | 'read' | 'unread' | 'sent' | 'failed' | 'sending' | 'default') => void</td>
        <td style=font-size:10px>Method of updating message status.</td>
    </tr>
    <tr>
        <td style=color:blue>sendTypingCommand</td>
        <td style=font-size:10px> (cvs: CurrentConversation) => void</td>
        <td style=font-size:10px>Method of sending the command being typing.</td>
    </tr>
    <tr>
        <td style=color:blue>setRepliedMessage</td>
        <td style=font-size:10px>(message: easemobChat.MessageBody | null) => void</td>
        <td style=font-size:10px>Method of setting replied message.</td>
    </tr>
    <tr>
        <td style=color:blue>clearMessages</td>
        <td style=font-size:10px>(cvs: CurrentConversation) => void</td>
        <td style=font-size:10px>Method of clearing conversation local messages.</td>
    </tr>
</table>

### useAddressContext

这个自定义 hook 返回联系人群组相关的 state 和管理 state 的方法。

#### 使用示例

```javascript
import React from "react";
import { useAddressContext } from "easemob-chat-uikit";

const ChatAPP = () => {
  const { appUsersInfo } = useAddressContext();
  console.log(appUsersInfo);
  return <div>ChatAPP</div>;
};
```

#### useAddressContext 属性和方法概览

<table>
    <tr>
        <td>Attribute/Method</td>
        <td>Type</td>
        <td>Description</td>
    </tr> 
    <tr>
        <td>appUsersInfo</td>
        <td style=font-size:10px>Record&lt;string, AppUserInfo&gt;</td>
        <td style=font-size:10px>Information for all users.</td>
    </tr> 
    <tr>
        <td>groups</td>
        <td style=font-size:10px>GroupItem[]</td>
        <td style=font-size:10px>All groups.</td>
    </tr> 
    <tr>
        <td style=color:blue>setAppUserInfo</td>
        <td style=font-size:10px>(appUsersInfo: Record&lt;string, AppUserInfo&gt;) => void</td>
        <td style=font-size:10px>Method of setting user information.</td>
    </tr>
    <tr>
        <td style=color:blue>setGroups</td>
        <td style=font-size:10px> (groups: GroupItem[]) => void</td>
        <td style=font-size:10px>Method of setting group data.</td>
    </tr>
    <tr>
        <td style=color:blue>setGroupMemberAttributes</td>
        <td style=font-size:10px>(groupId: string, userId: string, attributes: easemobChat.MemberAttributes) => void</td>
        <td style=font-size:10px>Method of setting group member attributes.</td>
    </tr>
</table>



