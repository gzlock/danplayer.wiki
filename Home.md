# 在网页使用DanPlayer

### HTML
```html
<!--如果需要播放HLS格式的视频资源，必须加载hls.js-->
<script src="https://cdn.jsdelivr.net/npm/hls.js@0.12.4/dist/hls.min.js"></script>

<!--如果需要播放MPD格式的视频资源，必须加载dash.js-->
<script src="https://cdn.jsdelivr.net/npm/dashjs@3.0.0/dist/dash.mediaplayer.min.js"></script>

<!--加载DanPlayer的js-->
<script src="https://cdn.jsdelivr.net/npm/danplayer/danplayer.umd.min.js"></script>
...
<script>
const $video = document.querySelector('...')
// 具体的配置参数说明请看wiki的参数列表
const player = new danplayer.Player($video)
</script>
```

### NPM
```
npm install danplayer
```
#### js项目(支持Vue,React)
```js
import { Player } from 'danplayer'
...
const $container = ...
const options = ...
new Player($container，options)
```

#### typescript项目(支持Vue，React)
```typescript
import { Player } from 'danplayer'
...
const $container = ...
const options = ...
new Player($container，options)
```

# 二次开发流程

#### 克隆项目到本地，安装依赖
```
git clone https://github.com/gzlock/danplayer.git
cd ./danplayer
yarn install
```

#### 启动热更新的网页开发模式
```
yarn run serve
```

#### 编译，输出到 ./dist 文件夹
```
yarn run build-lib
```