# fei的商店 · WooCommerce 工具店（源码归档）

线上店铺「fei的商店」的**主题与插件源码归档**。

站点运行环境：阿里云轻量应用服务器（2 vCPU / 2 GiB），WordPress 7.2 + WooCommerce 9.7.1 + MariaDB，Nginx + PHP。

这个仓库只收录**站点正在启用的主题和插件**。WordPress 内核、WooCommerce 本体、`uploads/`、`wp-config.php` 与数据库都不放进来——那部分是 160 MB 以上的原版代码，配置里还有明文数据库口令，不适合进公开仓库。

## 目录

| 路径 | 内容 | 版本 | 体积 |
| --- | --- | --- | --- |
| `themes/titan-tools-center/` | 站点当前启用主题，工具/五金店风格（Titan Tools Center） | 2.3.1 | 12 MB |
| `plugins/wenprise-alipay-checkout-for-woocommerce/` | 支付宝当面付/网页支付网关 | 3.1.2 | 1.0 MB |
| `plugins/classic-editor/` | 经典编辑器（关掉区块编辑器） | 1.7.0 | 148 KB |

## 店铺定位

工具与软件服务两类商品，目前在售 12 件，代表商品：

- 936 恒温焊台
- T12 智能焊台
- 智能焊台
- 微信小程序定制开发
- 商城服务器部署服务
- AI 智能体定制开发

## 仓库未收录的部分

服务器 `wp-content` 下另有 13 个主题和 2 个插件（均为官方或第三方原版，未修改）：

| 主题 | 版本 | 体积 | | 插件 | 版本 | 体积 |
| --- | --- | --- | --- | --- | --- | --- |
| astra | 4.9.0 | 24 MB | | woocommerce | 9.7.1 | 56 MB |
| zakra | 4.1.4 | 16 MB | | akismet | 5.3.6 | 464 KB |
| kadence | 1.2.18 | 12 MB | | | | |
| neve | 4.0.1 | 12 MB | | | | |
| twentytwentyfive | 1.0 | 8.6 MB | | | | |
| go | — | 4.7 MB | | | | |
| woostify | 2.3.9 | 4.4 MB | | | | |
| ipsum | 1.0 | 3.7 MB | | | | |
| context-blog | 1.1.8 | 3.6 MB | | | | |
| twentytwentyfour | 1.3 | 3.3 MB | | | | |
| twentytwentythree | 1.6 | 2.8 MB | | | | |
| popularfx | 1.2.6 | 1.2 MB | | | | |
| ink-context-blog | 1.0.5 | 896 KB | | | | |

需要全量镜像时按下面的命令抽取即可。

## 许可证

- Titan Tools Center：GPL v2 or later（Titan Themes）
- Classic Editor：GPL v2 or later（WordPress Contributors）
- Wenprise Alipay Payment Gateway：版权归 WordPress 智库（wpzhiku.com），此处仅作自有站点部署归档，未做修改再分发

## 如何更新这份归档

在服务器上抽取启用中的主题与插件，覆盖本地后提交：

```bash
# 服务器侧（wp-content 目录）
tar czf - themes/titan-tools-center \
         plugins/wenprise-alipay-checkout-for-woocommerce \
         plugins/classic-editor > /tmp/wp-src.tar.gz

# 本地
scp root@<server>:/tmp/wp-src.tar.gz .
tar xzf wp-src.tar.gz && rm wp-src.tar.gz
git add -A && git commit -m "sync: wp-content 主题与插件" && git push
```
