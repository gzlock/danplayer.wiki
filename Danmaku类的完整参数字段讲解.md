### 完整参数
```typescript
{
    // 播放器内部没有用到这个字段
    // 这个字段是用来给开发者识别弹幕的所有者的
    // 可以自由使用，也可以不使用
    id: '弹幕id',
    
    // 必须设置的字段
    text:'弹幕内容',

    // 弹幕字体颜色，不设置这个字段的话默认为白色
    fill: 'white', 

    // 弹幕的边框颜色，多数用于区分弹幕的发送者，例如有边框的是自己的弹幕，无边框的是别人的弹幕
    borderColor: 'red', 

    // 普通视频模式下与视频播放进度$video.currentTime匹配，相差少于0.1秒就在屏幕渲染这个弹幕
    // 直播视频模式无视这个字段，发弹幕后立即在屏幕上渲染
    currentTime: 155,

    // 弹幕类型
    // 0为固定在视频顶部的弹幕
    // 1为流动式弹幕
    // 2为固定在视频底部的弹幕
    // 不设置则默认为1
    type: 0
}
```

### 本文适用于四个使用情况：
```typescript
// 发弹幕
player.sendDanmaku({参数})
// 批量填充弹幕
player.fillDanmakus([{参数}, {参数}])

// 监听播放器控制栏中发弹幕的功能
player.set({ beforeSendDanmaku: async danmaku => {
    // danmaku的数据为上文的参数结构
    // 返回true 将弹幕渲染到屏幕
    // 返回false 不渲染此弹幕到屏幕
}})

// 监听弹幕的鼠标右键菜单
player.set({
    danmaku:{
        contextmenu: danmaku => {
            // danmaku的数据为上文的参数结构
            // 返回对象
            return {'按钮名称1':()=>{},'按钮名称2':()=>{}}
        }
    }
})

```
