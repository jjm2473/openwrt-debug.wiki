Welcome to the openwrt-debug wiki!

### Usage
```bash
echo 'src-git debug https://github.com/jjm2473/openwrt-debug.git;main' > feeds.conf
./scripts/feeds update debug
./scripts/feeds install -d y struct-dump
make defconfig
grep 'CONFIG_PACKAGE_kmod-struct-dump=y' .config || exit
make V=s package/struct-dump/{clean,compile}
ls build_dir/target-*/linux-*/debug/struct-dump/
```