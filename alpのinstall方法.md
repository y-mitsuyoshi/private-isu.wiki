# バイナリファイルをダウンロード

```shell
wget https://github.com/tkuchiki/alp/releases/download/v1.0.21/alp_linux_arm64.zip
```


# バイナリを解凍

```shell
unzip alp_darwin_amd64.zip
```

unzipがない場合は`apt install unzip`

# alpを使用できるようにbinに移動

```shell
mv alp /usr/local/bin/
```

# alpが使用できるかを確認

```shell
alp  --help
```