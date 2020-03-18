
* 离线下载docker images。 大image经常下载途中失败，即使layer缓存也多次重试失败可考虑下面这个文件

[https://raw.githubusercontent.com/moby/moby/master/contrib/download-frozen-image-v2.sh](https://raw.githubusercontent.com/moby/moby/master/contrib/download-frozen-image-v2.sh)

* eg：  bash download-frozen-image-v2.sh ubuntu ubuntu:latest
* 依赖：yum install jq go