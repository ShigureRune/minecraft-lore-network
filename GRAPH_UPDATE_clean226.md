# clean226 /G — 2026-12-03 JST

基準main 4cde8cd9861229b2919079e603db10c9c3c7ccc0。graph v2.55→2.56、site v0.10.1→0.10.2。本文v6.37のclean222–225選択反映であり全面同期ではない。既存辺・全進捗データ・既存座標保持。玄武岩の次元にN追加。追加ノード6、辺26。実機・公開描画未確認。

## 追加関係
- soul_soil → basalt_liquid_reaction_20261203： 直下の基質条件・消費なし（26.3静的解析）（確認済み仕様・資料、本編v6.35 / clean223）
- ice_material_main → basalt_liquid_reaction_20261203： 隣接する青氷が必要（確認済み仕様・資料、本編v6.35 / clean223）
- basalt_liquid_reaction_20261203 → basalt： 溶岩を玄武岩へ置換・自然生成と別（確認済み仕様・資料、本編v6.35 / clean223）
- basalt → amethyst_geode_shell_20261203： 滑らかな玄武岩が外殻（3版）（確認済み仕様・資料、本編v6.35 / clean223）
- amethyst_geode_shell_20261203 → amethyst： 方解石の内側にアメジスト層（確認済み仕様・資料、本編v6.35 / clean223）
- soul_sand → soul_soil_vegetation_20261203： ウォート支持の直接タグ（確認済み仕様・資料、本編v6.36 / clean224）
- soul_soil → soul_soil_vegetation_20261203： 歪んだ菌類・根・スプラウト支持の直接タグ（確認済み仕様・資料、本編v6.36 / clean224）
- soul_soil_vegetation_20261203 → warped_fungus： 土側の支持条件（26系）（確認済み仕様・資料、本編v6.36 / clean224）
- soul_sand → soul_sand_bubbles_20261203： 砂限定の上昇気泡柱タグ（確認済み仕様・資料、本編v6.36 / clean224）
- soul_soil → soul_sand_bubbles_20261203： 土は気泡柱を作らない（公式）（確認済み仕様・資料、本編v6.36 / clean224）
- soul_soil → dried_ghast： 周囲環境音タグ共通・レシピ材料ではない（3版）（確認済み仕様・資料、本編v6.36 / clean224）
- overworld_fossil → fossil_minerals： spine_3の鉱石用NBTに追加7座標（3版）（確認済み仕様・資料、本編v6.34 / clean222）
- sculk_catalyst → sculk_charge_decay_20261203： チャージ移動・距離依存減衰（確認済み仕様・資料、本編v6.37 / clean225）
- sculk_charge_decay_20261203 → sculk： チャージ消費による地形変換・減衰と残留を区別（確認済み仕様・資料、本編v6.37 / clean225）
- h36_geology_cycle_20261203 → soul： 可動資源としての比較（仮説、本編v6.37 / clean225）
- h36_geology_cycle_20261203 → soul_sand： 魂系成分を含む堆積基質候補（仮説、本編v6.37 / clean225）
- h36_geology_cycle_20261203 → soul_soil： 灰による変質と固定化の比較（仮説、本編v6.37 / clean225）
- h36_geology_cycle_20261203 → sift_natural_soulshale： 固結体候補・形成経路未証明（仮説、本編v6.37 / clean225）
- h36_geology_cycle_20261203 → ichor_liquid： 流動性資源との比較・同一性未証明（仮説、本編v6.37 / clean225）
- h36_geology_cycle_20261203 → ichor_cycle_loss_nether_hyp_20261203： 古代生態系の循環崩壊モデルとの統合（仮説、本編v6.37 / clean225）
- h36_geology_cycle_20261203 → sculk_charge_decay_20261203： 可動チャージ減衰と固体残留の類比（仮説、本編v6.37 / clean225）
- h36_geology_cycle_20261203 → soulblock： 貯蔵・動力供給の比較（仮説、本編v6.37 / clean225）
- h36_geology_cycle_20261203 → corruption： 資源と汚染状態を区別（仮説、本編v6.37 / clean225）
- h36_geology_cycle_20261203 → dried_ghast： 生体情報・基質・エネルギー分離モデル（仮説、本編v6.37 / clean225）
- h36_geology_cycle_20261203 → ghast_tear： 生体情報を担う可能性・未証明（仮説、本編v6.37 / clean225）
- h36_geology_cycle_20261203 → prismarine： 結晶化候補・同一性未証明（仮説、本編v6.37 / clean225）

検査: {"nodes":724,"edges":1454,"duplicateNodes":0,"duplicateEdges":0,"missingEndpoints":0,"missingLayout":0,"oldEdgesPreserved":true,"advancementPreserved":true,"embed":true}
