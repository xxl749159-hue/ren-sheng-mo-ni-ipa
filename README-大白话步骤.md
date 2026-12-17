# 人生模拟 IPA：不用 Mac 的做法（大白话版）

## 先说清三件事
1. 网页文件改后缀变不成 IPA。IPA 里面必须有一个真正编译出来的 iOS 程序，这个程序打开后再显示你的游戏网页。
2. 编译这一步只能在 Mac 上做。你没有 Mac、我这边也没有，但 GitHub 有免费的 Mac 机器可以借来编译，这就是下面的办法。
3. 编译出来的是**没签名的 IPA**。它还不能直接装，要用你自己的证书在 ESign / Feather 里签一下才能装——这一步你本来就会。

还有一个要提前知道的：IPA 版的存档和网页版是分开的，网页版玩到的进度不会带过来，IPA 版是新存档。以后更新 IPA 时，只要包名不变、用同一个证书覆盖安装，存档一般还在。

## 这个压缩包里是什么（已经给你配好了）
- `RenShengMoNi/index.html`：你的游戏，就是你发我的那个文件，一个字没改。
- `RenShengMoNi/AppDelegate.swift`、`ViewController.swift`：那个“壳”程序，作用就是全屏打开游戏网页，并让存档关掉 App 再打开还在。
- `RenShengMoNi/Assets.xcassets/`：App 图标（绿底白卡“人生”两个字，不喜欢以后可以换）。
- `project.yml`：告诉编译工具这个 App 叫什么、包名是什么（com.selene.renshengmoni）。
- `.github/workflows/build-ipa.yml`：告诉 GitHub 的 Mac 机器怎么编译、怎么打包成 IPA。

## 你要做的（每步为什么）
1. **注册/登录 GitHub**（github.com）。为什么：借它的 Mac 编译，得先有个账号。免费的就行。
2. **新建一个仓库**（Repository），名字随便，比如 `renshengmoni`，选 Public（公开）。为什么：公开仓库用 Mac 编译不花钱；私有仓库的 Mac 时间要收费。注意：公开的意思是别人能看到这个游戏的代码，你介意的话先跟我说，我们再想别的办法。
3. **把这个压缩包解压后的所有文件传上去**（仓库页面有 “uploading an existing file”）。为什么：GitHub 的 Mac 只能编译它那里的文件。注意 `.github` 是隐藏文件夹，传的时候别漏了它，漏了就不会自动编译。
4. **点仓库上方的 Actions，等它跑完**（一般几分钟，绿勾就是成功）。为什么：这一步就是在借来的 Mac 上真编译。
5. **点进跑完的那次记录，在最下面 Artifacts 里下载 `RenShengMoNi-IPA`**，解压得到 `RenShengMoNi.ipa`。为什么：这就是编译好的 IPA 文件。
6. **把 IPA 发到手机，用你的证书在 ESign / Feather 里签名安装**。为什么：没签名的 IPA iPhone 不让装，你的证书就是用来过这一关的。

哪一步卡住就截图发我，我看图告诉你点哪。

## 不想折腾的备选
如果只是想在桌面有个图标点开就玩：用 Safari 打开游戏链接 → 分享按钮 → “添加到主屏幕”。不用签名、不用编译，但它本质还是网页，存档跟着 Safari 走，清理 Safari 数据存档会没。
