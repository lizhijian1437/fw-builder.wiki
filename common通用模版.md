## 项目目录结构
```
.
├── fwb.n #主配置文件
└── nodes #节点目录
    ├── node1 #子节点
    │   └── fwb.n #子节点配置文件
    └── node2 #子节点
        └── fwb.n #子节点配置文件
```

## 模版使用方法

* fwb.n

```
TEMPLATE := common

DEPEND := [
    node1
    node2
]

TRACE := {
#!/bin/bash
if [ "$1" == "IN" ];then
    echo "${FBAU_CURRENT_NODE_NAME} IN"
elif [ "$1" == "OUT" ];then
    echo "${FBAU_CURRENT_NODE_NAME} OUT"
fi
}
```

* nodes/node1/fwb.n、nodes/node2/fwb.n

```
TRACE := {
#!/bin/bash
if [ "$1" == "IN" ];then
    echo "${FBAU_CURRENT_NODE_NAME} IN"
elif [ "$1" == "OUT" ];then
    echo "${FBAU_CURRENT_NODE_NAME} OUT"
fi
}
```

进入项目根目录，调用fw-build/build.sh

功能：使用common模版，主节点依赖node1、node2，每个节点执行会调用配置内的TRACE，其中IN是开始执行该节点时调用，OUT是依赖节点执行完成后调用。执行顺序'主节点(IN) -> node1(IN) -> node1(OUT) -> node2(IN) -> node2(OUT) ->主节点(OUT)