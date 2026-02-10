# 4.1.7.30 版本

# 数据库
路径： db_storage/wxid下

contact->联系人
message->消息

## 加密方式
<img width="634" height="380" alt="image" src="https://github.com/user-attachments/assets/bba1a468-dc2b-483f-823c-de0955af87bc" />
使用sqlcipher4加密
先根据sqlcipher_api_routines定位到所有的sqlite3的RVA
然后根据"com.Tencent.WCDB.Config.Cipher"全局变量的引用定位出来setCipherKey方法
<img width="1379" height="340" alt="image" src="https://github.com/user-attachments/assets/83813e0f-7817-46f0-9314-6c24deaa36a4" />
因为是C++,所以 rdx+8 才是数据库key的地址

frida写了个dbkey.js脚本，直接重启微信取到key:
<img width="705" height="299" alt="image" src="https://github.com/user-attachments/assets/83ba8155-a023-4675-b7f3-dd2e26553c05" />

然后每个dbfile的的前16字节为salt，根据key+salt生成最后的raw_key，就是原始口令，用原始口令就可以用DB Browser工具打开数据库了
<img width="810" height="131" alt="image" src="https://github.com/user-attachments/assets/d7638281-c5fa-4b62-9c43-b7be569eb38c" />




