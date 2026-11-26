# 云端部署说明（关键矿产知识图谱）

本目录的 `dist/` 由 `build_cloud_package.py` 从 `01_系统代码与数据` **自动生成**，不要直接改 `dist` 里的文件；要改内容请改源目录后重跑本脚本。

## 一、这个包能做什么

- 以**交付快照**为数据源，完整运行前端 8 个工作区（数据浏览、分析应用、方法与质量）。
- 不需要 Neo4j、不需要 DeepSeek、不需要你的电脑开机；任何人都能打开链接。
- 可选开启访问码保护，只有拿到访问码的人能进入。

## 二、先看清限制

1. 数据是分析时点 **2026-11-25** 的交付快照（149 节点 / 318 条业务关系），不是实时联网数据。
2. “查询与验收 → 12 条参数化查询 → 运行查询”在快照模式下按钮为**禁用**状态（该功能需要本机 Neo4j）。
3. “资料出处 → 查看资料”会跳到 cninfo 等外部网站，属于外部链接。
4. AI 辅助回答需要在 Secrets 里填 DeepSeek 密钥；不填时侧栏显示“AI辅助回答：未配置”，其它功能不受影响。
5. 免费实例长时间无人访问会休眠；**链接不会失效**，再打开会自动唤醒，等 30—60 秒。

## 三、路线一：Streamlit Community Cloud（推荐，免费、永久链接）

### 3.1 把 dist 放进一个 GitHub 仓库

1. 登录 https://github.com → 右上角 `+` → **New repository**，名称例如 `mineral-kg`，可见性选 **Public**，创建。
2. 进入仓库 → **Add file → Upload files** → 把 `dist` 目录里的**全部内容**拖进去（包括 `.streamlit` 这个以点开头的隐藏文件夹），然后 **Commit changes**。
   - Windows 资源管理器默认不显示点开头的文件夹：先在“查看”里勾选“隐藏的项目”。
   - 如果网页上传漏了 `.streamlit`，页面会丢掉主题与配置（仍能运行，但样式不同）。
3. 回到仓库根目录确认能看到 `app.py`、`requirements.txt`、`.streamlit/config.toml`。

> 注意：仓库是 Public，项目数据对社会公开可见。只上传 `dist` 内容，**绝不要**上传 `01_系统代码与数据/.env.local`、`secrets.toml` 或任何密钥。

### 3.2 创建应用

1. 打开 https://share.streamlit.io → **Continue with GitHub** → 授权。
2. 点 **Create app / New app** → 选择刚建的仓库、分支 `main`、Main file path 填 `app.py`。
3. 打开 **Advanced settings**：
   - Python version 选 **3.11**（或 3.10）。
   - Secrets 粘贴下面内容，并把访问码换成你自己的：

     ```toml
     KG_BACKEND = "snapshot"
     KG_ACCESS_CODE = "你的访问码"
     ```

4. 点 **Deploy**，首次构建约 2—5 分钟。
5. 部署成功后得到形如 `https://<你的名字>-mineral-kg.streamlit.app` 的链接，发给任何人都能打开。

登录后也可以用预填链接直接进入创建页（仍需你本人确认仓库）：

```text
https://share.streamlit.io/deploy?repository=<你的GitHub用户名>/mineral-kg&branch=main&mainModule=app.py
```

### 3.3 之后怎么更新

1. 修改 `01_系统代码与数据` 里的内容（页面、数据、文案）。
2. 重新运行 `python build_cloud_package.py` 生成新的 `dist`。
3. 把新的 `dist` 内容覆盖到 GitHub 仓库（网页可整包重传，或使用 GitHub Desktop）。
4. 云端会自动重新部署，链接不变。

改访问码或加 DeepSeek 密钥：在 share.streamlit.io 里进入该 App → **Settings → Secrets** 修改，不要把 `secrets.toml` 提交到公开仓库。

## 四、路线二：自己的服务器 / 容器

`dist` 里已经带 `Dockerfile`，任意有 Docker 的机器（云主机、实验室服务器）上执行：

```bash
docker build -t mineral-kg .
docker run -d --name mineral-kg -p 8501:8501 \
  -e KG_BACKEND=snapshot \
  -e KG_ACCESS_CODE=你的访问码 \
  mineral-kg
```

然后用服务器公网 IP 访问 `http://<服务器IP>:8501`；要 HTTPS 就在前面加 Nginx 或云厂商的负载均衡。缺点是服务器要一直付费开着。

## 五、为什么不用临时隧道

`cloudflared tunnel`、`ngrok` 之类的临时链接指向你本机的 8501 端口：**电脑一关、进程一停，链接立刻失效**，而且地址每次都会变。这不符合“本机开关不影响、别人也能打开”的要求，所以正式分享请走上面的托管方案。

## 六、本包文件说明

| 文件 | 说明 |
|---|---|
| `app.py` | Streamlit 入口，8 个工作区 |
| `kg.py` / `d_adapter.py` / `d_app/` | 数据加载、检索、展示、可视化模块 |
| `data/graph.json` | 交付快照图数据（149 节点 / 318 条业务关系） |
| `A/` `B/` `C/` `originals/` `D_handoff/` | 页面展示所需的规范数据、抽取审核记录、地图数据与资料依据 |
| `reports/B_metrics.json` | 抽取审核指标（65 条 / 70.77%） |
| `requirements.txt` | 云端最小依赖（不含 Neo4j / FastAPI） |
| `.streamlit/config.toml` | 主题与服务器配置 |
| `.streamlit/secrets.toml.example` | 密钥与访问码模板（不要改名提交） |
| `Dockerfile` | 自建服务器部署用 |
| `.gitignore` | 防止误提交密钥与缓存 |
