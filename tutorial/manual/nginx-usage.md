---
order: 10
maintainers:
  - user: m1ngsama
    since: 2025-11
---

# 快速上手 nginx

nginx 可以直接发布网页，也可以把请求转发给后面的程序，这叫反向代理。有多个后端时，它还能把请求分给它们，也就是负载均衡。这篇用最少的步骤，在 Debian 或 Ubuntu 上用 nginx 发布一个静态页面，并说明每一步的作用。文末给出反向代理的最小配置。

## 安装 nginx

1. 更新软件包列表：

   ```bash
   sudo apt update
   ```

2. 安装 nginx：

   ```bash
   sudo apt install nginx
   ```

3. 查看 nginx 的运行状态：

   ```bash
   systemctl status nginx
   ```

   输出里有 `active (running)`，说明 nginx 已经在运行。按 `q` 退出。

## 写一个页面

1. 用 vim 创建 `index.html`：

   ```bash
   vim index.html
   ```

2. 按 `i`，进入输入模式。
3. 输入 `hello XD`。
4. 按 `Esc`，回到普通模式。
5. 输入 `:wq`，按 Enter。`:` 进入命令模式，`w` 表示写入（write），`q` 表示退出（quit）。

   回到命令行后，运行 `cat index.html`，能看到 `hello XD`。

vim 的完整用法见 [vim 文档](https://www.vim.org/docs.php)。

## 把页面放到网站目录

1. 创建网站目录：

   ```bash
   sudo mkdir -p /var/www/myWebsite
   ```

2. 把 `index.html` 移到网站目录。这个目录属于 root，所以要用 `sudo`：

   ```bash
   sudo mv index.html /var/www/myWebsite/
   ```

   运行 `ls /var/www/myWebsite`，输出里有 `index.html`，说明移动成功。

## 配置文件的位置

nginx 的主配置文件是 `/etc/nginx/nginx.conf`。nginx 启动时先读这个文件，里面有运行用户、进程数、日志位置这类全局设置，也有 `http` 块，管压缩、超时等和网页有关的设置。网站本身的配置通常不写在这里，而是放在单独的文件里，由主配置文件里的 `include` 指令加载进来。

Debian 和 Ubuntu 把这些子配置放在三个目录里。`/etc/nginx/conf.d/` 里以 `.conf` 结尾的文件都会被加载。`/etc/nginx/sites-available/` 放写好的站点配置，放在这里的配置不会生效。`/etc/nginx/sites-enabled/` 放已经启用的站点，里面一般是指向 `sites-available` 中文件的软链接。这篇只用 `conf.d`。

1. 打开 `/etc/nginx/nginx.conf`，找到 `http` 块，确认里面有下面三行：

   ```nginx
   include       /etc/nginx/mime.types;
   include       /etc/nginx/conf.d/*.conf;
   include       /etc/nginx/sites-enabled/*;
   ```

   用 apt 安装的 nginx 默认就有这三行，不用修改。如果缺了 `conf.d` 那一行，后面写的配置不会生效。

## 写站点配置

::: info 注
Debian 和 Ubuntu 安装 nginx 时，会在 `sites-enabled` 里启用一个默认站点。这个站点是 80 端口的默认服务器，用 IP 地址访问时由它响应，所以你只能看到 nginx 的欢迎页。下面第 1 步停用这个默认站点。
:::

1. 删除默认站点的软链接。这一步只删除链接，`sites-available/default` 仍然保留：

   ```bash
   sudo rm /etc/nginx/sites-enabled/default
   ```

2. 创建站点配置文件：

   ```bash
   sudo vim /etc/nginx/conf.d/hello.conf
   ```

3. 写入下面的内容，保存并退出：

   ```nginx
   server {
       listen 80;
       server_name localhost;

       root /var/www/myWebsite;
       index index.html;

       location / {
           try_files $uri $uri/ =404;
       }
   }
   ```

这段配置的意思是：在 80 端口上监听 HTTP 请求，站点名叫 `localhost`，网站文件放在 `/var/www/myWebsite`。访问一个目录时，返回目录里的 `index.html`。`try_files` 先找请求的文件，再找同名目录，都找不到就返回 404。`server_name` 测试时用 `localhost` 就行，正式使用时改成你的域名。

## 测试配置并重载

1. 检查配置：

   ```bash
   sudo nginx -t
   ```

2. 确认输出里有下面这一行。如果没有，按输出里的错误信息修改配置，再运行一次 `sudo nginx -t`：

   ```text
   nginx: configuration file /etc/nginx/nginx.conf test is successful
   ```

3. 重载 nginx，让新配置生效：

   ```bash
   sudo systemctl reload nginx
   ```

   这条命令成功时没有输出。

4. 在浏览器里访问服务器的 IP 地址，页面显示 `hello XD`。

::: info 注
`nginx -t` 只检查配置，不让配置生效，要 `reload` 以后才生效。`reload` 时，旧的 worker 进程处理完手上的请求才退出，所以不会断开正在进行的访问。改了配置却没有效果，先看看是不是忘了 `reload`。
:::

## 一次请求的过程

浏览器访问 `http://服务器IP/` 时，nginx 这样处理：

1. 请求到达 80 端口。
2. nginx 根据 `listen` 和 `server_name` 选出一个 `server` 块。
3. nginx 用 `location` 匹配请求的路径。
4. nginx 把 `root` 和请求路径拼成文件路径，再按 `try_files` 的顺序找文件。

出错时，也按这个顺序找原因。`nginx -t` 报错，说明配置文件写错了。返回 404，说明拼出来的文件路径不存在，检查 `root` 和文件名。返回 403，说明 nginx 没有权限读这个文件，检查文件和目录的权限。

`conf.d` 里的每个 `server {}` 都是一个虚拟主机，所以同一个 80 端口上可以放多个站点。nginx 看请求头 `Host` 里的域名，和各个 `server_name` 比对，从而分清请求是给哪个站点的。

## 下一步：反向代理

反向代理把请求转发给后端程序，例如一个运行在 3000 端口的 Node 服务。所有请求都先到 nginx，再由 nginx 转给后端，对外只开放 80 和 443 端口。HTTPS、缓存和负载均衡也可以交给 nginx 处理。最小配置如下：

```nginx
server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

两行 `proxy_set_header` 把访客请求的域名和访客的 IP 地址传给后端。不写这两行，nginx 发给后端的 `Host` 是 `127.0.0.1:3000`，后端看到的来源 IP 也都是 nginx 自己。`proxy_set_header` 的默认值见 [nginx 文档](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_set_header)。

## 使用 sites-available

如果想用 `sites-available` 和 `sites-enabled` 管理站点，把配置文件放进 `sites-available`，再在 `sites-enabled` 里建一个软链接：

```bash
sudo ln -s /etc/nginx/sites-available/hello.conf /etc/nginx/sites-enabled/hello.conf
```

建好以后，同样运行 `sudo nginx -t` 检查，再运行 `sudo systemctl reload nginx`。

本文的初版由 sheepkinn 编写，见[他的仓库](https://github.com/sheepkinn/sheepkinn.github.io)。
