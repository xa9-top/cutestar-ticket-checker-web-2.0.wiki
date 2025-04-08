### API 文档：票信息查询接口

---

#### **API 概述**

通过 `ticket_data` 参数查询票的详细信息，返回 JSON 格式的票务数据或错误信息。

---

#### **请求方式**

- **HTTP Method**: GET  
- **Endpoint**: `/path/to/api.php`  

---

#### **请求参数**

| 参数名称      | 必填 | 类型   | 说明                                                         |
| ------------- | ---- | ------ | ------------------------------------------------------------ |
| `ticket_data` | 是   | String | 票唯一标识数据，需经过 **URL 编码**（如包含特殊字符需客户端提前编码）。 |

---

#### **请求示例**

```http
GET /api/ticket_info.php?ticket_data=PImc1Siq2Gx0L6oxlSlgXw== HTTP/1.1
Host: api.example.com
Accept: application/json
```

---

#### **响应示例**

##### 成功响应（HTTP 200）

```json
{
    "ticket_name": "\u666e\u901a\u7968",
    "ticket_type": "N",
    "ticket_number": "N0001",
    "ticket_data": "PImc1Siq2Gx0L6oxlSlgXw==",
    "ticket_state": "0",
    "entry_time": null
}
```

##### 错误响应（HTTP 200）

```json
{
    "error": "错误描述信息"
}
```

---

#### **错误码说明**

| 错误场景                | 错误消息示例                        | 处理建议                            |
| ----------------------- | ----------------------------------- | ----------------------------------- |
| 缺少 `ticket_data` 参数 | `"error": "缺少ticket_data参数"`    | 检查参数是否完整传递                |
| `ticket_data` 值为空    | `"error": "ticket_data不能为空"`    | 确保参数值有效且非空字符串          |
| 数据库中未找到匹配数据  | `"error": "未找到有效的电子票信息"` | 验证 `ticket_data` 是否正确或已过期 |
| 数据库连接失败          | `"error": "数据库连接失败: ..."`    | 检查服务端数据库配置及状态          |

---

#### **注意事项**

1. **安全性**  
   - 生产环境建议限制 `Access-Control-Allow-Origin` 的域名，避免跨域滥用。
2. **兼容性**  
   - 客户端需对 `ticket_data` 进行 URL 编码，服务端自动解码。

---

#### **开发调试建议**

1. 使用 Postman 或 Insomnia 工具测试接口。
2. 检查服务端日志以捕获未处理的异常（如 SQL 错误）。