# 恒安工业检维修官网

一个可直接放到 GitHub 的静态官网模板，适合工业设备检维修、计划维保、应急抢修、运维管理类业务。

## 预览内容

- 首页首屏
- 服务能力展示
- 典型场景
- 服务流程
- 联系咨询区

## 本地运行

这是纯静态站点，直接双击 `index.html` 也能打开。更推荐用本地静态服务器：

```bash
python3 -m http.server 8080
```

然后访问 `http://localhost:8080`

## 免费部署

最省事的免费方案是 GitHub Pages：

1. 新建一个 GitHub 仓库
2. 把本目录代码推上去
3. 在仓库设置里打开 `Pages`
4. 选择 `Deploy from a branch`
5. 分支选 `main`，目录选 `/ (root)`

部署后通常会得到一个类似下面的免费地址：

- `https://你的用户名.github.io/仓库名/`

如果你想要另一个免费部署选项，也可以用 Cloudflare Pages：

- `https://pages.cloudflare.com/`

## 可以继续改的内容

- 公司名称
- 联系电话
- 服务范围
- 案例内容
- 品牌色
- 联系表单的提交逻辑
- 多语言版本

## 说明

这里的“免费域名”更准确地说是免费子域名。真正独立域名通常需要购买，但 GitHub Pages / Cloudflare Pages 都能先免费上线。
