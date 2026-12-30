# Vue2 + xgplayer 仿网易云音乐播放器

> 历史归档项目：旧域名 `*.zusheng.club`（原在线预览、图床与博客链接）已下线，仅保留源码参考。最新项目见 [zusheng.cc](https://zusheng.cc)。

## 前言

API 源自[网易云音乐 NodeJS 版 API](https://github.com/Binaryify/NeteaseCloudMusicApi)，非常感谢 API 提供者。

最近一项考试需要用到 vue2 所以没有选择 3，本身也很少接触 Audio API。发现如此全面的网易云音乐 API 后来踩踩坑，交互界面参考 Spotify、YouTube Music，后续有用 vue3、vite、typescript 重写移动端版本。

如果对您有帮助，欢迎点右上角 "Star" 支持一下，谢谢！

## 演示

1. 主页

![主页](./screenshots/01.png)

![主页](./screenshots/02.png)

2. 自动提取主题色

![自动提取主题色](./screenshots/gif_02.gif)

![自动提取主题色](./screenshots/03.png)

3. 播放 mv

![播放 mv](./screenshots/07.png)

4. 艺人详情

![艺人详情](./screenshots/gif_01.gif)

5. 播放列表

![播放列表](./screenshots/05.png)

## 项目中遇到的问题和总结记录

- 虚拟无限滚动列表组件
- 用 Observer API 配合 Vue 自定义指令实现全局图片懒加载
- Vue3 中使用 mapActions 和 mapMutations 语法糖
- Canvas 提取图片主题色
- Canvas 压缩图片分辨率
- mouse 和 touch 冲突

## 技术栈

- vue2
- axios
- vue-cli
- less
- fetch

## 特点

- [x] 推荐歌单
- [x] 推荐 MV
- [x] 推荐歌手
- [x] 推荐新曲
- [x] 视频播放器
- [x] 音乐播放器
- [x] 显示播放进度
- [x] 拖动调整进度
- [x] 全局图片懒加载
- [x] 自动提取封面主题色
- [x] 显示缓存进度
- [x] 播放错误重连
- [x] 播放列表
- [x] 刷新恢复播放
- [x] 搜索所有内容
- [x] 搜索提示
- [x] vip 提示
- [ ] 登录
- [x] 自动连播
- [x] 选择码率
- [x] 随机播放
- [x] 播放模式
- [ ] 歌词
