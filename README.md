# DuckDuckGo搜索服务 ddg-search

一个提供DuckDuckGo网络搜索能力并具备内容抓取和解析功能的模型上下文协议（MCP）服务器。
null## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| search |  Search DuckDuckGo and return formatted results.  Args:     query: The search query string     max_results: Maximum number of results to return (default: 10)     ctx: MCP context for logging  |
| fetch_content |  Fetch and parse content from a webpage URL.  Args:     url: The webpage URL to fetch content from     ctx: MCP context for logging  |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777419062294531](https://mcp.xiaobenyang.com/inspector/1777419062294531)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777419062294531](https://mcp.xiaobenyang.com/inspector/1777419062294531)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "DuckDuckGo搜索服务": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777419062294531/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "DuckDuckGo搜索服务": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777419062294531/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "DuckDuckGo搜索服务": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777419062294531",
          },
          "transport": "stdio"
        }
      }
}

```
