# 牌桌 · 同事牌局平台（GitHub Pages 部署包）

这个目录就是可以直接上传到 GitHub 的仓库内容：`index.html` 一个文件，无其他依赖。

## 三步上线

1. 打开 https://github.com/new ，Repository name 填 `poker-table`（随意，会成为链接的一部分），
   可见性选 **Public**（Private 仓库的 Pages 需要付费套餐），点 Create repository。
2. 在新仓库页点 **uploading an existing file**，把本目录里的 `index.html` 拖进去，点 **Commit changes**。
3. 进入 **Settings → Pages**，Build and deployment 的 Source 选 **Deploy from a branch**，
   Branch 选 **main**、目录选 **/(root)**，点 **Save**。

等 1 分钟左右刷新该页面，顶部会出现访问地址：

```
https://<你的GitHub用户名>.github.io/poker-table/
```

把这个地址发到微信群或 QQ 群，同事点开就能玩，手机、平板、电脑都行，不需要安装、不需要登录。

## 以后更新版本

只改一个文件：在仓库里点开 `index.html` → 右上角铅笔图标或用 **Add file → Upload files** 覆盖 →
Commit。约 1 分钟后链接内容自动更新，地址不变。

## 这个包里有什么

- 11 款可玩牌局：斗地主、跑得快、锄大地、掼蛋、五十K、德州扑克、炸金花、红心大战、拱猪、牛牛、二十一点
- 26 条规则条目（11 条可玩 + 15 条先收录规则）
- 程序库：上传单个 HTML 小工具、随时运行（沙箱 iframe）、下载、导出/导入 JSON 包
- 发牌动画与伪 3D 牌桌（纯 CSS，无 3D 库）

## 两点如实说明

- **国内访问**：github.io 在国内部分地区会慢或打不开（DNS 被污染）。若同事反馈打不开，
  可换 Cloudflare Pages（pages.dev）或 Gitee Pages（需实名）托管同一份 `index.html`，文件完全通用。
- **程序库不跨人同步**：上传的程序存在各人自己的浏览器（IndexedDB）里，不会自动同步给同事，
  跨人共享要用「导出程序库」生成 JSON 包再发给对方「导入程序包」。

维护：张友轩 · 紫金矿业期货组
