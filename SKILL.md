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

| 字段 | 说明 | 示例 |
|------|------|------|
| `ip` | IP 地址 | `ip:1.2.3.4` |
| `port` | 端口号 | `port:443` |
| `transport` | 传输协议 | `transport:tcp` / `transport:udp` |
| `protocol` | 应用层协议 | `protocol:http` / `protocol:ssh` |
| `hostname` | 主机名 | `hostname:www.example.com` |
| `domain` | 域名 | `domain:example.com` |

### 服务识别字段

| 字段 | 说明 | 示例 |
|------|------|------|
| `service` | 服务名称 | `service:http` / `service:ssh` |
| `app` | 应用名称 | `app:nginx` / `app:apache` / `app:mysql` |
| `version` | 版本信息 | `version:1.18.0` |
| `os` | 操作系统 | `os:linux` / `os:windows` |

### HTTP/Web 字段

| 字段 | 说明 | 示例 |
|------|------|------|
| `title` | 页面标题 | `title:"后台管理"` |
| `body` | 响应体内容 | `body:"password"` |
| `header` | HTTP 响应头 | `header:"Server: nginx"` |
| `server` | 服务器标识 | `server:nginx` |
| `status_code` | HTTP 状态码 | `status_code:200` |
| `favicon` | favicon hash | `favicon:"-123456789"` |
| `cert` | SSL 证书域名 | `cert:*.example.com` |
| `ssl_version` | SSL/TLS 版本 | `ssl_version:tls1.2` |

### 地理位置字段

| 字段 | 说明 | 示例 |
|------|------|------|
| `country` | 国家代码 | `country:cn` / `country:us` |
| `country_cn` | 国家中文名 | `country_cn:中国` |
| `city` | 城市名 | `city:beijing` / `city:shanghai` |
| `city_cn` | 城市中文名 | `city_cn:北京` |
| `asn` | ASN 号 | `asn:4134` |
| `asname` | ASN 名称 | `asname:CHINANET` |
| `isp` | 运营商 | `isp:China Telecom` |

### 组织信息字段

| 字段 | 说明 | 示例 |
|------|------|------|
| `org` | 组织名称 | `org:Google LLC` |
| `owner` | 所有者 | `owner:Alibaba` |

### 时间字段

| 字段 | 说明 | 示例 |
|------|------|------|
| `time` | 扫描时间 | `time:"2024-01-01"` |
| `updated_at` | 更新时间 | `updated_at:>2024-01-01` |

### 其他字段

| 字段 | 说明 | 示例 |
|------|------|------|
| `response` | 原始响应 | `response:"Welcome"` |
| `response_hash` | 响应 hash | `response_hash:abc123` |
| `html_hash` | HTML hash | `html_hash:def456` |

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

## 使用建议

1. **首次使用**：检查 MEMORY.md 中是否已配置 API Key，如未配置则引导用户配置
2. **查询优化**：使用具体条件缩小范围，避免返回过多结果消耗配额
3. **配额管理**：Quake 有查询次数限制，注意查看剩余配额
4. **敏感信息**：查询结果可能包含敏感数据，注意保护用户隐私
5. **分页查询**：使用 `start` 和 `size` 参数进行分页，最大 size 为 100

## 常见应用场景

| 场景 | 查询示例 |
|------|---------|
| 资产梳理 | `domain:company.com` |
| 子域名发现 | `domain:*.example.com` |
| 证书透明度 | `cert:example.com` |
| 暴露面发现 | `org:"Company Name"` |
| 端口扫描 | `ip:1.2.3.4 && port:1-65535` |
| 服务识别 | `app:nginx && country:cn` |
| 漏洞资产 | `app:weblogic && version:14.1.1` |
| 影子资产 | `cert:*.company.com && !domain:company.com` |