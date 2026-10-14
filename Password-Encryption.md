# 数据库密码加密（ENC）| Password Encryption (ENC)

> 关联 Issue / Related issues: [#312](https://github.com/baomidou/dynamic-datasource/issues/312)、[#462](https://github.com/baomidou/dynamic-datasource/issues/462)、[#488](https://github.com/baomidou/dynamic-datasource/issues/488)、[#490](https://github.com/baomidou/dynamic-datasource/issues/490)、[#598](https://github.com/baomidou/dynamic-datasource/issues/598)、[#623](https://github.com/baomidou/dynamic-datasource/issues/623)、[#367](https://github.com/baomidou/dynamic-datasource/issues/367)、[#720](https://github.com/baomidou/dynamic-datasource/issues/720)、[#168](https://github.com/baomidou/dynamic-datasource/issues/168)、[#672](https://github.com/baomidou/dynamic-datasource/issues/672)

---

## 中文

### 一、内置 ENC 用法（三步）

**1. 生成密文**（用框架自带工具，保证与解密侧算法一致）：

```java
import com.baomidou.dynamic.datasource.toolkit.CryptoUtils;

public class EncDemo {
    public static void main(String[] args) throws Exception {
        // 用内置默认密钥加密（RSA，自动分组，密文再长也不会超限）
        System.out.println("ENC(" + CryptoUtils.encrypt("my-db-password") + ")");
    }
}
```

**2. 写入配置**——`password`、`username`、`url` 均支持 `ENC(...)` 包裹：

```yaml
spring:
  datasource:
    dynamic:
      datasource:
        master:
          url: jdbc:mysql://xxx:3306/db
          username: root
          password: ENC(密文内容)     # 形如 ENC(xxxxxXXX==)
```

**3. 自定义密钥（可选）**——生成自己的公私钥后配置公钥：

```yaml
spring:
  datasource:
    dynamic:
      public-key: MFwwDQYJ...   # 全局，对所有数据源生效
      datasource:
        master:
          public-key: MFww...   # 也可单数据源单独指定
```

加密侧用 `CryptoUtils.encrypt(privateKeyString, plainText)` 配套生成。

### 二、自定义加密算法（AES / SM4 / KMS…）

`EncDataSourceInitEvent` 是**扩展点**：默认实现只处理 `ENC(...)` 的 RSA 解密；你要换算法（国密 SM4、KMS 托管密钥等），二选一：

- 注册自定义的 `DataSourceInitEvent` Bean，在 `beforeCreate` 里替换 `url/username/password`；
- 或直接覆盖 `EncDataSourceInitEvent` Bean 为你的实现（[#488](https://github.com/baomidou/dynamic-datasource/issues/488)）。

### 三、常见报错与问题

| 报错 / 问题 | 原因与解决 |
| --- | --- |
| `Data must not be longer than 53 bytes`（[#367](https://github.com/baomidou/dynamic-datasource/issues/367)） | 默认 RSA 密钥单块上限 53 字节。**不要用第三方工具加密**，用 `CryptoUtils.encrypt(...)`（内置分组逻辑）；或改用自定义算法 |
| 解密失败，报 `could not decrypt an ENC(...) property, check the public-key configuration`（4.6+） | fail-fast 设计：公钥配错/长度不匹配/密文被截断。4.6 之前会把密文当明文直接用，表现为莫名的 `Access denied`——老版本请升级以获得准确报错（[#490](https://github.com/baomidou/dynamic-datasource/issues/490)） |
| 单库配了不同 `public-key` 不生效（[#598](https://github.com/baomidou/dynamic-datasource/issues/598)、[#623](https://github.com/baomidou/dynamic-datasource/issues/623)） | 单数据源 `public-key` 优先于全局；确认配置在该数据源节点下，且密钥文本完整（Base64，无换行） |
| `url: ENC(...)` 解密失败（[#720](https://github.com/baomidou/dynamic-datasource/issues/720)） | url 同样走解密，确认密文里没有多余空格/换行 |
| 与 **jasypt** 冲突（[#168](https://github.com/baomidou/dynamic-datasource/issues/168)、[#672](https://github.com/baomidou/dynamic-datasource/issues/672)） | jasypt 默认语法**也是** `ENC(...)`，两者会互相抢解密。改 jasypt 的前后缀（`jasypt.encryptor.property.prefix`）避免撞车，或二选一 |

### 四、安全提示

- 默认内置密钥是**公开**的（源码可见），只防肩窥/误传，不防有心人；生产请用自定义公私钥或 KMS 方案；
- `public-key` 是"解密密钥"，本身不敏感（公钥），私钥只用于离线加密，**不要**把私钥提交进仓库。

---

## English

### 1. Built-in ENC in three steps

**Generate** with the bundled tool (guarantees the decrypt side matches):

```java
System.out.println("ENC(" + CryptoUtils.encrypt("my-db-password") + ")");
```

**Use** — `password`, `username` and `url` all accept `ENC(...)`:

```yaml
spring:
  datasource:
    dynamic:
      datasource:
        master:
          password: ENC(...)
```

**Custom key** — set `spring.datasource.dynamic.public-key` (global) or per datasource, and encrypt with `CryptoUtils.encrypt(privateKeyString, plainText)`.

### 2. Custom algorithms (AES / SM4 / KMS)

`EncDataSourceInitEvent` is the extension point — register your own `DataSourceInitEvent` bean, or override the `EncDataSourceInitEvent` bean, replacing `url/username/password` in `beforeCreate`.

### 3. Errors & pitfalls

| Error | Cause / fix |
| --- | --- |
| `Data must not be longer than 53 bytes` | Default RSA keys are 512-bit (53-byte blocks). Use `CryptoUtils.encrypt` (chunking built in) — don't encrypt with third-party tools |
| `could not decrypt an ENC(...) property, check the public-key configuration` (4.6+) | Fail-fast on wrong/incomplete keys. Before 4.6 the ciphertext was silently used as the password (confusing `Access denied`) — upgrade for an accurate error |
| Per-datasource `public-key` ignored | Per-datasource key wins over the global one; verify placement and Base64 completeness |
| Conflict with **jasypt** | jasypt also uses `ENC(...)` by default — change its prefix/suffix (`jasypt.encryptor.property.prefix`) or use only one of them |

### 4. Security notes

The built-in default key is public in the source — fine as a mild obfuscation only. Use custom keys or a KMS for production; never commit the private key.

---

## 相关文档 / Further reading

- [连接池常见坑 | Connection Pool Gotchas](Connection-Pool-Gotchas)
- [动态增删数据源 | Adding & Removing Datasources at Runtime](Dynamic-Add-Remove-Datasource)
- Wiki 首页 / Wiki home: [中文](Home) | [English](Home-English)
