# VRChatワールドの軽量化

「橋の上で街と水面を同時に見ると重い」「列車がすれ違うと放送が途切れる」。そんなとき、どの処理をどう比べれば原因を絞れるかを、Unityプロジェクトに沿って調べる日本語の [Agent Skill](https://agentskills.io/specification) です。

鉄道ワールド「潮見線」の事例を使い、プレイヤーの目に留まる造形や文字、乗り物の操作性を保ちながら負荷を抑える方法を紹介します。

## 使い方

[skills CLI](https://github.com/vercel-labs/skills) で追加できます。

```sh
npx skills add Narazaka/optimizing-vrchat-worlds-skill --skill optimizing-vrchat-worlds
```

手動でCodexに導入する場合は、[optimizing-vrchat-worlds](skills/optimizing-vrchat-worlds) をフォルダーごとプロジェクトの `.agents/skills/` にコピーします。新しいセッションで、重くなる場所や動作を指定してください。

> $optimizing-vrchat-worlds 橋から街を見下ろすときだけ重くなります。水面と街並みのどちらが原因か調べる手順を、プロジェクトの構成に合わせて提案してください。

## 読みたいところから

| 資料 | 扱うこと |
|---|---|
| [症状から調べる](skills/optimizing-vrchat-worlds/SKILL.md) | 同じ視点での比較、Unity ProfilerとFrame Debuggerの使い分け |
| [景観・材質・照明](skills/optimizing-vrchat-worlds/references/rendering.md) | 区画とLOD、テクスチャ配列、動く車体に残せる陰影、水面、樹木 |
| [乗り物・案内・音声](skills/optimizing-vrchat-worlds/references/runtime.md) | 走行表の補間、Udon同期と途中参加、物理判定、UIの更新、同時発音 |

潮見線の例はUnity 2022.3、Built-in Render Pipeline、Windows PC向けです。資料中の距離や更新間隔はこのワールドの設計値です。各施策の効果は、対象のワールドと端末でフレーム時間を比べて確かめてください。
