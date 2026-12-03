---
order: 3
maintainers:
  - user: m1ngsama
    since: 2026-09
---

# 计算机网络与代理

这篇讲终端连接一个网站要经过哪几步，代理换掉了其中哪一步，以及终端里的程序怎样知道要走代理。

## 概览

在终端输入 `git clone https://github.com/nbtca/documents.git` 以后，Git 要先做完下面四件事，才能收到第一个字节：

1. 解析域名，把 `github.com` 换成 IP 地址。
2. 和这个 IP 的 443 端口建立 TCP 连接，也就是完成[三次握手](https://www.rfc-editor.org/rfc/rfc9293#section-3.5)。
3. 在这条连接上做 TLS 握手，协商加密方式，验证对方的证书。
4. 在加密通道里发出 HTTP 请求。

每一步都可能单独失败，失败时的报错各不相同。所以连不上的时候，先根据报错判断卡在哪一步，再往下查。

IP 地址找到的是一台机器，端口找到的是这台机器上的某个程序。常用的默认端口登记在 [IANA 的端口号注册表](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)里，HTTP 是 80，HTTPS 是 443，SSH 是 22。

用了代理以后，第 2 步变了。程序不再直接连接 GitHub，而是连接代理，再由代理去连接 GitHub。这样就多出两个问题，一是域名由谁来解析，二是程序怎样知道要走代理。这篇的后半部分讲这两个问题。

## 域名怎么变成地址

程序自己不做完整的解析。它把域名交给系统里的 stub resolver，stub resolver 再去问递归解析器。递归解析器依次询问根服务器、顶级域服务器和权威服务器，把结果缓存起来，再返回给你。这套分工见 [RFC 1034 §5](https://www.rfc-editor.org/rfc/rfc1034#section-5)，几种角色的准确定义见 [RFC 9499 §6](https://www.rfc-editor.org/rfc/rfc9499#section-6)。本机的 `hosts` 文件比这整套流程优先。

查一个域名解析到哪个地址：

::: code-group

```bash [macOS]
dig +short github.com
```

```bash [Linux]
dig +short github.com
```

```powershell [Windows]
Resolve-DnsName github.com
```

:::

多数 Linux 发行版没有预装 `dig`，可以用 `apt install dnsutils`、`dnf install bind-utils` 或 `pacman -S bind` 安装。不想装的话，系统自带的 `getent hosts github.com` 也能显示解析结果。Windows 上除了 `Resolve-DnsName`，也可以用老的 `nslookup`。

`dig` 的完整用法见 [ISC 的 BIND 9 手册](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility)，`getent` 见[它的 man page](https://man7.org/linux/man-pages/man1/getent.1.html)，Windows 上的命令见 [`Resolve-DnsName`](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname)。

解析域名和建立连接是两件分开的事。域名可以在一台机器上解析，连接从另一台机器发起。后面讲的 [socks5 和 socks5h 的区别](#用-socks5-还是-socks5h)就来自这一点。

## 端口通不通

拿到 IP 以后，程序去连接这个 IP 的某个端口。用下面的命令测试这一步：

::: code-group

```bash [macOS]
nc -vz github.com 443
```

```bash [Linux]
nc -vz github.com 443
```

```powershell [Windows]
Test-NetConnection github.com -Port 443
```

:::

在 Windows 上，看输出里的 `TcpTestSucceeded` 是不是 `True`。Linux 上也可能没有预装 `nc`，可以用 `apt install netcat-openbsd`、`dnf install nmap-ncat` 或 `pacman -S openbsd-netcat` 安装。要看本机已有的连接和正在监听的端口，用 [`ss -tunlp`](https://man7.org/linux/man-pages/man8/ss.8.html)。Windows 上的命令说明见 [`Test-NetConnection`](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)。

如果域名能解析，这一步却超时，通常是你所在的网络不放行这个端口，这时就要用代理。

## 加密握手时暴露了什么

TLS 握手在 TCP 连接建立之后进行。TLS 1.3 现在由 [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) 定义，它在 2026 年 7 月取代了 RFC 8446。程序发出的第一条握手消息叫 [ClientHello](https://www.rfc-editor.org/rfc/rfc9846#section-4.2.2)，里面带有 [SNI 扩展](https://www.rfc-editor.org/rfc/rfc6066#section-3)，写着你要访问的域名。一个 IP 上可能有几百个网站，服务器要根据 SNI 选择出示哪张证书。

SNI 默认不加密。路上经过的任何一台设备，即使看不到内容，也能读出你访问的域名。[RFC 9849](https://www.rfc-editor.org/rfc/rfc9849) 定义的 ECH（Encrypted Client Hello）可以加密这一部分，但要客户端和服务器都支持。

## 选 HTTP 代理还是 SOCKS 代理

HTTP 代理能看懂 HTTP。访问明文 HTTP 网站时，程序把完整的 URL 写进[请求行](https://www.rfc-editor.org/rfc/rfc9112#section-3.2)，代理照着 URL 替你转发。访问 HTTPS 网站时，代理没有密钥，读不懂加密的内容，所以程序改用 CONNECT 方法。[RFC 9110 §9.3.6](https://httpwg.org/specs/rfc9110.html#CONNECT) 这样定义 CONNECT：

> The CONNECT method requests that the recipient establish a tunnel to the destination origin server identified by the request target and, if successful, thereafter restrict its behavior to blind forwarding of data, in both directions, until the tunnel is closed.

blind forwarding（盲转发）的意思是，隧道建好以后，代理只来回搬运字节，不解析，也不修改。同一节还规定，CONNECT 的请求行只写主机和端口，而且必须写端口：

```http
CONNECT server.example.com:443 HTTP/1.1
Host: server.example.com
```

所以通过 HTTP 代理访问 HTTPS 网站时，代理知道你连接了哪台主机的哪个端口，但看不到具体路径和内容。

SOCKS 代理不懂 HTTP。它只替你建立一条 TCP 连接，然后搬运字节，所以 SSH、数据库连接这类不是 HTTP 的流量它也能转发，HTTP 代理就做不到。

SOCKS5 由 [RFC 1928](https://www.rfc-editor.org/rfc/rfc1928) 定义。程序先发送版本号和自己支持的认证方法，服务端从中选一种（[§3](https://www.rfc-editor.org/rfc/rfc1928#section-3)）。如果选的是用户名和口令，就按 [RFC 1929](https://www.rfc-editor.org/rfc/rfc1929) 认证。然后程序发出请求（[§4](https://www.rfc-editor.org/rfc/rfc1928#section-4)），其中 `CMD` 表示要做什么操作，`ATYP` 表示地址类型，`DST.ADDR` 和 `DST.PORT` 是目标地址和端口。

如果只访问 HTTP 和 HTTPS，两种代理都能用。如果 Git 远程用的是 SSH 地址，或者要连接其他 TCP 服务，就要用 SOCKS 代理。

### 用 socks5 还是 socks5h

[RFC 1928 §5](https://www.rfc-editor.org/rfc/rfc1928#section-5) 规定 `ATYP` 有三种取值：

> `X'01'` the address is a version-4 IP address, with a length of 4 octets
>
> `X'03'` the address field contains a fully-qualified domain name. The first octet of the address field contains the number of octets of name that follow, there is no terminating NUL octet.
>
> `X'04'` the address is a version-6 IP address, with a length of 16 octets.

`X'03'` 表示地址字段里放的是域名，也就是说，协议允许程序把域名原样交给代理，由代理去解析。因此同一个 SOCKS5 代理有两种用法。一种是程序在本地解析域名，把得到的 IP 填进 `DST.ADDR`，这时 `ATYP` 是 `X'01'`。另一种是程序不解析，直接把域名填进 `DST.ADDR`，这时 `ATYP` 是 `X'03'`，域名在代理那一端解析。

curl 用代理地址的前缀区分这两种用法。[`--proxy`](https://curl.se/docs/manpage.html#--proxy) 的地址以 `socks5://` 开头时在本地解析，以 `socks5h://` 开头时交给代理解析。[`--socks5-hostname`](https://curl.se/docs/manpage.html#--socks5-hostname) 的说明是“Use the specified SOCKS5 proxy (and let the proxy resolve the hostname)”，手册也指出它和给 `--proxy` 加 `socks5h://` 前缀效果一样。

如果本机的域名解析本身就有问题，用 `socks5://` 照样连不上，因为解析仍然在本地进行，这时要改用 `socks5h://`。`socks5h` 里的 `h` 是 curl 自己的写法，RFC 里没有这个词。

## 让终端走代理

::: code-group

```bash [macOS / Linux]
export all_proxy=socks5h://127.0.0.1:PORT
export http_proxy=$all_proxy
export https_proxy=$all_proxy

env | grep -i proxy

unset all_proxy http_proxy https_proxy ALL_PROXY HTTP_PROXY HTTPS_PROXY
```

```powershell [Windows]
$env:http_proxy  = "http://127.0.0.1:PORT"
$env:https_proxy = $env:http_proxy

Get-ChildItem Env: | Where-Object Name -match 'proxy'

Remove-Item Env:http_proxy, Env:https_proxy -ErrorAction SilentlyContinue
```

:::

把 `PORT` 换成本机代理实际监听的端口。这样设置只对当前窗口有效，关掉窗口就失效了。

也可以把这几行写进 shell 的启动文件，让每个新窗口都走代理。但这样一来，代理没有运行时，所有联网命令都会去连接一个没有程序监听的端口，结果全部失败。更稳妥的做法是定义两个开关函数，需要时才打开代理，写法见[终端、shell 与 PATH](/tutorial/terminal-shell-and-path#按需开关代理)。PowerShell 的启动文件是 `$PROFILE`，见 [about_profiles](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_profiles)。

在 Windows 上，可以把变量永久写进你的用户账户：

```powershell
[Environment]::SetEnvironmentVariable("http_proxy", "http://127.0.0.1:PORT", "User")
[Environment]::SetEnvironmentVariable("http_proxy", $null, "User")   # 撤销
```

Windows 另有一套 WinHTTP 代理设置，和环境变量无关，有些程序只读它：

```powershell
netsh winhttp show proxy
```

这套设置用 [`netsh`](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh) 管理，修改它通常要有管理员权限。没有管理员权限也没关系，多数命令行程序都认上面的环境变量。

### 同一个变量，不同程序读法不同

这些代理环境变量没有写进任何 RFC，只是各个程序沿用下来的习惯。curl 作者在[《Everything curl》](https://everything.curl.dev/usingcurl/proxies/env.html)里讲了这段历史。变量名一样，不代表每个程序的处理方式都一样，具体要看那个程序自己的文档。

curl 手册的 [ENVIRONMENT](https://curl.se/docs/manpage.html#ENVIRONMENT) 一节写道：

> The environment variables can be specified in lower case or upper case. The lower case version has precedence. `http_proxy` is an exception as it is only available in lower case.

网上不少教程同时写 `export ALL_PROXY=` 和 `export all_proxy=`。对 curl 来说，第二行就够了，因为小写优先。只有当你还要照顾读取规则不同的其他程序时，两行都写才有用。

`NO_PROXY` 的差别更大。同一个值，curl 和 .NET 的理解不一样：

| 你写的值         | curl（[`--noproxy`](https://curl.se/docs/manpage.html#--noproxy)） | .NET / PowerShell（[`HttpClient.DefaultProxy`](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient.defaultproxy)） |
| ---------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| `example.com`    | 匹配 `example.com` 和 `www.example.com`                            | 只匹配 `example.com`，不匹配 `www.example.com`                                                                                         |
| `.example.com`   | 同上                                                               | 匹配 `www.example.com`，不匹配 `example.com`                                                                                           |
| `*`              | 全部不走代理                                                       | 不支持通配符                                                                                                                           |
| `192.168.0.0/16` | 7.86.0 起支持                                                      | 不支持                                                                                                                                 |

.NET 文档的原话是“Asterisks are not supported for wildcards; use a leading dot in case you want to match a subdomain”。

### PowerShell 用户要多注意两点

在 PowerShell 7.0 及以后的版本里，`Invoke-WebRequest` 用 .NET 的 [`HttpClient.DefaultProxy`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-webrequest#notes) 决定走不走代理。它读上面这些环境变量，`NO_PROXY` 也按上表右列的规则处理，所以设好环境变量以后，它会跟着走代理。Windows 自带的 PowerShell 5.1 不读这些环境变量，要走代理就给 `Invoke-WebRequest` 加 `-Proxy` 参数。

另外，`curl` 这个名字在两代 PowerShell 里指的不是同一个东西。在 PowerShell 5.1 里，`curl` 是 `Invoke-WebRequest` 的别名，[这个版本的文档](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-webrequest?view=powershell-5.1)写着“This command can be run using the `iwr`, `curl`, or `wget` aliases”。它的参数和真正的 curl 完全不同，照 curl 的写法输入会出错，要用真正的 curl 就得写 `curl.exe`。PowerShell 7 去掉了这个别名，`curl` 就是 curl 本身。

输入 `Get-Alias curl` 可以看出你用的是哪一种：有输出就是别名，报错说找不到就是真正的 curl。

### 为什么浏览器能通而终端不通

浏览器使用操作系统的代理设置。终端里的程序不读这个设置，只读自己进程里的[环境变量](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap08.html#tag_08_01)。

环境变量在创建子进程时传下去。所以 `export` 以后，只有之后从这个窗口启动的程序能拿到，已经在运行的程序不受影响。具体的继承过程见[终端、shell 与 PATH](/tutorial/terminal-shell-and-path#环境变量为什么只对新开的程序生效)。

## 给 Git 单独配代理

Git 通过 HTTP 传输时底层用的是 curl，所以上面那些环境变量对 Git 也有效。此外，`git config` 里还有三项代理配置，适用范围从大到小：

| 配置项                                                                                                        | 范围                |
| ------------------------------------------------------------------------------------------------------------- | ------------------- |
| [`http.proxy`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-httpproxy)                    | 所有 HTTP(S) 远程   |
| [`http.<url>.*`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-httplturlgt)                | 匹配特定 URL 的远程 |
| [`remote.<name>.proxy`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-remoteltnamegtproxy) | 指定名字的那个远程  |

`http.proxy` 的说明是“Override the HTTP proxy, normally configured using the `http_proxy`, `https_proxy`, and `all_proxy` environment variables”，也就是说，它的优先级比环境变量高。**很久以前写进全局配置的 `http.proxy` 会一直生效**。你换了代理，也改了环境变量，Git 却还在连接旧的、已经没有程序监听的端口。用这条命令列出所有和代理有关的配置：

```bash
git config --global --get-regexp proxy
```

`http.<url>.*` 按 scheme、主机名、端口、路径的顺序逐项比较。主机名里可以用 `*` 匹配一级子域，路径按斜杠分段做前缀匹配。

这些配置都只对 HTTP(S) 远程有效。如果远程地址是 `git@github.com:...` 这样的 SSH 地址，Git 走的是 SSH，代理要写在 SSH 自己的配置里。先用 `git remote -v` 看清楚你的远程是哪一种。

Git 手册还要求：

> Any proxy, however configured, must be completely transparent and must not modify, transform, or buffer the request or response in any way.

如果代理改写了内容，Git 会出现各种很难找到原因的故障。下一节讲的情况就是一例。

## 证书验不过时先看是谁签的

有些校园网、企业网或安全软件会在中途解密流量，再用自己签发的证书重新加密，冒充你要访问的网站。这时 TLS 握手能完成，但证书的签发者不是公共 CA，curl 和 Git 会报证书错误。用下面的命令查看签发者：

::: code-group

```bash [macOS / Linux]
curl -vI https://github.com 2>&1 | grep -i 'issuer\|subject'
```

```powershell [Windows]
curl.exe -vI https://github.com 2>&1 | Select-String 'issuer|subject'
```

:::

如果 `issuer` 不是 Sectigo、DigiCert、Let's Encrypt 这类公共 CA，而是学校或某个安全产品的名字，你遇到的就是这种情况。

正确的做法是把这个机构的根证书装进系统的信任库，证书一般向网管要。不要运行 `git config --global http.sslVerify false`。这条命令会让之后所有的连接都不再验证对方身份，任何人都能冒充任何网站，带来的风险比它省下的麻烦大得多。

## 常见报错对照

| 你看到的                                  | 卡在哪                   | 从哪查起                                     |
| ----------------------------------------- | ------------------------ | -------------------------------------------- |
| `Could not resolve host`                  | 域名没解析出来           | 换个 DNS，或改用 `socks5h://` 把解析交给代理 |
| `Connection timed out`                    | TCP 连不上               | 端口是否被网络拦住；是否需要走代理           |
| `Connection refused`                      | 对端明确拒绝             | 代理地址或端口写错，或者代理没在运行         |
| `SSL certificate problem`                 | 证书链验不过             | 见上一节                                     |
| `unable to get local issuer certificate`  | 同上                     | 同上                                         |
| `Proxy CONNECT aborted`                   | 代理拒绝建隧道           | 代理是否允许该端口；认证是否正确             |
| `Failed to connect to 127.0.0.1 port ...` | 代理本身没在跑           | 启动代理，或取消那几个环境变量               |
| `Empty reply from server`                 | 连上了但对方没按预期回应 | 协议写错，例如把 HTTP 代理当 SOCKS 用        |

## 一次把四步都验一遍

::: code-group

```bash [macOS / Linux]
dig +short github.com                      # 1 域名能否解析
nc -vz github.com 443                      # 2 TCP 能否连上
curl -v -I https://github.com              # 3 4 完整走一遍
env | grep -i proxy                        # 当前环境里的代理变量
git config --global --get-regexp proxy     # Git 自己的代理配置
GIT_CURL_VERBOSE=1 git ls-remote https://github.com/nbtca/documents.git HEAD
```

```powershell [Windows]
Resolve-DnsName github.com                 # 1 域名能否解析
Test-NetConnection github.com -Port 443    # 2 TCP 能否连上
curl.exe -v -I https://github.com          # 3 4 完整走一遍
Get-ChildItem Env: | Where-Object Name -match 'proxy'
netsh winhttp show proxy                   # 系统级代理，与环境变量是两套
git config --global --get-regexp proxy
$env:GIT_CURL_VERBOSE=1; git ls-remote https://github.com/nbtca/documents.git HEAD
```

:::

[`git ls-remote`](https://git-scm.com/docs/git-ls-remote) 只读取远程仓库的引用列表，不改动本地的任何东西。成功时，它输出一行对象名和引用名。

如果自己找不到原因，把上面这些命令的输出贴到群里，或者[开一个 Issue](https://github.com/nbtca/documents/issues)。别人要看到完整的输出才能判断问题在哪。

## 延伸阅读

- [《Everything curl》](https://everything.curl.dev/)，curl 作者写的完整手册，代理一章比 man page 详细
- [RFC 9110 — HTTP Semantics](https://httpwg.org/specs/rfc9110.html)，现行的 HTTP 语义规范
- [RFC 1928 — SOCKS Protocol Version 5](https://www.rfc-editor.org/rfc/rfc1928)
- [git config 文档](https://git-scm.com/docs/git-config)
- [.NET 的 HttpClient.DefaultProxy](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient.defaultproxy)，PowerShell 7 和 .NET 程序的代理行为以它为准
