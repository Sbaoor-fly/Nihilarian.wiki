# BOTAPIS

```bot:sendFriendMessage(int:qq,string:msg)```

 - 向好友发送信息
 
```bot:sendGroupMessage(int:groupqq,string:msg)```

 - 发送群聊信息
 
```bot:sendTempMessage(int:qq,string:msg)```

 - 发送临时会话信息
 
```bot:recall(int:messageid)```

 - 根据messageid撤回信息
 
```bot:mute(int:qq,int:groupqq,int:time)```

 - 禁言某人
 
```bot:wssend(string:wsname,string:text)```

 - 发送websocket信息到服务端
 - wsname为位于index.lua中的wsname
 - 返回一个bool值为是否发送成功