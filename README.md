# 超的技术博客

基于 [Hexo](https://hexo.io/) 与 [Butterfly](https://github.com/jerryc127/hexo-theme-butterfly) 构建的个人技术博客，记录 **AI 应用开发、深度学习、Java 后端与科研工程** 中的实践沉淀。

- 在线访问：[https://cuicanxingheya1.netlify.app](https://cuicanxingheya1.netlify.app)

## 技术栈与特性

- **框架与主题**：Hexo `8.1.1` + `hexo-theme-butterfly` `5.5.2`
- **站内搜索**：基于 `hexo-generator-search` 的本地实时关键词检索
- **文章评论**：基于 GitHub Issues 的 [Utterances](https://utteranc.es/) 评论系统（绑定 `chaogelinjia/hexo-blog`）
- **多媒体与清单页**：
  - **图片**：基于 Butterfly 原生相册瀑布流与灯箱预览
  - **电影**：按「硬核科幻与 AI 启示 / 人物传记与技术史 / 个人高分偏爱」分类的影单时间轴
  - **音乐**：基于本地化 APlayer 与本地音频托管的循环歌单及全站悬浮播放器
- **部署托管**：GitHub + Netlify 自动构建部署

## 目录结构

```text
.
├── _config.yml                         # Hexo 核心配置（站点信息、搜索、部署等）
├── _config.hexo-theme-butterfly.yml    # Butterfly 主题配置（导航、评论、悬浮播放器等）
├── package.json                        # 项目依赖与脚本
└── source/
    ├── _posts/                         # 博客技术文章
    ├── Gallery/                        # 相册集与瀑布流页面
    ├── movies/                         # 电影清单页面
    ├── music/                          # 音乐页面与本地音频（source/music/audio/）
    ├── aplayer/                        # 本地化 APlayer 静态资源
    ├── about/                          # 关于页面
    └── img/                            # 站点与文章图片资源
```

## 本地运行

```bash
# 1. 安装依赖
npm install

# 2. 清理缓存并生成静态文件
npx hexo clean && npx hexo generate

# 3. 启动本地预览服务（默认 http://localhost:4000）
npx hexo server
```
