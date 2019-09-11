# 在网页使用DanPlayer(推荐)

### HTML
```html
<!--如果需要播放HLS格式的视频资源，必须引入hls.js-->
<script src="https://cdn.jsdelivr.net/npm/hls.js@0.12.4/dist/hls.min.js"></script>

<!--如果需要播放MPD格式的视频资源，必须引入dash.js-->
<script src="https://cdn.jsdelivr.net/npm/dashjs@3.0.0/dist/dash.mediaplayer.min.js"></script>

<!--引入DanPlayer的js-->
<script src="https://cdn.jsdelivr.net/gh/gzlock/danplayer/dist/danplayer.umd.min.js"></script>
```

<!--
# 针对开发人员

### NPM(TODO)
```
npm install danplayer
```

#### 安装依赖
```
yarn install
```

#### 启动热更新的开发模式
```
yarn run serve
```

#### 编译，输出到 ./dist 文件夹
```
yarn run build-lib
```

#### 检修代码格式
```
yarn run lint
```
-->