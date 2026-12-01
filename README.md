# nakano-overlay-data

中野試行（plateau-generation-pipeline）の重ね合わせビューアが参照する、公式 PLATEAU タイルのミラー置き場。

## 公式タイル (tileset.json + data/*.b3dm)

- 出典: 東京都デジタルツイン「3Dデジタルマップ 建築物モデル（中野区）LOD1」FY2024 PLATEAU update（東京都 / Project PLATEAU・国土交通省）。CC BY 4.0。
- 原典: https://tokyodt-open-catalog-bucket.s3.ap-northeast-1.amazonaws.com/data/3d-digital-maps/fy2024-plateau-update/gzip/13114_nakano-ku/bldg_lod1/tileset.json
- 原典バケットは Referer が公式ビューアに限定され一般の Web ページから直接読み込めないため、試行範囲（中野駅周辺）に関係するリーフタイル 13 件だけを抽出した複製をここに置く。タイル内容は無加工。

※ 生成データ（生成建物の GeoJSON）はこのリポジトリには置いていない。ビューア側に内蔵している。
