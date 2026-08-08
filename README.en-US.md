

# v2ary2clash
* Convert v2ray subscriptions to clash subscriptions
* Convert ssr subscriptions to [clashr](https://t.me/clashr4ssr) subscriptions
## Usage
#### Main Program:
* macOS:    clashconfig-darwin-amd64
* windows:  clashconfig-windows-amd64
* Linux 64: clashconfig-linux-amd64
* Raspberry Pi:    clashconfig-linux-armv7
#### How to use:
1. Download, extract, and run the main program corresponding to your operating system. By default, the program will listen on 0.0.0.0:5050.
2. Set up your clash subscription link using the format below, or you can directly access it via a browser to download the configuration file and set it up manually.
##### v2ray to clash
```
http://127.0.0.1:5050/v2ray2clash?sub_link=REPLACE_WITH_YOUR_V2RAY_SUBSCRIPTION_LINK
```
##### ssr to clashr
```
http://127.0.0.1:5050/ssr2clashr?sub_link=REPLACE_WITH_YOUR_SSR_SUBSCRIPTION_LINK
```
## References:
- [Godlike Rules](https://github.com/ConnersHua/Profiles)
