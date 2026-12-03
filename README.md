# 个人主页（本地站点）

纯静态站点，无外部依赖（不加载任何 CDN），可直接推到 GitHub Pages。

- GitHub：`innova-1`
- 仓库名：**`jcyan`**
- 站点地址：**`https://innova-1.github.io/jcyan/`**
- CV 直链：**`https://innova-1.github.io/jcyan/assets/Yan_Jichao_CV_1page_v1.2.pdf`**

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

## 一、把仓库改成 jcyan

**如果沿用已推送的仓库**：GitHub → 进入 `innova-1.github.io` → Settings → Repository name → 改成 `jcyan` → Rename。
（GitHub 会自动把旧地址跳转到新地址。）

**如果新建仓库**：新建 `jcyan`（不要勾选 README），然后本地：

```powershell
cd "E:\学习文件\PhD申请\website"
git remote set-url origin https://github.com/innova-1/jcyan.git
git push -u origin main
```

本地 remote 已经指向 `https://github.com/innova-1/jcyan.git`，改完仓库名直接 push 即可。

## 二、开启 Pages

仓库 → Settings → Pages → Source 选 `Deploy from a branch` → 分支 **`main`**、目录 **`/ (root)`** → Save。

一两分钟后访问：**https://innova-1.github.io/jcyan/**

## 三、本地预览

```powershell
cd "E:\学习文件\PhD申请\website"
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

或直接双击 `index.html`。

## 四、填申请表时用的链接

| 栏位 | 填 |
|---|---|
| Personal Website | `https://innova-1.github.io/jcyan/` |
| CV Link | `https://innova-1.github.io/jcyan/assets/Yan_Jichao_CV_1page_v1.2.pdf` |

**填之前自己点一次**，确认 CV 那个链接返回的是 PDF 而不是网页。

## 五、更新 CV

1. 用新 PDF 覆盖 `assets/Yan_Jichao_CV_1page_v1.2.pdf`（保持同名，链接不失效）；
2. 或改名后在 `index.html` 里替换 3 处文件名；
3. `git add . && git commit -m "update CV" && git push`。

## 六、注意

- **不要把申请材料**（PS、推荐信草稿、套磁信）放进这个目录——推上去就是公开的。
- 站点只放：简介、研究方向、论文、经历、CV、联系方式。
- git 已配置本地代理 `http://127.0.0.1:7890`（若某天 push 失败，先确认代理是否在运行）。
