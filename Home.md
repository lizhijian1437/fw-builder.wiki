## 支持的各类模版

[common通用模版](./common通用模版)

[firmware固件制作模版](./firmware固件制作模版)

## 可使用的API

fw-build/scripts/base.sh 提供了基础工具接口

fw-build/scripts/parser.sh 提供了基础解析接口

fw-build/scripts/fbc.sh 提供了fw-build的配置接口 

fw-build/scripts/jshn.sh 提供了json的操作接口 

## 配置支持的格式

* 值配置

```
KEY := value
```

* 数组配置

```
ARRAY := [
  value1
  value2
  value3
]
```

* HOOK配置

```
HOOK := {
#!/bin/bash
echo "HelloWorld"
}
```

## 基础参数

TEMPLATE(必填)：在主配置文件中设置，选择使用哪个模版

DEPEND(非必填): 可在任意配置文件中设置，表示该节点依赖哪些其他节点

## 基础环境变量

FBAU_PROJECT: 项目目录

FBAU_CURRENT_NODE_PATH: 当前工作节点的目录(当节点工作时，工作目录也在该目录)

FBAU_CURRENT_NODE_NAME: 当前工作节点的名称

FBAU_CURRENT_NODE_BUILD: 当前节点输出目录

FBAU_BUILD_SCRIPT: build.sh脚本，支持嵌套构建
