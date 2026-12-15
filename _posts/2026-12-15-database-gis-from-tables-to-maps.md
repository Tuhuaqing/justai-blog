---
title: "从一张表到一张地图：数据库里的 GIS 是怎么实现的"
date: 2026-12-15 11:38:00 +0800
categories: [数据库, GIS]
tags: [GIS, 空间数据库, MySQL, PostgreSQL, PostGIS, Oracle, 地理信息, 空间索引]
description: "从传统关系数据库的能力边界说起，讲清 GIS 的核心概念、地理信息在数据库中如何存储与索引，以及 MySQL、PostgreSQL（PostGIS）和 Oracle 各自如何实现空间能力。"
---

打开外卖软件，搜索“附近的咖啡店”，几毫秒后屏幕上出现了一串结果，还贴心地标注了距离。对用户来说，这只是地图上的一次点击；对后端来说，这是一次货真价实的空间查询：给定一个点，找出距离它 3 公里内的所有对象，按距离排序，可能还要判断“是否在配送范围内”这种多边形包含关系。

在普通关系数据库里，“附近”并不好查。它涉及形状、距离、相交、包含，这些概念在一维有序的 B+ 树世界里并不存在。这就是 GIS 与空间数据库要解决的问题。

这篇文章从传统数据库的能力边界讲起，由浅入深地介绍：GIS 到底是什么、地理信息在数据库里怎么存、空间索引为什么长成 R 树的样子，以及 MySQL、PostgreSQL（PostGIS）和 Oracle 这三大数据库分别是怎么实现 GIS 能力的。

## 一、传统数据库的舒适区，以及它的边界

关系数据库最擅长的事情是：用表存结构化数据，用 B+ 树索引加速等值查询和范围查询，用事务保证一致性。

比如一张门店表：

| id | name | city | latitude | longitude |
| --- | --- | --- | --- | --- |
| 1 | 国贸店 | 北京 | 39.9087 | 116.4606 |
| 2 | 中关村店 | 北京 | 39.9834 | 116.3166 |
| 3 | 五道口店 | 北京 | 39.9929 | 116.3376 |

“查北京的门店”很简单：`WHERE city = '北京'`，B+ 树索引直接命中。“查经度在 116.3 到 116.5 之间的门店”也不难：给 `longitude` 建个普通索引就行。但问题一旦变成：

> 找出距离天安门 5 公里内的所有门店，并按距离从近到远排序。

传统索引就尴尬了。你可以给 `(latitude, longitude)` 建联合索引，但 B+ 树是一维有序结构：它能快速定位 latitude 的范围，却无法同时对 longitude 做范围裁剪——在一个很大的纬度区间内，仍然要把所有点扫一遍再过滤。更麻烦的是，“5 公里内”是一个圆形范围，换算成经纬度并不是一个和坐标轴对齐的矩形；至于“配送范围是否覆盖这个点”“两个运营区域是否重叠”，用两个数值列和普通索引几乎无法表达。

有人会想到把 GeoJSON 整段存进 `TEXT` 或 `JSON` 字段。这确实能存，但数据库不知道里面是一个多边形还是别的东西，没法为它建空间索引，也无法用 SQL 做“相交”“包含”“距离”这类运算，最终还是要靠应用层把数据全拉出来自己算。

所以缺的不是两个字段，而是三样东西：

1. **数据结构**：能表示点、线、面以及更复杂的几何形状；
2. **空间运算**：相交、包含、距离、缓冲区、面积等；
3. **空间索引**：能在二维甚至更高维的坐标上高效检索。

这三样，正是空间数据库的核心。

## 二、GIS 到底是什么

GIS（Geographic Information System，地理信息系统）是一套用来采集、存储、管理、分析、可视化和发布地理空间数据的系统。很多人的第一反应是“电子地图”，但地图只是 GIS 的输出界面，真正有意思的部分在数据和计算上。

一个 GIS 系统通常包含四层：

- **空间数据**：现实世界中的道路、河流、建筑、行政区划、POI，被抽象成点、线、面；
- **属性数据**：每个空间对象附带的名称、类型、人口、等级等信息，通常还是存在普通的关系表里；
- **空间分析**：叠加分析、缓冲区分析、网络分析、空间统计、可视域分析等；
- **可视化与交互**：地图渲染、瓦片服务、图层控制。

换句话说，GIS 的关键不是“画地图”，而是把**位置**变成一种可以查询、计算和推理的一等公民。

### 2.1 矢量数据与栅格数据

地理数据在计算机里有两种基本表达方式：

- **矢量数据（Vector）**：用坐标串描述几何形状。点是 `(x, y)`，线是一串有序的点，面是一圈闭合的线。优点是精确、紧凑、适合做拓扑和属性关联，适合表达道路、边界、建筑轮廓这类对象。
- **栅格数据（Raster）**：把空间切成规则网格，每个格子存一个值，比如高程、温度、遥感影像像素。优点是适合连续变化的场数据，代价是数据量大、边界精度取决于分辨率。

![矢量与栅格：两种表达地理世界的方式]({{ site.baseurl }}/assets/images/2026-12-15-gis-vector-raster.svg)

*图 1：矢量用点/线/面描述对象，栅格用规则网格存储每个格子的值。*

空间数据库（尤其是 PostGIS 和 Oracle Spatial）可以同时管理矢量与栅格，但大多数业务系统里，用得最多的是矢量数据。下文讨论的也主要是矢量。

### 2.2 几何模型：点、线、面

OGC（Open Geospatial Consortium）的 **Simple Features** 标准定义了最常见的一套几何模型，几乎被所有主流数据库和 GIS 软件采用：

| 类型 | 说明 | WKT 示例 |
| --- | --- | --- |
| Point | 单个点 | `POINT (116.3975 39.9087)` |
| LineString | 折线 | `LINESTRING (0 0, 1 1, 2 2)` |
| Polygon | 多边形，外环加若干内环（洞） | `POLYGON ((0 0, 0 1, 1 1, 1 0, 0 0))` |
| MultiPoint | 多点集合 | `MULTIPOINT ((0 0), (1 1))` |
| MultiLineString | 多线集合 | `MULTILINESTRING ((0 0, 1 1), (2 2, 3 3))` |
| MultiPolygon | 多面集合 | `MULTIPOLYGON (((0 0, 0 1, 1 1, 1 0, 0 0)))` |
| GeometryCollection | 混合几何集合 | 上面任意类型的集合 |

这些几何对象在文本里叫 **WKT**（Well-Known Text），在二进制传输格式里叫 **WKB**（Well-Known Binary）。日常交换数据时还经常见到 **GeoJSON**，它本质上是把几何和属性一起用 JSON 表达，地图前端（Leaflet、Mapbox GL、OpenLayers）以及各种开放数据平台都大量使用它。

除了二维坐标，几何还可以带高度 Z 或测量值 M，比如 `POINT Z (x y z)`、`POINT M (x y m)`，不过大多数业务场景先聚焦在二维。

### 2.3 空间关系：不止是“在哪儿”

有了几何对象，数据库就能回答很多传统 SQL 回答不了的问题：

- 两个对象是否**相交**（`ST_Intersects`）
- 一个对象是否**包含**另一个对象（`ST_Contains` / `ST_Within`）
- 是否**接触**但不重叠（`ST_Touches`）
- 是否**重叠**（`ST_Overlaps`）
- 距离是多少（`ST_Distance`）、是否在某个距离内（`ST_DWithin`）
- 两个对象的交集、并集、差集（`ST_Intersection`、`ST_Union`、`ST_Difference`）
- 缓冲区、简化、凸包（`ST_Buffer`、`ST_Simplify`、`ST_ConvexHull`）

这些谓词背后有个很通用的模型，叫 **DE-9IM**（Dimensionally Extended nine-Intersection Model）：它把两个几何对象的内部、边界、外部两两组合成 9 种交集关系，用一个 3×3 矩阵描述，各种拓扑关系都可以用矩阵模式来判定。OGC 的 `ST_Relate` 系列函数以及 Oracle 的 `SDO_RELATE` 的 mask 参数，本质上都在描述这种关系矩阵。

### 2.4 坐标系：GIS 里最大的坑

在数据库里存 `(x, y)` 之前，必须先回答一个问题：这两个数字是什么坐标系下的？

- **地理坐标系（Geographic CRS）**：用经纬度表示位置，单位是**度**。常见的有 WGS 84（EPSG:4326，GPS、国际标准）、CGCS2000（EPSG:4490，中国大地坐标系）。经度范围约 -180～180，纬度约 -90～90。
- **投影坐标系（Projected CRS）**：把地球表面投影到平面上，单位通常是**米**。常见的有 Web Mercator（EPSG:3857，绝大多数 Web 地图瓦片使用）、UTM、高斯-克吕格投影等。

同一个坐标值在不同坐标系下代表完全不同的位置，同一段距离在不同坐标系下算出来的数值也可能天差地别。所以每个几何对象都要关联一个 **SRID**（Spatial Reference System Identifier，空间参考系统标识），数据库靠它知道“这串数字该怎么解释”。

几个容易踩的坑：

- **单位陷阱**：在 EPSG:4326 下，直接算距离得到的是“度”而不是“米”。1 度经度在赤道约 111 公里，在北极附近趋近于 0，不能当长度用。
- **Web Mercator 并不保距离**：EPSG:3857 让地图看起来方正美观，但投影会产生随纬度变化的尺度变形，用它做长距离测量或面积统计会有误差。它适合展示和瓦片，不适合精确量算。
- **轴序陷阱**：EPSG:4326 的官方轴序是“纬度、经度”，但大量 GIS 库和 PostGIS 习惯按“经度、纬度”读写坐标；而 MySQL 8.0 默认遵循 SRS 定义。同一个 `POINT(116.39 39.90)` 在不同系统里可能被解读成两个完全不同的地方，跨系统导入导出坐标时务必明确轴序。
- **国内偏移**：高德、腾讯等国内在线地图使用的 GCJ-02（火星坐标系）和百度使用的 BD-09 并不是标准 EPSG 坐标系，相对 WGS 84 有非线性偏移。数据库里一般存标准坐标（WGS 84 或 CGCS2000），在展示/接入第三方地图时再做转换，不要把偏移坐标当标准坐标入库。

## 三、地理信息在数据库里是怎么存的

有了几何模型和坐标系，接下来看看它们如何落到数据库的存储层。

### 3.1 原生的几何类型

空间数据库不会把几何存成普通字符串，而是提供**原生的空间数据类型**，比如 MySQL 的 `GEOMETRY` 系列、PostGIS 的 `geometry` / `geography`、Oracle 的 `SDO_GEOMETRY`。

一个几何值在磁盘上通常包含：

- 几何类型（点、线、面等）；
- SRID（或由列/对象元数据携带）；
- 维度信息（二维/三维/是否带 M）；
- 坐标串的二进制编码。

![一个几何值在数据库里的样子]({{ site.baseurl }}/assets/images/2026-12-15-gis-geometry-storage.svg)

*图 2：WKT/GeoJSON 是输入输出表示，真正落盘的是二进制几何结构，并附带 SRID 等元数据。*

编码格式可以理解为 WKB 的变体（PostGIS 使用 EWKB，MySQL 使用自己的内部几何格式，Oracle 使用 `SDO_GEOMETRY` 对象）。相比把 WKT/GeoJSON 存成文本，二进制格式更紧凑，并且数据库可以针对类型和坐标系做校验、直接调用计算引擎。

在 PostgreSQL 里，列的 typmod 可以同时约束类型和 SRID：

```sql
geom geometry(Point, 4326)
```

这表示这一列只能存 SRID 为 4326 的点。在 MySQL 8.0 里也可以通过列的 `SRID` 属性做约束：

```sql
location POINT NOT NULL SRID 4326
```

在 Oracle 里，SRID 存在 `SDO_GEOMETRY` 对象的 `SDO_SRID` 字段里。

### 3.2 平面与球面：geometry 还是 geography

同样是“两个点的距离”，在 PostGIS 里要先想清楚用哪种类型：

- `geometry`：按平面坐标计算。若 SRID 是 4326，坐标单位是度，距离结果也是度。适合做投影后的平面运算，或者逻辑上就是笛卡尔坐标的数据。
- `geography`：按地球椭球面计算，坐标是经纬度，距离和面积以米、平方米为单位。适合计算真实地表距离，但计算会更重，支持的空间函数也比 `geometry` 少一些。

大多数 PostGIS 应用的实践是：**能投影到合适的平面坐标系（如当地 UTM 或国家投影）就用 geometry 做平面运算；需要跨大范围、以真实地表距离为准的场景用 geography，或使用 `ST_Transform` 把 geometry 转到投影坐标系后再计算。**

### 3.3 空间索引：B+ 树的尽头，R 树的开始

这是空间数据库最核心的工程问题：如何在一堆二维坐标里快速找到“这个矩形范围内的所有对象”？

B+ 树适合一维有序数据。你把所有点按 x 坐标排好，查询 `x BETWEEN a AND b` 很快，但查询是二维的：`x BETWEEN a AND b AND y BETWEEN c AND d`。即使建了 `(x, y)` 联合索引，B+ 树也只能先按 x 缩小范围，然后在这个范围里逐个检查 y，x 范围大时性能会迅速退化。把 x、y 映射成一个一维数字（比如 Morton 曲线 / Z-order、Geohash）是一种思路，但它在范围查询和更新上各有取舍。

空间数据库普遍采用的是 **R 树（R-tree）及其变体**：

- 每个几何对象先算一个**最小外接矩形 MBR**（Minimum Bounding Rectangle），用一个矩形把复杂形状框起来；
- 叶子节点存对象的 MBR，内部节点存子节点的 MBR 的并集；
- 查询时从根往下走，只访问与查询范围有交集的分支，其余子树直接剪枝；
- 最终得到的候选对象，再用**精确几何运算**做一次过滤（refine）。

这就是空间查询经典的 **filter & refine（过滤-精化）** 两阶段：先靠 MBR 索引快速筛掉绝大多数对象，再用真正的几何谓词（例如多边形是否真的相交）判断。由于 MBR 只是近似框，索引扫出的候选里可能有“假阳性”（两个对象的 MBR 相交，但实际形状不相交），精化阶段会把它们剔除。

![R 树：用外接矩形给二维空间建索引]({{ site.baseurl }}/assets/images/2026-12-15-gis-rtree-mbr.svg)

*图 3：R 树按 MBR 组织节点；查询窗口 Q 与节点 A 的 MBR 相交，整棵子树进入候选，与 B 不相交则直接剪枝。P2 的 MBR 与 Q 相交但真实形状不相交，是假阳性。*

常见的空间索引实现：

- **R 树**：MySQL（InnoDB/MyISAM 的 `SPATIAL INDEX`）、PostGIS 的 GiST 索引、Oracle 的 R-tree 空间索引都属于这个家族；
- **四叉树 / SP-GiST**：PostGIS 的 `SP-GiST` 支持四叉树、kd 树等结构，对点数据尤其高效；
- **网格 / Geohash**：把空间划分成格子，实现简单，适合按格网检索，但格子大小固定时容易有热点；
- **BRIN**：PostgreSQL 的块范围索引，适合按时间或空间顺序追加的大表，比如轨迹数据；
- **KNN 查询**：PostGIS 提供 `<->` 距离操作符，配合 `ORDER BY ... LIMIT` 可以让索引直接按距离由近到远返回结果，而不必先框一个大范围再排序。

在 MySQL 的 InnoDB 中，空间索引的底层实现是基于 B 树的 R 树，这一点常被忽略；Oracle 除了 R 树，历史上也提供过四叉树空间索引。选择哪种索引，往往由数据库实现和数据的分布决定，而不是你能随意指定。

### 3.4 一次空间查询的执行过程

以“找出天安门 5 公里内的门店”为例，一次典型的空间查询大概经历这样的步骤：

1. **解析与改写**：SQL 到达数据库，优化器识别出 `ST_DWithin(location, center, 5000)` 或 `ST_Intersects(...)` 这类空间谓词；
2. **索引扫描**：如果能用空间索引，数据库根据查询几何的外接矩形，在 R 树中查找可能相交的叶子节点，得到候选集合；
3. **精确过滤**：对候选对象执行精确几何计算，判断是否真的满足距离/相交条件；
4. **排序与返回**：按距离排序、分页，返回结果。

![一次空间查询的执行过程：先过滤，再精化]({{ site.baseurl }}/assets/images/2026-12-15-gis-spatial-query-pipeline.svg)

*图 4：空间查询的标准执行路径。索引扫描只产出候选，精确几何计算负责最终判定；把 `ST_Distance` 直接放进 WHERE 条件通常无法利用索引。*

这里有两个实践上的关键点：

- **不是所有空间函数都能走索引**。比如 PostgreSQL 中常见的写法 `WHERE ST_Distance(geom, q) < 5000` 通常无法使用空间索引，因为优化器无法把通用函数调用转换成索引可用的范围条件；而 `ST_DWithin(geom, q, 5000)` 是为此设计的，可以走索引。MySQL 同样如此，`WHERE ST_Distance(location, @p) < 5000` 很可能全表扫描，通常需要先用矩形范围（如 `ST_Within` / `MBRContains`）利用索引圈定候选，再计算精确距离。
- **不要包住索引列做函数运算**。例如对索引列做 `ST_Transform(geom, 4326)` 再比较，索引会失效（除非专门建表达式索引）；也不要在列上套 `ST_Buffer` 之类的函数后再让 SQL 优化器去猜。

## 四、三大数据库的 GIS 实现

### 4.1 MySQL：从“能存几何”到“能用空间函数”

MySQL 的空间支持起步并不晚：4.1 版本就引入了 `GEOMETRY` 类型和一组 OpenGIS 风格的函数，但很长一段时间里空间索引主要由 MyISAM 引擎提供，InnoDB 直到 5.7 才支持 `SPATIAL INDEX`。真正让 MySQL 的空间能力明显完善的是 8.0 系列：

- 内置了空间参考系统（SRS）字典，支持 SRID 属性约束和坐标系转换（`ST_Transform`）；
- 补齐了大量 `ST_*` 空间函数，涵盖构造、转换、关系判断、距离、面积、缓冲区等；
- InnoDB 支持在 `NOT NULL` 且指定了 SRID 的空间列上创建 `SPATIAL INDEX`；
- 对地理坐标系下的距离计算做了支持（如 `ST_Distance` 对 geographic SRS 按椭球计算），并支持 `ST_AsGeoJSON` 等输出地理 JSON 的函数。

MySQL 提供的空间类型包括 `GEOMETRY`、`POINT`、`LINESTRING`、`POLYGON`、`MULTIPOINT`、`MULTILINESTRING`、`MULTIPOLYGON`、`GEOMETRYCOLLECTION`，基本覆盖 OGC Simple Features 的常见类型。

#### 建表和插入

```sql
CREATE TABLE poi (
  id BIGINT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  -- MySQL 8.0：地理列的 SRID 属性会约束写入值的 SRID；建空间索引要求 NOT NULL
  location POINT NOT NULL SRID 4326,
  SPATIAL INDEX idx_poi_location (location)
) ENGINE=InnoDB;

-- EPSG:4326 的轴序是 latitude-longitude，MySQL 8.0 默认按 SRS 定义的轴序解析
INSERT INTO poi (id, name, location) VALUES
(1, '天安门', ST_GeomFromText('POINT(39.9087 116.3975)', 4326)),
(2, '天坛',   ST_GeomFromText('POINT(39.8822 116.4066)', 4326));
```

> 轴序提醒：MySQL 8.0 中地理 SRS 默认按 EPSG 定义的轴序解释坐标，4326 即“纬度在前、经度在后”。如果你的数据习惯是“经度、纬度”，可以在 `ST_GeomFromText` 中使用 `axis-order=long-lat` 选项（较新版本支持），或者统一在应用层转换，千万不要不同表混用两种顺序。

#### 查询：先用索引圈范围，再算精确距离

```sql
SET @center = ST_GeomFromText('POINT(39.9042 116.4074)', 4326);

SELECT id, name, ST_Distance(location, @center) AS dist_m
FROM poi
WHERE ST_Within(
        location,
        ST_GeomFromText(
          'POLYGON((39.85 116.35, 39.85 116.45, 39.95 116.45, 39.95 116.35, 39.85 116.35))',
          4326
        )
      )
  AND ST_Distance(location, @center) < 5000
ORDER BY dist_m;
```

上面的 `ST_Within` 负责用矩形范围走空间索引缩小候选集，`ST_Distance` 再算精确的椭球距离（单位米）。实际使用时建议用 `EXPLAIN` 确认是否命中 `idx_poi_location`。另外，MySQL 并没有 PostGIS 的 `ST_DWithin` 之外那样完善的“索引辅助 KNN”能力，按距离排序的近邻查询通常需要先限定范围再排序。

**MySQL 的定位**：对于已经使用 MySQL 的业务，存 POI、行政区划、简单围栏，做“范围内的对象”“附近查询”，MySQL 8.0 足够胜任。但它本质上是在关系数据库里逐步补齐空间能力，没有独立的 geography 类型，空间函数和生态的丰富程度与 PostGIS 相比仍有差距；涉及复杂空间分析、栅格、大规模空间数据时，往往需要把这类计算交给专业的 GIS 组件。

### 4.2 PostgreSQL + PostGIS：开源 GIS 的事实标准

PostgreSQL 本身早就有一些基础几何类型（`point`、`box`、`path`、`polygon`、`circle` 等）以及 GiST 索引框架，但它们更像是数学几何类型，缺少 SRID、地理坐标系计算、OGC 函数和完整的空间分析能力。真正让 PostgreSQL 成为“GIS 数据库”的，是它的扩展——**PostGIS**。

PostGIS 是 OSGeo 社区维护的开源空间数据库扩展，使用 `CREATE EXTENSION postgis;` 即可在 PostgreSQL 上启用。它提供：

- `geometry`（平面几何）与 `geography`（椭球地理）两种核心类型；
- 基于 OGC Simple Features 的完整空间函数体系，以及 `ST_Relate` 系列拓扑谓词；
- 坐标转换（基于 PROJ）、几何编辑与简化、缓冲区、叠加分析、空间聚合与聚类；
- 栅格数据（`postgis_raster`）、拓扑（`postgis_topology`）、3D 几何等扩展模块；
- 与 QGIS、GeoServer、GDAL/OGR、pgRouting、Mapbox 生态的良好集成，`ST_AsMVT` 可以直接生成前端地图使用的矢量瓦片。

PostGIS 的空间索引主要使用 **GiST**（本质上是 R 树风格的包围盒索引），同时支持 **SP-GiST**（适合点数据的四叉树/kd 树）、**BRIN**（日志/轨迹类顺序数据）以及各种表达式索引。常用的空间操作符包括：

- `&&`：两个外接矩形相交（索引友好的基础操作符）；
- `@` / `~`：包含关系；
- `<->`：距离，可用于 KNN 查询；
- `ST_DWithin`、`ST_Intersects`、`ST_Contains` 等函数可以自动利用空间索引。

#### 建表、建索引和查询

```sql
CREATE EXTENSION IF NOT EXISTS postgis;

CREATE TABLE poi (
  id bigserial PRIMARY KEY,
  name text NOT NULL,
  geom geography(Point, 4326)
);

INSERT INTO poi (name, geom) VALUES
('天安门', ST_SetSRID(ST_MakePoint(116.3975, 39.9087), 4326)::geography);

CREATE INDEX idx_poi_geom ON poi USING GIST (geom);

WITH q AS (
  SELECT ST_SetSRID(ST_MakePoint(116.4074, 39.9042), 4326)::geography AS g
)
SELECT p.id, p.name, ST_Distance(p.geom, q.g) AS dist_m
FROM poi p
CROSS JOIN q
WHERE ST_DWithin(p.geom, q.g, 5000)
ORDER BY p.geom <-> q.g
LIMIT 10;
```

这里用的是 `geography`，所以 `ST_MakePoint` 的坐标顺序是常见的“经度、纬度”，`ST_DWithin` 的距离单位是米。`ST_DWithin` 可以利用 GiST 索引过滤候选，`<->` 配合 `ORDER BY ... LIMIT` 可以做索引辅助的 KNN 近邻排序。

如果数据本身是投影坐标下的平面数据，或者你更关心平面几何运算，就用 `geometry`：

```sql
CREATE TABLE parcel (
  id bigserial PRIMARY KEY,
  footprint geometry(Polygon, 3857)
);

CREATE INDEX idx_parcel_footprint ON parcel USING GIST (footprint);

-- 假设已用 ST_Transform 转到适合当地的投影坐标系，单位才可当作米
SELECT ST_Area(footprint) AS area_m2 FROM parcel;
```

注意：如果 `footprint` 的 SRID 是 4326，`ST_Area` 得到的单位是“平方度”，没有实际意义；需要先转换到合适的投影坐标系，或者转换为 `geography` 计算椭球面积。

**PostGIS 的定位**：如果项目要认真做 GIS，PostgreSQL + PostGIS 通常是默认选择。开源、功能完整、生态成熟，从简单的附近查询到复杂的空间分析、栅格、路径规划、矢量瓦片，都能在数据库层完成。

### 4.3 Oracle：企业级 GIS 的“重量级”选手

在商业数据库里，Oracle 的空间能力起步很早，产品化也最完整。Oracle 的空间功能分为两个层次：

- **Oracle Locator**：随 Oracle 数据库提供的基础空间能力，包括 `SDO_GEOMETRY` 数据类型、空间索引和一组基本的空间操作/函数，适合存几何、做基础空间查询；
- **Oracle Spatial and Graph**：完整的商业选项，提供更丰富的空间分析、地理编码、3D、GeoRaster（栅格）、拓扑模型、网络数据模型等，需要额外授权。

具体功能边界和授权方式随版本和合同而变化，实际项目中要对照所用版本的授权说明确认。

Oracle 使用自己的对象类型 **`SDO_GEOMETRY`** 来表示空间数据，而不是标准的 `GEOMETRY` 名字。它的主要字段是：

| 字段 | 含义 |
| --- | --- |
| `SDO_GTYPE` | 几何类型，如 2001=二维点、2002=二维线、2003=二维面，后两位是维度 |
| `SDO_SRID` | 空间坐标系标识 |
| `SDO_POINT` | 当几何是单个点时，可直接存 `SDO_POINT_TYPE(x, y, z)` |
| `SDO_ELEM_INFO` | 描述坐标串的组成方式（简单/复杂几何、环、起点等） |
| `SDO_ORDINATES` | 坐标数组 |

对于点、线、面等简单形状，理解起来和 OGC 的几何模型类似；复杂多边形（带洞）则通过 `SDO_ELEM_INFO` 和 `SDO_ORDINATES` 组合表达。

Oracle 建空间索引有一个与其他数据库不同的前置步骤：必须先在 `USER_SDO_GEOM_METADATA` 中注册表的几何列，声明坐标维度范围和 SRID，然后才能创建空间索引。

#### 建表、注册元数据、建索引

```sql
CREATE TABLE poi (
  id   NUMBER PRIMARY KEY,
  name VARCHAR2(100) NOT NULL,
  geom SDO_GEOMETRY
);

INSERT INTO poi (id, name, geom) VALUES (
  1, '天安门',
  SDO_GEOMETRY(2001, 4326, SDO_POINT_TYPE(116.3975, 39.9087, NULL), NULL, NULL)
);

-- 空间元数据：表的几何列、坐标范围、SRID
INSERT INTO user_sdo_geom_metadata (table_name, column_name, diminfo, srid)
VALUES (
  'POI', 'GEOM',
  SDO_DIM_ARRAY(
    SDO_DIM_ELEMENT('LONG', -180, 180, 0.005),
    SDO_DIM_ELEMENT('LAT',  -90,  90, 0.005)
  ),
  4326
);

-- 创建空间索引（默认使用 R-tree）
CREATE INDEX idx_poi_geom ON poi(geom) INDEXTYPE IS MDSYS.SPATIAL_INDEX;
```

#### 空间查询：SDO_FILTER 与 SDO_RELATE

Oracle 的空间操作符把“过滤”和“精化”明确分开了：

- `SDO_FILTER`：只做外接矩形（MBR）相交判断，速度最快，可能返回假阳性候选；
- `SDO_RELATE`：带 `mask` 参数做精确拓扑关系判断，如 `'mask=ANYINTERACT'`、`'mask=CONTAINS'`、`'mask=INSIDE'`；
- `SDO_WITHIN_DISTANCE`：判断距离是否在阈值内；
- `SDO_NN`：最近邻查询，可以结合 `sdo_num_res` 或 `sdo_batch_size` 等参数。

```sql
SELECT id, name
FROM poi
WHERE SDO_WITHIN_DISTANCE(
        geom,
        SDO_GEOMETRY(2001, 4326, SDO_POINT_TYPE(116.4074, 39.9042, NULL), NULL, NULL),
        'distance=5000 unit=m'
      ) = 'TRUE';

-- 精确判断某个矩形内有哪些点
SELECT id, name
FROM poi
WHERE SDO_RELATE(
        geom,
        SDO_GEOMETRY(
          2003, 4326, NULL, NULL,
          SDO_ELEM_INFO_ARRAY(1, 1003, 1),
          SDO_ORDINATE_ARRAY(116.35, 39.85, 116.45, 39.85, 116.45, 39.95, 116.35, 39.95, 116.35, 39.85)
        ),
        'mask=ANYINTERACT'
      ) = 'TRUE';
```

对 4326 这类地理坐标系，Oracle 空间查询中的距离默认按米处理，示例里的 `unit=m` 是显式声明单位。

**Oracle 的定位**：在已经深度使用 Oracle 的企业（尤其是金融、电信、政务、大型 ERP/CRM 环境）里，Oracle Spatial 可以无缝利用 RAC、分区、安全、备份恢复等企业能力，也支持成熟的 2D/3D、地理编码、栅格和网络分析。它的代价是授权成本、运维复杂度和生态封闭程度。

### 4.4 横向对比

| 维度 | MySQL 8.0+ | PostgreSQL + PostGIS | Oracle Locator / Spatial |
| --- | --- | --- | --- |
| 空间类型 | 内置 `GEOMETRY` 系列 | 扩展提供 `geometry`、`geography`、栅格等 | `SDO_GEOMETRY` 等 |
| 坐标系管理 | 内置 SRS 字典，列级 SRID 约束 | `spatial_ref_sys`，typmod 约束 SRID | `SDO_SRID` + 元数据表 |
| 空间索引 | InnoDB / MyISAM 的 `SPATIAL INDEX`（R 树） | GiST、SP-GiST、BRIN 等 | R-tree 等，`MDSYS.SPATIAL_INDEX` |
| 距离/面积语义 | 支持地理 SRS 椭球计算，但地理能力仍在补齐 | `geometry` 平面单位 / `geography` 椭球米制，体系清晰 | 支持地理/投影，距离单位需显式处理 |
| 主要空间函数 | 常用 `ST_*` 函数齐全 | OGC/SQL-MM 体系 + 大量扩展函数 | `SDO_*` 操作符与 `SDO_GEOM.*` 包 |
| 栅格 / 拓扑 / 网络 | 不支持或能力有限 | PostGIS Raster、Topology、pgRouting | GeoRaster、拓扑、网络数据模型（Spatial 选项） |
| 社区与工具生态 | 中等 | 最丰富，开源 GIS 生态中心 | 商业企业级，绑定 Oracle 平台 |
| 授权成本 | 开源 / 商业 | 开源 | Locator 随库提供，Spatial 需额外授权 |

## 五、选型与实践建议

### 5.1 怎么选

- **已经在用 MySQL，需求是附近查询、POI、行政区域、简单电子围栏**：MySQL 8.0+ 是够用的，重点是建对 SRID、用对索引、别在索引列上套函数。
- **新项目、认真做 GIS**：直接上 PostgreSQL + PostGIS。它的空间函数、索引类型、栅格/拓扑/路径规划、地图前端和瓦片链路最完整，社区资料也最丰富。
- **企业已有 Oracle 生态，或需要商业支持与 RAC 能力**：考虑 Oracle Spatial，并提前确认 Locator 与 Spatial and Graph 的功能和授权差异。

除此以外还有一些专用或新兴选项，比如 DuckDB 的 spatial 扩展、ClickHouse 的部分地理函数、Elasticsearch/OpenSearch 的 geo 查询等，它们在特定场景（分析型查询、全文与地理混合检索）下各有优势，但通常不以“完整 GIS 数据库”为目标。

### 5.2 常见坑清单

1. **SRID 不写或写错**：没有 SRID 的几何只是裸坐标；SRID 不一致的两列不能直接做空间运算。不同数据库的轴序默认也可能不同，导入导出时务必核对。
2. **把度当米**：4326 下的 `geometry` 距离是度；正确做法是用 `geography`、`ST_Transform` 到合适的投影坐标系，或者使用数据库提供的椭球距离函数。
3. **直接拿距离函数做条件**：`ST_Distance(a, b) < x` 往往走不了索引；用 PostGIS 的 `ST_DWithin`，或在 MySQL 中先用矩形范围过滤。
4. **索引失效**：给空间列套函数、隐式类型转换、两列 SRID 不一致，都会导致空间索引无法使用，务必用 `EXPLAIN` / `EXPLAIN ANALYZE` 验证执行计划。
5. **无效几何**：自相交的多边形、不闭合的环、坐标顺序写反，都会让空间谓词产生意想不到的结果。入库前用 `ST_IsValid` 检查，必要时用 `ST_MakeValid` 修复。
6. **国内坐标系偏移**：不要把 GCJ-02/BD-09 坐标当成 WGS 84 或 CGCS2000 存储，也不要混着算距离，转换关系要统一在数据接入层处理。
7. **大数据量下的空间查询**：考虑分区表、空间索引、数据简化、结果缓存；Web 地图展示优先输出矢量瓦片（如 PostGIS 的 `ST_AsMVT`），而不是把全量几何传回浏览器。
8. **版本差异**：空间函数、SRS 支持、索引行为在不同版本之间演进较快，生产环境以实际数据库版本文档和 `EXPLAIN` 结果为准。

## 六、结语

GIS 走进数据库，本质上是一次“数据模型升级”：

- 从“存两个数字”升级为能被数据库理解、能参与计算的**几何对象**；
- 从一维有序的 B+ 树升级为能处理空间范围检索的 **R 树 / GiST 空间索引**；
- 从简单的数值比较升级为包含相交、包含、距离、缓冲区在内的**空间运算体系**。

MySQL 用逐版本补齐的方式在关系数据库中实现了可用的空间能力；PostgreSQL 通过 PostGIS 扩展把 GIS 做到了开源生态的标杆；Oracle 则以 Locator/Spatial 提供了面向企业的完整商业方案。对大多数开发者来说，理解 SRID、geometry 与 geography、空间索引的 filter & refine 原理，再配合一份正确的执行计划，就已经能避开 GIS 使用中的大部分“坑”了。

---

参考资料：

- [MySQL 8.0 Reference Manual: Spatial Data Types](https://dev.mysql.com/doc/refman/8.0/en/spatial-type-overview.html)
- [MySQL 8.0 Reference Manual: Spatial Analysis Functions](https://dev.mysql.com/doc/refman/8.0/en/spatial-analysis-functions.html)
- [MySQL Blog: Geography in MySQL 8.0](https://dev.mysql.com/blog-archive/geography-in-mysql-8-0/)
- [MySQL Blog: Axis Order in Spatial Reference Systems](https://dev.mysql.com/blog-archive/axis-order-in-spatial-reference-systems/)
- [PostGIS Documentation](https://postgis.net/docs/)
- [PostGIS: ST_DWithin](https://postgis.net/docs/ST_DWithin.html)
- [PostGIS: Geography](https://postgis.net/workshops/postgis-intro/geography.html)
- [Oracle Spatial and Graph Documentation](https://docs.oracle.com/en/database/oracle/oracle-database/19/spatl/)
- [OGC Simple Features](https://www.ogc.org/standards/sfa/)
