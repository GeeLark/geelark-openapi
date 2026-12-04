自定义域名配置成功后，请调用[OEM 自定义设置](https://open.geelark.cn/api/phone-customization) 接口设置自定义域名

## 如使用服务器，请参考以下Nginx配置，将自己域名的请求反向代理至geelark.cn

```
server {
    listen 80;
    server_name phone.test.com;


    return 301 https://$host$request_uri;
}


server {
    listen 443 ssl;
    server_name phone.test.com;


    ssl_certificate     /etc/nginx/ssl/test_com.crt;
    ssl_certificate_key /etc/nginx/ssl/test_com.key;


    location / {
        proxy_pass https://phone.geelark.cn;
        proxy_ssl_server_name on;
        proxy_set_header Host phone.geelark.cn;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 如使用Cloudflare，请参考以下步骤

### 1. 添加域名

登录 Cloudflare，点击 "Domains" -> "Overview"，在右角上的 "Add domain" 添加域名，在返回的页面上选择 "Connect a domain"。
![](http://showdoc.geelark.com/server/index.php?s=/api/attachment/visitFile&sign=9fca640af4f9c9e636d8648e45c98e61)
![](http://showdoc.geelark.com/server/index.php?s=/api/attachment/visitFile&sign=8873ae3259e6ec0e586ce6ded2c76182)

在页面中输入域名，并点击 "Continue"，选择相应的套餐，页面会提示要修改的 DNS 服务器地址。
![](http://showdoc.geelark.com/server/index.php?s=/api/attachment/visitFile&sign=1dfb950d2f7dcbb3bc64b6afe360a0cf)

前往域名注册服务商修改 DNS 服务器地址为 Cloudflare 所提供的 DNS 服务器

### 2. 创建 Worker

回到 Cloudflare dash 页面，选择 "Worker Routes"，点击 "Manage Workers"，在新页面点击 "Create application"，返回页面后，点击 "Start with Hello World"，输入 Worker name，并点击 "Deploy"。
![](http://showdoc.geelark.com/server/index.php?s=/api/attachment/visitFile&sign=f8a70202ff1adec15017f9bc6ba6c5a8)
![](http://showdoc.geelark.com/server/index.php?s=/api/attachment/visitFile&sign=f7a7431bdb2ae3ba558035502d5b8834)
![](http://showdoc.geelark.com/server/index.php?s=/api/attachment/visitFile&sign=780ef62bed9b901885bf050c8a3055ac)
![](http://showdoc.geelark.com/server/index.php?s=/api/attachment/visitFile&sign=a22eae11b28561bfdb16833846c5baea)

### 3. 修改 Worker 代码

在 "Compute" -> "Workers & Page"，选择刚才部署的 Worker，这里是：phone-proxy，点击后选择 "Edit code" 修改 js 代码
Worker 代码（在 "Edit code" 中粘贴）：

```js
/**
 * Welcome to Cloudflare Workers! This is your first worker.
 *
 * - Run "npm run dev" in your terminal to start a development server
 * - Open a browser tab at http://localhost:8787/ to see your worker in action
 * - Run "npm run deploy" to publish your worker
 *
 * Learn more at https://developers.cloudflare.com/workers/
 */

export default {
  async fetch(request) {
    const url = new URL(request.url);

    url.hostname = "phone.geelark.cn";

    const headers = new Headers(request.headers);

    // proxy_set_header Host phone.geelark.cn;
    headers.set("Host", "phone.geelark.cn");

    // proxy_set_header X-Real-IP $remote_addr;
    const clientIP = request.headers.get("CF-Connecting-IP");
    if (clientIP) {
      headers.set("X-Real-IP", clientIP);
      headers.set("X-Forwarded-For", clientIP);
    }

    // proxy_set_header X-Forwarded-Proto $scheme;
    headers.set("X-Forwarded-Proto", "https");

    const newRequest = new Request(url, {
      method: request.method,
      headers,
      body: request.method === "GET" || request.method === "HEAD"
        ? undefined
        : request.body,
      redirect: "follow",
    });

    return fetch(newRequest);
  },
};
```
修改完成后 "Deploy" 部署，如下图。
![](http://showdoc.geelark.com/server/index.php?s=/api/attachment/visitFile&sign=72efeca8dbe402c17d011cd1aa62e4fa)
![](http://showdoc.geelark.com/server/index.php?s=/api/attachment/visitFile&sign=b0ab9420b0024fefc108d6a760a23037)
![](http://showdoc.geelark.com/server/index.php?s=/api/attachment/visitFile&sign=6d7918210c00afd3ed759b4761cab6d9)

### 4. 添加子域名

回到 Worker & Pages 页面，选择 "Domains" 页面，并点击 "Add Domain" 添加域名，在跳出的对话框输入域名，并点击 "Add Domain" 完成域名添加。
![](http://showdoc.geelark.com/server/index.php?s=/api/attachment/visitFile&sign=9f1e46e6918c1603ad4712b79d009996)
![](http://showdoc.geelark.com/server/index.php?s=/api/attachment/visitFile&sign=6c546e84e3bc3d6ff65432c3dcb327b6)