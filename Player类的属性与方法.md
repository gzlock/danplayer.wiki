### 创建player
```typescript
import { Player } from 'danplayer'

const player = new Player($container)
```

### 方法列表
```typescript
// 播放
player.play()

// 切换播放器的播放状态，播放<-->暂停
player.toggle()

// 切换播放器的全屏状态，非全屏<-->全屏
player.toggleFullScreen()

// 切换播放器的画中画状态，普通状态<-->画中画状态
player.togglePictureInPicture()

// 重新计算播放器的大小，播放器内部已经监听了window.onresize事件调用resize()，类似的需求请开发者不要再自行实现
player.resize()

// 销毁播放器，包括网页元素
player.destroy()

// 清空所有所有弹幕数据
player.clearDanmaku()

// 发弹幕
player.sendDanmaku({text:'弹幕内容'})

// 批量填充弹幕
player.fillDanmakus([{text:'弹幕1'}, {text:'弹幕2'}, {text:'弹幕3'}])

// 修改播放器的设置，请查阅参数字段讲解 https://github.com/gzlock/danplayer/wiki/Player的完整参数字段讲解
player.set({})
```

### 属性列表
```typescript
// player的根元素
player.$root

// player的视频元素
player.$video

// player的设置数据，建议使用player.set()修改播放器的设置
player.options

// 播放器正在播放的视频类型，有三个值
// native 正在播放浏览器原生支持的视频
// hls.js 正在播放HLS格式的视频
// dash.js 正在播放MPD格式的视频
player.type

// 视频的播放进度，取自player.$video.currentTime
player.currentTime

// 播放器的宽度
player.width

// 播放器的高度
player.height

// 播放器的全屏状态，布尔类型
player.isFullScreen

// 播放器的debug数据
player.debug

// 播放器的播放状态，ture为已经暂停，false为播放中
player.paused
```