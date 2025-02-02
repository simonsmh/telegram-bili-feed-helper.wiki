# FunctionGraph APIG
0. [注册爱国云](https://console.huaweicloud.com/functiongraph/?region=ap-southeast-1#/serverless/dashboard)
1. 创建空白事件函数，复制贴贴代码
2. 创建触发器：APIG with None，在广州和香港都创建，最终得到两个调用URL，写入RETRY_FG_LIST，原理为调用失败时自动重试
3. 哔哩漫游等插件同样支持设置为该服务器：`***.apig.cn-east-3.huaweicloudapis.com/函数名称/https://api.bilibili.com`
4. 为Bot设置BILI_API：`BILI_API=https://***.apig.ap-southeast-1.huaweicloudapis.com/函数名称/https://api.bilibili.com`

![image](https://github.com/user-attachments/assets/cee6ea3b-8871-4f5d-b0c2-75c7956593d4)

![image](https://github.com/user-attachments/assets/205fdc10-c50a-4721-b7ee-fb4991da7f6c)

```js
exports.handler = async (event, context) => {
  let RETRY_FG_LIST = [
    // "<APIG endpoint>"
  ];

  let target_url = event.pathParameters[""];
  const params = new URLSearchParams(
    event.queryStringParameters || {}
  ).toString();
  if (params) {
    target_url += "?" + params;
  }
  let header = {};
  for (const [key, value] of Object.entries(event.headers)) {
    if (
      !key.toLowerCase().startsWith("x-") &&
      !["host", "connection", "noretry"].includes(key.toLowerCase())
    ) {
      header[key] = value;
    }
  }
  let response = await fetch(target_url, { headers: header });
  let data = await response.json();

  // RETRY_FG_LIST
  if (
    data.hasOwnProperty("code") &&
    data.code !== 0 &&
    !event.headers.noretry
  ) {
    for (let base_url of RETRY_FG_LIST) {
      let retry_url = base_url + target_url;
      response = await fetch(retry_url, {
        headers: { ...header, noretry: "true" },
      });
      data = await response.json();
      if (data.code === 0) {
        break;
      }
    }
  }
  const output = {
    statusCode: response.status,
    headers: {
      "Content-Type": "application/json",
    },
    isBase64Encoded: false,
    body: JSON.stringify(data),
  };
  return output;
};
