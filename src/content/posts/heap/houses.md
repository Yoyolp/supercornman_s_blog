---
title: House系列以及总结
published: 2026-06-28
description: "House 系列以及总结"
tags: ["ctfwp", "heap"]
category: ctf
draft: True                  # 这个是 草稿，如果为 True 则最终无法显示
---

## house of spirit

漏洞成因
堆溢出写
适用范围
* 2.23—— 至今
### 利用原理

利用堆溢出，修改 chunk size，伪造出 fake chunk，然后通过堆的释放和排布，控制 fake chunk。house of spirit 的操作思路有很多，比如可以按如下操作进行利用：

* 申请 chunk A、chunk B、chunk C、chunk D
* 对 A 写操作的时候溢出，修改 B 的 size 域，使其能包括 chunk C
* 释放 B，然后把 B 申请回来，再释放 C，则可以通过读写 B 来控制 C 的内容

### 相关技巧
起初 house of spirit 主要是针对 fastbin，后来引入了 tcachebin 后，也可以使用 tcachebin 版本的 house of spirit。利用方法与 fastbin 场景下类似，注意好不同版本下的检查条件即可。
### 利用效果

* 劫持 fastbin/tcachebin 的 fd 之后，可以任意地址分配、任意地址读写



