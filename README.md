# 个人主页（本地站点）

纯静态站点，无外部依赖（不加载任何 CDN），可直接推到 GitHub Pages。
GitHub 用户名：**innova-1** → 站点地址将是 `https://innova-1.github.io/`

## 目录结构

```
website/
├── index.html          # 主页
├── style.css           # 样式（单文件）
├── .nojekyll           # 让 GitHub Pages 不做 Jekyll 处理
├── assets/
│   ├── Yan_Jichao_CV_1page_v1.2.pdf   # 套磁用一页 CV（主页 "CV (PDF)" 指向它）
│   └── Yan_Jichao_CV_full.pdf          # 两页版
└── README.md
```

## 本地预览

直接双击 `index.html`。或起本地服务：

```powershell
cd "E:\学习文件\PhD申请\website"
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 发布到 GitHub Pages

1. 在 GitHub 新建仓库，名字必须是 **`innova-1.github.io`**。
2. 把本目录下**所有文件**（不是 `website` 文件夹本身，而是里面的内容）推上去：

```powershell
cd "E:\学习文件\PhD申请\website"
git init
git add .
git commit -m "personal site"
git branch -M main
git remote add origin https://github.com/innova-1/innova-1.github.io.git
git push -u origin main
```

3. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`，保存。
4. 一两分钟后访问 **https://innova-1.github.io/**

> 若 `innova-1` 这个账号已经有一个 `innova-1.github.io` 仓库（用于个人主页），就直接把文件推进去覆盖；
> 若想分开，用普通仓库（如 `homepage`），地址则是 `https://innova-1.github.io/homepage/`。

## 主页上要改的地方

| 位置 | 现状 | 说明 |
|---|---|---|
| 头部 GitHub 链接 | 已指向 `https://github.com/innova-1` | 无需再改 |
| `assets/` 里的 CV | `Yan_Jichao_CV_1page_v1.2.pdf` | 换新 CV 时**保持同名**即可，HTML 不用动 |
| footer "Last updated" | December 2026 | 每次更新顺手改 |

## 填申请表时用的链接

- 个人主页：`https://innova-1.github.io/`
- CV 直链：`https://innova-1.github.io/assets/Yan_Jichao_CV_1page_v1.2.pdf`

后者可直接粘进 "CV Link" 一栏（要求能直接下载）。

## 更新 CV

1. 用新 PDF 覆盖 `assets/Yan_Jichao_CV_1page_v1.2.pdf`（保持同名，链接不失效）；
2. 或改名为 `Yan_Jichao_CV.pdf`，同时替换 `index.html` 里 3 处文件名；
3. `git add . && git commit -m "update CV" && git push`。

## 注意

- **不要把申请材料**（PS、推荐信草稿、套磁信）放进这个目录——推上去就是公开的。
- 站点只放：简介、研究方向、论文、经历、CV、联系方式。
