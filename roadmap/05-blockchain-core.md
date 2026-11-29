# 05 · 区块链原理与智能合约（第 8-13 月，主线 B）

**适用对象**：要转 Web3/链上基础设施，或想理解"链到底怎么跑"的工程师。
**记录时间**：2026-11-24
**一句话结论**：不要从"写合约"开始，要从"账本怎么达成共识"开始。否则你只会写 CRUD 式的合约，永远碰不到 infra、MEV、L2 这些高价值岗位。

> 合规前置：境内虚拟货币相关业务活动属于非法金融活动，代币发行融资被明确禁止。学习阶段**一律使用测试网**（Sepolia、Holesky、本地 Anvil），不要参与任何真实资金的项目。

---

## 学习路径（顺序不要乱）

```
密码学底座 → 比特币(UTXO/脚本/PoW) → 以太坊(账户/EVM/状态) → 共识
   → 智能合约(Solidity/Foundry) → 安全审计 → 扩容(L2) → (选修)零知识证明
```

---

## 模块 1 · 密码学底座（3 周）

不懂这些，后面全是黑箱。

- **哈希**：SHA-256、Keccak-256（注意：以太坊用的是 Keccak 而非标准 SHA3）、抗碰撞性、Merkle 树（为什么能证明"某笔交易在区块里"只需 log n 个哈希）
- **非对称加密**：椭圆曲线、**secp256k1**、私钥→公钥→地址（`keccak256(pubkey)[12:]`）、ECDSA 签名与可塑性（为何需要 EIP-2）
- **签名与恢复**：`ecrecover`、v/r/s、为什么签名能证明"我是地址主人"而无须暴露私钥
- **HD 钱包**：BIP32（派生路径）、BIP39（助记词）、BIP44（`m/44'/60'/0'/0/0`）；一个助记词派生无限地址的原理
- **其他**：对称加密（AES）、MAC、KDF（scrypt/PBKDF2/Argon2，钱包加密用）、MPC 与门限签名（机构托管方案）

**动手**：用 Go 的 `go-ethereum/crypto` 从私钥生成地址、对消息签名、用 `ecrecover` 验证；再用 BIP39 助记词派生 5 个地址，与 MetaMask 结果对齐（对齐不上说明路径错了）。

---

## 模块 2 · 比特币（3 周）

- **UTXO 模型**：没有"余额"，只有未花费输出；一笔交易的输入输出；找零
- **脚本**：栈式、非图灵完备、P2PKH/P2SH/SegWit 的脚本差异；为什么限制脚本能力
- **区块结构**：header（prev hash、merkle root、时间戳、难度、nonce）+ body；区块奖励与减半
- **PoW 与难度调整**：目标值、最长链规则、51% 攻击的成本估算、自私挖矿
- **隔离见证与 Taproot**：为什么能扩容、Schnorr 签名与 MAST
- **闪电网络**：状态通道、HTLC、路由——理解"链下扩容"的思路（对理解 L2 有帮助）

**动手**：用 `bitcoinjs-lib` 或 Go 的 `btcd` 库，构造一笔测试网交易（理解 UTXO 选择、手续费计算、找零），并手动解析一个真实区块的所有交易。

**读**：比特币白皮书（9 页，逐句读）；《Mastering Bitcoin》第 1-6 章。

---

## 模块 3 · 以太坊与 EVM（5 周）★

这是 Web3 工程的"操作系统原理"。

- **账户模型**：EOA vs 合约账户；nonce（防重放，也是并发控制）、balance、codeHash、storageRoot
- **交易生命周期**：签名 → 进 mempool → 打包 → 执行 → 收据（receipt）；失败也扣 gas
- **Gas 机制**：21000 基础费、calldata（零字节 4 gas / 非零 16 gas）、存储（SSTORE 20000 新增 / 5000 修改 / 退款）、**EIP-1559**（baseFee 销毁 + priorityFee 给矿工）、gas limit vs gas used
- **EVM 执行模型**：栈（1024 深度）、内存（按 32 字节付费扩展）、**存储（key-value，每槽 32 字节）**、程序计数器；opcode 分类（算术/环境/区块/内存/存储/控制流/日志）
- **状态树**：MPT（Merkle Patricia Trie）、stateRoot 如何保证全局状态一致、RLP 编码
- **日志与事件**：`LOG0-LOG4`、topic（indexed 参数）、为什么事件比存储便宜、为什么索引器靠事件
- **合约调用**：`CALL` / `STATICCALL` / `DELEGATECALL` / `CALLCODE` 的区别（**delegatecall 是代理模式与安全漏洞的共同来源**）
- **创建合约**：CREATE vs CREATE2（确定性地址， counterfactual 部署的基础）
- **自毁与 selfdestruct**：EIP-6780 之后语义已变

**动手（关键）**

1. 在 `evm.codes` 上逐条执行一段字节码，手算 gas
2. 用 Foundry 的 `vm.ffi`/trace 分析一笔复杂的 DeFi 交易：每个 internal call 的 gas 与 storage 变更
3. 手写一个最小 ERC20（不用 OpenZeppelin），部署到 Anvil，用 `cast` 调用每个方法，观察 storage slot 变化

**读**：以太坊白皮书；《Mastering Ethereum》第 1-8 章 + EVM 章节；`evm.codes` 全表。

---

## 模块 4 · 共识（2 周）

- **为什么需要共识**：异步/部分同步网络、FLP 不可能性（直觉即可）、拜占庭容错 3f+1
- **PoW**：概率最终性、分叉选择
- **PoS（以太坊）**：验证者质押、slot（12s）/epoch（32 slot）、**Casper FFG**（检查点最终性）+ **LMD-GHOST**（分叉选择）、惩罚（slashing）、提款
- **BFT 类**：PBFT（三阶段）、Tendermint（CometBFT）、HotStuff；与 Raft（崩溃容错，非拜占庭）的对比
- **共识 vs 执行 vs 数据可用性**：模块化区块链的分层思维（这是理解 L2/DA 层的前提）

---

## 模块 5 · 智能合约开发（5 周）

- **Solidity 0.8.x**：类型（`uint256` 默认、`address payable`、`bytes32`）、可见性、`modifier`、`receive`/`fallback`、`try/catch`、自定义 error（省 gas）
- **存储布局**：slot 打包（多个小类型共享一个 32 字节槽）、动态数组/映射的 slot 计算（`keccak256(key . slot)`）、`immutable`/`constant`
- **代币标准**：ERC20（含 approve 竞态）、ERC721、ERC1155、**ERC4626**（代币化金库，DeFi 乐高的标准接口）、ERC2612（permit 免 gas 授权）
- **模式**：Ownable/AccessControl、Pausable、ReentrancyGuard、**代理升级**（Transparent / UUPS / Beacon，EIP-1967 slot，存储冲突风险）
- **工具链**：**Foundry**（forge 测试、cast 交互、anvil 本地链、`vm.prank`/`vm.warp`/`vm.deal`、fork mainnet 测试）为主；Hardhat 用于需要 JS 生态时
- **测试**：单元测试 → **fuzz 测试**（随机输入）→ **invariant 测试**（不变量恒成立），Foundry 原生支持，这是"专业"与"业余"的分界线
- **Gas 优化**：打包存储、calldata vs memory、短路求值、`unchecked`（谨慎）、事件替代存储、自定义 error

**动手**：实现一个完整协议：ERC20 + 质押挖矿 + 治理（提案/投票/时间锁），全部配 fuzz 与 invariant 测试，覆盖率 > 90%。

---

## 模块 6 · 安全与审计（4 周）★ 最高性价比

> 一个能独立发现漏洞的工程师，在 Web3 的议价能力远高于一个只会写合约的。

**必学漏洞模式**

| 漏洞 | 本质 | 防护 |
|---|---|---|
| 重入（Reentrancy） | 外部调用前未更新状态 | Checks-Effects-Interactions + ReentrancyGuard |
| 预言机操纵 | 用可操纵的现货价当价格源 | TWAP、Chainlink、多源校验、偏差阈值 |
| 闪电贷攻击 | 无抵押借巨额资金在同一交易内操纵状态 | 不依赖单笔交易内可变的量 |
| 价格/精度问题 | 除法顺序、decimals 不一致、舍入方向 | 先乘后除、统一精度、向下取整对协议有利 |
| 签名重放 | 签名无 nonce/chainId/合约地址绑定 | EIP-712 + nonce + domain separator |
| 访问控制缺失 | 初始化函数可被抢跑、`onlyOwner` 漏写 | 初始化加锁、权限最小化、两阶段转移 |
| delegatecall 注入 | 代理调用恶意实现、存储冲突 | 严格升级流程 + 存储布局检查 |
| 抢跑/三明治 | mempool 可见 | 滑点保护、私有交易通道、commit-reveal |
| 拒绝服务 | 循环无上限、外部调用失败阻塞 | 分页、pull-over-push、gas 上限 |
| 舍入套利 | 反复存取套利 | 精度损失留存在协议侧 |

**训练方法（比看书有效 10 倍）**

1. **Ethernaut**（OpenZeppelin）全 30 关通关
2. **Damn Vulnerable DeFi** 全关（真实 DeFi 攻击场景复现）
3. **Capture the Ether** 基础题
4. 精读 3 份 Code4rena / Sherlock 的高危报告：不看结论，自己先找
5. 工具：`Slither`（静态分析）、`Echidna`/`Medusa`（fuzz）、`Mythril`（符号执行）、`Tenderly`（交易模拟与 debug）

**产出**：对某个真实开源协议（TVL 中等、代码 2000 行内）写一份完整审计报告：范围、方法论、发现（含严重等级）、PoC、修复建议。

---

## 模块 7 · 扩容与 L2（3 周）

- **Rollup 原理**：执行移到 L2，把交易数据/证明发回 L1
- **Optimistic Rollup**：fraud proof、7 天挑战期、为什么提款慢（Arbitrum/Optimism/Base）
- **ZK Rollup**：validity proof、即时最终性、证明成本（zkSync/StarkNet/Scroll/Linea）
- **数据可用性**：blob（EIP-4844）、DA 层（Celestia/EigenDA）、"DA 是 Rollup 的真正瓶颈"
- **其他路线**：状态通道、Plasma（已边缘化）、侧链、Validium
- **跨链**：桥的三种模式（锁定-铸造、流动性池、原生验证）、**桥是黑客提款机**（历史上损失最大的一类）

---

## 模块 8 · 零知识证明（选修，4 周+）

只在两个场景投入：做 ZK 基础设施，或做隐私/合规证明。

- 概念：完备性/可靠性/零知识、交互式→非交互式（Fiat-Shamir）、多项式承诺（KZG）
- 体系：**zk-SNARK**（Groth16：证明小、需 trusted setup；PLONK：通用 setup）、**zk-STARK**（无需 setup、证明大）
- 工程：`circom` + `snarkjs`（写电路、生成证明、链上验证）、`halo2`（Zcash 系）、`RISC Zero`/`zkVM`（用 Rust 写程序，自动生成证明）
- 现实：写电路是"另一种编程"，学习曲线陡，先做一个小电路（如"证明我知道 x 使 hash(x)=y"）

---

## 模块 9 · Go 工程师的独特切入点（2 周）

这是你相对纯合约开发者的差异化：

- **`go-ethereum` 源码**：`core/state`（StateDB）、`trie`（MPT 实现）、`core/txpool`（交易池排序与替换规则）、`p2p`（devp2p 协议）、`ethclient`（RPC 客户端）
- **合约绑定**：`abigen` 从 ABI 生成 Go 代码；用 Go 直接调合约、监听事件
- **自建节点**：`geth` / `reth`（Rust，性能更好）/ `erigon`（ archive 友好）；同步模式（full/snap/archive）、磁盘与带宽估算
- **RPC 层**：自建 vs Alchemy/Infura/QuickNode；批量请求、`eth_getLogs` 区间限制、限流与重试
- 这些能力直接对应"链上基础设施工程师"岗位

---

## 阶段产出

1. **一个完整 DApp**：合约（含测试）+ 前端（wagmi/viem）+ 事件索引，部署到 Sepolia，README 有架构图与演示 GIF
2. **Ethernaut + Damn Vulnerable DeFi 通关记录**（写清每关漏洞本质与修复）
3. **一份合约审计报告**（Markdown + PoC 代码）
4. **一篇笔记**：《手推一次 EVM 交易的 gas 消耗》，逐条 opcode 对账

---

## 资源

**书**

- 《Mastering Bitcoin》Antonopoulos —— 比特币圣经，前 6 章精读。
- 《Mastering Ethereum》Antonopoulos & Wood —— 以太坊全景，EVM 与合约部分反复看。
- 《Ethereum Yellow Paper》—— 不必全读，查 EVM 定义与 gas 表时用。
- 《Readings in Cryptography》/ Boneh 的密码学课程（Coursera）—— 想深入密码学时。

**文档 / 站点**

- `evm.codes` —— EVM opcode 交互式参考，**每天都会打开**。
- Solidity 官方文档（含 Security Considerations 章节，必读）。
- Foundry Book（`book.getfoundry.sh`）—— 工具链唯一权威。
- OpenZeppelin Contracts 源码 + 文档 —— 工业标准实现，读 ERC20/ERC4626/AccessControl 源码。
- Ethereum Improvement Proposals（EIPs）—— 读 EIP-20/721/1559/1967/4337/4844 原文，比任何二手解读准确。

**训练平台**

- Ethernaut（免费，合约安全入门）
- Damn Vulnerable DeFi（免费，DeFi 攻击实战）
- Paradigm CTF（历年题目，难度高，质量极高）
- Code4rena / Sherlock / Immunefi —— 读真实审计报告与漏洞赏金案例
- Cyfrin Updraft（免费系统课程）

**开源必读**

- `Uniswap/v2-core`、`v3-core`（AMM 数学与 tick 实现）
- `aave-v3-core`（利率模型、清算）
- `solady` / `solmate`（gas 极致优化的写法）
- `go-ethereum`（Go 工程师的入口）

---

## 常见误区

- **跳过原理直接写合约**：写着写着就不知道为什么 gas 高、为什么会被重入。
- **只会用 OpenZeppelin 拼装**：不理解 ERC4626 的舍入方向，就会写出可被套利的金库。
- **不写 fuzz/invariant 测试**：专业审计的第一句话就是"测试覆盖率与不变量是什么"。
- **在公链上做"业务系统"**：链适合"多方互不信任 + 需要公开可验证"的场景，不适合当数据库用（贵、慢）。
- **碰真实资金的项目**：技术没成熟前，任何"帮我发个币"的邀约都是坑，且境内违法。
