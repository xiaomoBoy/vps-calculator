# VPS 价格换算

单个 HTML 文件的中文 VPS 价格换算页，无需后端和数据库。

在本目录启动：

```bash
python3 -m http.server 8765
```

浏览器打开 `http://127.0.0.1:8765/`。

验算示例：套餐 A 年付 60 美元，套餐 B 月付 6 美元。

```
http://127.0.0.1:8765/?pa=60&ca=USD&ya=year&pb=6&cb=USD&yb=month
```
