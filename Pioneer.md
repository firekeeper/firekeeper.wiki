> pioneer 是一个基于 jQuery 组件库，其中包含 `library` 工具库和 `components` 组件库，借助 `webpack` 提供的资源打包能力，可以做到随心所欲的引用需要用到的工具或组件。

## 快速开始

### 引用工具或组件

假设我们现在需要用到 `library/async.js` 发送 ajax 请求，在 `app/module/app.js` 中进行引用。

```javascript
// 导入通用样式
import '../common/style.sass'
// 导入 async 工具库
// 在项目中可以直接引用 pioneer 内的工具或组件，而无需考虑目录位置
// 同时也无需关注引用的文件后缀名，无论该工具或组件是用哪种语言实现的(es6, coffescript, typescript)
import async from 'pioneer/library/async'
// 接下来就可以随心所欲的使用 async 了
async.register('...')
```
