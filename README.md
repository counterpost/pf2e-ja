# Pathfinder 2e 日本語化モジュール（pf2e-ja）

[Foundry VTT](https://foundryvtt.com/) の Pathfinder 2e システム（[pf2e](https://github.com/foundryvtt/pf2e)）を日本語で遊ぶための、非公式の無料モジュールです。
画面の表示と、コンペンディウム（特技・呪文・アイテムなど）を日本語にします。

## 導入方法

1. Foundry VTT の「アドオンモジュール」→「モジュールをインストール」を開く
2. 「マニフェストURL」に次のURLを貼り付けて、インストールする

   ```
   https://raw.githubusercontent.com/counterpost/pf2e-ja/main/module.json
   ```

3. ワールドを開き、「モジュール管理」で次の3つを有効にする
   - Pathfinder 2e 日本語化モジュール
   - [Babele](https://github.com/League-of-Foundry-Developers/fvtt-module-babele)（必須）
   - [libWrapper](https://github.com/ruipin/fvtt-lib-wrapper)（必須）
4. 設定で言語を「日本語」にする

対応する Foundry VTT のバージョンは 13〜14 です。

## 対応状況

| 内容 | 状況 |
|---|---|
| 画面の表示 | ほぼ日本語（新しく増えた一部は英語） |
| 特技・呪文・アイテム・アクション・背景・ヘリテージ・クラス特徴など | 日本語 |
| 状態・ハザード・ジャーナル | 日本語 |
| Monster Core のモンスター | 名前などは日本語、説明文の多くは英語 |
| PF2e 8.7.2 で増えた項目 | 翻訳済み（増えた画面の文言は翻訳中。訳が入るまで英語で表示） |
| 神格・効果・使い魔のアビリティ | 未対応 |

市販のシナリオの本文は、このモジュールには含めていません。

## 翻訳の方針

読んで意味が分かることと、同じ用語をいつも同じ訳にすることを大切にしています。

- **名前（特技・呪文・アイテム・クラス特徴など）**: 基本はカタカナ表記。[Archives of Nethys](https://2e.aonprd.com/) などで原文を探しやすくするため。和訳した方が分かりやすい名前は和訳する
- **スキル名**: 日本語訳。何度も使う言葉なので、直感的に分かることを優先する
- **フィート（feat）**: 「特技」と訳す
- **能力値などの定着した言葉**: 日本語訳
- **状態（condition）**: 日本語訳。プレイ中にすぐイメージできるようにするため
- **説明文**: 検索のしやすさより、日本語としての読みやすさを優先する

翻訳には機械翻訳（AI）を使い、用語は人が決めた辞書でそろえています。

## 不具合・誤訳の報告、連絡先

[Issues](https://github.com/counterpost/pf2e-ja/issues) へお願いします。項目の名前と、どこがおかしいかを書いてもらえると助かります。

変更の記録は [CHANGELOG.md](CHANGELOG.md) にあります。

## 権利とライセンス

- このモジュールのプログラム（`scripts`、`styles`）は [MIT License](LICENSE) です。ゲームの文章とその訳文は MIT License の対象ではありません。
- 元になったルールの文章は、出典の本ごとに Open Game License 1.0a（OGL）または ORC License で公開されているものです。どちらに当たるかは、Foundry VTT の各項目の出典欄で確認できます。
- Pathfinder は Paizo Inc. の商標です。

pf2e-ja uses trademarks and/or copyrights owned by Paizo Inc., used under Paizo's Community Use Policy ([paizo.com/licenses/communityuse](https://paizo.com/licenses/communityuse)). We are expressly prohibited from charging you to use or access this content. pf2e-ja is not published, endorsed, or specifically approved by Paizo. For more information about Paizo Inc. and Paizo products, visit [paizo.com](https://paizo.com).
