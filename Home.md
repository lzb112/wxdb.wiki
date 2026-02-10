
# 4.1.7.30 版本

## 数据库

**路径：** `db_storage/wxid` 下

- `contact` -> 联系人
- `message` -> 消息

## 加密方式

<img width="634" height="380" alt="image" src="https://github.com/user-attachments/assets/bba1a468-dc2b-483f-823c-de0955af87bc" />

使用 **sqlcipher4** 加密

### 定位方法

1. 先根据 `sqlcipher_api_routines` 定位到所有的 sqlite3 的 RVA
2. 然后根据 `"com.Tencent.WCDB.Config.Cipher"` 全局变量的引用定位出来 `setCipherKey` 方法

<img width="1379" height="340" alt="image" src="https://github.com/user-attachments/assets/83813e0f-7817-46f0-9314-6c24deaa36a4" />

### 密钥获取

因为是 C++，所以 `rdx+8` 才是数据库 key 的地址。

使用 Frida 写了个 `dbkey.js` 脚本，直接重启微信取到 key：

<img width="705" height="299" alt="image" src="https://github.com/user-attachments/assets/83ba8155-a023-4675-b7f3-dd2e26553c05" />

### 数据库解密

- 每个 dbfile 的前 **16 字节**为 salt
- 根据 `key + salt` 生成最后的 `raw_key`（原始口令）
- 使用原始口令就可以用 DB Browser 工具打开数据库了

<img width="810" height="131" alt="image" src="https://github.com/user-attachments/assets/d7638281-c5fa-4b62-9c43-b7be569eb38c" />