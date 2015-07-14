## iShangMai JS Methods & APIs
### Basic definition
API address list ：`Constants.js`<br><br>
Ajax Call : `ajaxRequest({API_PATH},{METHOD},{PARAM OBJECT},function(res,err){})`<br><br>
JQuery Dom7: `$`<br><br>
iShangmai Dom7: `$$`<br><br>

### Utilities `Util.js`

**Cell Swipeout Operation**<br><br>
1. Close cell when it is swipedout : `Util.closeCurrentSwiper();`<br><br>
2. Delete cell when it is swipedout : `Util.deleteCurrentSwiper();` <br><br>

**Modal**<br><br>
1. Alert : `Util.alert({message})`<br><br>
2. Prompt : `Util.prompt({title}, {text}, {okHandle}, {cancelHandle})`<br><br>
3. Loading Indicator : `Util.indicatorShow({title}) | Util.indicatorHide()`<br><br>
4. Modal Popup : `Util.popup({elId},{title},{htmlcontent if using custom popup},{(bool)usingTemplate}) | Util.closePop()`<br><br>
5. Comfirm : `Util.comfirm({title},{comfirmed function callback})`<br><br>

**Message Notification**<br>
Enqueue notification content: `AppParam.notificationPool.enqueue(options)`<br><br>
**Notification options**<br>
* `title {required}` <br><br>
Notification title
* `subtitle {required}` <br><br>
Subtitle of notification
* `message {required}` <br><br>
Content of notifiction
* `image_url {options}` <br><br>
icon of notification
* `customLayoutType {required}` <br><br>
layout type of notification -> 'none'/'quickReply'
* `onReply {required when customLayoutType equals quickReply}` <br><br>
on reply event function callback -> `function({replymessage}, {el})` where `{replymessage}` is the value of user input in field and `{el}` is the element container that renders corresponding notification item

**Local/Session Storage**<br>
* LocalStorage access : `Util.localStorage`<br><br>
Serialize object to localstorage : `Util.save(key,value)`<br><br>
Deserialize object from localstorage : `Util.load(key,value)`<br><br>
* SessionStorage access : `Util.sessionStorage`<br><br>

### Weixin `Weixin.js`
1. Show/Hide top right menu item<br>
`AppParam.weixin.enableTopRightMenu((bool){enabled})`
2. Change weixin share content <br>
`AppParam.weixin.registerCurrentShareWithCustomUrl(icon,desc,customUrl)`
3. Choose local image from device camera or device photo gallery<br>
`AppParam.weixin.chooseImage(function(localids){})`
4. Upload local image to weixin server<br>
`AppParam.weixin.uploadImage(localid,function(serverId){})`
5. Get weixin authorized url<br>
`AppParam.weixin.getAuthUrl((bool){willGetUserInfo}, redirectLink)`
6. Trim current encoded url<br>
`AppParam.weixin.trimUrl(url)`

### Pull to refresh/load more `pulltorefresh.js`
1. `var puller = new pullToRefresh(refreshOptions)`<br>
   `puller.bind();`<br><br>
**Refresh options**<br>
`container`<br>
html element render container<br>
`onRefresh`<br>
refresh function callback<br><br>

2. `var Scroller = new infiniteScroll(infiniteScrollOptions);`<br>
   `Scroller.bind();`<br><br>
**InfiniteScrollOptions options**<br>
`container`<br>
html element render container<br>
`onInfiniteScroll`<br>
pull to load more function callback<br>

## JS files notifications `notification.js`
Steps -> <br>1. registered notification with unique identifier and function callback -> <br> 2. call notification by passing identifier and param state.<br>
**Register notification**<br>
`notificationCenter.defaultCenter().registerNotificationWithIdentifier({identifier},{function callback})`<br>
**Fire notification**<br>
`notificationCenter.defaultCenter().callNotificationWithIdnetifier({identifier},{param state})`

## File API
**File upload(multiple) Weixin**<br>
* `api.weixinImageUploader(serverIds,completion)`<br>
serverIds are mediaIds get from weixin image uploading service after client's images are uploaded<br>
completion -> function callback when images are successfully uploaded<br><br>

## iShangmai API Services Connector `api.js`
API connector to ishangmai backend services

## Tags API `tags.js`
**To be continued**