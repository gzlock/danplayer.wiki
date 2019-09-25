本文适用于以下两个使用情况：
```typescript
import { Player } from 'danplayer'
// 构建参数
const player = new Player($container, {参数})

// 改变设置
player.set({参数})
```

以下内容为TypeScript

```typescript
interface PlayerOptions {
  // 直播模式，影响：视频进度条，播放时间，默认为false，即普通的VOD视频模式
  live: boolean

  // 音量，默认为0.7
  volume: number

  // 是否自动播放，如果<video autoplay>video元素设置了autoplay，那将会设置为true
  autoplay: boolean,

  // ui 的隐藏时间
  uiFadeOutDelay: number

  // DanPlayer在网页中的寸尺大小
  width: number | string
  height: number | string

  // 视频来源，也可以在<video src=""></video>的src设置
  src: string

  // 是否允许全屏，影响到：双击视频画面全屏，播放器右下角的全屏按钮，默认为true
  fullScreen: boolean

  // 是否显示DanPlayer底部控制栏发送弹幕的功能区域，默认为true
  danmakuForm: boolean

  // 唯一播放，当为true的话，会暂停其它DanPlayer实例的播放，默认为false
  unique: boolean

  // 播放器的颜色，包括：视频进度条滑块，音量滑块，配置选项的高亮颜色，默认为#00a1d6
  color: string

  // 扩展按钮对象，name将会作为按钮的文本内容，对应的事件作为按钮的onclick事件
  extraButtons: { [name: string]: () => void }

  // 只会在控制栏点击【发送】弹幕按钮后执行的Promise事件，会传入这次要发送的弹幕数据
  // 返回true后会在屏幕上渲染这次发送的弹幕
  // 返回false则不在屏幕上渲染这次发送的弹幕
  beforeSendDanmaku: (danmaku: Danmaku) => Promise<boolean>

  // 弹幕层的配置
  danmaku: {
      // 全局，所有弹幕的透明度，范围在0～1，0为完全透明，1为不透明
      alpha: number

      // 全局，所有弹幕的字体大小，默认值为28
      fontSize: number

      // 显示/隐藏【弹幕层】，包括【切换弹幕显示/隐藏的按钮】，默认为true
      enable: boolean

      // 流动式弹幕(从右到左)的时间，以秒为单位(例如5.5)，数值越小越快
      flowDuration: number

      // 固定式弹幕(视频顶部和底部)的隐藏时间，以秒为单位(例如5.5)
      fadeoutDuration: number

      // 弹幕防重叠选项，见下方
      limit: LimitType 

      // 当触发弹幕的右键菜单前执行的**普通函数**，传入Danmaku类，返回以“按钮名称”为键，函数为值的对象
      contextMenu: ((danmaku: Danmaku) => { [name: string]: () => void }) | undefined
  }
}
enum LimitType {
  UnLimited, // 不限
  UnOverlap, // 防重叠
  Percent25, // 25%的屏幕显示弹幕
  Half, // 50%的屏幕显示弹幕
  Percent75, // 75%的屏幕显示弹幕
}
```