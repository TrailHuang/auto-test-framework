# 自动化测试框架设计文档

**日期**: 2026-05-14
**作者**: Trae AI Assistant
**状态**: 已批准

## 概述

使用 Go 语言开发一个自动化测试框架，用于测试运行在 Linux 服务器上的一组二进制程序。这些程序的主要功能是加载 pcap 包、输出日志、接收策略配置等。

## 架构设计

```
┌─────────────────────────────────────────────────────────┐
│                    测试框架 (Go)                          │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────┐ │
│  │  测试用例    │  │  执行引擎    │  │  报告生成器    │ │
│  │  解析器     │→ │  (串行)      │→ │  (JUnit/HTML)  │ │
│  └─────────────┘  └──────────────┘  └────────────────┘ │
│                        │                                │
│  ┌─────────────────────┴─────────────────────────────┐ │
│  │              设备连接器                            │ │
│  ├──────────┬──────────┬──────────┬──────────────────┤ │
│  │ SSH 模块 │ SCP 模块 │ HTTP 模块│ Telnet 模块      │ │
│  └──────────┴──────────┴──────────┴──────────────────┘ │
└─────────────────────────────────────────────────────────┘
                          │
              ┌───────────┴───────────┐
              │   被测试 Linux 设备    │
              │  ┌─────────────────┐  │
              │  │ 二进制程序组    │  │
              │  │ (加载pcap/日志) │  │
              │  └─────────────────┘  │
              └───────────────────────┘
```

## 目录结构

```
tests/
├── setup.sh              # 根目录前置钩子（可选）
├── teardown.sh           # 根目录后置钩子（可选）
│
├── test_basic/           # 每个测试用例一个目录
│   ├── input/            # 输入文件夹：存放该测试需要的文件
│   │   ├── test.pcap
│   │   ├── policy.json
│   │   └── init.sh
│   ├── output/           # 输出文件夹：存放测试结果
│   │   └── (执行前清空)
│   └── case.yaml         # 测试用例定义
│
├── test_policy/
│   ├── input/
│   │   └── policy_v2.json
│   ├── output/
│   └── case.yaml
│
├── pcap_tests/           # 子组
│   ├── setup.sh
│   ├── teardown.sh
│   │
│   ├── test_load/
│   │   ├── input/
│   │   │   └── sample.pcap
│   │   ├── output/
│   │   └── case.yaml
│   │
│   └── test_reload/
│       ├── input/
│       │   ├── reload.pcap
│       │   └── reload.sh
│       ├── output/
│       └── case.yaml
```

## 测试用例格式

```yaml
# case.yaml
name: "PCAP加载基础测试"
description: "验证PCAP文件能被正确加载"

input_dir: "input"      # 默认值，可省略
output_dir: "output"    # 默认值，可省略

steps:
  - type: "scp_upload"
    local: "{{input_dir}}/test.pcap"
    remote: "/data/test.pcap"
  
  - type: "ssh"
    command: "/opt/bin/load_pcap /data/test.pcap"
    expect_exit_code: 0
  
  - type: "telnet"
    port: 9999
    commands:
      - "show pcap status"
    expect_contains:
      - "loaded"
  
  - type: "custom"
    command: "./tools/verify-log.sh --expected {{input_dir}}/expected.json --actual /var/log/target.log --report {{output_dir}}/result.json"
  
  - type: "scp_download"
    remote: "/var/log/target.log"
    local: "{{output_dir}}/target.log"
```

## 步骤类型

| 类型 | 说明 | 关键字段 |
|------|------|----------|
| `ssh` | 通过 SSH 执行命令 | `command`, `expect_exit_code`, `expect_contains` |
| `scp_upload` | 上传文件到设备 | `local`, `remote` |
| `scp_download` | 从设备下载文件 | `remote`, `local` |
| `http_post` | 发送 HTTP POST 请求 | `url`, `body_file`, `expect_status` |
| `telnet` | 通过 Telnet 查询设备状态 | `port`, `commands`, `expect_contains` |
| `custom` | 执行自定义命令 | `command`, `expect_exit_code` |

## 变量替换

| 变量 | 说明 | 示例值 |
|------|------|--------|
| `{{input_dir}}` | 当前测试的输入目录 | `/path/to/tests/pcap_tests/test_load/input` |
| `{{output_dir}}` | 当前测试的输出目录 | `/path/to/tests/pcap_tests/test_load/output` |
| `{{case_name}}` | 当前测试用例名称 | `test_load` |
| `{{device_ip}}` | 设备IP（从配置读取） | `192.168.1.100` |

## 执行流程

### 目录遍历

```
执行 tests/ 目录
  ↓
执行 tests/setup.sh（如果存在）
  ↓
执行 tests/test_basic/case.yaml
  ↓
执行 tests/test_policy/case.yaml
  ↓
进入 tests/pcap_tests/ 目录
  ↓
执行 tests/pcap_tests/setup.sh（如果存在）
  ↓
执行 tests/pcap_tests/test_load/case.yaml
  ↓
执行 tests/pcap_tests/test_reload/case.yaml
  ↓
执行 tests/pcap_tests/teardown.sh（如果存在）
  ↓
...（继续其他子目录）
  ↓
执行 tests/teardown.sh（如果存在）
```

### 单条测试执行

```
执行 case.yaml
  ↓
1. 解析 case.yaml
2. 确认 input_dir = 当前目录/input/
3. 确认 output_dir = 当前目录/output/
4. 清空 output_dir/ 目录
5. 验证 input_dir/ 目录存在
6. 执行 steps...
   - 步骤中 {{input_dir}} 替换为实际路径
   - 步骤中 {{output_dir}} 替换为实际路径
7. 收集测试结果到 output_dir/
8. 标记测试完成
```

## 执行控制

```bash
# 运行所有测试
./test-runner run --dir tests

# 运行指定测试用例
./test-runner run --dir tests --include test_basic,test_load

# 跳过指定测试
./test-runner run --dir tests --skip stress_tests,test_concurrent

# 运行指定目录
./test-runner run --dir tests/pcap_tests
```

## 设备配置

设备连接信息通过配置文件或命令行参数提供：

```yaml
# config.yaml
device:
  host: "192.168.1.100"
  
  ssh:
    port: 22
    user: "root"
    password: "password"    # 或使用 key
    key: "/path/to/key"     # SSH 私钥路径
    timeout: 30             # 连接超时（秒）
  
  scp:
    port: 22                # 默认与 SSH 相同
    user: "root"
    password: "password"
    key: "/path/to/key"
    timeout: 60             # 传输超时（秒）
    bandwidth_limit: 0      # 带宽限制（KB/s），0表示不限制
  
  telnet:
    port: 9999
    timeout: 10             # 连接超时（秒）
    prompt: "> "            # 命令提示符（用于判断命令执行完成）
    login_prompt: "login: " # 登录提示符（如果需要认证）
    password_prompt: "Password: "
  
  http:
    port: 8080
    base_url: ""            # 如果不设置，自动使用 http://{{device.host}}:{{http.port}}
    timeout: 30             # 请求超时（秒）
    headers: {}             # 自定义请求头
```

## 核心组件

### 1. 测试用例解析器 (parser)

- 解析 YAML 配置文件
- 构建测试用例树
- 处理变量替换

### 2. 执行引擎 (executor)

- 串行执行测试用例
- 支持分组和钩子
- 处理测试包含/跳过列表

### 3. 设备连接器 (connector)

- SSH 模块：执行远程命令
- SCP 模块：文件传输
- HTTP 模块：策略下发
- Telnet 模块：设备状态查询

### 4. 报告生成器 (reporter)

- 输出测试结果
- 支持 JUnit XML 格式
- 支持 HTML 报告
