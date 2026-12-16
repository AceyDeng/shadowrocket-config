[General]
# LAN and local bypasses
bypass-system = true
skip-proxy = 127.0.0.0/8,192.168.0.0/16,10.0.0.0/8,172.16.0.0/12,162.14.0.0/16,211.99.96.0/19,162.159.192.0/24,162.159.193.0/24,162.159.195.0/24,fc00::/7,fe80::/10,localhost,*.local,captive.apple.com,passenger.t3go.cn,*.ccb.com,wxh.wo.cn,*.abcchina.com,*.abcchina.com.cn
tun-excluded-routes = 10.0.0.0/8,127.0.0.0/8,169.254.0.0/16,172.16.0.0/12,192.168.0.0/16,224.0.0.0/4,255.255.255.255/32

# IPv6
ipv6 = false
prefer-ipv6 = false

# Public DoH: Alibaba, 360 and Tencent
dns-server = https://dns.alidns.com/dns-query,https://doh.360.cn/dns-query,https://doh.pub/dns-query
fallback-dns-server = https://doh.pub/dns-query
dns-fallback-system = false
dns-direct-system = false
hijack-dns = 8.8.8.8:53,8.8.4.4:53,1.1.1.1:53,1.0.0.1:53,223.5.5.5:53,119.29.29.29:53

# Real IP exceptions for games, STUN and local IP aliases
always-real-ip = *.msftncsi.com,*.msftconnecttest.com,*.srv.nintendo.net,*.stun.playstation.net,xbox.*.microsoft.com,*.xboxlive.com,*.battlenet.com.cn,*.battlenet.com,*.blzstatic.cn,*.battle.net,*.turn.twilio.com,*.stun.twilio.com,stun.syncthing.net,stun.*,127.*.*.*.sslip.io,127-*-*-*.sslip.io,*.127.*.*.*.sslip.io,*-127-*-*-*.sslip.io,127.*.*.*.nip.io,127-*-*-*.nip.io,*.127.*.*.*.nip.io,*-127-*-*-*.nip.io

# Do not fall back to direct if the selected node does not support UDP
udp-policy-not-supported-behaviour = REJECT

[Proxy Group]
加密货币 = select,🇯🇵JP,🇭🇰HK,🇨🇳TW,🇸🇬SG,🇺🇸US
影音平台 = select,🇭🇰HK,🇯🇵JP,🇨🇳TW,🇸🇬SG,🇺🇸US
AI = select,🇯🇵JP,🇨🇳TW,🇸🇬SG,🇺🇸US
TikTok = select,🇯🇵JP,🇨🇳TW,🇸🇬SG,🇺🇸US
社交媒体 = select,🇭🇰HK,🇯🇵JP,🇨🇳TW,🇸🇬SG,🇺🇸US
谷歌 = select,🇭🇰HK,🇯🇵JP,🇨🇳TW,🇸🇬SG,🇺🇸US
其他 = select,🇭🇰HK,🇯🇵JP,🇨🇳TW,🇸🇬SG,🇺🇸US
漏网之鱼 = select,🇭🇰HK,🇯🇵JP,🇨🇳TW,🇸🇬SG,🇺🇸US,DIRECT
🇺🇸US = url-test,interval=300,tolerance=100,timeout=5,url=http://www.gstatic.com/generate_204,policy-regex-filter=🇺🇸|US|USA|America|america|United States|美国|凤凰城|洛杉矶|西雅图|芝加哥|纽约|沪美|美
🇯🇵JP = url-test,policy-select-name=🇯🇵 JAPAN 11,interval=300,tolerance=100,timeout=5,url=http://www.gstatic.com/generate_204,policy-regex-filter=🇯🇵|JP|Japan|japan|Tokyo|tokyo|日本|东京|大阪
🇨🇳TW = url-test,policy-select-name=🇨🇳 TAIWAN 03,interval=300,tolerance=100,timeout=5,url=http://www.gstatic.com/generate_204,policy-regex-filter=🇨🇳(?=[^A-Za-z0-9]*(?:TW|TWN|Taiwan|Taipei|TAIWAN|TAIPEI|taiwan|台湾|台灣|台北|台中|新北|彰化))|TW|TWN|Taiwan|Taipei|TAIWAN|TAIPEI|taiwan|台湾|台灣|台北|台中|新北|彰化
🇭🇰HK = url-test,policy-select-name=🇭🇰 HONG KONG 19,interval=300,tolerance=100,timeout=5,url=http://www.gstatic.com/generate_204,policy-regex-filter=🇭🇰|HK|Hong|hong|香港|深港|沪港|京港|港
🇸🇬SG = url-test,url=http://www.gstatic.com/generate_204,interval=600,tolerance=0,timeout=5,select=0,policy-regex-filter=🇸🇬|SG|Sing|sing|新加坡|狮城|沪新|京新|深新|杭新|广新

[Rule]
# System · 系统与局域网
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/BlockHttpDNS/BlockHttpDNS.list,REJECT
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Lan/Lan.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/LingJingMaster/Shadowrocket-Rules/main/ApplePush.list,DIRECT

# Subscription · 吹雪云
DOMAIN,xn--9kqs1lo79d.cc,DIRECT

# Speed Test · 网络测速
DOMAIN-SUFFIX,ippure.com,其他,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/AceyDeng/Acey-s-/main/Speedtest.list,其他,force-remote-dns

# X & Grok
RULE-SET,https://raw.githubusercontent.com/AceyDeng/Acey-s-/main/Grok_Intelligence.list,AI,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Twitter/Twitter.list,社交媒体,force-remote-dns

# Telecom & Payment · 通信与支付
RULE-SET,https://raw.githubusercontent.com/AceyDeng/Acey-s-/main/Tello.list,其他,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/PayPal/PayPal.list,🇺🇸US,force-remote-dns

# Amazon · 海外购物
# Amazon Shopping · 亚马逊购物
DOMAIN-SUFFIX,amazon.com,其他,force-remote-dns
DOMAIN-SUFFIX,amazon.co.jp,其他,force-remote-dns
DOMAIN-SUFFIX,amazon.co.uk,其他,force-remote-dns
DOMAIN-SUFFIX,amazon.de,其他,force-remote-dns
DOMAIN-SUFFIX,amazon.sg,其他,force-remote-dns
DOMAIN-SUFFIX,amazon.com.au,其他,force-remote-dns
DOMAIN-SUFFIX,amazon.ca,其他,force-remote-dns

# Amazon Images · 商品图片
DOMAIN-SUFFIX,amazonimages.com,其他,force-remote-dns
DOMAIN-SUFFIX,media-amazon.com,其他,force-remote-dns
DOMAIN-SUFFIX,images-amazon.com,其他,force-remote-dns
DOMAIN-SUFFIX,ssl-images-amazon.com,其他,force-remote-dns

# Amazon Payment & Links
DOMAIN-SUFFIX,amazonpay.com,其他,force-remote-dns
DOMAIN-SUFFIX,amzn.to,其他,force-remote-dns
DOMAIN-SUFFIX,amzn.com,其他,force-remote-dns

RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Spotify/Spotify.list,影音平台,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/AceyDeng/Acey-s-/main/ctm-clubsim.list,其他,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/AceyDeng/Acey-s-/main/octopus-hk.list,其他,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/AceyDeng/Acey-s-/main/HK_Banks.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Cryptocurrency/Cryptocurrency.list,加密货币,force-remote-dns

# 淘宝 / 饿了么 · 直连
DOMAIN-SUFFIX,ele.me,DIRECT
DOMAIN-SUFFIX,taobao.com,DIRECT
DOMAIN-SUFFIX,tmall.com,DIRECT
DOMAIN-SUFFIX,alicdn.com,DIRECT
DOMAIN-SUFFIX,taobaocdn.com,DIRECT
DOMAIN-SUFFIX,alipay.com,DIRECT
DOMAIN-SUFFIX,alipayobjects.com,DIRECT
DOMAIN-SUFFIX,alibaba.com,DIRECT
DOMAIN-SUFFIX,aliyun.com,DIRECT
DOMAIN-SUFFIX,mmstat.com,DIRECT
DOMAIN-SUFFIX,tb.cn,DIRECT

# Mobile Games · 手游
RULE-SET,https://raw.githubusercontent.com/AceyDeng/Acey-s-/main/HPJY.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/AceyDeng/Acey-s-/main/PUBG.list,其他,force-remote-dns

# Social & Meta · 社交
# 抖音媒体 · 直连
DOMAIN-SUFFIX,douyincdn.com,DIRECT
DOMAIN-SUFFIX,douyinliving.com,DIRECT
DOMAIN-SUFFIX,douyinvod.com,DIRECT
DOMAIN-SUFFIX,douyinpic.com,DIRECT
DOMAIN,v9-awememusicpgc.amemv.com,DIRECT
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/TikTok/TikTok.list,TikTok,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Line/Line.list,社交媒体,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Instagram/Instagram.list,社交媒体,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Threads/Threads.list,社交媒体,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Whatsapp/Whatsapp.list,社交媒体,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/VPSDance/ai-proxy-rules/main/rules/surge/meta-ai.list,社交媒体,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Facebook/Facebook.list,社交媒体,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Discord/Discord.list,其他,force-remote-dns

RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Telegram/Telegram.list,其他,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Reddit/Reddit.list,其他,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Pinterest/Pinterest.list,其他,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Snap/Snap.list,其他,force-remote-dns

# Development · 开发服务
RULE-SET,https://raw.githubusercontent.com/AceyDeng/Acey-s-/main/yahoo.list,其他,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/GitHub/GitHub.list,其他,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/GitLab/GitLab.list,其他,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Atlassian/Atlassian.list,其他,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/AOL/AOL.list,其他,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Wikipedia/Wikipedia.list,其他,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Twitch/Twitch.list,其他,force-remote-dns

# AI · 人工智能
# Grok Bot · Cursor
DOMAIN-SUFFIX,cursor-cdn.com,AI,force-remote-dns
DOMAIN-SUFFIX,cursor.com,AI,force-remote-dns
DOMAIN-SUFFIX,cursor.sh,AI,force-remote-dns
DOMAIN-SUFFIX,cursorapi.com,AI,force-remote-dns
DOMAIN-SUFFIX,cursorvm.com,AI,force-remote-dns

# Claude · 补充域名
DOMAIN-SUFFIX,claude.com,AI,force-remote-dns
DOMAIN-SUFFIX,claudeusercontent.com,AI,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Claude/Claude.list,AI,force-remote-dns

# Google AI · 补充域名
DOMAIN,aistudio.google.com,谷歌,force-remote-dns
DOMAIN,notebooklm.google.com,谷歌,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Gemini/Gemini.list,谷歌,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/AceyDeng/Acey-s-/main/Gamma.list,谷歌,force-remote-dns

# OpenAI · 补充域名
DOMAIN-SUFFIX,oaistatsig.com,AI,force-remote-dns
DOMAIN,cdn.openaimerge.com,AI,force-remote-dns
DOMAIN,cdn.workos.com,AI,force-remote-dns
DOMAIN,forwarder.workos.com,AI,force-remote-dns
DOMAIN,setup.workos.com,AI,force-remote-dns
DOMAIN,images.workoscdn.com,AI,force-remote-dns
DOMAIN,workos.imgix.net,AI,force-remote-dns
DOMAIN,challenges.cloudflare.com,AI,force-remote-dns
DOMAIN,rum.browser-intake-datadoghq.com,AI,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/OpenAI/OpenAI.list,AI,force-remote-dns

RULE-SET,https://raw.githubusercontent.com/AceyDeng/Acey-s-/main/Perplexity.list,AI,force-remote-dns

# Games · 游戏服务
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/Game.list,其他,force-remote-dns

# Media · 流媒体
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/YouTube/YouTube.list,影音平台,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/Disney.list,影音平台,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/BiliBili.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Netflix/Netflix.list,影音平台,force-remote-dns
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/ChinaMedia.list,DIRECT

# Global Media · 全球媒体
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/GlobalMedia.list,影音平台,force-remote-dns

# Google
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Google/Google.list,谷歌,force-remote-dns

# Apple
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Apple/Apple.list,DIRECT
DOMAIN-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Apple/Apple_Domain.list,DIRECT

# Microsoft
RULE-SET,https://raw.githubusercontent.com/Rabbit-Spec/Surge/Master/Rules/Microsoft.list,其他,force-remote-dns

# Routing · 国内与海外
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/ChinaMax/ChinaMax.list,DIRECT
DOMAIN-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/ChinaMax/ChinaMax_Domain.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Global/Global.list,其他,force-remote-dns
DOMAIN-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/Global/Global_Domain.list,其他,force-remote-dns

# GeoIP
GEOIP,CN,DIRECT,no-resolve

# Final · 最终规则
FINAL,漏网之鱼,force-remote-dns

[Host]
*.in-addr.arpa = server:system
*.ip6.arpa = server:system
*.local = server:system
localhost = 127.0.0.1

[URL Rewrite]
'^https?://(www.)?g.cn' 'https://www.google.com' 302
'^https?://(www.)?google.cn' 'https://www.google.com' 302
