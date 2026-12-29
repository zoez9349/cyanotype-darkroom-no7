# 《蓝晒怪谈：七号暗房》可玩原型与小游戏工程包

## 1. 开箱即玩（零外部依赖）
直接双击打开 `index.html`（支持手机/电脑任意现代浏览器），即可完整体验：
- 独创「蓝晒老相纸 × 旧民国剪报 × 朱砂红印泥」美术质感
- 完整可玩前 3 关（1937 缺席的全家福 / 1939 末班有轨电车 / 1941 戏院空座票根）
- 《值夜守则》对照找诡 + 放大镜温和提示 + 「护心符」胆小保护模式
- 隐藏付费功能「朱砂阴瞳」透视红字遗言 + IAA/IAP 双轨解锁弹窗演示
- 每关 A/B 关键抉择 + 多结局分支结案证书

## 2. 微信 / 抖音小游戏工程骨架说明
- `minigame-wechat/`：微信开发者工具小游戏工程配置（含 `wx.createRewardedVideoAd` IAA 激励视频与 `wx.requestMidasPayment` IAP 双轨封装）
- `minigame-douyin/`：抖音开发者工具小游戏工程配置（含 `tt.createRewardedVideoAd`、`tt.requestGamePayment` 及抖音爆款必备的 `tt.getGameRecorderManager` 自动录屏分享钩子）

## 3. 正式开发推荐路线
1. 将本原型直接导入 **Cocos Creator 3.8+** 或 **LayaAir**，替换 SVG 为高精蓝晒手绘/AI 精修图层，一键导出微信小游戏 + 抖音小游戏双端包（首包控制在 4MB 以内）。
2. 第一阶段务必保持 `MONETIZATION_MODE = 'IAA'`，零版号合规上线验证次留与分享率；跑出爆款数据后再升级版号开通 IAP 内购。
