#### Hello everyone! So, i made the community made "plugin" for python to use functionality of the whitelists
> WARNING: This is **not a real plugin**, you need to** install file with plugin first**!
    Also, this only supports **username and password whitelists**, but i will inplement this soon anyway (this means you cant add, remove, whitelist and blacklist people in hwid or ip whitelists)
# Preparing
Firstly, you need to install the file with class you need to use
1. Download the [file in github](https://github.com/alexbomb6666/yaris-example) (yaris.py)
2. Place it in your project directory
3. Add this code to your main .py file: (you need )
```python
import requests
from yaris import Yaris
yaris = Yaris()
yaris.set_public_key(***Your whitelist public key here***) #place your public whitelist key here
yaris.set_private_key(***Your whitelist private key here***) #place your private key here
```
### Reminder
>To use "plugin", you need to install "requests" plugin. To do so, open the console in your code editor and write:
```bash
pip install requests
```
