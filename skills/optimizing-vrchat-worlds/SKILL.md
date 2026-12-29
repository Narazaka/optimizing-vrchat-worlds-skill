---
name: optimizing-vrchat-worlds
description: Use when a VRChat Unity world needs a performance review, a scalable design for scenery or moving vehicles, or diagnosis of low FPS, draw calls, Udon spikes, audio dropouts or late join issues. VRChatワールドの軽量化、広い景観、車窓、照明、音切れ、同期負荷、潮見線の最適化事例の相談に。
---

# VRChatワールドの軽量化

**どこに立ち、どちらを向き、何が動いた瞬間に重いか**を起点にする。静的な形は一緒に見える範囲でまとめ、変化するものは必要な時だけ更新する。近くで見る造形、文字、遊びに必要な挙動を保つ。

## 症状から引く

| 症状 | 最初の比較 | 詳細 |
|---|---|---|
| 建物の多い方角でCPUの描画処理が増える | 同じ街区の材質スロット数と描画回数、結合前後に見える範囲 | [材質と区画](references/rendering.md) |
| 橋の上、水面、樹林、鏡の前でGPU時間が増える | 反射カメラ、影、葉の重なりを一つずつ変える | [水・樹木・光](references/rendering.md) |
| 遠景が突然消える、室内が平板、入口でアバターの色が跳ぶ | LOD境界、陰影を格納する場所、屋内外の光の連続性 | [景観と照明](references/rendering.md) |
| 乗り物が動くと引っかかる、操作位置がずれる | 停止中と走行中のUdon・物理、表示と当たり判定の更新順 | [乗り物と物理](references/runtime.md) |
| 人が増えると重い、途中参加だけ位置が違う | 人数集計、同期の受信状態と現地での表示処理 | [案内と同期](references/runtime.md) |
| すれ違いやイベント集中時に音が欠ける | 実際に重なる声数、仮想化、再生を途中で止めた箇所 | [音声](references/runtime.md) |

潮見線の例はUnity 2022.3・Built-in Render Pipeline・Windows PC向け。資料中の数値は設計値または資産の集計値で、各施策の短縮時間は未計測。Android向けにはターゲットを切り替え、シェーダー、圧縮形式、メモリ、実機での表示と速度を別に確認する。

## 比較の進め方

1. 端末、VR／デスクトップ、解像度、リフレッシュレート、影、ミラー、参加人数、アバターを記録する。近景、最も遠くまで見える場所、移動・混雑時の再現経路を決める。新規設計なら、典型的な街区と最も負荷が集中する場面を先に試作する。
2. ウォームアップ後、同じ経路で一つずつ変更する。目標90 Hzなら1フレーム約11.1 msで、クライアントやアバターもこの時間を使う。CPUとGPUは並行するため単純に足さない。平均と、引っかかる瞬間の遅いフレームを分けて比べる。
3. Unity ProfilerでMain Thread、Render Thread、GPU、GC Alloc、Physics、Audioを確認する。待機が長いときは描画完了待ちやフレーム制限も見る。Frame Debuggerで同じ形を何回、どのカメラ・パス・材質が描いたかを調べる。EditorとVRChat実機の結果は分ける。
4. 画質と操作を同じ経路で再確認する。静止画のほか、移動中の両眼、見切れる瞬間、接近時の文字、乗降や途中参加を対象に応じて試す。生成系なら既存Prefabの上書き後も試す。

実測できる場合は変更前後のフレーム時間、関連指標、残った不具合を並べる。ソースだけ読める場合は、確認した構造、負荷に関する仮説、仮説を判定できる最小の比較を示す。数値を引用するときは実装例と対象ワールドの設定を区別する。

## 例　運河の遊覧船から見る港町

岸では軽く、橋から水面と街が同時に見えると重い。橋上の視点を固定し、反射用カメラだけを止めて比較する。

- GPU時間が大きく下がり、必要な映り込みが空と太陽だけなら、水面の法線と視線で色を作る。船体や人物の反射が必要なら、反射解像度と対象レイヤーを絞る。
- 変化が小さく、建物の描画命令でRender Threadが詰まるなら、同時に見える岸の一区画で材質を共有する。橋の向こうや角を曲がった先は別区画でも試す。
- 同じ橋上と船上で、反射の見え方、遠方の店名の可読性、街角を曲がった時の描画量を再確認する。橋だけで軽くなっても、船から見えない建物まで描くようなら結合範囲を狭める。

## 見落としやすい点

| 判断に迷う場面 | 切り分け |
|---|---|
| 全体の三角形数が多い | その視点で描く面、影・反射の再描画、画面を覆う面積を分ける |
| Batchesが減ったのに遅い | 大きくなった描画範囲、ピクセル処理、メモリ転送を調べる |
| 通信量が減った | 同期の正しさ、CPU時間、GPU時間をそれぞれ評価する |
| 見えない場所を止めたい | ゲーム進行は維持する。省略できるのは再開時に復元可能な表示や音から |

[Unity Profiler](https://docs.unity3d.com/2022.3/Documentation/Manual/Profiler.html) · [Frame Debugger](https://docs.unity3d.com/2022.3/Documentation/Manual/FrameDebugger.html) · [VRChat Build & Test](https://github.com/vrchat-community/creator-docs/blob/main/Docs/docs/worlds/udon/using-build-test.md)
