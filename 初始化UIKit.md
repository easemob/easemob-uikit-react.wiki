## UIKitProvider 组件说明

`easemob-chat-uikit` 提供 `UIKitProvider` 组件来管理数据。 `UIKitProvider` 不渲染任何 UI, 只用来为其他组件提供全局的 context，它自动监听 SDK 事件, 在组件树中向下传递数据来驱动组件更新，在 `UIKitProvider` 中支持配置：1.SDK 和 UIKit 初始化配置；2.国际化文案；3.自定义表情回复的表情；4.需要展示和隐藏的features; 5.主题相关配置。

**UIKit 中其他组件必须用 `UIKitProvider` 包裹。**

## 使用示例

```jsx
import React from 'react';
import { UIKitProvider } from 'easemob-chat-uikit';
import 'easemob-chat-uikit/style.css';
ReactDOM.createRoot(document.getElementById('root') as Element).render(
<div>
    <UIKitProvider
      initConfig={{
        appKey: 'your app key', // 必须，你的appKey
        userId: 'user ID', // 非必须，如果想要自动登录，需要传入userId，token/password
        token: 'token', // 非必须，登录所需 token
        password: 'password', // 非必须，登录所需 password
        translationTargetLanguage: 'zh', // 非必须，文本消息翻译功能要翻译成的目标语言
        useUserInfo: true, // 非必须，是否使用用户属性，使用用户属性功能的话每个用户设置好自己的用户属性，UIKit内部会自动去获取用户的头像，昵称来展示，[怎么设置用户属性](https://doc.easemob.com/document/web/userprofile.html)
        useReplacedMessageContents: false, // 非必须，发送文本消息时如果被内容审核（Moderation）进行了内容替换，发送方会收到替换后的内容。若该开关为关闭状态，则发送方不会收到替换后的内容。
        deviceId: 'webim' // 非必须，影响[多设备登录](https://doc.easemob.com/document/web/multi_device.html)
      }}
      {/** 所有的文案可以在这里查看 URL: https://github.com/easemob/Easemob-UIKit-web/tree/dev/local， 支持的设置请参考[i18next](https://www.i18next.com/overview/getting-started) */}
      local={{
        fallbackLng: 'en',
        lng: 'en',
        resources: {
          en: {
            translation: {
              'conversationTitle': 'Conversation List',
              // ...
            },
          },
        },
      }}
      {/** 自定义消息组件中表情回复列表里的表情，所支持的 key 在 https://github.com/easemob/Easemob-UIKit-web/tree/dev/module/reaction/emojiConfig.ts 中查看，value 可以是自定义的表情图片。 */}
      reactionConfig={{
        map: {
            '😀': <img src={'customIcon'} alt={'emoji_1'} />,
            '😄': <img src={'customIcon'} alt={'emoji_2'} />,
        }
      }}
      {/** 配置展示和隐藏哪些功能，这里是全局配置，如果在使用某个具体组件时，也传了 props 这里的配置就会失效。 */}
      features={{
        conversationList: { // 会话列表组件
          search: true, // 是否显示搜索功能
          item: { // 每个会话组件
            moreAction: true, // 是否展示 `更多` icon
            deleteConversation: true, // 是否显示删除会话列表功能
            pinConversation: true, // 收否显示置顶功能
            muteConversation: true, // 是否显示会话免打扰功能
          },
        },
        chat: { // 会话组件
          header: { // 会话组件头部
            threadList: true, // 群组会话是否显示子区列表 icon
            moreAction: true, // 是否显示更多 icon
            clearMessage: true, // 是否显示清空历史消息功能
            deleteConversation: true, // 是否显示删除会话功能
            audioCall: false, // 是否显示语音通话功能 (https)
            videoCall: true, // 是否显示视频通话功能 (https)
          },
          message: { // 消息组件
            status: true, // 是否显示消息状态（发送成功、已收到、已读、发送失败）
            reaction: true, // 是否显示消息表情回复功能
            thread: true, // 群组会话中是否显示创建子区功能
            recall: true, // 是否显示撤回功能
            translate: true, // 是否显示翻译功能
            edit: true, // 文本消息是否显示发送后编辑功能
            reply: true, // 是否显示引用功能
            delete: true, // 是否显示删除消息功能（只在自己的漫游消息中删除，不会把对方的删除）
            select: true, // 是否显示多选功能，多选后可以删除或合并转发
            forward: true, // 是否显示单条转发功能
            report: true, // 是否显示举报功能
            moreAction: true, // 是否显示`更多`操作 icon
          },
          messageInput: { // 底部的消息输入框组件
            mention: true, //是否显示@功能
            typing: true, // 是否显示对方输入状态功能
            record: true, // 是否显示发送语音功能
            emoji: true, // 是否显示表情功能 
            moreAction: true, // 是否显示`更多`操作 icon
            picture: true, // 是否显示发送图片功能
            video: true, // 是否显示发送视频功能
            file: true, // 是否显示发送文件功能
            contactCard: true, // 是否显示发送名片功能
          },
        },
        {/** 主题相关配置 */}
        theme: {
          primaryColor: 203, // 主题色，可以设置 Hue 值，或者 16 进制颜色值
          mode: 'light', // 设置明暗主题，'light' || 'dark'
          avatarShape: 'square', // 头像形状圆形或者方形 'circle' || 'square'
          bubbleShape: 'square', // 消息气泡形状大圆角或者小圆角 'ground' || 'square'
          componentsShape: 'square' // 其他组件的形状 'ground' || 'square'
        },
      }}
    >
    {/** children */}
    </UIKitProvider>
  </div>,
);
```