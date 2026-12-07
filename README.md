# 小米手表计算器 · Xiaomi Watch Calculator

> 为小米手表（Vela JS 快应用）写的一个计算器，按 466×466 圆屏逐行算过可用宽度，把键盘铺满圆形。
> A calculator quick app for Xiaomi Watch (Xiaomi Vela JS), laid out to fill a 466×466 round display.

<img src="docs/preview.svg" width="300" alt="预览">

## 功能

- **标准计算**：加减乘除、百分比、退格，逐次结算，顶部显示算式
- **专业模式**：`sin` `cos` `tan`（角度制）、`log`、`√`、`π`
- **手势操作**：计算器页左滑进专业模式、上滑进设置；专业页右滑返回；设置页下滑返回
- **震动反馈**：强度（关闭 / 轻 / 重）× 时机（按下 / 松开 / 两次），配置写入本地存储，重启仍生效
- **圆屏自适应**：每行按键宽度按该行上下边缘的弦长计算，中间行最宽、上下行收窄

## 适配设备

在 **Xiaomi Watch S4 eSIM (M424W1)，466×466 圆屏** 上开发并实机验证。

同为 466×466 的 Vela 机型（Watch S3 / S4 / S5、Redmi Watch 5 等）理论上可用，但**未逐一测试**。换屏幕尺寸时改 `src/manifest.json` 的 `designWidth`（见下文）。

## 目录结构

```
src/
├── app.ux                     # 应用入口
├── manifest.json              # 包名、路由、权限、designWidth
├── common/logo.png            # 应用图标 120×120
├── i18n/                      # 多语言（模板自带，未使用）
└── pages/
    ├── index/index.ux         # 标准计算器
    ├── pro/pro.ux             # 专业模式
    └── settings/settings.ux   # 震动设置
docs/preview.svg               # README 预览图
```

## 开发

需要 [AIoT IDE](https://iot.mi.com/vela/quickapp/zh/guide/start/use-ide.html)（VS Code 内核）+ Node.js 18 + JDK + Android platform-tools。

```bash
# 1. 在 AIoT IDE 里新建一个 Watch 项目（会生成正确的构建配置）
# 2. 用本仓库的 src/ 覆盖新项目的 src/
# 3. 安装依赖并构建
npm install
npm run build      # 产物：dist/<包名>.debug.<版本>.rpk
```

也可以直接用 `aiot build` / `aiot start --watch`。

## 打包签名

`npm run release` 会读取项目根目录下的证书：

```
sign/certificate.pem
sign/private.pem
```

没有就先自己生成一对（**不要提交到仓库**，已在 `.gitignore` 里）：

```bash
mkdir -p sign
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout sign/private.pem -out sign/certificate.pem \
  -days 3650 -subj "/C=CN/O=YourName/CN=yourname"
```

## 安装到手表

Vela 手表**不支持 `adb install`**，必须经手机侧写入。实测可用的是 [AstroBox](https://astrobox.online)：

1. 手机装 AstroBox，授予「附近设备」和「精确定位」权限
2. 设置里登录小米账号（与小米运动健康同一账号），自动获取 AuthKey
3. 手表：设置 → 系统操作 → 连接新手机
4. AstroBox → 设备 → 扫描 → 选设备 → 输入 AuthKey → 两端确认配对
5. 设备页 → 安装应用 → 本地文件 → 选 `.rpk`

> 手表进入「连接新手机」会与当前手机解绑，装完需要回小米运动健康重新配对。
> 如果提示「空间不足」，先删掉三方表盘（每个 1~5 MB）再装——十几 KB 的包也可能被拦。
> 每次更新安装前把 `manifest.json` 的 `versionCode` 加 1，否则手表会缓存旧包。

## 实现要点

- **`designWidth: 233`**，即 466 的一半，CSS 单位 ×2 得到真机像素。换机型时改成「屏宽 / 2」即可让布局等比缩放。
- **布局是 Flexbox**，Vela 不需要、也不该用 `position: absolute`。
- **圆屏宽度约束**：`chord(y) = 2√(R² − (y − cy)²)`，`R = 116.5`。每行的按键宽度都按这个式子算过，并在圆内留 3~5 单位余量。
- **手势**：官方 `@swipe` 事件在 Vela 上标注为 not-support，滑动是用 `touchstart` / `touchend` 的坐标差判断的（轴向互斥，阈值 50px）。
- **震动**：`@system.vibrator` 只有 `mode: 'short' | 'long'`，没有振幅参数，所以「强度」实际调的是震动时长。
- **路由**：`router.push({ uri: '/pages/pro' })` 里的 uri 是 `manifest.json` 里注册的路由键，不是文件路径。

## 已知限制

- 没有括号和运算优先级，按键按下即结算上一步（和手机自带计算器一致的即时执行模型）
- 切换页面不保留当前算式
- 底部一行为了贴合圆弧收得较窄，`0` 和 `+` 只有 34 宽

## 自定义

- 包名：`src/manifest.json` 的 `package`（默认 `com.watchlab.calculator`），上架前请改成自己的
- 配色：`<style>` 里的 `#d9d9d9`（数字键）、`#0a84ff`（运算符）、`#ff3b30`（C）

## License

[MIT](LICENSE)
