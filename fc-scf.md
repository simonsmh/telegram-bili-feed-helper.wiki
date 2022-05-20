alinode
```js
const axios = require('axios').default;
exports.handler = async (req, resp, context) => {
    resp.setHeader("Content-Type", "application/json");
    resp.send(JSON.stringify((await axios.get('https://api.bilibili.com' + req.path, { params: req.queries })).data));
}
```
alipython
```python
import requests
import json
def handler(environ, start_response):
    start_response('200 OK', [('Content-type', 'application/json')])
    return [requests.get(f"https://api.bilibili.com{environ['PATH_INFO']}", params=environ.get('QUERY_STRING')).text]
```
