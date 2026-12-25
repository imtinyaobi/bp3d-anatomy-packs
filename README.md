# bp3d-anatomy-packs

202 块骨骼 + 77 个左右侧重点肌实体 + 15 件肌腱韧带的量化网格数据包镜像仓（共 335 个真实 BodyParts3D FMA 部件，7.776 MB 二进制 / 10.5 MB base64 文本）。

当前生效的永久 CDN：
- https://bp3d-anatomy-packs-7f3a.deed.page/
- https://bp3d-anatomy-packs-b-9d2e.deed.page/

`mirror-packs.yml` 为 GitHub Actions 镜像模板：将其放入 `.github/workflows/` 后，工作流会从上述永久 CDN 下载 6 个数据包文件（manifest.json、axial_bones.bin.b64、limb_bones.bin.b64、muscles_1.bin.b64、muscles_2.bin.b64、ligaments.bin.b64）并提交至本仓 `packs/` 目录，从而激活主版 HTML 的 jsDelivr 备用源。也可直接把 `.workbuddy/bp3d/packs_cdn/` 下的 6 个文件推送至 `packs/` 目录。

数据授权与免责声明见 ATTRIBUTION.md。
