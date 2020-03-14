**Ant Design Blazor 由4个项目组成，其中有一个是组件库，一个是文档项目和两个托管项目。**

## 组件库 AntBlazor

### 样式同步与修改
组件库在 `components` 文件夹下，子目录为组件目录，另外 `components/core` 是底层库，`components/style` 是 Ant Design 的公共样式。

#### 样式同步

`components/{组件名}/style` 目录中的 `index.less` 文件是组件样式，与 `components/style` 都是由定时任务从 ant-design 仓库同步最新版本，所以这里的文件不能修改。

#### 样式修改

如果需要增加组件样式，可在 `components/{组件名}/style`目录中添加 `patch.less` 文件，在里面写增加的组件，并在 `entry.less` 组件中引入：
```
@import './patch.less';
```
`entry.less` 用于构建组件原样式和增加新样式时所用，最终在 `components/components.less` 文件导入所有的组件，并在 `components/ant-design-blazor.less` 文件导入了基础样式和所有组件样式，被 gulp 构建成 `wwwroot/css/ant-design-blazor.css` 。
