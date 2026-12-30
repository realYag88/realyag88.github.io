# 掲載をやめた作品

カプラメーの一覧から外した作品の記録です。このフォルダはサイトには公開されません。
ゲームやツールの本体は残してあり、下のURLを直接開くと使えます(検索結果には出ない設定)。

## Games

| 作品 | 内容 | 最終更新 | 外した日 | 本体 | リポジトリ |
|---|---|---|---|---|---|
| グリグル | 勇者として12のダンジョンを進み、魔王に挑むスロットRPG | 2026-12-12 | 2026-12-30 | https://caprame.com/GuriGuru/ | [GuriGuru](https://github.com/realYag88/GuriGuru) |
| ネコと暮らす | 保護猫を迎えて、現実の時間で一緒に暮らすネコの生活シミュレーター | 2026-11-17 | 2026-12-30 | https://caprame.com/neko-kurashi/ | [neko-kurashi](https://github.com/realYag88/neko-kurashi) |
| サモンディフェンス | カードから魔物を召喚して道を守る、卓上遊戯風のタワーディフェンス | 2026-10-17 | 2026-12-30 | https://caprame.com/summon-defense/ | [summon-defense](https://github.com/realYag88/summon-defense) |
| The Grail Hunter | 剣とタロットの魔法で聖杯を探す、横スクロールアクションの試作版(制作中。完成したら載せ直す) | 2026-12-30 | 2026-12-30 | https://caprame.com/TheGrailHunter/ | [TheGrailHunter](https://github.com/realYag88/TheGrailHunter) |

## Tools

| 作品 | 内容 | 最終更新 | 外した日 | 本体 | リポジトリ |
|---|---|---|---|---|---|
| Neuralaxy | 一覧を持たず、タグで呼び出すメモアプリ | 2026-12-12 | 2026-12-22 | https://caprame.com/neuralaxy/ | [neuralaxy](https://github.com/realYag88/neuralaxy) |
| 雷光ジェネレーター | 雷エフェクトを生成し、発生から消えるまでを透過PNGの連番で書き出すツール | 2026-10-31 | 2026-12-22 | https://caprame.com/lightning-generator/ | [lightning-generator](https://github.com/realYag88/lightning-generator) |

## 載せ直すとき

1. `_archive/content.json` の項目を、サイトの `content.json` の同じ欄(games / tools)に戻す
2. `_archive/images/` のサムネイルを `images/` に戻す
3. 本体の `index.html` から `<meta name="robots" content="noindex">` を消す
4. `python3 _build/build.py` を実行する
