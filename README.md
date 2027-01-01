> 语言：**中文** · [English](README.en.md)

# 12岁攒1800买Switch被退，孩子的愿望该不该尊重？

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

一份围绕「未成年人攒钱买主机被家长退货」的话题讨论单页：攒钱过程体现的毅力与愿望该如何看待、游戏是否等于有害、主机游戏与短视频在内容可控性上的差别，以及「堵不如疏」的家庭教育思路。纯静态单文件，关闭 JavaScript 投票仍可阅读正文。

**在线访问：** https://dujeongil-galaxy.github.io/parenting-switch-refund-debate/

## 这份页面想讨论什么

事件本身很简单：一个十二岁的孩子把平时省下的零钱凑到 1800 元，买了一台心仪已久的游戏机，最终被家长以未成年人大额消费为由退回。法理上家长可以主张退货，但页面同时整理了争论中另外几个角度：攒钱背后的延迟满足与毅力、主机作品的内容可控性、短视频信息流的不可控，以及硬性封堵之后可能出现的代偿路径。

## 页面包含

| 章节 | 内容 |
| --- | --- |
| 事情经过 | 攒钱、下单、退货三阶段时间线 |
| 争论焦点 | 毅力被扼杀、游戏不等于洪水猛兽、对短视频的双标、堵不如疏 |
| 屏幕时间对比 | 主机游戏与短视频信息流在内容可控性、主动性、付费方式上的对照 |
| 立场投票 | 本地浏览器记录「站孩子 / 站家长」，可一键预填到本仓库 GitHub Issues |
| 评论墙 | 四种代表性旁观观点，不代表页面立场 |
| 相关项目 | 同账号下其他开源站点互链 |

## 关键词与命名

仓库名 `parenting-switch-refund-debate` 按「主题 + 事件」排序，由英文高频词组合而成（parenting / switch / refund / debate）：家庭教育打头，Switch 退货是引出话题的案例。页面标题把中文搜索问句前置：**「12岁攒1800买Switch被退」「孩子买游戏机被退货」「玩游戏影响学习吗」「孩子沉迷游戏怎么办」**，正文覆盖「家庭教育」「主机游戏」「短视频沉迷」「亲子沟通」「堵不如疏」等表达。不追冷门词，只用真实有人在搜的说法。

配套 `robots.txt`、`sitemap.xml`、`canonical`、`og:*`、`Twitter Card` 与 `Article` + `FAQPage` 结构化数据，只按 Google / Bing 的规则做，不针对百度做任何特殊处理。

## 文件结构

```
index.html     单文件自包含页面（内联 CSS、内联 JS、JSON-LD）
favicon.svg    站点图标
robots.txt     允许收录并指向 sitemap
sitemap.xml    单页站点地图
.nojekyll      关闭 GitHub Pages 的 Jekyll 处理
README.md      中文说明（默认）
README.en.md   English README
```

## 本地预览

纯静态站点，没有构建步骤：克隆后直接打开根目录 `index.html`，或起一个本地静态服务。

```bash
# 任选其一
python -m http.server 8137 --bind 127.0.0.1
npx serve .
```

## 内容来源与免责

页面内容根据一段公开短视频话题整理，仅作观点讨论与家庭教育角度的交流，不构成对家长、商家或任何一方的定性评判；文中评论墙为代表性观点陈列，不代表本站立场。涉及未成年人消费与家庭教育的具体问题，请结合实际情况沟通判断。

## 授权

内容可自由转载，转载请注明来源链接。

<!-- FLN:START -->

## 友链

同一账号下的其他项目（有 GitHub Pages 的挂网页，没网页的挂仓库页），按建站时间从旧到新排列。

### 教程 · 工具 · 理财

- [投资理财五个公式笔记](https://github.com/dujeongil-galaxy/investment-formulas/blob/main/formulas.md)
- [Git 与 GitHub 中文教程](https://github.com/dujeongil-galaxy/git-github-tutorial)
- [Visa / Mastercard 多币种余额账本](https://dujeongil-galaxy.github.io/visa-mastercard-balance-ledger/)
- [Android 每日打卡提醒](https://github.com/dujeongil-galaxy/android-daily-checkin-reminder)
- [计算机网络入门教程](https://dujeongil-galaxy.github.io/computer-network-beginner-guide/)
- [Windows 安装原理](https://dujeongil-galaxy.github.io/windows-install-principle/)
- [hosts 文件科普](https://dujeongil-galaxy.github.io/hosts-file-explained/)

### 安全 · 维权 · 应急

- [隧道火灾怎么逃生](https://dujeongil-galaxy.github.io/tunnel-fire-escape/)
- [隧道 · 九十秒](https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/)
- [12321 投诉骚扰电话指南](https://dujeongil-galaxy.github.io/12321-complaint-guide/)
- [南京 2·23 高层火灾复盘](https://dujeongil-galaxy.github.io/nanjing-223-highrise-fire/)
- [车主年检维权指南](https://dujeongil-galaxy.github.io/baoli-nianjian-weiquan/)
- [手机被盗应急指南](https://dujeongil-galaxy.github.io/phone-stolen-emergency-guide/)
- [职业学校学生权益保护指南](https://dujeongil-galaxy.github.io/vocational-student-rights/)

### 社会事件 · 公共议题

- [莆田系医院名单查询](https://dujeongil-galaxy.github.io/putian-hospital-list/)
- [螃蟹有痛觉吗？](https://dujeongil-galaxy.github.io/crab-pain/)
- [两起恶性事件记录](https://dujeongil-galaxy.github.io/jp-attacks/)
- [戒网瘾学校之后](https://dujeongil-galaxy.github.io/internet-addiction-camps/)
- [师生冲突对比](https://dujeongil-galaxy.github.io/teacher-student-conflict-cases/)
- [家庭教育 · 女儿勇敢自信话题](https://dujeongil-galaxy.github.io/daughter-brave-over-docile/)
- [吉首校园正当防卫案](https://dujeongil-galaxy.github.io/jishou-defense-case/)
- [医生该救谁](https://dujeongil-galaxy.github.io/doctor-and-the-accused/)
- [家庭教育 · 懂事孩子吃亏话题](https://dujeongil-galaxy.github.io/docile-kid-loses-out/)
- [深圳“网约车拒绝逆行”争议： 交警核查后的后续](https://dujeongil-galaxy.github.io/shenzhen-wrong-way-case/)
- [宗教治国与女性地位](https://dujeongil-galaxy.github.io/theocracy-and-women/)
- [HPV疫苗：家长签字拒绝后学校仍施压](https://dujeongil-galaxy.github.io/hpv-vaccine-school-pressure/)
- [05后女生的隐私与消费观](https://dujeongil-galaxy.github.io/privacy-and-consumption/)

### 数据 · 观察 · 随笔

- [车载 ETC 与 NOA 收费对比](https://dujeongil-galaxy.github.io/etc-fee-comparison/)
- [双休购 ShuangxiuGo](https://dujeongil-galaxy.github.io/shuangxiugou/)
- [婚恋数据溯源核查](https://dujeongil-galaxy.github.io/dating-data-factcheck/)
- [哈韩的一个理由](https://dujeongil-galaxy.github.io/why-i-like-korea/)
- [成都地铁 16 年](https://dujeongil-galaxy.github.io/chengdu-metro-16-years/)
- [当 手写中文提醒 遇上 跨服IP争议](https://dujeongil-galaxy.github.io/cross-border-etiquette-report/)

### 站点入口

- [站点首页](https://dujeongil-galaxy.github.io/) —— 同一账号下所有项目的入口

## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
