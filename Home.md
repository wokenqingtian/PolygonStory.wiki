**多边形的故事**可以作为一个初学Swift同学的把玩项目

##### 知识点：

- UIPanGestureRecognizer的使用
- 二维数组布局
- CGAffineTransform与UIView的animate的使用
- 贝塞尔曲线的实时绘制
- 数据驱动视图的思考思路

另：自我感觉自己的方法命名还是不错的，也可以把玩一下...

##### 项目结构：

```
Models
  ├── Polygon             # 单个多边形的数据模型
  ├── PCellData           # 自定义的JXPoint数据模型
  └── PolygonsDataSource  # 整体的数据初始化与数据变更
Views
  ├── Pcell               # 自定义的多边形Cell，负责状态与动画的变更显示
  ├── Canvas              # 核心文件，负责与数据源交互／实时管理Cell／负责触摸交互
  └── TrendChart          # 分裂度走势图的绘制
Tools
  └── Math                # 对多种取随机数的一个封装
ViewControllers
  ├── OneViewController   # 与StoryBoard进行配合并自行Canvas的初始化／充值／计时器的调用
  ......
  └── FourteenViewController
```
##### 功能实现：

- [Canvas布局实现](https://github.com/wokenqingtian/PolygonStory/wiki/feature/Canvas布局实现)
- [实时走势图的绘制](https://github.com/wokenqingtian/PolygonStory/wiki/feature/实时走势图的绘制)
- [触摸玩法实现](https://github.com/wokenqingtian/PolygonStory/wiki/feature/触摸玩法实现)

##### 笔记：

* [心路历程](https://github.com/wokenqingtian/PolygonStory/wiki/feature/心路历程)