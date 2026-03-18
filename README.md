# 手机称重器小程序

## 项目结构

```
phone-scale/
├── index.html          # 主页面
├── app.js              # 小程序逻辑
├── app.json            # 小程序配置
├── app.wxss            # 小程序样式
├── pages/
│   └── index/
│       ├── index.wxml
│       ├── index.js
│       └── index.wxss
└── README.md
```

## 功能说明

### 1. 气压计模式
- 利用手机气压传感器检测压力变化
- 当物体放在手机上时，气压微小变化可被检测
- 适用于有气压计的 Android 设备

### 2. 触摸压力模式
- 利用 iPhone 3D Touch / Android Force Touch
- 检测屏幕受压程度估算重量
- 适用于支持压感屏幕的设备

### 3. 平衡模式
- 将手机作为天平使用
- 一端放待测物，一端放已知重量
- 通过倾斜角度计算重量比

## 使用方法

### 网页版
1. 直接用浏览器打开 `index.html`
2. 或将文件部署到任何静态服务器

### 小程序版
1. 登录微信公众平台
2. 注册小程序账号
3. 下载微信开发者工具
4. 导入项目并上传

## 注意事项

⚠️ **准确性说明**：
- 手机没有专业称重传感器
- 此工具仅供娱乐参考
- 准确度因设备而异
- 不建议用于商业或精确测量

## 技术实现

### 传感器API使用
- `AbsoluteOrientationSensor` - 方向传感器
- `AmbientLightSensor` - 环境光传感器
- `Touch.force` - 触摸压力
- `DeviceMotionEvent` - 设备运动

### 重量计算算法
```javascript
// 基于触摸压力
weight = touch.force * 500 * calibrationFactor

// 基于气压变化  
weight = pressureDelta * sensitivity * calibrationFactor

// 基于平衡角度
weight = referenceWeight * sin(tiltAngle) / sin(referenceAngle)
```
