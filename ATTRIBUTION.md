# BodyParts3D 量化网格数据包 · 来源与许可

本仓库用于镜像「全身运动系统 3D 解剖教具」的量化网格数据包（packs/）。

- 原始几何：BodyParts3D / Anatomography，Life Science Integrated Database Center，FMA 编号体系
- 原始仓库：https://github.com/Kevin-Mattheus-Moerman/BodyParts3D
- 数据许可：CC BY-SA 2.1 Japan（https://creativecommons.org/licenses/by-sa/2.1/jp/）
- 处理流程：二进制 STL → 顶点焊接 → meshoptimizer 简化（LockBorder，相对包围盒误差 0.02）→ Int16 位置 / Int8 法线 / Uint16 索引量化（4 字节块对齐）
- 坐标系：three.X = 模型X；three.Y = 模型Z（竖直向上）；three.Z = −模型Y（向前）
- 合规声明：程序化尾骨、近似起止点、正向运动学演示均为「教学示意，非精确解剖测量」；仅供教学使用，不用于临床诊断。
