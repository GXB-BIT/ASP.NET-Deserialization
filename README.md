# ASP.NET-Deserialization
ASP.NET(Webform) VIEWSTATE反序列化漏洞批量识别脚本
ASP.NET(Webform)反序列化漏洞ASP.NET(Webform) 反序列化漏洞的核心触发点是 Webform 框架中的VIEWSTATE参数 —— 该参数用于存储页面控件状态数据，默认以 Base64 编码传输，内部包含序列化的对象数据。当服务器端对 VIEWSTATE 的验证机制失效（如未启用EnableViewStateMac或密钥泄露），且直接对未经严格校验的 VIEWSTATE 数据进行反序列化时，攻击者可构造恶意序列化对象，触发漏洞实现远程代码执行（RCE）等高危操作。

工具使用方法：该脚本使用python3编写，下载项目后执行python3 .\NetDeserialization.py -k .\key.txt -u .\url.txt命令即可


usage: NetDeserialization.py [-h] -k KEYS_FILE -u URLS_FILE [--timeout TIMEOUT] [-o OUTPUT]

Verify candidate key pairs and report used MAC layout + decryption algorithm

optional arguments:

  -h, --help          show this help message and exit
  
  -k KEYS_FILE, --keys-file -k参数指定key值文件
                      
  -u URLS_FILE, --urls-file -u参数指定要检测的url文件
                      
  --timeout TIMEOUT   
  
  -o OUTPUT, --output OUTPUT
                    output file for successful matches (default:success.txt)
                      
                        
<img width="850" height="138" alt="image" src="https://github.com/user-attachments/assets/5c34e2a8-ccb2-49a7-96f3-5b936d9cb850" />

python环境无法运行的可下载exe文件

使用方法：.\NetDeserialization.exe -k key.txt -u url.txt

<img width="1099" height="331" alt="image" src="https://github.com/user-attachments/assets/a8e75217-1a2d-42fc-b9e7-f5510edba20f" />
