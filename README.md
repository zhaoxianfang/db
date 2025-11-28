# 数据库操作

![](https://img.shields.io/packagist/dt/zxf/db) ![](https://img.shields.io/github/stars/zhaoxianfang/db.svg) ![](https://img.shields.io/github/forks/zhaoxianfang/db.svg) ![](https://img.shields.io/github/tag/zhaoxianfang/db.svg) ![](https://img.shields.io/github/release/zhaoxianfang/db.svg) ![](https://img.shields.io/github/issues/zhaoxianfang/db.svg)


## 📦 安装

```bash
composer require zxf/db
```
## 配置

### Laravel
发布配置
````php
php artisan vendor:publish --provider="zxf\Db\Providers\DbServiceProvider"
````

### 其他框架
把配置文件 `config/db.php` 复制到框架对应的配置文件目录
