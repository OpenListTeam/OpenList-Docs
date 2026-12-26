---
title:
  en: New Unicom Cloud Disk
  zh-CN: 新联通云盘
icon: iconfont icon-state
# This control sidebar order
top: 694
# A page can have multiple categories
categories:
  - guide
  - drivers
# A page can have multiple tags
tag:
  - Storage
  - Guide
  - '302'
# this page is sticky in article list
sticky: true
# this page will appear in starred articles
star: true
---

<!--@include: @/snippets/reverse-tip.md-->

## Get the credential { lang="en" }

## 获取账号凭据 { lang="zh-CN" }

::: en
This driver connects to the cloud disk embedded in the **China Unicom App (中国联通 App)**. It uses a different API from the `WoPan` / 中国联通云盘 driver (`pan.wo.cn`), so their tokens are **not** interchangeable.

The account consists of a `token_online` and an `appId`, both captured from the App, and is filled in as:

```text
token_online#appId
```

Steps to obtain them:

1. **Open your packet capture tool.** Configure it to capture the App's HTTPS traffic (such as mitmproxy, Charles or HttpCanary; only capture your own traffic and install the CA certificate as the tool requires).
2. **Log in to the China Unicom App.** Open the China Unicom App on your phone and log in, then open the cloud disk page once.
3. **Locate the target request.** Find the `POST /mobileService/onLine.htm` request — the host is `loginxhm.10010.com` on most versions (some App versions use `loginxx.10010.com`).
4. **Copy the required parameters.** In the request's **Form Data**, copy `token_online` and `appId` separately.
5. **Join and fill in.** Join them as `token_online#appId` and fill the result in the **Token** field.
:::

::: zh-CN
本驱动对接的是**中国联通 App 内嵌的联通云盘**，与 `沃盘 / 中国联通云盘` 驱动（`pan.wo.cn`）使用的不是同一套接口，两者的令牌**不能混用**。

账号由抓包得到的 `token_online` 和 `appId` 组成，填写格式为：

```text
token_online#appId
```

操作步骤：

1. **开启抓包工具**：打开并配置好抓包工具（如 mitmproxy、Charles、HttpCanary 等），准备抓取 App 的 HTTPS 请求；请只抓自己的流量，并按工具要求安装证书
2. **登录中国联通 App**：在手机上打开并正常登录「中国联通」App，再打开一次云盘页面
3. **定位目标请求**：找到 `POST /mobileService/onLine.htm` 请求，大多数版本域名为 `loginxhm.10010.com`（部分 App 版本为 `loginxx.10010.com`）
4. **复制所需参数**：在该请求的 **Form Data** 中，分别复制 `token_online` 和 `appId`
5. **拼接并填入**：按 `token_online#appId` 拼接，填入 **令牌（Token）** 一栏
:::

::: tip
::: en
- `#` is required and separates the two parts: `token_online` first, `appId` after it.
- If only `token_online` is filled in (without `#appId`), the driver falls back to a built-in default AppID. Filling in the `appId` captured from your own App is recommended.
- If you log out of the App, change the account password, or the token expires, the captured credential becomes invalid. Capture a new one.
- Keep the credential private — anyone holding it can access your cloud disk.
:::
::: zh-CN
- `#` 不能省略，前后顺序为 `token_online` 在前、`appId` 在后
- 如果只填 `token_online`（不写 `#appId`），驱动会使用内置的默认 AppID；建议还是填写自己 App 抓到的 `appId`
- 退出 App 登录、修改密码或令牌过期后，之前抓到的凭据会失效，需要重新抓包
- 请妥善保管凭据，泄露后他人可直接访问你的云盘
:::
:::

## Root folder ID { lang="en" }

## 根文件夹 ID { lang="zh-CN" }

::: en
Keep the default value `0`, which points to the root of the personal cloud. Normally there is no need to change it.
:::

::: zh-CN
保持默认值 `0` 即可，表示个人云根目录，一般无需修改。
:::

## Sort { lang="en" }

## 排序方式 { lang="zh-CN" }

::: en
Optional. Supported values:

| Value | Meaning |
| --- | --- |
| `default` | Cloud disk default order (default) |
| `name_asc` / `name_desc` | By file name, ascending / descending |
| `time_asc` / `time_desc` | By modification time, ascending / descending |
| `size_asc` / `size_desc` | By file size, ascending / descending |
:::

::: zh-CN
可选，支持以下取值：

| 取值 | 含义 |
| --- | --- |
| `default` | 云盘默认排序（默认） |
| `name_asc` / `name_desc` | 按文件名升序 / 降序 |
| `time_asc` / `time_desc` | 按修改时间升序 / 降序 |
| `size_asc` / `size_desc` | 按文件大小升序 / 降序 |
:::

## OpenList fill-in examples { lang="en" }

## OpenList 挂载填写示例 { lang="zh-CN" }

::: en
| Field | Value |
| --- | --- |
| Driver | 新联通云盘 |
| Token | `token_online#appId` captured from the China Unicom App |
| Root folder ID | `0` |
| Sort | `default` |

Supported operations: list, get file info, get direct download link, make directory, upload, rename, move, copy, delete, capacity query.
:::

::: zh-CN
| 字段 | 填写内容 |
| --- | --- |
| 驱动 | 新联通云盘 |
| 令牌（Token） | 从中国联通 App 抓包得到的 `token_online#appId` |
| 根文件夹 ID | `0` |
| 排序方式 | `default` |

支持的操作：列目录、获取文件信息、获取下载直链、新建目录、上传、重命名、移动、复制、删除、容量查询。
:::

## The default download method used { lang="en" }

## 默认使用的下载方式 { lang="zh-CN" }

::: en

```mermaid
---
title: Which download method is used by default?
---
flowchart TB
    style a1 fill:#bbf,stroke:#f66,stroke-width:2px,color:#fff
    style a2 fill:#ff7575,stroke:#333,stroke-width:4px
    subgraph ide1 [ ]
    a1
    end
    a1[302]:::someclass====|default|a2[user equipment]
    classDef someclass fill:#f96
    c1[local proxy]-.alternative.->a2[user equipment]
    b1[Download proxy URL]-.alternative.->a2[user equipment]
    click a1 "../drivers/common.html#webdav-policy"
    click b1 "../drivers/common.html#webdav-policy"
    click c1 "../drivers/common.html#webdav-policy"
```

:::
::: zh-CN

```mermaid
---
title: 默认使用的哪种下载方式？
---
flowchart TB
    style a1 fill:#bbf,stroke:#f66,stroke-width:2px,color:#fff
    style a2 fill:#ff7575,stroke:#333,stroke-width:4px
    subgraph ide1 [ ]
    a1
    end
    a1[302]:::someclass====|默认|a2[用户设备]
    classDef someclass fill:#f96
    c1[本机代理]-.备选.->a2[用户设备]
    b1[代理URL]-.备选.->a2[用户设备]
    click a1 "../drivers/common.html#webdav-策略"
    click b1 "../drivers/common.html#webdav-策略"
    click c1 "../drivers/common.html#webdav-策略"
```

:::
