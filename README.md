# 大山叔的个人网站 · 使用说明

这个网站已经做好了，一共四个页面，手机上也能正常看。

## 一、网站文件都在哪

本地文件夹：`site/`

```
site/
├── index.html      首页（自我介绍 + 精选作品 + 最近笔记）
├── gallery.html    作品页（照片展示）
├── notes.html      笔记页（文章列表）
├── guestbook.html  留言板页
├── assets/
│   ├── style.css   样式（改颜色、布局在这个文件）
│   ├── script.js   手机菜单的开关
│   └── placeholder.svg  占位图（放上真照片后就不用它了）
└── README.md       本说明
```

## 二、怎么改成你自己的内容

用记事本或 VS Code 打开 `.html` 文件，把里面带【】的文字换成你自己的就行。

常改的几处：

| 位置 | 改什么 |
|---|---|
| 每个页面的 `<title>` | 浏览器标签上显示的网站名字 |
| `index.html` 英雄区 | 你的名字、一句话介绍、自我介绍 |
| 各页面的 `【你的名字】` | 换成真名 |
| `gallery.html` 的作品卡片 | 照片路径和说明 |
| `notes.html` 的笔记卡片 | 日期、标题、摘要 |

## 三、怎么放照片

1. 把照片文件复制进 `assets/` 文件夹，比如 `assets/photo01.jpg`
2. 在 html 里找到对应的 `<img src="assets/placeholder.svg">`
3. 把 `placeholder.svg` 改成 `photo01.jpg`

多放一张照片，就把下面这一整块复制一份，改改路径和说明：

```html
<div class="photo-card">
  <img src="assets/photo01.jpg" alt="作品说明">
  <div class="caption">作品说明文字</div>
</div>
```

> 提示：照片先压小一点再传（手机拍的原图一张好几 MB，网页加载慢）。
> 用「预览」.app 或在线工具把宽度压到 1200 像素左右就够清晰了。

## 四、怎么换颜色

打开 `assets/style.css`，最上面 `:root` 里有几个颜色：

- `--accent: #8b6f47;` 是主题色（现在是暖棕色），换成你喜欢的颜色
- `--bg: #faf8f5;` 是背景色

## 五、留言板怎么启用（一次性操作）

留言板用的是 utterances，免费，留言存在 GitHub 仓库的 Issues 里，访客用 GitHub 账号留言。

步骤：

1. 打开 https://utteranc.es/
2. 点页面上的 **Configure** 按钮
3. 按提示在 GitHub 给这个仓库安装 utterances app（选 `Only select repositories`，勾 `lidashan123.github.io`）
4. 配置页面里：
   - Repository 填 `lidashan123/lidashan123.github.io`
   - Issue term 选 `pathname`
   - Theme 选 `github-light`
5. 页面下方会生成一段 `<script>` 代码，复制它
6. 把 `guestbook.html` 里那段「留言板待启用」的提示文字删掉，换成复制的代码

## 六、以后怎么更新网站

方式一（推荐，最简单）：
把改好的文件直接拖进 GitHub 仓库网页，点 Commit 就行，网站几十秒后自动更新。

方式二（用命令）：

```bash
cd site
git add .
git commit -m "更新网站"
git push
```

## 七、备份

本地这份 `site/` 文件夹就是备份。每次改完，顺手复制一份到别的地方（U 盘、移动硬盘、网盘都行）。
GitHub 仓库里也有一份线上备份，双保险。
