# TradeGenius Auto Swap

TradeGenius 平台自动交易脚本，支持自定义代币和链进行自动交换。

## 功能

- 自动选择余额最大的代币作为发送代币
- 自动选择目标代币和链
- 自动点击 MAX 和 Confirm
- 自动检测交易成功并关闭弹窗
- 可视化 UI 界面，实时显示运行状态和日志
- 快捷键 `Ctrl+S` 启动/停止

## 安装

无需安装任何扩展，直接在浏览器控制台运行。

## 使用方法

1. 访问 [TradeGenius](https://www.tradegenius.com)
2. 确保已登录钱包
3. **重要**：手动将配置的两个代币（如 USDT 和 KOGE）添加到 `Saved` 列表
4. 按 `F12` 打开开发者工具
5. 切换到 `Console` 标签
6. 复制 `tradegenius_userscript.js` 全部代码，粘贴到控制台
7. 按 `Enter` 执行
8. 按 `Ctrl+S` 或点击右下角面板的 `Start` 按钮开始交易

## 配置

在脚本的 `CONFIG` 对象中修改配置：

```javascript
const CONFIG = {
    // 交易设置
    targetChain: 'binance',      // 目标链
    token1: 'USDT',              // 第一个代币
    token2: 'KOGE',              // 第二个代币

    // 延迟设置（毫秒）
    waitAfterChoose: 1500,        // 点击 Choose 后等待
    waitAfterTokenSelect: 2000,   // 选择代币后等待
    waitBeforeConfirm: 5000,      // 点击 Confirm 前缓冲
    waitAfterConfirm: 3000,       // 点击 Confirm 后等待
    waitAfterTradeMin: 8000,      // 交易成功后最小等待
    waitAfterTradeMax: 10000,     // 交易成功后最大等待

    // 重试设置
    maxRetryConfirm: 20,          // Confirm 最大重试次数

    // 超时设置
    buttonLoadingTimeout: 30000,  // 按钮加载超时（毫秒）
};
```

### 支持的链

- `binance` (BNB)
- `solana`
- `ethereum`
- `optimism`
- `arbitrum`
- `polygon`
- `avalanche`
- `sonic`

## 使用方法

1. 访问 [TradeGenius](https://www.tradegenius.com)
2. 确保已登录钱包
3. 按 `Ctrl+S` 或点击右下角面板的 `Start` 按钮
4. 脚本自动开始交易循环

## 运行流程

```
1. 检查并关闭成功弹窗
   ↓
2. 检测 Choose 按钮
   ↓
3. 选择发送代币（余额最大）
   ↓
4. 选择接收代币（Saved 标签）
   ↓
5. 选择目标链
   ↓
6. 点击 MAX
   ↓
7. 等待缓冲 → 点击 Confirm
   ↓
8. 检测交易成功 → 关闭弹窗
   ↓
9. 随机等待后继续下一轮
```

## 注意事项

- **目前仅支持英文界面**
- 请确保钱包中有足够的代币余额
- 脚本会自动刷新页面当按钮加载超时
- 交易失败会自动重试
- 建议在测试网络先测试

## 免责声明

本脚本仅供学习交流使用，使用本脚本进行交易的风险由使用者自行承担。

## License

MIT
