富龙滑雪场 · 局部坐标数据说明 / Fulong
© OpenStreetMap contributors, ODbL 1.0 https://www.openstreetmap.org/copyright · https://opendatacommons.org/licenses/odbl/1-0/
produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved.
Source: https://aigeo.car-metaverse.com/cases/chongli-snow-town/fulong-v0.4.1.html
线位和数据库遵循 ODbL 1.0。高程数据保留上述 Copernicus 署名。来源及许可详见图册。
plan.csv 为原始线点及区域边界，保持原始顺序。局部平面东、北坐标为米，不是经纬度。原 JSON 的线位坐标以厘米存储。
elevation.csv 从西北向东逐行向南排列。原网格原点与步长为千米，海拔值除以 10 换算成米。
routes.csv 记录三维模型长度、端点高差和倾角，平均倾角按端点高差与三维长度之比取反正弦。最大倾角按约 60 米窗口估算。座位空白表示无数据或不适用。
profiles.csv 按上端往下端排列，距离沿三维线路累计。雪道按地形插值，索道按线段端点插值，未建模实际缆绳高度及弧垂。上下段分开计量，S1 至 S3 是无名线的临时编号。
fulong.obj 为三角网及 42 组折线，坐标单位米，X 东 Y 北 Z 上。高程面与插值路线可能有局部偏差。
仅供展示和分析，非实测雪道、实时开放状态或导航依据。
