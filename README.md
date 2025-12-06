# Boron - Compound 协议清算机器人

![License](https://img.shields.io/badge/license-MIT-blue.svg)

Boron 是一个用于 Compound 借贷协议的清算机器人 DApp，允许用户浏览不健康的账户并执行清算以获取利润。它结合了 React 前端 UI、自动化机器人系统和以太坊智能合约。

## 📖 目录

- [功能特性](#功能特性)
- [技术栈](#技术栈)
- [项目结构](#项目结构)
- [安装](#安装)
- [使用指南](#使用指南)
- [功能说明](#功能说明)
- [开发指南](#开发指南)
- [参考资料](#参考资料)

## ✨ 功能特性

### 账户监控
- **实时监控**：实时查询 Compound API 获取健康因子 < 1.0 的账户
- **详细信息**：显示账户的债务和抵押品头寸
- **智能排序**：按借款价值排序账户
- **分页浏览**：每页显示 100 个账户

### 清算分析
- **最大清算额计算**：基于 close_factor 计算可清算的最大金额
- **Gas 费用估算**：估算交易执行成本
- **利润预测**：计算预期利润（清算激励 - 偿还金额 - Gas 费用）
- **详细分解**：展示每个账户的债务和抵押品代币明细

### 数据可视化
- **时间序列图表**：每日清算收入趋势
- **直方图分布**：清算利润分布
- **排行榜**：按收入排名的前 10 名清算者和被清算者
- **事件历史**：详细的清算事件表格，包含时间戳

### 自动化机器人
- **后台处理**：基于 Web Worker 的后台执行
- **状态持久化**：使用 IndexedDB 保存机器人状态
- **生命周期管理**：唤醒 → 运行 → 休眠的完整生命周期
- **多机器人支持**：可扩展的架构支持多个机器人实例

### 智能合约交互
- **动态 Gas 估算**：使用 `estimateGas()` 进行精确估算
- **多币种支持**：支持 ETH 和 ERC20 代币偿还
- **激励计算**：自动计算 1.08 倍清算激励
- **抵押品收益计算**：准确计算可获得的抵押品数量

### 多网络支持
- 支持以太坊主网（Mainnet）
- 支持测试网络（Ropsten、Kovan、Rinkeby）
- 支持 Ganache 本地开发
- 基于环境的网络自动选择

## 🛠 技术栈

### 前端技术
- **React 16.8.6** - 使用类组件的 UI 库
- **Rimble UI** - 以太坊专用 UI 组件库
- **Plotly.js & react-plotly.js** - 数据可视化和图表
- **styled-components** - CSS-in-JS 样式方案
- **react-number-format** - 数字格式化工具
- **Classnames** - 动态 CSS 类管理

### 区块链 & Web3
- **web3.js 1.2.1** - 以太坊区块链交互
- **@openzeppelin/contracts-ethereum-package** - 标准智能合约库
- **@openzeppelin/upgrades** - 合约升级的代理模式
- **@openzeppelin/cli** - OpenZeppelin 命令行工具

### 开发与构建
- **Truffle** - 智能合约开发框架
- **OpenZeppelin SDK** - 合约编译和部署
- **react-app-rewired** - 无需 eject 的 CRA webpack 覆写
- **worker-plugin** - Web Worker 打包
- **comlink** - Web Worker RPC 库

### 数据存储
- **dexie** - 轻量级 IndexedDB 封装，用于机器人状态持久化

### 代码质量
- **ESLint** - JavaScript 代码检查
- **Prettier** - 代码格式化
- **Husky** - Git hooks 用于 pre-commit/pre-push
- **lint-staged** - 对暂存文件运行 linter
- **openzeppelin-test-helpers** - 智能合约测试工具
- **Chai** - 断言库

### 网络配置
- **truffle-hdwallet-provider** - HD 钱包提供者
- **Infura** - 以太坊 RPC 端点

## 📁 项目结构

```
boron/
├── contracts/                      # Solidity 智能合约
│   ├── Counter.sol                 # 演示可升级性的合约
│   └── Wallet.sol                  # ERC20 代币管理合约
├── client/                         # React 前端（Create React App）
│   ├── src/
│   │   ├── components/
│   │   │   ├── BotControlPanel/   # 机器人管理 UI + workers
│   │   │   ├── UnhealthyAccounts/ # 账户浏览器
│   │   │   ├── Liquidations/      # 分析仪表板
│   │   │   ├── Header/            # 导航栏
│   │   │   ├── Hero/              # 首页欢迎部分
│   │   │   ├── Web3Info/          # 钱包信息显示
│   │   │   └── Footer/            # 页脚
│   │   ├── abis/                  # Compound cToken ABI（8个市场）
│   │   ├── utils/
│   │   │   └── getWeb3.js         # Web3 初始化
│   │   ├── App.js                 # 主应用组件和路由
│   │   └── index.js               # React 入口
│   ├── public/                     # 静态资源
│   ├── config/                     # Webpack 配置
│   ├── config-overrides.js         # CRA webpack 自定义
│   └── package.json                # 前端依赖
├── test/                           # 智能合约测试
│   ├── counter.js                  # Counter 合约测试
│   └── wallet.js                   # Wallet 合约测试
├── migrations/                     # Truffle 迁移脚本
├── .openzeppelin/                  # OpenZeppelin SDK 配置
├── truffle-config.js               # Truffle 配置
├── package.json                    # 根依赖
└── solhint.json                    # Solidity 代码检查配置
```

## 📦 安装

### 前置要求

- Node.js (v12 或更高版本)
- npm 或 yarn
- MetaMask 浏览器扩展
- Git

### 安装步骤

1. **克隆仓库**
```bash
git clone https://github.com/hangyy/boron.git
cd boron
```

2. **安装根目录依赖**
```bash
npm install
```

3. **安装客户端依赖**
```bash
cd client
npm install
```

4. **增加 Node 内存限制（如果需要）**
```bash
export NODE_OPTIONS=--max_old_space_size=4096
```

5. **编译智能合约（可选）**
```bash
# 返回根目录
cd ..
npm run build-contracts
```

## 🚀 使用指南

### 启动开发服务器

```bash
cd client
npm start
```

应用将在 [http://localhost:3000](http://localhost:3000) 启动

### 构建生产版本

```bash
cd client
npm run build
```

### 运行测试

```bash
# 合约测试
npm test

# 前端测试
cd client
npm test
```

### 连接钱包

1. 确保已安装 MetaMask
2. 连接到所需网络（Mainnet、Ropsten、Kovan 或 Rinkeby）
3. 点击页面上的"Connect Wallet"按钮
4. 授权 MetaMask 连接

## 📘 功能说明

### 1. 浏览不健康账户（Browse Accounts）

查看 Compound 协议上所有健康因子 < 1.0 的账户：

- **账户地址**：可清算的借款人地址
- **债务信息**：显示所有借入资产及数量
- **抵押品信息**：显示所有抵押资产及数量
- **最大清算额**：基于协议规则可清算的最大金额
- **Gas 费用**：预估的交易执行成本（USD）
- **预期利润**：执行清算后的预期收益

### 2. 浏览清算历史（Browse Liquidations）

查看历史清算数据和统计：

- **每日收入图表**：时间序列折线图显示每日清算总收入
- **清算者排行榜**：按总收入排名的前 10 名清算者
- **被清算者排行榜**：被清算次数和金额最多的前 10 名借款人
- **利润分布**：清算事件利润的直方图分布
- **完整事件列表**：所有历史清算事件的详细表格

### 3. 管理机器人（Manage Bot）

控制自动化清算机器人：

- **初始化机器人**：创建和配置机器人实例
- **启动/停止**：控制机器人的运行状态
- **状态监控**：查看机器人当前状态和活动
- **后台执行**：机器人在 Web Worker 中运行，不阻塞 UI

### 核心机器人类型

#### AccountsBot
- 监控 Compound 协议账户
- 识别清算机会
- 计算利润并执行清算
- 使用 IndexedDB 持久化状态

## 👨‍💻 开发指南

### 主要组件

#### UnhealthyAccounts Component
- 位置：`client/src/components/UnhealthyAccounts/index.js`
- 功能：查询 Compound API，显示不健康账户
- 使用的 API：`https://api.compound.finance/api/v2/account`

#### Liquidations Component
- 位置：`client/src/components/Liquidations/index.js`
- 功能：从区块链获取历史清算事件并可视化
- 使用 Plotly.js 创建图表

#### BotControlPanel Component
- 位置：`client/src/components/BotControlPanel/index.js`
- 功能：管理机器人生命周期
- 集成 Web Worker 进行后台处理

### 智能合约

#### Counter.sol
演示合约升级功能的简单计数器合约：
```solidity
function increment() public
function decrement() public
```

#### Wallet.sol
ERC20 代币转账合约：
```solidity
function transferERC20(address to, address erc20Address, uint256 amount) public
```

### Web3 集成

Web3 初始化流程（`client/src/utils/getWeb3.js`）：
1. 检测 `window.ethereum`（现代 MetaMask）
2. 回退到 `window.web3`（旧版 MetaMask）
3. 本地开发使用 Ganache (localhost:8545)
4. 生产环境使用 Infura

### 添加新的 cToken 市场

要支持新的 Compound 市场：

1. 将 cToken ABI 文件添加到 `client/src/abis/`
2. 在相关组件中导入 ABI
3. 更新市场列表配置

### 代码风格

项目使用：
- ESLint 进行代码检查
- Prettier 进行代码格式化
- Husky 和 lint-staged 在提交时自动格式化

运行格式化：
```bash
cd client
npx prettier --write "src/**/*.js"
npx eslint --fix "src/**/*.js"
```

### 环境变量

创建 `.env` 文件用于配置：
```
REACT_APP_INFURA_KEY=your_infura_key
REACT_APP_NETWORK=mainnet
```

## 🔗 参考资料

### 官方文档
- [Compound Protocol 文档](https://compound.finance/docs)
- [Compound API](https://compound.finance/docs/api)
- [OpenZeppelin SDK](https://docs.openzeppelin.com/cli)
- [Truffle Suite](https://www.trufflesuite.com/docs)
- [Web3.js](https://web3js.readthedocs.io/)

### 教程
- [How to Build a Compound Liquidation Bot](https://blog.baowebdev.com/2019/11/how-to-build-a-compound-liquidation-bot/)
- [Using OpenZeppelin Tutorial Starter Kit](https://blog.baowebdev.com/2019/10/using-openzeppelin-tutorial-starter-kit/)

### Compound 协议资源
- [Compound Protocol GitHub](https://github.com/compound-finance/compound-protocol)
- [Compound Governance](https://compound.finance/governance)
- [cToken 合约地址](https://compound.finance/docs#networks)

## ⚠️ 免责声明

本项目仅供教育和研究目的。使用此机器人进行真实交易存在风险：

- **智能合约风险**：合约可能存在漏洞
- **市场风险**：价格波动可能导致亏损
- **Gas 费用**：交易成本可能超过利润
- **竞争风险**：其他机器人可能抢先执行清算
- **技术风险**：网络延迟、RPC 失败等

**请勿在未充分理解风险的情况下使用真实资金。**

## 📄 许可证

MIT License

Copyright (c) 2024

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 🤝 贡献

欢迎贡献！请随时提交 Pull Request。

对于重大更改，请先开启一个 issue 讨论您想要更改的内容。

## 📧 联系方式

如有问题或建议，请开启一个 [GitHub Issue](https://github.com/hangyy/boron/issues)。

---

**Happy Liquidating! 🚀**
