APIG with None
```js
exports.handler = async (event, context) => {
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
            !["host", "connection"].includes(
                key.toLowerCase()
            )
        ) {
            header[key] = value;
        }
    }
    const response = await fetch(target_url, { headers: header });
    const data = await response.json();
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
