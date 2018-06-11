在 teambition 中镶嵌第三方开发的统计报表应用，当用户点击`保存`，`另存为`后，向第三方推送信息

-----

**第三方接入**

* 安装

```shell
$ yarn add ts-lib
$ yarn add tb-apps-sdk
```
或
```shell
$ npm install ts-lib
$ npm install tb-apps-sdk
```

* 使用

```javascript
// ES6 Modules
import { AppSDK } from 'tb-apps-sdk'
import { hostAPI } from 'tb-apps-sdk/api/report-app'

// 接收到推送后的行为
const onPush = (...params) => {
  // params表示推送信息
  // console.log(...params)
  doSomethingWithParams(params)
}

const bridge = AppSDK.fork(hostAPI, onPush)
// 初始化
bridge.init()
// 发送已准备好接收推送的信号，参数见下
bridge.start({'save': true, 'saveAs': true, ...})
```

或

```javascript
// CommonJS
var AppSDK = require('tb-apps-sdk').AppSDK
var hostAPI = require('tb-apps-sdk/api/report-app').hostAPI

function onPush(params) {
  doSomethingWithParams(params)
}

var bridge = AppSDK.fork(hostAPI, onPush)
bridge.init()
bridge.start({'save': true, 'saveAs': true, ...})
```

-----

**start 参数**

一个对象，格式如下

```javascript
{
  'save': true | false, // boolean, 表示是否支持 保存 功能, 默认支持
  'saveAs': true | false, // boolean, 表示是否支持 另存为 功能, 默认支持
  'custom1': true | false, // 表示是否支持 自定义1 功能（未完成）
  ...
}
```

-----

**推送信息格式**

* 保存

```javascript
{
  type: 'SAVE'
  payload: {
    _id, // 报表id
    'logo', // 报表缩略图
    'name', // 报表名称
    'created', // 报表创建日期
    'updated', // 报表改动日期
    '_organizationId', // 报表所属企业id
    '_featureId' // 报表所属能力id
  }
}
```

* 另存为

```javascript
{
  type: 'SAVE_AS'
  payload: {
    _id, // 另存为的新报表id
    'logo', // 报表缩略图
    'name', // 报表名称
    'created', // 报表创建日期
    'updated', // 报表改动日期
    '_organizationId', // 报表所属企业id
    '_featureId' // 报表所属能力id
  }
}
```

* 删除

```javascript
{
  type: 'DELETE'
  payload: {
    _id, // 报表id
  }
}
```

* 自定义行为（未完成）

```javascript
{
  type: 'custom'
  payload: {} // 自定义行为的附带信息
}
```

