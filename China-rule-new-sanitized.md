# Acey · Shadowrocket 公开版（审阅草稿）
# 2026-12-24 | 基于 Surge Test.conf 的业务分流
# 用户自行导入自己的订阅；无私人节点、订阅、证书或远程 API。
# 部分跨客户端语法和空地区组需要实际导入验证。

[General]
# 局域网与系统代理例外
bypass-system = true
skip-proxy = 127.0.0.0/8,192.168.0.0/16,10.0.0.0/8,172.16.0.0/12,162.14.0.0/16,211.99.96.0/19,162.159.192.0/24,162.159.193.0/24,162.159.195.0/24,fc00::/7,fe80::/10,localhost,*.local,captive.apple.com,passenger.t3go.cn,*.ccb.com,wxh.wo.cn,*.abcchina.com,*.abcchina.com.cn
tun-excluded-routes = 10.0.0.0/8,127.0.0.0/8,169.254.0.0/16,172.16.0.0/12,192.168.0.0/16,224.0.0.0/4,255.255.255.255/32

# IPv6
ipv6 = false
prefer-ipv6 = false

# 公共 DoH · 阿里 / 360 / 腾讯
dns-server = https://dns.alidns.com/dns-query,https://doh.360.cn/dns-query,https://doh.pub/dns-query
fallback-dns-server = https://doh.pub/dns-query
dns-fallback-system = false
dns-direct-system = false
hijack-dns = 8.8.8.8:53,8.8.4.4:53,1.1.1.1:53,1.0.0.1:53,223.5.5.5:53,119.29.29.29:53

# 游戏、STUN 与本地真实 IP
always-real-ip = *.msftncsi.com,*.msftconnecttest.com,*.srv.nintendo.net,*.stun.playstation.net,xbox.*.microsoft.com,*.xboxlive.com,*.battlenet.com.cn,*.battlenet.com,*.blzstatic.cn,*.battle.net,*.turn.twilio.com,*.stun.twilio.com,stun.syncthing.net,stun.*,127.*.*.*.sslip.io,127-*-*-*.sslip.io,*.127.*.*.*.sslip.io,*-127-*-*-*.sslip.io,127.*.*.*.nip.io,127-*-*-*.nip.io,*.127.*.*.*.nip.io,*-127-*-*-*.nip.io

# UDP 不支持时拒绝，避免回退直连
udp-policy-not-supported-behaviour = REJECT

[Proxy Group]
# 全部节点：手动选择自己的订阅节点
All = select,PROXY,policy-regex-filter=.+

# Apple Intelligence
Siri AI = select,Japan,Singapore,United States,Hong Kong,Taiwan,DIRECT,All

# TikTok 独立分流
TikTok = select,Japan,Taiwan,Singapore,United States,Hong Kong,DIRECT,All

# 通用 AI
AI = select,Japan,Hong Kong,Taiwan,United States,Singapore,DIRECT,All

# Apple 服务
Apple = select,DIRECT,Hong Kong,Taiwan,Japan,United States,Singapore,All

# 微软服务
Microsoft = select,Hong Kong,Japan,Taiwan,Singapore,United States,DIRECT,All

# Telegram
Telegram = select,Hong Kong,Taiwan,Japan,United States,Singapore,DIRECT,All

# 游戏服务
Game = select,Hong Kong,Japan,Taiwan,Singapore,United States,South Korea,DIRECT,All

# Tello 通信
Tello = select,DIRECT,United States

# PayPal
PayPal = select,United States,Hong Kong,Taiwan,Japan,Singapore,DIRECT,All

# YouTube
YouTube = select,Hong Kong,Taiwan,Japan,United States,Singapore,DIRECT,All

# Netflix
Netflix = select,Hong Kong,Taiwan,Japan,United States,Singapore,DIRECT,All

# Disney
Disney = select,Hong Kong,Taiwan,Japan,United States,Singapore,DIRECT,All

# 哔哩哔哩
Bilibili = select,Hong Kong,Taiwan,DIRECT,Japan,United States,Singapore,All

# 国内影音
China Media = select,Hong Kong,Taiwan,Singapore,DIRECT,Japan,United States,All

# 全球影音
Global Media = select,Hong Kong,Japan,Taiwan,Singapore,United States,DIRECT,All

# Google
Google = select,Hong Kong,Japan,Taiwan,Singapore,United States,DIRECT,All

# 海外服务
Global Proxy = select,Hong Kong,Taiwan,Japan,United States,Singapore,DIRECT,All

# 未匹配流量（不设直连）
Final = select,Hong Kong,Japan,Taiwan,Singapore,United States,All

# Hong Kong · 匹配朋友订阅对应地区并测速
Hong Kong = url-test,interval=300,tolerance=100,timeout=5,url=http://www.gstatic.com/generate_204,policy-regex-filter=(?i)🇭🇰|香港|hong\s*kong|(?:^|[^a-z])HK(?:[^a-z]|$)

# Japan · 匹配朋友订阅对应地区并测速
Japan = url-test,interval=300,tolerance=100,timeout=5,url=http://www.gstatic.com/generate_204,policy-regex-filter=(?i)🇯🇵|日本|东京|東京|大阪|japan|tokyo|osaka|(?:^|[^a-z])JP(?:[^a-z]|$)

# Taiwan · 匹配朋友订阅对应地区并测速
Taiwan = url-test,interval=300,tolerance=100,timeout=5,url=http://www.gstatic.com/generate_204,policy-regex-filter=(?i)🇹🇼|台湾|台灣|臺灣|台北|臺北|taiwan|taipei|(?:^|[^a-z])TW(?:[^a-z]|$)

# Singapore · 匹配朋友订阅对应地区并测速
Singapore = url-test,interval=300,tolerance=100,timeout=5,url=http://www.gstatic.com/generate_204,policy-regex-filter=(?i)🇸🇬|新加坡|狮城|獅城|singapore|(?:^|[^a-z])SG(?:[^a-z]|$)

# United States · 匹配朋友订阅对应地区并测速
United States = url-test,interval=300,tolerance=100,timeout=5,url=http://www.gstatic.com/generate_204,policy-regex-filter=(?i)🇺🇸|美国|美國|洛杉矶|洛杉磯|纽约|紐約|西雅图|西雅圖|united\s*states|america|(?:^|[^a-z])USA?(?:[^a-z]|$)

# South Korea · 匹配朋友订阅对应地区并测速
South Korea = url-test,interval=300,tolerance=100,timeout=5,url=http://www.gstatic.com/generate_204,policy-regex-filter=(?i)🇰🇷|韩国|韓國|首尔|首爾|korea|seoul|(?:^|[^a-z])KR(?:[^a-z]|$)

[Rule]
# 拦截 HTTPDNS
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/BlockHttpDNS/BlockHttpDNS.list,REJECT

# 香港银行直连，排除 sc.com 与 zainvest.group（逻辑规则待实机确认）
AND,((RULE-SET,https://raw.githubusercontent.com/EpochTX/EpochTX/716cc576706a50772932c8a8e8b5241acdced4d7/rules/HKBank/HKBank.list),(NOT,((DOMAIN-SUFFIX,sc.com))),(NOT,((DOMAIN-SUFFIX,zainvest.group)))),DIRECT

# Tello 通信
RULE-SET,https://raw.githubusercontent.com/AceyDeng/Acey-s-/main/Tello.list,Tello

# Apple Intelligence 优先匹配
RULE-SET,https://raw.githubusercontent.com/AceyDeng/Acey-s-/main/SiriAI.list,Siri AI,force-remote-dns

# TikTok
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/TikTok.list,TikTok,force-remote-dns

# 通用 AI
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/AIGC.list,AI,force-remote-dns

# 苹果服务
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/Apple.list,Apple

# Netflix（优先于 Microsoft）
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/Netflix.list,Netflix,force-remote-dns

# 微软服务
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/Microsoft.list,Microsoft,force-remote-dns

# Telegram
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/Telegram.list,Telegram,force-remote-dns

# 游戏服务
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/Game.list,Game,force-remote-dns

# PayPal
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/PayPal.list,PayPal,force-remote-dns

# YouTube
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/YouTube.list,YouTube,force-remote-dns

# Disney
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/Disney.list,Disney,force-remote-dns

# 哔哩哔哩
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/BiliBili.list,Bilibili

# 国内影音
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/ChinaMedia.list,China Media

# 全球影音
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/GlobalMedia.list,Global Media,force-remote-dns

# Google
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/Google.list,Google,force-remote-dns

# 海外服务
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/Proxy.list,Global Proxy,force-remote-dns

# 国内域名
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/China.list,DIRECT

# 局域网直连
RULE-SET,LAN,DIRECT

# 国内 IP 直连
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/ChinaCIDR.list,DIRECT

# 未命中规则
FINAL,Final,force-remote-dns

[URL Rewrite]
# Google 中国域名跳转
'^https?://(?:www\.)?g\.cn(?=[:/?#]|$)' 'https://www.google.com' 302

# Google 中国域名跳转
'^https?://(?:www\.)?google\.cn(?=[:/?#]|$)' 'https://www.google.com' 302
