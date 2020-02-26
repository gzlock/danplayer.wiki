以下内容为TypeScript

本文适用于以下两个使用情况：
```typescript
import { Player } from 'danplayer'
// 构建参数
const player = new Player($container, {参数})

// 改变设置
player.set({参数})
```

```typescript
interface PlayerPublicOptions {

  // 是否启用直播模式，没有进度条，没有播放时间
  live: boolean

  // 音量，0~1，默认为0.7
  volume: number

  // 自动播放，根据浏览器的差异不一定有效
  autoplay: boolean,

  // ui 的隐藏时间，毫秒
  uiFadeOutDelay: number

  // 视频寸尺
  width: number | string
  height: number | string

  // 视频来源，也可以在<video src=""></video>的src设置
  src: string

  iconSrc: string

  // 前进的秒数，毫秒
  forward: number,
  // 倒退的秒数，毫秒
  backward: number,

  // 扩展按钮
  extraButtons: { [name: string]: () => void } | HTMLElement[]

  // 弹幕层的配置 DanmakuLayerOptions
  danmaku: Partial<DanmakuLayerOptions>

  // 是否需要全屏
  fullScreen: boolean

  // 是否显示播放器底部中间的弹幕输入框
  danmakuForm: boolean

  // 唯一播放的播放器
  unique: boolean

  // 播放器的亮色，包括：进度条、进度滑块、音量滑块、音量条
  color: string

  // 发送弹幕前的事件
  beforeSendDanmaku?: (danmaku: Danmaku) => Promise<boolean>

  // 强制启用hls.js或者dash.js
  // 多数用于移动平台，因为Android webview支持hls，导致不会使用hls.js
  // 丢失了hls.js提供的画质选项
  // 默认留空即不使用
  forceUse?: ForceUse,

  // 配置界面文本
  ui?: UiString,

  preload?: 'none' | 'auto' | 'metadata'

  timeFormat? : 'hh:mm:ss'
  // VOD播放时间格式化，默认值为hh:mm:ss
  // h为小时，hh为当小时只有一位数时补一个0
  // m为分钟，mm为当分钟只有一位数时补一个0
  // s为秒，ss为当秒只有一位数时补一个0

  // 是否启用画中画按钮，默认为true
  // 如果浏览器不支持画中画功能就不显示画中画按钮
  pictureInPicture?: bool
}

// 限制弹幕显示的区域
enum LimitType {
  UnLimited, // 不限
  UnOverlap, // 防重叠
  Percent25, // 25%的屏幕显示弹幕
  Half, // 50%的屏幕显示弹幕
  Percent75, // 75%的屏幕显示弹幕
}

// 是否强制使用Hls.js或者Dash.js
enum ForceUse {
  Hls = 1,
  Dash = 2,
}

// 弹幕层的配置
interface DanmakuLayerOptions {
  // 弹幕层的弹幕文字透明度，0~1，默认为1
  alpha: number
  // 是否显示弹幕层，默认为true
  enable: boolean
  // 流式弹幕的时间，毫秒
  flowDuration: number
  // 固定式弹幕的时间，毫秒
  fadeoutDuration: number,
  // 弹幕的字体大小
  fontSize: number,
  // 弹幕的显示区域限制
  limit: LimitType // 防重叠选项
  // 弹幕的右键菜单
  contextMenu: ((danmaku: Danmaku) => { [name: string]: () => void }) | undefined
}

// 不配置的项目使用默认文本
class UiString {
  live = '直播'
  play = '播放'
  pause = '暂停'
  volume = '音量'
  danmakuInputHint = '输入弹幕内容'
  danmakuSend = '发送'
  danmakuType = '类型'
  danmakuTypeFlow = '流动'
  danmakuTypeTopFixed = '顶部'
  danmakuTypeBottomFixed = '底部'
  danmakuColor = '颜色'
  fullscreen = '全屏观看'
  cancelFullscreen = '取消全屏'
  switchQuality = '切换画质'
  showDanmaku = '显示弹幕'
  hideDanmaku = '隐藏弹幕'
  autoQualitySelect = '自动'
}
```