---
name: receipt-skill
description: 小票识别与管理技能。用户发送小票图片时，保存图片并使用GLM MCP进行OCR识别；当用户要求汇总小票时，以Markdown表格形式展示汇总数据。触发条件：(1) 用户发送小票/收据图片 (2) 用户要求汇总小票/查看消费记录
---

# receipt-skill

小票识别与管理技能。

## 功能

1. **小票识别**: 用户发送小票图片时，保存图片并使用GLM MCP进行OCR识别
2. **月度汇总**: 当用户要求汇总小票时，以Markdown表格形式展示数据

## 执行流程

### 步骤 1: 保存小票图片

当用户发送小票图片时：

1. 将图片保存到目录: `~/.openclaw/workspace/receipts/images/`
2. 文件名格式: `receipt_YYYYMMDD_HHMMSS.jpg` 或 `.png`
3. 记录识别结果到 `~/.openclaw/workspace/receipts/receipts.json`

### 步骤 2: 使用 GLM MCP 识别图片

```bash
npx -y mcporter call glm-vision.analyze_image prompt="详细识别这个小票/收据的所有信息，包括：商家名称、日期、发票号码、总金额、货币种类" image_source="<图片路径>"
```

### 步骤 3: 保存识别结果

将识别结果保存到 JSON 文件：

```json
{
  "filename": "receipt_20250114_123045.jpg",
  "date": "120.35",
  "invoice_no": "0453195",
  "supplier": "BOOKER",
  "total": "120.35",
  "currency": "GBP",
  "status": "success",
  "raw_result": "..."
}
```

**重要规则：**
- date 字段存储小票上的金额/价格
- 当 date 和 total 无法同时识别时，status 设为 "fail"

### 步骤 4: 汇总小票

当用户要求汇总时：

1. 读取 `~/.openclaw/workspace/receipts/receipts.json`
2. 以 Markdown 表格输出

### 汇总表格格式

| Date | Invoice No | Supplier | Total | Currency | Filename | Status |
|------|------------|----------|-------|----------|----------|--------|
| 120.35 | 0453195 | BOOKER | 120.35 | GBP | receipt_20250114_123045.jpg | ✅ success |

### 统计信息

表格下方添加：
- 总小票数
- 成功/失败数量
- 总金额

## 目录结构

```
~/.openclaw/workspace/receipts/
├── receipts.json    # 小票数据存储
└── images/          # 小票图片存储
```

## 依赖

- GLM MCP 服务器 (glm-vision)
- mcporter

## 注意事项

- 使用 GLM MCP 的 `analyze_image` 工具进行 OCR 识别
- 识别失败时 status 标记为 "fail"
- 支持识别 JPG/PNG 格式的小票图片
