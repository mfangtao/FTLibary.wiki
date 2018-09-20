#涛锅锅常用方法封装

说明:涛锅锅自用方法封装,目前只有少量方法,后续会持续更新

##1.FDateUtils 时间格式化,就像微信朋友圈那样时间显示
```
showTimeText(历史时间)
```
##2.FOSUtils 获取系统版本    小米or华为or其他
```
OSUtils.getRomType()

public enum ROM_TYPE {
        MIUI,
        FLYME,
        EMUI,
        OTHER
    }

```
##3.FCommon 常用方法
* MD5加密
```
md5(String string)
```
* AlertDialog提示，只有一个确定按钮，title统一为  温馨提示
```
DialogHint(Context contxt, String message)
```
* 获取手机型号
```
getMobileType()
```
* 获取IMEI
```
imeiString(Context context)
```
* 获取应用版本名称
```
getVersionName(Context context)
```
* 获取APP版本号
```
getVersionCode(Context mContext)
```
* 复制内容到粘贴板
```
copy(String data, Context context)
```
* 保存网络图片到本地相册
```
saveImageToPhotos(Context context, String url)
```
##4.view
* gridView 自动计算高度
```
FGridView
```
* ListView上拉加载更多
```
FLoadMoreListView
```
* 圆形ImageView
```
FRoundImageView
```