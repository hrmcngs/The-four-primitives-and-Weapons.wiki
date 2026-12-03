# 開発環境でのビルド・起動

以下は開発用チェックアウトでの操作です。配布MODのダウンロードは[CurseForge](https://www.curseforge.com/minecraft/mc-mods/the-four-primitives-and-weapons)を参照してください。

## 任意MODを選んでビルド・導入

`bash sh/menu.sh` のビルド一覧から「選択MOD＋必須の軽量化MODでビルド・導入」を選びます。
「ビルド」「導入のみ」「クライアント起動」を選択でき、JARの番号を空白区切りで複数指定します。
候補は `libs/external`・`libs/local`・`libs/runtime_selected` と入力したフォルダです。
TiCEXなどの **Forge 1.20.1版JARと必須依存MODも一緒に選択**してください。
自動ダウンロードや、必須依存の自動追加は行いません。

```bash
bash sh/build/build-with-mods.sh
# JARを直接指定（パスに空白がある場合も対応）
bash sh/build/build-with-mods.sh --jar "/path/TiCEX.jar" --jar "/path/TaCZ.jar" --offline
# 導入だけ行い、後で実行する起動コマンドを表示
bash sh/build/build-with-mods.sh --jar "/path/mod.jar" --prepare
```

選択ごとに `libs/interactive_<hash>/` を作り、元のJAR・既存の起動プロファイルは変更しません。
追加MODは開発環境の実行依存として読み込み、本体の配布JARには同梱しません。
ビルドでは選択MODの依存解決・リマップも確認しますが、起動互換性は `--run` で別途確認が必要です。
同じMOD IDの複数バージョン、本体・既存のCurios/JEIとの二重導入は拒否します。

TiCEX一式は `bash sh/build/build-with-mods.sh --ticex --offline` で選択できます。
現在の構成は TiCEX 0.7.0-hotfix（beta）、Tinkers’ Construct 3.11.2.166、
Mantle 1.11.117、AddonAPI-DynLoad 2.1.0 です。
JARと配布元・SHA-512の記録は `libs/external/ticex/` に保存しています（Git対象外）。
Tinkers’ Constructは、既存のJEI 15.20.0.129を満たす3.11系を選択しています。

選択式ビルドでは **Embeddium・Oculus・extra_video_settingsを必ず導入**します。
追加MODは選択したものだけです（本体のCurios・JEI依存は引き続き有効）。
軽量化JARが不足している場合はビルド前に停止します。
追加MODなしの場合は `bash sh/build/build-with-mods.sh --performance-only --offline` を使えます。
この操作ではシェーダーパックや既存のゲーム設定を書き換えません。

開発実行は `-PdevRunDirectory=/tmp/maw-test-profile` でゲームデータの保存先を分離できます。
通常は従来どおり `run/` を使います。`runServer` ではEmbeddium・Oculus・extra_video_settingsを読み込みません。
これらはクライアント専用であり、専用サーバーの `mods` フォルダへ入れないでください。

## 特定MODを選んで起動

`bash sh/menu.sh` →「ゲームを起動したい」→「特定MODを選んで起動（軽量化MODは必須）」で、任意のJAR・TiCEX一式・軽量化のみを選べます。任意JARは番号を空白区切りで複数選択してください。依存MODも選択が必要です。

直接使う場合は `bash sh/run/run-with-mods.sh` または `bash sh/run/run_client_mac.sh --select-mods`。既定はオフラインで、オンラインは `online` を指定します。`--ticex` でTiCEXと依存一式、`--performance-only` で軽量化のみを指定できます。Embeddium・Oculus・extra_video_settingsは常に追加され、選ばなかった任意MODはその起動構成へ入りません。

## Tinkersだけを選んでビルド・起動する

```bash
bash sh/build/build-with-mods.sh --tinkers --offline
bash sh/run/run-with-mods.sh --tinkers
# TiCEXも追加する場合
bash sh/build/build-with-mods.sh --ticex --offline
```

## 確認待ちの開発メモ

旧READMEには「daggerの鞘をback／beltスロットに入れたとき3Dモデルが出ない」「外部アドオンにも自動適用しやすくしたい」というメモがありました。再現条件・対応状況は未確認です。作業状況の管理先は[Issues](https://github.com/hrmcngs/The-four-primitives-and-Weapons/issues)です。
