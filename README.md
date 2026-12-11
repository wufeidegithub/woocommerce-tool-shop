# fei的商店 · WooCommerce 工具店（源归档）

线上店铺「fei的商店」的主题与插件归档。

运行环境：阿里云轻量应用服务器（2 vCPU / 2 GiB），WordPress 7.2 + WooCommerce 9.7.1 + MariaDB，Nginx + PHP。

## 仓库内容

- `README.md`：说明与清单
- `wp-content-2026-12-11.tar.gz`：站点启用中的主题与插件快照（19 MB 解包 / 214 个文件）

快照包含：

| 路径 | 内容 | 版本 |
| --- | --- | --- |
| `themes/titan-tools-center/` | 启用中主题，工具/五金店风格 | 2.3.1 |
| `plugins/wenprise-alipay-checkout-for-woocommerce/` | 支付宝网关 | 3.1.2 |
| `plugins/classic-editor/` | 经典编辑器 | 1.7.0 |

## 还原

```bash
cd <wordpress>/wp-content
tar xzf wp-content-2026-12-11.tar.gz
```

## 未收录

WordPress 内核、WooCommerce 本体（56 MB）、其余 13 个官方主题、`uploads/`、`wp-config.php` 与数据库。配置里有明文数据库口令，不进公开仓库。

## 店铺定位

工具与软件服务两类，在售 12 件，代表商品：936 恒温焊台、T12 智能焊台、智能焊台、微信小程序定制开发、商城服务器部署服务、AI 智能体定制开发。

## 许可证

Titan Tools Center：GPL v2 or later（Titan Themes）。Classic Editor：GPL v2 or later（WordPress Contributors）。Wenprise Alipay Payment Gateway：版权归 WordPress 智库（wpzhiku.com），仅作自有站点部署归档。
