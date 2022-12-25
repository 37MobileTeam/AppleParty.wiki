Welcome to the AppleParty wiki!

### 3.2 使用说明

因为账号记录是存放在 Keychain 里，所以首次打开时，会提示需要访问**钥匙串**：

![AppleParty-01.png](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/d59f3db38ca3404d9d6e4200f21e4a75~tplv-k3u1fbpfcp-watermark.image?)

> 如果点击“拒绝”，则不会保存账号和密码信息。

然后，会显示主界面：

![AppleParty-02.png](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/92ec2fedb7474f48b330b2c35e4ead91~tplv-k3u1fbpfcp-watermark.image?)

默认情况下弹出登陆界面，也可以点击取消登陆（快捷键`esc`）：

![AppleParty-03.png](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/1f5f51f0478c43cba38b33e1f3aeed59~tplv-k3u1fbpfcp-watermark.image?)


现在默认登陆都需要双重认证：
![AppleParty-04.png](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/bf29dc92b2764b4ebec38e5347d3811b~tplv-k3u1fbpfcp-watermark.image?)


如果需要使用短信验证码，可以点击“发送短信验证码”，如果希望通过语言验证码，可以勾选“拨打语言来电”切换：
![AppleParty-05.png](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/67aae4e6f00d4994b7714a28a42b27f6~tplv-k3u1fbpfcp-watermark.image?)



#### 3.2.1 批量上传内购买项目和商店素材
点击“我的 App”，显示帐号所有的App，可以操作内购买项目管理和商店素材管理。

![AppleParty-06.png](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/afe2b079a39541299b073c7df0d86b1b~tplv-k3u1fbpfcp-watermark.image?)

点击内购管理，显示当前已有的内购品项列表:

![AppleParty-07.png](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/ee478e3bd8e848acb3f8138a2b9cd0da~tplv-k3u1fbpfcp-watermark.image?)

* 刷新：刷新当前App的内购品项列表（刚刚上传的品项不会马上生效，所以可以手动刷新）
* 导入表格：通过固定表格的形式，批量创建内购品项
* 导出表格：导出所有品项的信息 Excel 表
* 导出品项 ID：导出品项productID和内购品项id的对应表
* 下载表格示例：批量创建内购品项的示例 Excel 表格

表格格式更新，删除无法字段，支持多种本地化语言：
![AppStoreConnectAPI-05](https://user-images.githubusercontent.com/11418363/209473406-fdce9b6b-91e7-4c86-8041-3ceebf6842eb.png)

支持多种本地化语言，通过在表格最后的列增加，本地化语言标识，每种语言增加2列，分别对应本地化的名字和描述。
![AppStoreConnectAPI-06](https://user-images.githubusercontent.com/11418363/209473415-5e14e0f3-8cf9-498a-9355-9104c1d39114.png)

内购列表更新支持不同的价格国家地区的价格显示：
![AppStoreConnectAPI-07](https://user-images.githubusercontent.com/11418363/209473423-adb48f1c-80eb-4906-81bc-b6fa808e215b.png)


导入表格后，首次需要设置 API 密钥：
![AppStoreConnectAPI-08](https://user-images.githubusercontent.com/11418363/209473425-20fd6b39-a4fa-47bf-9900-b9df4f1238bb.png)

> 密钥获取，参考本文：[使用 App Store Connect API 批量创建内购商品 - 掘金](https://juejin.cn/post/7181099247956131896)。

提交后，会自动执行上传，如果存在的商品会更新内容，成功时：
![AppStoreConnectAPI-09](https://user-images.githubusercontent.com/11418363/209473431-3ad570e3-c638-4021-8b37-7a6e6435eb82.png)


**批量素材上传**

点击“素材一键导入”一键上传，素材可以分别在不同尺寸下显示。


![AppleParty-11.png](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/bbf4646dca7b4c8e98f552114fe8e250~tplv-k3u1fbpfcp-watermark.image?)

对应的尺寸，上传视频和截图后，填写排序的位置和视频海报帧：

![AppleParty-12.png](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/69bdb394a69f4e448636647a41c5dbd3~tplv-k3u1fbpfcp-watermark.image?)

> 可点击右上角 `？`按钮查看帮助文档。

#### 3.2.2 其它扩展功能

邮箱功能，一方面是可以设置快速邮件发送，另一方面是工具效率自动邮箱的通知需求。

![AppleParty-13.png](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/96b33c06f2d3485e98966898e4fe627c~tplv-k3u1fbpfcp-watermark.image?)

二维码功能也是一个工作中的小痛点。

![AppleParty-14.png](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/2fec93fb9f0242f48f9e40a14d423980~tplv-k3u1fbpfcp-watermark.image?)
