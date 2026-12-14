---
title: 用了 nohup，PyTorch 分布式训练为什么还是会退出
slug: pytorch-nohup-sighup
date: 2026-12-01
category: 技术
description: 一次双卡 FSDP 训练退出的排查：PyTorch Elastic 可能重新接管 SIGHUP，nohup 与 setsid 解决的是不同层面的问题。
tags: [PyTorch, 分布式训练, Linux, 踩坑记录]
draft: false
---

今天排查一项双卡 FSDP 训练时，我发现训练早在几天前就已经停止了。

启动命令明明用了 `nohup`，也把输入输出重定向到了文件。按我原来的理解，断开 SSH 后，训练应该还能在后台继续运行。

但日志显示，启动器收到了 **`SIGHUP`**，随后关闭了两个训练进程。

问题在于：**`nohup` 设置的信号处理方式，可能被 PyTorch 分布式启动器重新覆盖。**

## nohup 的作用有一个前提

`SIGHUP` 最初与终端连接挂断有关。在远程操作中，终端或 shell 退出可能通过相关机制让进程收到这个信号。

常见的后台启动方式是：

```bash
nohup python train.py > train.log 2>&1 </dev/null &
```

这里几部分分别负责不同的事：

- `nohup`：让启动的程序继承“忽略 `SIGHUP`”的设置。
- `> train.log 2>&1`：将标准输出和错误输出写入日志。
- `</dev/null`：让标准输入脱离终端。
- `&`：让 shell 在后台运行命令。

关键是，**忽略信号是一项可以被程序修改的设置**。程序运行之后，仍然可以注册自己的 `SIGHUP` 处理器。

因此，`nohup` 能否达到预期，取决于启动后的程序是否保留了这项设置。

## PyTorch 分布式启动器可能重新接管 SIGHUP

这次训练的启动链路是：

```text
accelerate launch
    → PyTorch Elastic 启动器
        → 两个训练 worker
```

在相关版本和启动路径中，PyTorch Elastic 会为包括 `SIGHUP` 在内的信号注册处理器。收到信号后，启动器进入终止流程，关闭它管理的训练进程。[PyTorch Elastic 源码](https://github.com/pytorch/pytorch/blob/main/torch/distributed/elastic/multiprocessing/api.py)

于是，实际过程可能是：

1. `nohup` 将 `SIGHUP` 设置为忽略。
2. Elastic 启动后重新注册信号处理器，覆盖之前的设置。
3. 启动器随后收到 `SIGHUP`。
4. 启动器关闭 worker，训练结束。

这就解释了为什么命令写着 `nohup`，日志里仍然会出现因 `SIGHUP` 退出的记录。

**问题的关键是启动器的信号处理行为，而不是 GPU 数量。** 直接运行 `python train.py`，与通过 `torchrun` 或 `accelerate` 启动，处理信号的路径可能不同。即使用 `torchrun` 只启动一个 worker，也可能遇到类似情况。

## 收到了 SIGHUP，不等于已经查明是谁发送的

这次日志能确认的是：启动器收到了 `SIGHUP`，并关闭了两个 worker。

但它不能直接证明信号来自关闭 SSH，更不能仅凭时间接近，就断定是关闭远控窗口导致的。

关闭远控窗口、关闭远端终端、退出 SSH，是不同的动作。它们是否最终让训练收到信号，需要结合当时的进程关系和日志判断。

所以，这次排查解决了“为什么 `nohup` 没有挡住退出”的疑问，**信号的具体来源仍未确定**。

## setsid 改变的是进程与终端的关系

一种处理方式是在服务器上使用 `setsid`，让训练进入新的会话，而不继续依附原来的控制终端。[Linux `setsid` 手册](https://www.man7.org/linux/man-pages/man1/setsid.1.html)

例如，先把环境激活、工作目录和原有训练命令放进 `train.sh`，然后启动：

```bash
setsid -f bash ./train.sh \
    </dev/null >> train.log 2>&1
```

它与 `nohup` 的区别是：

| 工具 | 主要改变什么 |
|---|---|
| `nohup` | 启动时如何处理 `SIGHUP` |
| `setsid` | 进程所属的会话及其与控制终端的关系 |

`setsid` 不会阻止 Elastic 注册信号处理器。它解决的是原终端挂断影响训练的这条路径。

如果有人直接向启动器发送 `SIGHUP`，或者训练遭遇内存不足、程序异常、容器停止等问题，训练仍然可能退出。

需要交互查看和管理训练时，也可以使用服务器上的 `tmux`。集群已有作业调度系统时，则应使用对应的作业提交方式。

## 启动成功之后，还要验证断开连接

`setsid -f` 命令返回，只说明启动动作已经提交，不能证明训练初始化成功，也不能证明断开 SSH 后还能继续运行。

我会用下面的步骤验收：

1. 查看日志，确认模型初始化或检查点加载完成。
2. 确认训练步数已经增长。
3. 主动退出 SSH。
4. 重新连接，确认步数继续增长，并检查是否出现新的退出记录。

这次服务器上已经确认有 `setsid`，但新的启动方式还需要完成这项断线实测。

以后启动长时间训练，我会把**断开终端后仍能继续更新参数**作为启动验收的一部分。命令里有 `nohup`、进程暂时还在、GPU 有占用，都不足以单独证明这一点。
