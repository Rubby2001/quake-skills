---
name: quake
description: 调用 360 Quake API 进行网络资产测绘查询，包括主机、服务、域名、证书等
metadata: { "copaw": { "emoji": "🌍" } }

---

# Quake 网络空间测绘

使用 360 Quake API 进行网络资产查询。需要在 MEMORY.md 中配置 API Key 后使用。

## 配置 API Key

首次使用前，需要在 `MEMORY.md` 中添加配置：

```markdown
## 工具设置

### Quake API
- **API Key**: your_quake_api_key_here
```

获取 API Key：登录 [Quake 控制台](https://quake.360.net/) → 个人中心 → API 管理

## 基础查询命令

### 标准查询（表格输出）

```bash
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"查询语句","size":20,"start":0}' | python3 -c "
import json, sys
data = json.load(sys.stdin)
print(f\"总数: {data['meta']['pagination']['total']} 条记录\\n\")
print(f\"{'IP:端口':<22} {'服务':<12} {'国家':<10} {'城市':<15} {'组织':<30}\")
print('-' * 100)
for item in data.get('data', []):
    ip_port = f\"{item.get('ip', '-')}:{item.get('port', '-')}\"
    service = item.get('service', {}).get('name', 'unknown') or 'unknown'
    loc = item.get('location', {})
    country = loc.get('country_cn', '-') or '-'
    city = loc.get('city_cn', '-') or '-'
    org = item.get('org', '-') or '-'
    print(f'{ip_port:<22} {service:<12} {country:<10} {city:<15} {org[:28]:<30}')
"
```

### 查看配额

```bash
curl -s "https://quake.360.net/api/v3/user/info" \
  -H "X-QuakeToken: YOUR_API_KEY" | python3 -c "
import json, sys
data = json.load(sys.stdin)
print(f\"剩余配额: {data.get('data', {}).get('remaining_quota', 'N/A')}\")
"
```

## 查询字段大全

### 网络基础字段

| 字段        | 说明       | 示例                              |
| ----------- | ---------- | --------------------------------- |
| `ip`        | IP 地址    | `ip:1.2.3.4`                      |
| `port`      | 端口号     | `port:443`                        |
| `transport` | 传输协议   | `transport:tcp` / `transport:udp` |
| `protocol`  | 应用层协议 | `protocol:http` / `protocol:ssh`  |
| `hostname`  | 主机名     | `hostname:www.example.com`        |
| `domain`    | 域名       | `domain:example.com`              |

### 服务识别字段

| 字段      | 说明     | 示例                                     |
| --------- | -------- | ---------------------------------------- |
| `service` | 服务名称 | `service:http` / `service:ssh`           |
| `app`     | 应用名称 | `app:nginx` / `app:apache` / `app:mysql` |
| `version` | 版本信息 | `version:1.18.0`                         |
| `os`      | 操作系统 | `os:linux` / `os:windows`                |

### HTTP/Web 字段

| 字段          | 说明         | 示例                     |
| ------------- | ------------ | ------------------------ |
| `title`       | 页面标题     | `title:"后台管理"`       |
| `body`        | 响应体内容   | `body:"password"`        |
| `header`      | HTTP 响应头  | `header:"Server: nginx"` |
| `server`      | 服务器标识   | `server:nginx`           |
| `status_code` | HTTP 状态码  | `status_code:200`        |
| `favicon`     | favicon hash | `favicon:"-123456789"`   |
| `cert`        | SSL 证书域名 | `cert:*.example.com`     |
| `ssl_version` | SSL/TLS 版本 | `ssl_version:tls1.2`     |

### 地理位置字段

| 字段         | 说明       | 示例                             |
| ------------ | ---------- | -------------------------------- |
| `country`    | 国家代码   | `country:cn` / `country:us`      |
| `country_cn` | 国家中文名 | `country_cn:中国`                |
| `city`       | 城市名     | `city:beijing` / `city:shanghai` |
| `city_cn`    | 城市中文名 | `city_cn:北京`                   |
| `asn`        | ASN 号     | `asn:4134`                       |
| `asname`     | ASN 名称   | `asname:CHINANET`                |
| `isp`        | 运营商     | `isp:China Telecom`              |

### 组织信息字段

| 字段    | 说明     | 示例             |
| ------- | -------- | ---------------- |
| `org`   | 组织名称 | `org:Google LLC` |
| `owner` | 所有者   | `owner:Alibaba`  |

### 时间字段

| 字段         | 说明     | 示例                     |
| ------------ | -------- | ------------------------ |
| `time`       | 扫描时间 | `time:"2024-01-01"`      |
| `updated_at` | 更新时间 | `updated_at:>2024-01-01` |

### 其他字段

| 字段            | 说明      | 示例                   |
| --------------- | --------- | ---------------------- |
| `response`      | 原始响应  | `response:"Welcome"`   |
| `response_hash` | 响应 hash | `response_hash:abc123` |
| `html_hash`     | HTML hash | `html_hash:def456`     |

## 常用查询示例

### 基础查询

```bash
# 搜索指定 IP
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"ip:1.2.3.4","size":20}'

# 搜索指定域名
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"domain:example.com","size":20}'

# 搜索开放特定端口的资产
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"port:3389","size":20}'

# 搜索特定应用
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"app:nginx","size":20}'
```

### 组合查询

```bash
# 域名 + 端口
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"domain:example.com && port:443","size":20}'

# 应用 + 国家
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"app:apache && country:us","size":20}'

# 标题 + 响应体
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"title:\"login\" && body:\"password\"","size":20}'

# 排除结果
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"app:nginx && !port:80","size":20}'

# OR 查询
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"port:80 || port:443 || port:8080","size":20}'
```

### 高级查询

```bash
# 证书域名查询
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"cert:*.example.com","size":20}'

# favicon 指纹查询
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"favicon:\"-123456789\"","size":20}'

# 响应体搜索
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"body:\"index of /\"","size":20}'

# 服务版本查询
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"service:ssh && version:openssh","size":20}'

# ASN 查询
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"asn:4134","size":20}'

# 运营商查询
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"isp:\"China Telecom\"","size":20}'

# 组织查询
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"org:Google","size":20}'

# 中国境内资产
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"country:cn","size":20}'

# 特定城市
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"city_cn:北京 && port:443","size":20}'
```

### 安全审计查询

```bash
# 暴露的数据库服务
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"(app:mysql || app:postgresql || app:mongodb) && !port:3306","size":20}'

# 暴露的管理后台
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"title:\"管理\" || title:\"admin\" || title:\"后台\"","size":20}'

# 暴露的远程桌面
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"port:3389 || port:5900 || port:5901","size":20}'

# 目录遍历漏洞
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"body:\"Index of /\"","size":20}'
```

## 输出格式化模板

### 简洁表格

```bash
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"YOUR_QUERY","size":20}' | python3 -c "
import json, sys
data = json.load(sys.stdin)
print(f\"总数: {data['meta']['pagination']['total']}\\n\")
for item in data.get('data', []):
    print(f\"{item.get('ip')}:{item.get('port')}\")
"
```

### 详细表格

```bash
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"YOUR_QUERY","size":20}' | python3 -c "
import json, sys
data = json.load(sys.stdin)
print(f\"总数: {data['meta']['pagination']['total']}\\n\")
print(f\"{'IP:端口':<22} {'服务':<15} {'国家':<8} {'城市':<12} {'组织':<25} {'主机名':<30}\")
print('-' * 120)
for item in data.get('data', []):
    ip = f\"{item.get('ip', '-')}:{item.get('port', '-')}\"
    svc = item.get('service', {}).get('name', '-') or '-'
    loc = item.get('location', {})
    country = loc.get('country_cn', '-') or '-'
    city = loc.get('city_cn', '-') or '-'
    org = (item.get('org') or '-')[:23]
    host = (item.get('hostname') or '-')[:28]
    print(f'{ip:<22} {svc:<15} {country:<8} {city:<12} {org:<25} {host:<30}')
"
```

### 导出 JSON

```bash
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"YOUR_QUERY","size":100}' > quake_result.json
```

### 导出 IP 列表

```bash
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"YOUR_QUERY","size":100}' | python3 -c "
import json, sys
data = json.load(sys.stdin)
for item in data.get('data', []):
    print(item.get('ip'))
" > ips.txt
```

### 导出 IP:端口 列表

```bash
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"YOUR_QUERY","size":100}' | python3 -c "
import json, sys
data = json.load(sys.stdin)
for item in data.get('data', []):
    print(f\"{item.get('ip')}:{item.get('port')}\")
" > targets.txt
```

## 返回数据结构

每条记录包含以下主要字段：

```json
{
  "ip": "1.2.3.4",
  "port": 443,
  "transport": "tcp",
  "hostname": "example.com",
  "org": "Example Inc.",
  "asn": 13335,
  "location": {
    "country_cn": "美国",
    "country_en": "United States",
    "country_code": "US",
    "city_cn": "洛杉矶",
    "city_en": "Los Angeles",
    "isp": "Cloudflare",
    "asname": "CLOUDFLARE"
  },
  "service": {
    "name": "http/ssl",
    "http": {
      "title": "Example Domain",
      "server": "nginx",
      "status_code": 200,
      "body": "...",
      "header": "..."
    }
  },
  "time": "2024-01-01T00:00:00.000Z"
}
```

## 完整API文档

### 接口请求Header设置

当用户取得API Key之后，需要在请求接口时，添加`X-QuakeToken: API Key`到**HTTP Header**即可。

针对**POST**请求，还需要指定请求包内容类型为JSON，即：添加`Content-Type: application/json`到请求**HTTP Header**即可。

> 接口请求示例 - CURL

```bash
curl -X POST -H "X-QuakeToken: d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx" -H "Content-Type: application/json" https://quake.360.net/api/v3/search/quake_service -d '{"query": "port: 443", "start": 0, "size": 10}'
```

 其中：

- `-X POST`：采用POST方式访问接口
- `-H "X-QuakeToken: {API Key}"`：添加X-QuakeToken到HTTP Header，其内容为用户的API Key
- `-H "Content-Type: application/json"`：当请求方式为POST时，须指定请求内容的类型为JSON
- `https://quake.360.net/api/v3/search/query_string/quake_service`：具体请求的接口网址
- `-d '{"query": "port: 443", "start": 0, "size": 10}'`：POST请求时，请求数据具体内容，以JSON的格式

> 接口请求示例 - Python

```python
import requests

headers = {
    "X-QuakeToken": "用户API Key"
}

data = {
    "query": "port: 443",
    "start": 0,
    "size": 10
}

response = requests.post(url="https://quake.360.net/api/v3/search/quake_service", headers=headers, json=data)
print(response.json())
```

### 接口返回统一数据格式

| 字段    | 类型   | 是否必须 | 备注         | 内容                                                         |
| ------- | ------ | -------- | ------------ | ------------------------------------------------------------ |
| code    | int    | Y        | 请求状态码   | 若为`0`，则请求成功，非`0`则请求失败                         |
| message | string | Y        | 请求信息     | 若请求状态码`code = 0`，则返回`Successful`；若`code != 0`，则返回相应的错误信息 |
| data    | object | N        | 具体数据字段 | 接口返回的所有数据都会在该字段里                             |
| meta    | object | N        | 额外信息字段 | 提供一些接口返回的额外信息，比如**分页信息**                 |

- 错误码列表

| Code  | 错误说明                                                     |
| ----- | ------------------------------------------------------------ |
| q3004 | 验证码验证错误                                               |
| q3005 | 访问已被限速，请输入验证码                                   |
| q3007 | 用户 A 积分不足，当前积分：B                                 |
| u3009 | 缺少 A 请求参数                                              |
| u3010 | A 参数应为 B 类型                                            |
| q3011 | 用户缺少必要权限，请联系管理员 [quake@360.cn](mailto:quake@360.cn) |
| q3015 | 查询语句解析错误：A                                          |
| q3017 | 暂不支持该字段查询。[A]                                      |

### 用户信息

- 接口地址：`/api/v3/user/info`
- 请求方式：**GET**
- 接口描述： 获取用户详情

##### 接口参数

  Headers

| 字段           | 类型 | 必填 | 示例                                | 备注            |
| -------------- | ---- | ---- | ----------------------------------- | --------------- |
| `X-QuakeToken` | str  | 是   | d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx | 用户API调用私钥 |

##### 使用范例

###### shell请求范例

```shell
curl -X GET "https://quake.360.net/api/v3/user/info" -H "X-QuakeToken: d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx"
```

##### 返回值范例

```json
{
  "code": 0,
  "message": "Successful",
  "data": {
    "id": "5ea7e45147bc09xxxxxxxxcb",
    "user": {
      "id": "5ea7e45147bc09xxxxxxxxc8",
      "username": "xxxxxxx",
      "fullname": "XX",
      "email": "xxxxxx@360.cn"
    },
    "baned": false,
    "ban_status": "使用中",
    "credit": 5000,
    "persistent_credit": 1000,
    "token": "xxxx-xxxx",
    "mobile_phone": "",
    "source": "quake",
    "privacy_log": {
      "status": false,
      "time": null
    },
    "enterprise_information": {
      "name": null,
      "email": null,
      "status": "未认证"
    },
    "personal_information_status": false,
    "role": [
      {
        "fullname": "注册用户",
        "priority": 4,
        "credit": 3000
      }
    ]
  },
  "meta": {}
}
```

### 服务数据接口

#### 服务数据接口列表

| 接口名                 | 请求地址                                 |
| ---------------------- | ---------------------------------------- |
| `获取服务数据筛选字段` | `/api/v3/filterable/field/quake_service` |
| `服务数据实时查询`     | `/api/v3/search/quake_service`           |
| `服务数据深度查询`     | `/api/v3/scroll/quake_service`           |
| `获取聚合数据筛选字段` | `/api/v3/aggregation/quake_service`      |
| `聚合信息查询`         | `/api/v3/aggregation/quake_service`      |

------

#### 服务数据接口详细说明

#### 获取服务数据筛选字段接口

- 接口地址：`/api/v3/filterable/field/quake_service`
- 请求方式：**GET**

##### 使用范例

###### shell请求范例

```shell
curl -X GET "https://quake.360.net/api/v3/filterable/field/quake_service" -H "X-QuakeToken: d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx"
```

###### 接口返回范例

```json
{
    "code": 0,
    "message": "Successful.",
    "data": [
        "components.product_level",
        "components.product_catalog",
        "location.country_cn",
        "domain",
        "service.http.favicon.hash",
        "service.http.host",
        "components.product_vendor",
        "location.city_en",
        "service.http.title",
        "service.name",
        "time",
        "location.isp",
        "transport",
        "location.province_en",
        "components.product_name_cn",
        "asn",
        "location.city_cn",
        "location.province_cn",
        "service.http.status_code",
        "service.http.infomation.mail",
        "org",
        "service.http.icp.main_licence.unit",
        "location.district_cn",
        "service.cert",
        "service.http.server",
        "hostname",
        "service.http.body",
        "components.product_type",
        "location.district_en",
        "service.http.favicon.data",
        "ip",
        "service.http.icp.licence",
        "components.version",
        "location.country_en",
        "port",
        "service.response",
    ],
    "meta": {},
}
```

------

#### 服务数据实时查询接口

- 接口地址：`/api/v3/search/quake_service`
- 请求方式：**POST**
- 该接口仅适用小批量的数据查询，若存在**深度翻页**查询需求（即**一次性查询10W数据**），请移步下面的**深度查询接口**。

##### 接口参数

| 字段           | 类型      | 必填 | 默认值  | 备注                                                         |
| -------------- | --------- | ---- | ------- | ------------------------------------------------------------ |
| `query`        | str       | 是   | `*`     | 查询语句                                                     |
| `rule`         | str       | 否   | 无      | 类型为IP列表的服务数据收藏名称                               |
| `ip_list`      | List[str] | 否   | 无      | IP列表                                                       |
| `start`        | int       | 否   | `0`     | 返回结果的下标切片位置                                       |
| `size`         | int       | 否   | `10`    | 返回结果的切片长度                                           |
| `ignore_cache` | bool      | 否   | `false` | 是否忽略缓存                                                 |
| `start_time`   | str       | 否   | 无      | 查询起始时间，接受`2020-10-14 00:00:00`格式的数据，时区为`UTC` |
| `end_time`     | str       | 否   | 无      | 查询截止时间，接受`2020-10-14 00:00:00`格式的数据，时区为`UTC` |
| `include`      | List(str) | 否   | 无      | 包含字段                                                     |
| `exclude`      | List(str) | 否   | 无      | 排除字段                                                     |
| `latest`       | bool      | 否   | `true`  | 是否使用最新数据                                             |
| `shortcuts`    | list(str) | 否   | 无      | 对应web页面里的  过滤无效请求   排除蜜罐  排除CDN （最新值请从WEB的url里获取） |

##### 使用范例

###### shell请求范例

```shell
curl --location 'https://quake.360.net/api/v3/search/quake_service' \
--header 'X-QuakeToken: xxxxxx' \
--header 'Content-Type: application/json' \
--data '{
    "query": " country:\"china\"",
    "start": 0,
    "size": 10,
    "ignore_cache": "False",
    "latest": "True",
    "shortcuts": [
        "610ce2adb1a2e3e1632e67b1"
    ]
}'
```

###### 返回值范例

```json
{
  "code": 0,
  "message": "Successful.",
  "data": [
      // 返回数据
  ],
  "meta": {
    "pagination": {
      "count": 1,
      "page_index": 1,
      "page_size": 1,
      "total": 68184
    }
  }
}
```

------

#### 服务数据深度查询接口

- 接口地址：`/api/v3/scroll/quake_service`
- 请求方式：**POST**

##### 接口参数

| 字段            | 类型      | 必填 | 默认值  | 备注                                                         |
| --------------- | --------- | ---- | ------- | ------------------------------------------------------------ |
| `pagination_id` | str       | 否   | 无      | 分页`id`，指定分页`id`能够获取更多分页数据，分页`id`过期时间为**5分钟** |
| `query`         | str       | 是   | `*`     | 查询语句                                                     |
| `rule`          | str       | 否   | 无      | 类型为IP列表的服务数据收藏名称                               |
| `ip_list`       | List[str] | 否   | 无      | IP列表                                                       |
| `size`          | int       | 否   | `10`    | 单次分页大小，分页大小越大，请求时间越长                     |
| `ignore_cache`  | bool      | 否   | `false` | 是否忽略缓存                                                 |
| `start_time`    | str       | 否   | 无      | 查询起始时间，接受`2020-10-14 00:00:00`格式的数据，时区为`UTC` |
| `end_time`      | str       | 否   | 无      | 查询截止时间，接受`2020-10-14 00:00:00`格式的数据，时区为`UTC` |
| `include`       | List(str) | 否   | 无      | 包含字段                                                     |
| `exclude`       | List(str) | 否   | 无      | 排除字段                                                     |
| `latest`        | bool      | 否   | `true`  | 是否使用最新数据                                             |

**include 和 exclude参数，可传参字段从获取可筛选服务字段接口获取**

##### 使用方法

1. 不指定`pagination_id`，发送第一个请求`request 1`
2. 第一个请求的返回包`response 1`中，`data`字段为返回的**查询数据**，`meta.pagination_id`字段为**该查询的分页id**
3. 第二次发送同样的请求，并指定`pagination_id`为第一次请求中的`pagination_id`（注意：除`pagination_id`外的其他查询参数不能更改）
4. 第二次请求返回值包含**第二页的查询数据**
5. 循环使用`pagination_id`发送更多请求，获取更多页的**查询数据**
6. 当`pagination_id`不变且`data`列表为空时,则代表翻到最后一页

##### 使用范例

###### 第一次请求shell范例

```shell
curl -X POST "https://quake.360.net/api/v3/scroll/quake_service" -H "X-QuakeToken: d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx" -H "Content-Type: application/json" -d '{
    "query": "service: http",
    "size": 1,
    "ignore_cache": false,
    "start_time": "2021-01-07 00:13:14",
    "end_time": "2021-05-20 01:13:14"
}'
```

###### 第一次返回值

```json
{
  "code": 0,
  "message": "Successful.",
  "data": [
    // 返回数据
  ],
  "meta": {
    "total": {"value": 8078638343, "relation": "eq"},
    "pagination_id": "66c5937994f2d3e429523da4",
    }
}
```

###### 第N次请求shell范例

```shell
curl -X GET "https://quake.360.net/api/v3/scroll/quake_service" -H "X-QuakeToken: d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx" -H "Content-Type: application/json" -d '{
    "query": "service: http",
    "pagination_id": "66c5937994f2d3e429523da4",
    "size": 1,
    "ignore_cache": false,
    "start_time": "2021-01-07 00:13:14",
    "end_time": "2021-05-20 01:13:14"
}' 
```

###### 第N次返回值

```json
{
  "code": 0,
  "message": "Successful.",
  "data": [
    // 返回数据
  ],
  "meta": {
    "total": {"value": 8078638343, "relation": "eq"},
    "pagination_id": "66c5937994f2d3e429523da4",
    }
}
```

------

#### 获取聚合数据筛选字段接口

- 接口地址：`/api/v3/aggregation/quake_service`
- 请求方式：**GET**

##### 使用范例

###### shell请求范例

```shell
curl -X GET "https://quake.360.net/api/v3/aggregation/quake_service" -H "X-QuakeToken: d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx"
```

###### 接口返回范例

```json
{
    "code": 0,
    "message": "Successful.",
    "data": [
        "ip",
        "port",
        "service",
        "product",
        "os",
        "asn",
        "org",
        "title",
        "server",
        "app",
        "catalog",
        "type",
        "level",
        "vendor",
        "isp",
        "status_code",
        "powered_by",
        "meta_keywords",
        "page_type",
        "icp",
        "app_and_version",
        "service_and_version",
        "unique_ip",
        "unique_domain",
        "unique_port",
        "unique_product",
        "unique_asn",
        "unique_org",
        "unique_isp",
        "unique_title",
        "unique_server",
        "unique_app",
        "unique_catalog",
        "unique_type",
        "unique_level",
        "unique_vendor",
        "unique_country",
        "unique_province",
        "unique_city",
        "province",
        "province_cn",
        "country",
        "country_cn",
        "country_code",
        "city",
        "city_cn",
        "district",
        "district_cn",
        "province_of_china",
    ],
    "meta": {},
}
```

------

#### 服务聚合数据查询接口

- 接口地址：`/api/v3/aggregation/quake_service`
- 请求方式：**POST**

##### 接口参数

| 字段               | 类型      | 必填 | 默认值  | 备注                                                         |
| ------------------ | --------- | ---- | ------- | ------------------------------------------------------------ |
| `query`            | str       | 是   | `*`     | 查询语句（支持的字段为**获取聚合数据筛选字段接口**返回的字段） |
| `rule`             | str       | 否   | 无      | 类型为IP列表的服务数据收藏名称                               |
| `ip_list`          | List[str] | 否   | 无      | IP列表                                                       |
| `size`             | int       | 否   | `5`     | 每项聚合数据的个数，聚合数量越大，请求响应时间越长，最大聚合数量1w |
| `ignore_cache`     | bool      | 否   | `false` | 是否忽略缓存                                                 |
| `aggregation_list` | List[str] | 是   | 无      | 需要获取的聚合名称列表  [注：最多仅支持聚合两个字段]         |
| `start_time`       | str       | 否   | 无      | 查询起始时间，接受`2020-10-14 00:00:00`格式的数据，时区为`UTC` |
| `end_time`         | str       | 否   | 无      | 查询截止时间，接受`2020-10-14 00:00:00`格式的数据，时区为`UTC` |
| `latest`           | bool      | 否   | `true`  | 是否使用最新数据                                             |

##### 使用范例

###### shell请求范例

```shell
curl -X POST "https://quake.360.net/api/v3/aggregation/quake_service" -H "X-QuakeToken: d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx" -H "Content-Type: application/json" -d '{
 "query": "country: China",
    "size": 1,
    "ignore_cache": false,
    "aggregation_list": ["service"],
 "start_time": "2021-01-07 00:13:14",
 "end_time": "2021-05-20 01:13:14"
}'
```

###### 接口返回范例

```json
{
    "code": 0,
    "message": "Successful.",
    "data": {"service": [{"key": "http", "doc_count": 137128183}]},
    "meta": {},
}
```

### 主机数据接口列表

| 接口名                 | 请求地址                              |
| ---------------------- | ------------------------------------- |
| `获取主机数据筛选字段` | `/api/v3/filterable/field/quake_host` |
| `主机数据实时查询`     | `/api/v3/search/quake_host`           |
| `主机数据深度查询`     | `/api/v3/scroll/quake_host`           |
| `获取聚合数据筛选字段` | `/api/v3/aggregation/quake_host`      |
| `聚合数据查询`         | `/api/v3/aggregation/quake_host`      |

------

### 主机数据接口

#### 获取主机数据筛选字段接口

- 接口地址：`/api/v3/filterable/field/quake_host`
- 请求方式：**GET**

##### 使用范例

###### shell请求范例

```shell
curl -X GET "https://quake.360.net/api/v3/filterable/field/quake_host" -H "X-QuakeToken: d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx"
```

###### 接口返回范例

```json
{
    "code": 0,
    "message": "Successful.",
    "data": [
        "location.owner",
        "location.street_cn",
        "location.country_cn",
        "org",
        "hostname",
        "ip",
        "time",
        "location.gps",
        "location.province_en",
        "location.province_cn",
        "location.street_en",
        "location.city_cn",
        "location.country_en",
        "asn",
        "location.city_en",
    ],
    "meta": {},
}
```

#### 主机数据实时查询接口

- 接口地址：`/api/v3/search/quake_host`
- 请求方式：**POST**
- 该接口仅适用小批量的数据查询，若存在**深度翻页**查询需求（即**一次性查询10W数据**），请移步下面的**深度查询接口**。

##### 接口参数

| 字段           | 类型      | 必填 | 默认值  | 备注                                                         |
| -------------- | --------- | ---- | ------- | ------------------------------------------------------------ |
| `query`        | str       | 是   | `*`     | 查询语句                                                     |
| `rule`         | str       | 否   | 无      | 类型为IP列表的主机数据收藏名称                               |
| `ip_list`      | List[str] | 否   | 无      | IP列表                                                       |
| `start`        | int       | 否   | `0`     | 返回结果的下标切片位置                                       |
| `size`         | int       | 否   | `10`    | 返回结果的切片长度                                           |
| `ignore_cache` | bool      | 否   | `false` | 是否忽略缓存                                                 |
| `start_time`   | str       | 否   | 无      | 查询起始时间，接受`2020-10-14 00:00:00`格式的数据，时区为`UTC` |
| `end_time`     | str       | 否   | 无      | 查询截止时间，接受`2020-10-14 00:00:00`格式的数据，时区为`UTC` |
| `include`      | List(str) | 否   | 无      | 包含字段                                                     |
| `exclude`      | List(str) | 否   | 无      | 排除字段                                                     |

**仅付费用户能够指定查询时间，非付费用户默认仅查询`近一年`的数据**
**include 和 exclude参数，可传参字段从获取可筛选主机字段接口获取**

##### 使用范例

###### shell请求范例

```shell
curl -X POST "https://quake.360.net/api/v3/search/quake_host" -H "X-QuakeToken: d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx" -H "Content-Type: application/json" -d '{
  "query": "service: http",
     "start": 20,
     "size": 1,
     "ignore_cache": false,
  "start_time": "2024-01-01 00:00:00",
  "end_time": "2024-02-01 00:00:00"
}'
```

###### 返回值范例

```json
{
    "code": 0,
    "message": "Successful.",
    "data": [
        {
            "hostname": "",
            "org": "China Mobile",
            "ip": "112.0.219.38",
            "os_version": None,
            "os_name": None,
            "location": {
                "owner": "",
                "province_cn": "江苏省",
                "isp": "中国移动",
                "province_en": "Jiangsu",
                "country_en": "China",
                "district_cn": "连云区",
                "gps": [119.298029, 34.670621],
                "street_cn": "",
                "city_en": "Lianyungang City",
                "district_en": "Lianyun District",
                "country_cn": "中国",
                "street_en": "",
                "city_cn": "连云港市",
                "country_code": "CN",
                "asname": "CMNET-Jiangsu-AP",
                "scene_cn": "家庭宽带",
                "scene_en": "Home Broadband",
                "radius": 11.2018,
            },
            "is_ipv6": False,
            "services": [
                {
                    "product": None,
                    "components": None,
                    "port": 8084,
                    "service_id": "8148ec2fe6ce51ca8e6198ef1311759c",
                    "name": "http",
                    "cert": "",
                    "transport": "tcp",
                    "time": "2024-01-31T23:59:48.886Z",
                    "version": "",
                    "tags": None,
                }
            ],
            "time": "2024-01-31T23:59:48.886Z",
            "asn": 56046,
            "id": "112.0.219.38",
        }
    ],
    "meta": {
        "pagination": {"count": 1, "page_index": 21, "page_size": 1, "total": 5050001}
    },
}
```

------

#### 主机数据深度查询接口

- 接口地址：`/api/v3/scroll/quake_host`
- 请求方式：**POST**

##### 接口参数

| 字段            | 类型      | 必填 | 默认值  | 备注                                                         |
| --------------- | --------- | ---- | ------- | ------------------------------------------------------------ |
| `pagination_id` | str       | 否   | 无      | 分页`id`，指定分页`id`能够获取更多分页数据，分页`id`过期时间为**5分钟** |
| `query`         | str       | 是   | `*`     | 查询语句                                                     |
| `rule`          | str       | 否   | 无      | 类型为IP列表的主机数据收藏名称                               |
| `ip_list`       | List[str] | 否   | 无      | IP列表                                                       |
| `size`          | int       | 否   | `10`    | 单次分页大小，分页大小越大，请求时间越长                     |
| `ignore_cache`  | bool      | 否   | `false` | 是否忽略缓存                                                 |
| `start_time`    | str       | 否   | 无      | 查询起始时间，接受`2020-10-14 00:00:00`格式的数据，时区为`UTC` |
| `end_time`      | str       | 否   | 无      | 查询截止时间，接受`2020-10-14 00:00:00`格式的数据，时区为`UTC` |
| `include`       | List(str) | 否   | 无      | 包含字段                                                     |
| `exclude`       | List(str) | 否   | 无      | 排除字段                                                     |

**include 和 exclude参数，可传参字段从获取可筛选主机字段接口获取**

##### 使用方法

1. 不指定`pagination_id`，发送第一个请求`request 1`
2. 第一个请求的返回包`response 1`中，`data`字段为返回的**查询数据**，`meta.pagination_id`字段为**该查询的分页id**
3. 第二次发送同样的请求，并指定`pagination_id`为第一次请求中的`pagination_id`（注意：除`pagination_id`外的其他查询参数不能更改）
4. 第二次请求返回值包含**第二页的查询数据**
5. 循环使用`pagination_id`发送更多请求，获取更多页的**查询数据**
6. 当`pagination_id`为`None`且`data`列表为空时,则代表翻到最后一页

##### 使用范例

###### 第一次请求shell范例

```shell
curl -X POST "https://quake.360.net/api/v3/scroll/quake_host" -H "X-QuakeToken: d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx" -H "Content-Type: application/json" -d '{
    "query": "service: http",
    "size": 1,
    "ignore_cache": false,
    "start_time": "2021-01-07 00:13:14",
    "end_time": "2021-05-20 01:13:14"
}'
```

###### 第一次返回值

```json
{
    "code": 0,
    "message": "Successful.",
    "data": [
        {
            "hostname": "c-73-232-139-235.hsd1.tx.comcast.net",
            "org": "Comcast Cable Communications, LLC",
            "ip": "73.232.139.235",
            "os_version": "",
            "os_name": "",
            "location": {
                "owner": "",
                "province_cn": "德克萨斯州",
                "province_en": "Texas",
                "isp": "comcast.com",
                "country_en": "United States",
                "district_cn": "",
                "gps": [-95.369803, 29.760427],
                "street_cn": "",
                "city_en": "Houston",
                "district_en": "",
                "country_cn": "美国",
                "street_en": "",
                "city_cn": "休斯顿",
                "country_code": "US",
                "radius": 0.0,
            },
            "is_ipv6": False,
            "services": [
                {
                    "product": "",
                    "components": [
                        {
                            "product_level": "硬件设备层",
                            "product_type": ["视频监控与摄像头"],
                            "product_vendor": "Hikvision杭州海康威视数字技术股份有限公司",
                            "product_name_cn": "Hikvision海康威视网络摄像头",
                            "product_name_en": "Hikvision-camera-weblogin",
                            "id": "5edf0cff50caf815c6bffd0a",
                            "version": "",
                            "product_catalog": ["IoT物联网"],
                        }
                    ],
                    "port": 81,
                    "service_id": "60a5b7a8250e459f958946bb",
                    "name": "http",
                    "transport": "tcp",
                    "time": "2021-05-20T01:13:12.842Z",
                    "version": "",
                    "tags": [],
                }
            ],
            "time": "2021-05-20T01:13:12.842Z",
            "asn": 7922,
            "id": "73.232.139.235",
        }
    ],
    "meta": {"total": 11547482, "pagination_id": "66c594ed89004a19c1955a8c"},
}
```

###### 第N次请求shell范例

```shell
> curl -X GET "https://quake.360.net/api/v3/scroll/quake_host" -H "X-QuakeToken: d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx" -H "Content-Type: application/json" -d '{
    "query": "service: http",
    "pagination_id": "66c594ed89004a19c1955a8c",
    "size": 1,
    "ignore_cache": false,
    "start_time": "2021-01-07 00:13:14",
    "end_time": "2021-05-20 01:13:14"
}'
```

###### 第N次返回值

```json
{
  "code": 0,
  "message": "Successful.",
  "data": [
    // 返回数据
  ],
  "meta": {"total": 11547482, "pagination_id": "66c594ed89004a19c1955a8c"}
}
```

------

#### 获取聚合数据筛选字段接口

- 接口地址：`/api/v3/aggregation/quake_host`
- 请求方式：**GET**

##### 使用案例

###### shell请求范例

```shell
curl -X GET "https://quake.360.net/api/v3/aggregation/quake_host" -H "X-QuakeToken: d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx"
```

###### 接口返回范例

```json
{
    "code": 0,
    "message": "Successful.",
    "data": [
        "ip",
        "port",
        "service",
        "product",
        "os",
        "asn",
        "org",
        "isp",
        "province",
        "province_cn",
        "country",
        "country_cn",
        "country_code",
        "city",
        "city_cn",
        "district",
        "district_cn",
        "province_of_china",
    ],
    "meta": {},
}
```

------

#### 主机聚合数据查询接口

- 接口地址：`/api/v3/aggregation/quake_host`
- 请求方式：**POST**

##### 接口参数

| 字段               | 类型      | 必填 | 默认值  | 备注                                                         |
| ------------------ | --------- | ---- | ------- | ------------------------------------------------------------ |
| `query`            | str       | 是   | `*`     | 查询语句                                                     |
| `rule`             | str       | 否   | 无      | 类型为IP列表的主机数据收藏名称                               |
| `ip_list`          | List[str] | 否   | 无      | IP列表                                                       |
| `size`             | int       | 否   | `5`     | 每项聚合数据的个数，聚合数量越大，请求响应时间越长，最大聚合数量1w |
| `ignore_cache`     | bool      | 否   | `false` | 是否忽略缓存                                                 |
| `aggregation_list` | List[str] | 是   | 无      | 需要获取的聚合名称列表    [注：最多仅支持聚合两个字段]       |
| `start_time`       | int       | 否   | 无      | 查询起始时间，接受`2020-10-14 00:00:00`格式的数据，时区为`UTC` |
| `end_time`         | int       | 否   | 无      | 查询截止时间，接受`2020-10-14 00:00:00`格式的数据，时区为`UTC` |

##### 使用范例

###### shell请求范例

```shell
curl -X POST "https://quake.360.net/api/v3/aggregation/quake_host" -H "X-QuakeToken: d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx" -H "Content-Type: application/json" -d '{
 "query": "country: China",
     "size": 1,
     "ignore_cache": false,
     "aggregation_list": ["service"],
 "start_time": "2021-01-07 00:13:14",
 "end_time": "2021-05-20 01:13:14"
}'
```

###### 接口返回范例

```json
{
    "code": 0,
    "message": "Successful.",
    "data": {"service": [{"key": "http", "doc_count": 1247353}]},
    "meta": {},
}
```

### favicon相似度查询接口

- 接口地址：`/api/v3/query/similar_icon/aggregation`
- 请求方式：**POST**

##### 接口参数

| 字段           | 类型  | 必填 | 默认值  | 备注                                                         |
| -------------- | ----- | ---- | ------- | ------------------------------------------------------------ |
| `favicon_hash` | str   | 是   |         | favicon的MD5值                                               |
| `similar`      | float | 是   | 0.9     | 相似度，范围0-1                                              |
| `size`         | int   | 否   | `10`    | 返回数量，最多支持50条数据返回                               |
| `ignore_cache` | bool  | 否   | `false` | 是否忽略缓存                                                 |
| `start_time`   | str   | 否   | 无      | 查询起始时间，接受`2020-10-14 00:00:00`格式的数据，时区为`UTC` |
| `end_time`     | str   | 否   | 无      | 查询截止时间，接受`2020-10-14 00:00:00`格式的数据，时区为`UTC` |

##### shell请求范例

```shell
curl -X POST "https://quake.360.net/api/v3/query/similar_icon/aggregation" -H "X-QuakeToken: d17140ae-xxxx-xxx-xxxx-c0818b2bbxxx" -H "Content-Type: application/json" -d '{
     "favicon_hash": "827fd6c561d4b1f932f75e0f9a17f766",
     "similar": 0.9,
     "size": 1,
     "ignore_cache": false,
     "start_time": "2021-01-01 00:00:00",
     "end_time": "2021-02-01 00:00:00"
}'
```

##### 返回值范例

```json
{
    "code": 0,
    "message": "Successful.",
    "data": [
        {
            "key": "827fd6c561d4b1f932f75e0f9a17f766",
            "doc_count": 84622,
            "data": "AAABAAEAICAAAAEAIADSAgAAFgAAAIlQTkcNChoKAAAADUlIRFIAAAAgAAAAIAgGAAAAc3p69AAAAplJREFUWIXt1j2IHGUYB/DfOzdnjIKFkECIVWIKvUFsIkRExa9KJCLaWAgWJx4DilZWgpDDiI0wiViIoGATP1CCEDYHSeCwUBBkgiiKURQJFiLo4d0eOxYzC8nsO9m9XcXC+8MW+3z+9/l6l2383xH+iSBpElyTdoda26xsDqp/h0CVZ3vwKm7tMBngAs7h7eRYebG6hMtMBHbMBX89vfARHprQ5U8cwdFQlIOZCVR5di1+w/wWXT/EY6EoN5NZCODuKZLDwzgSMCuBe2fwfX6QZwtpWzqfBBtLC3txF/ZhxKbBGx0EfsTJS77vwmGjlZrD4mUzUOXZjVjGI65cnTXchB8iupdDUb7QinsQZ7GzZftdQj2JVZ49iC/w6JjksIo7OnS9tiA5Vn6GtyK2+1MY5NkhfGDygVrBAxH5WkPuMjR7/3UsUFLl2Q68s4XkA3ws3v9zoSjX28Kr5wL1xrTxa6ou+f6OZGvqPg9v1wZeaUjcELE/DVfNhWFSvy/enOIZ9eq1sTokEMNLWI79oirP8g6fXpVnh7GEvY1sV/OJ4f0UhyKKk6EoX4x5pEkgXv6L6OM99YqNw/c4kXSwG5nkIfpLCynuiahW1GWeJHkfT4aiXO9atz1XcD6I6yLyHu6bIPk6Hg9FeYZ63y9EjBarPDvQ8VJ1nd9V3D4m+RncForyxFCQ4hSeahlej88Hefauurdwaufr5z/F/ZHAX6nL+mZE18e36IWiHLkFocqzW9QXcNz1+wUHxJ/f10JRPjvGP4pk/vj5L3F8AtufdD+/p6dJDknzX+05fDLGtife/766t9MRgFCUffWTudwE3AqBlVCUf0xLYGTQqzzbhydwJ3Y34g318J1tmX+DPBTlz9MS2MY2/nP8DTGaqeTDf30rAAAAAElFTkSuQmCC",
        }
    ],
    "meta": {},
}
```

## 使用建议

1. **首次使用**：检查 MEMORY.md 中是否已配置 API Key，如未配置则引导用户配置
2. **查询优化**：使用具体条件缩小范围，避免返回过多结果消耗配额
3. **配额管理**：Quake 有查询次数限制，注意查看剩余配额
4. **敏感信息**：查询结果可能包含敏感数据，注意保护用户隐私
5. **分页查询**：使用 `start` 和 `size` 参数进行分页，最大 size 为 100

## 常见应用场景

| 场景       | 查询示例                                    |
| ---------- | ------------------------------------------- |
| 资产梳理   | `domain:company.com`                        |
| 子域名发现 | `domain:*.example.com`                      |
| 证书透明度 | `cert:example.com`                          |
| 暴露面发现 | `org:"Company Name"`                        |
| 端口扫描   | `ip:1.2.3.4 && port:1-65535`                |
| 服务识别   | `app:nginx && country:cn`                   |
| 漏洞资产   | `app:weblogic && version:14.1.1`            |
| 影子资产   | `cert:*.company.com && !domain:company.com` |