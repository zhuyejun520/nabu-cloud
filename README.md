Nabu 平板资源库。

附件名是 **base64url 编码**，因为 GitHub 只接受 ASCII 文件名。
解码后是 `文件夹_文件名`，例如：

```
SVBB6L2v5Lu2X+S6keWOn+elgl83LjIuMC5pcGE
  → IPA软件_云原神_7.2.0.ipa
```

`manifest.json` 里有完整映射，工具箱「云端下载」会自动还原中文名与文件夹分组。

大于 1.9 GiB 的文件切成 `xxx.7z.001/002/...`，工具箱会合并后解压。
