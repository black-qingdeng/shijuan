# 拾卷

一个人的书斋：一个安静、极简的电子书阅读器，纯前端、可离线、可装到主屏幕。

- 认得 EPUB、PDF、MOBI / AZW3、FB2、CBZ、DOCX、HTML、Markdown 与 TXT；zip、RAR、7z、tar、gz 压缩包会自动拆开（RAR / 7z 由附带的 7-Zip WebAssembly 版解压，见 vendor/7z-wasm 里的许可），一次收下里面所有的书
- 翻页与无缝滚动、竖排、划线笔记、书签、朗读、生词温习、分类、私密书架、PDF 转文字版、读书日历、年度回顾
- 设了密码的 zip / RAR / 7z、PDF、Word（.docx）和 EPUB：收书时输入密码就能打开。压缩包、Word、EPUB 解开后存进书架；用对过的密码记在本机，下次自动先试，不写进备份，可在设置里忘掉。带 DRM 版权保护的书打不开
- 繁简转换：只改显示，不改书，划线与笔记的位置不变；搜索不分繁简（opencc-js，MIT / Apache-2.0，见 vendor/opencc）
- 离线词典：选中字词点「词典」。英文用 ECDICT（MIT，约 18 万词，见 vendor/ecdict）；中文释义来自《重編國語辭典修訂本》，© 中華民國教育部，CC BY-ND 3.0 TW，见 vendor/moedict
- PDF 转文字版：扫描件和乱码页用文字识别。「准」是 PaddleOCR PP-OCRv6（Apache-2.0，见 vendor/paddleocr），认得竖排与旧书；「快」是 tesseract.js（Apache-2.0，见 vendor/tesseract），iPhone App 里是系统自带的识别
- 生词本：按语言、考试级别（中考到 GRE）、出处和自己的分类来看、来温习；温习用 FSRS 算法排日子（ts-fsrs，MIT，见 vendor/ts-fsrs）
- 找书：内置维基文库、互联网档案馆、古登堡计划三个书源，可添加自己的 OPDS 书源（如 Calibre），书源能导入导出
- 对照翻译：Chrome 里用浏览器自带的本机离线翻译；也可选择连接 Claude（填你自己的 Anthropic API Key，只存本机），不连也完全能读
- 同一 Wi-Fi 互传：一台手机的 App 里点「等对方来连」，另一台 App 或网页版填上地址和六位连接码，书、进度、划线、生词互相补齐；电脑也可以直接用浏览器打开手机显示的地址传书。局域网里是不加密的 http，靠连接码把关，用完即关
- 网盘自动同步（仅 App）：填自己的 WebDAV 网盘（坚果云、群晖、Nextcloud 等），两台手机的进度和笔记自动合并，书按本取回。账号密码只存本机，不写进备份
- 不开上面两项时，书与笔记只存在你自己的设备里，不上传；也可以用「备份全部 / 从备份恢复」搬运

打开网页后：iPhone 用 Safari「分享 → 添加到主屏幕」，Mac 用 Safari「文件 → 添加到程序坞」。

安卓手机：[下载青灯 App](https://github.com/black-qingdeng/shijuan/releases/latest/download/qingdeng.apk)，点开安装即可。以后更新下载同一个链接，直接覆盖安装，不要先卸载，否则书会一起删掉。
