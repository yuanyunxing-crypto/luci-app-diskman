# DiskMan 0.2.11-r3 安装说明

适用环境为 OpenWrt 25.12，本文对应 x86/64 路由器上的 LuCI 软件包管理器。

[下载 luci-app-diskman-0.2.11-r3.apk](https://chatgpt.com/library?file_id=libfile_8c8e038cd4a4819181beb14207ae9490&account_id=personal)

## 公钥是否必需

两种方式任选一种。你无需生成密钥，也无需持有私钥。安装 r3 无需 Docker、解包或重启路由器。

| 安装方式 | 是否需要导入公钥 |
| --- | --- |
| LuCI 默认上传安装 | 需要。在每台路由器上导入一次，只要公钥仍在，就可验证用同一把密钥签名的包。 |
| SSH 单次安装 | 可省略。先核对下载文件的 SHA-256，再为本次 apk 命令指定 --allow-untrusted。 |

## 方式一 · LuCI 上传安装

1. 首次安装时，以 root 登录路由器 SSH，完整执行以下命令。已有相同公钥可直接跳到第 2 步。

```sh
mkdir -p /etc/apk/keys
cat > /etc/apk/keys/diskman-r3.pem <<'EOF'
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEApeHf39b54Pmll86TJRQk
MNF04KZoS9LfNhP0BBlYWwuWtjTmVGPa6franbukD3z4gAlLSoW5P7FvAF9OKorh
90QaP3zSE3DPCqazINzfVX3I9r6RsJW5DZ20F+mrNXNE7NBsMhdCJ4pipa66xfrP
VPP2YItFC8pl2OWuU+mgRoNhn+UACuKni8KHOwXlXDrEqMqaWN5Qhk5MKBGP+vBp
BKr4mca2bHY521MSJK1KbR5liP5meHytsTFrwNP2NE0lpUNdZ+aGx4HfRyyhbJmw
vK/SUesG4D7aLP8HF6LgSOllOAK8D4TLc8RyYnWvfo+JDuejxGaa++o4Ymel/3Tr
GQIDAQAB
-----END PUBLIC KEY-----
EOF
```

2. 打开 **LuCI → 系统 → 软件包 → 上传软件包**，选择下载的 **luci-app-diskman-0.2.11-r3.apk**，确认安装。若提示安装依赖，允许软件包管理器从已配置的软件源获取。
3. 安装完成后刷新 LuCI，打开 **系统 → 磁盘管理（Disk Man）**。看到磁盘列表即可完成页面验证，无需修改分区。

## 方式二 · SSH 单次安装

将 APK 上传到路由器的 /tmp，保留原文件名。以下命令会先校验文件，只有校验成功才继续安装。--allow-untrusted 对本次 apk 调用生效，无需修改全局设置。

```sh
cd /tmp && echo '7b62b122d6296cf58e41e4b67db657b308d9df48758df5c0ba0539fd01ccf4aa  luci-app-diskman-0.2.11-r3.apk' | sha256sum -c - &&
    apk add --allow-untrusted ./luci-app-diskman-0.2.11-r3.apk
```

## 确认安装结果

```sh
apk info -e luci-app-diskman && echo 'DiskMan 已安装'
```

| 提示 | 处理方式 |
| --- | --- |
| UNTRUSTED signature | 确认上传的是 r3，并核对公钥。执行 `sha256sum /etc/apk/keys/diskman-r3.pem`，预期结果为 `c9a31ddaff2aed2c1a25bff8a15f4cc9f792701a590a5167180a2f5a8c98f070`。也可选择方式二。 |
| ADB integrity error | 核对 APK 文件名和 SHA-256。早期 r1 曾出现此错误。若 r3 哈希一致仍报错，保留完整安装输出，单靠导入公钥无法解决内容完整性错误。 |

成品 r3 已完成签名和 15 个插件文件的本地校验。文档编写时，尚未收到 OpenWrt 25.12.6 实机安装成功的回执。

[OpenWrt 官方 APK 命令说明](https://openwrt.org/docs/guide-user/additional-software/apk)
