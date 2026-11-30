---
title: "SpatialData 从零入门：从 HDF5、AnnData、Zarr 到空间多组学的“GIS”"
description: "一份零门槛的交互式讲义：顺着 HDF5 → AnnData → Zarr → OME-Zarr 的演变脉络，讲清 SpatialData 为什么这样设计；结合真实的 Xenium 与 IMC 样本，看懂各层如何靠坐标对齐、靠 ID 与基因名/通道名关联，并拆解 uns[\"spatialdata_attrs\"] 这块“指路牌”。"
pubDate: 2026-11-30
lang: zh-CN
heroImage: /images/spatialdata-primer/cover.png
---

第一次打开 SpatialData 文件夹，很多人会被里面的名字绕晕：图像叫 OME-Zarr，分子坐标是 Parquet，细胞轮廓是 GeoParquet，表达矩阵又是 AnnData。这些名字背后其实是一条连贯的线索：超算存储、显微影像标准和单细胞分析生态，三条原本互不相干的技术路线，因为空间组学不得不走到了一起。

这份讲义就顺着这段历史来写：每一代格式当年为什么非出现不可，后来又为什么让位给下一代。讲到 SpatialData 本身时，只抓三件事：

- **坐标负责对齐**：每一层保存各自的坐标，再挂上变换，映射到同一个坐标系；
- **ID 负责连起同一个细胞**：表格靠 `uns["spatialdata_attrs"]` 这块“指路牌”，找到对应的掩膜像素或多边形；
- **基因名 / 通道名负责连起分子**：表的列名就对应分子点的基因名、图像的通道名。

讲义里有 8 个可以直接点击交互的演示。新增的两节用的是**公开发布的真实数据**：一个 Xenium 肾脏样本的 174 个细胞（真实轮廓、真实 ID、真实计数），以及一个 IMC 小鼠肝脏样本的真实通道图像与分割掩膜。点中任意一个细胞，就能看到它在各个图层和数据表里同时亮起来。

<div class="not-prose my-10">
  <div class="overflow-hidden rounded-2xl border border-slate-200 shadow-xl dark:border-slate-700">
    <iframe
      src="/interactive/spatialdata-primer.html"
      title="SpatialData 从零入门：交互式讲义"
      loading="lazy"
      style="display:block;width:100%;height:min(85vh,900px);min-height:560px;border:0;background:#fcfbf8;"
    ></iframe>
  </div>
  <div class="mt-3 flex items-center justify-between gap-4 text-sm text-slate-500 dark:text-slate-400">
    <span>约 30 分钟读完 · 建议单独全屏打开阅读</span>
    <a href="/interactive/spatialdata-primer.html" target="_blank" rel="noopener" class="font-medium text-indigo-600 hover:text-indigo-500 dark:text-indigo-400">单独全屏打开 ↗</a>
  </div>
</div>

## 讲义目录

1. **历史年表与先驱团队**：HDF5、OME、Zarr、AnnData、OME-Zarr、SpatialData 六个节点及背后的课题组。
2. **HDF5**：把整套文件系统封进单个文件的“大衣柜”。
3. **AnnData (.h5ad)**：单细胞时代为什么一张“十字对齐”的表就够了。
4. **Zarr**：按块读取的“快递自提柜”，为什么成了现代科学存储的主流。
5. **显微成像与 OME**：五维影像模型和物理单位是怎么定下来的。
6. **空间转录组与空间蛋白组**：为什么 OME-Zarr 也装不下了。
7. **SpatialData 的核心设计**：五个抽屉、坐标金标准、ID 桥梁，以及新增的两节——`spatialdata_attrs` 详解和真实样本的参考图与交互。
8. **五个核心操作与高频问答**：装进抽屉、按坐标裁剪、聚合成表达表、虚拟配准，以及数据交付前的三道安检关。
