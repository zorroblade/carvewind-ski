滑雪派 · 全国雪场资料  |  2026-12-30
OpenSkiStats / OpenSkiData / OpenSkiMap.org, © OpenStreetMap contributors (ODbL), Skimap.org, Who’s On First, © Mapterhorn
本衍生数据库按 ODbL 1.0 共享。许可及署名请与数据一并保留。
https://opendatacommons.org/licenses/odbl/1-0/
https://www.openstreetmap.org/copyright
https://openskidata.org/#license
https://skimap.org/
https://openskistats.org/ski-areas/
https://github.com/dhimmel/openskistats/tree/7ccb7a1f790fb65f6f68311db3d009a10cb3118e

【覆盖范围】
本次从 OpenSkiStats 的 2026-12-26 数据取 country_code=CN 的 307 条记录。按 OSM 对象编号匹配 2026-12-30 OpenStreetMap 的冬季运动用地，补充仅在用地层的 42 条候选。地理范围按数据源的 CN 标签筛选。地区由统计表提供，有 OSM 省级区域归属时优先采用该归属，冲突另标。用 Skimap.org 公开点位补齐 54 条无坐标记录。
349 条候选记录，主表 276，待核 73。共 349 个可用坐标和 269 个参考面。优先取多边形内部代表点，其次取雪道数据统计坐标，再用源编号匹配的点。点位不代表入口，参考面不是权属红线或开放范围。
1739 段雪道，含高山 1707 段、越野 32 段。按未闭合的 OSM way 计，筛选 piste:type 为 downhill 或 nordic，不把面、闭合环和路线关系重复算作线段。一条命名雪道可拆多段。未分配到单一场区的 74 段保留在雪道图层，ski_id 为空，不计入单场统计。
665 段场区输送设施，其中架空索道 261、魔毯 364、其他拖牵 40。仅纳入与场区匹配的选定类型，排除索道站、滑索、货运及无关观光索道。
此处记录数不等于独立营业雪场数。待核包括缺名、缺点、地区冲突、疑似重复、室内及规划等。主表也非营业认证。0 表示未收录对应线段，空白表示缺资料。含野雪、停用及危险线路，禁止据此导航或判断安全性和开闭情况。

【使用方法】
用表格软件按 UTF-8 打开 ski.csv。用 QGIS 或 ArcGIS 打开各组 .shp，请将同名 .dbf、.prj、.shx 和 .cpg 留在同一目录。WGS 84，EPSG:4326，经度在前。GeoJSON 的 points 和 areas 同时保留主表、待核，review 为空表示主表。雪道及输送图层与 SHP 记录一致。按 ski_id 关联各表，w 和 r 前缀表示 OSM way 和 relation，s 前缀为本次生成的统计记录短编号。索引保留完整来源编号。
01_ski_pt  主表点位
02_ski_area  主表参考面
03_check_pt  待核点位
04_check_area  待核参考面
05_piste  全部雪道线段
06_lift  场区索道、魔毯和拖牵

【字段】
面积 area_ha 以公顷计。长度 length_m 按 WGS 84 椭球逐段计算水平米数，非三维斜长。down_km / nord_km 分别为已关联的高山与越野线段总公里数。drop_m 为来源统计的最大与最小海拔差，非单条雪道落差。高程来自统计快照，不随新版线位重算。pistes、lifts 为线段数量。
kind 为源类型，difficulty、grooming 为难度与压雪标签，caution 标记名称中出现的废弃或危险提示，仅作补充。seats、capacity、rise_m 为来源记录的座位数、每小时载客量和爬升米数，未提供时留空。
link 优先用来源编号关联。如无唯一归属，则在线段与场区的相交长度占比至少一半，且比次高者高出十个百分点以上时匹配。在经纬度平面估算交叠占比。遇到来源冲突或多个场区时宜人工复核。数据经独立整理，无实时运营信息。
