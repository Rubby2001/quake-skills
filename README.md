# Quake Skill

🌍 360 Quake 网络空间测绘 API 封装 Skills，用于 CoPaw Agent。

## 功能特性

- 🔍 网络资产测绘查询
- 🌐 支持 30+ 查询字段（IP、域名、端口、应用、地理位置等）
- 📊 多种输出格式（表格、JSON、IP列表）
- 🔐 从 MEMORY.md 自动读取 API Key

## 安装

将 `SKILL.md` 放入 CoPaw 的 `active_skills/quake/` 目录即可：

```bash
mkdir -p ~/.copaw/active_skills/quake/
cp SKILL.md ~/.copaw/active_skills/quake/
```

## 配置

在 `MEMORY.md` 中添加 API Key：

```markdown
## 工具设置

### Quake API
- **API Key**: your_quake_api_key_here
```

获取 API Key：登录 [Quake 控制台](https://quake.360.net/) → 个人中心 → API 管理

## 使用示例

### 查询域名资产

```bash
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"domain:example.com","size":20}'
```

### 查询指定 IP

```bash
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"ip:1.2.3.4","size":20}'
```

### 查询应用指纹

```bash
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"app:nginx && country:cn","size":20}'
```

## 查询字段

| 字段类型 | 主要字段 |
|---------|---------|
| 网络基础 | `ip`, `port`, `transport`, `hostname`, `domain` |
| 服务识别 | `service`, `app`, `version`, `os` |
| HTTP/Web | `title`, `body`, `header`, `server`, `cert`, `favicon` |
| 地理位置 | `country`, `city`, `asn`, `asname`, `isp` |
| 组织信息 | `org`, `owner` |

更多字段和用法详见 [SKILL.md](./SKILL.md)

## 截图

![image-20260318165012571](./assets/image-20260318165012571.png)

## 许可证

[MIT License](./LICENSE)