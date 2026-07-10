# Build-Log-Week-1-Web3-Learning-Journey-
Week 1 build log

## Objective

从计算机基础较少的起点开始，了解 Web3 技术栈，完成第一个 Solidity 智能合约，并建立完整的 Web3 开发知识框架。

---

## Day 1 — Understanding Web3

### Topics

* Web2 与 Web3 的区别
* Blockchain 基础概念
* DeFi 基本原理
* NFT
* DAO
* 智能合约（Smart Contract）

### Outcome

理解了：

* 为什么区块链产品与传统互联网产品不同
* 智能合约如何替代传统服务器中的部分业务逻辑
* DeFi 的运行方式以及规则由代码执行的特点

---

## Day 2 — Development Environment

完成开发环境搭建：

* VS Code
* MetaMask
* Solidity
* Remix IDE

学习：

* 钱包地址
* 测试网络
* Gas Fee
* MetaMask 与智能合约交互

---

## Day 3 — First Solidity Contract

完成第一个 Check-In 智能合约。

功能：

* 用户每日签到
* 防止一天重复签到
* 查询累计签到次数
* 查询今日签到状态

学习内容：

* Contract
* Struct
* Mapping
* Event
* msg.sender
* block.timestamp
* require()

---

## Day 4 — Contract Deployment

学习：

* Compile
* Deploy
* Read Function
* Write Function

完成：

* MetaMask 部署智能合约
* 调用 Write Function
* 调用 Read Function

同时解决：

* Gas 不足
* MetaMask 网络配置
* 测试网 monad 测试币获取

---

## Day 5 — Code Review

学习 AI 生成代码后的人工检查流程。

重点检查：

* Business Logic
* Access Control
* State Storage
* Gas Consumption
* Security

开始理解：

"AI 能提高开发效率，但不能替代开发者进行代码审查。"

---

## Day 6 — GitHub Project Planning

整理项目：

* README
* Project Structure
* Repository Topics
* Documentation

规划：

Web3-CheckIn-DApp

包括：

* contracts
* frontend
* test
* scripts
* docs

---

## Day 7 — Understanding the Web3 Stack

建立完整技术架构：

User

↓

React Frontend

↓

ethers.js

↓

MetaMask

↓

Smart Contract

↓

Blockchain

进一步了解：

* Hardhat
* Foundry
* React
* ethers.js
* Smart Contract
* Backend
* Full Stack DApp

---

## Reflection

这一周最大的收获不是写出了一个智能合约，而是建立了对整个 Web3 开发流程的整体认识：

* 一个 DApp 如何从前端连接钱包
* 如何通过 ethers.js 调用智能合约
* 智能合约如何存储链上数据
* 如何逐步将一个 Solidity Demo 演进为完整项目

下一阶段目标：

1. 学习 Hardhat 工程化开发
2. 使用 React + ethers.js 构建前端
3. 完成完整 Check-In DApp
4. 学习 ERC20、NFT 与合约测试
5. 参与 Hackathon，完成第一个可展示的 Web3 项目
