[!CAUTION]

> このツールはバンダイナムコによって承認されたツールではありません。
> このツールの仕様によるゲーム機のクラッシュやブリックなどの責任を作者が負うことはありません。自己責任で運用してください。
>
> - フォーク元（GitHub・アーカイブ済み）: https://github.com/vivaria/tja2fumen
>
> - フォーク元（tendokyu.moe・本家GitHubからの移行先）: https://gitea.tendokyu.moe/vivaria/tja2fumen
>
> このツールは Wii および Wii U などのビッグエンディアンアーキテクチャを採用しているコンソール向けです。リトルエンディアンを採用しているコンソールには、フォーク元である [tja2fumen](https://github.com/vivaria/tja2fumen) を使用してください。

&nbsp;

<p align="center">
  <img    width="400"    src="logo.png"    alt="tja2fumen-for-BE – TJA chart converter"  />
  <br>
  <code>tja2fumen-for-BE</code> は、@vivaria 氏が作成した <code>tja2fumen</code> をベースに、ビッグエンディアンである Wii / Wii U に対応させたツールです。
</p>

---

> [!IMPORTANT]
> リトルエンディアン向けの変換を行いたい場合は、本家 [tja2fumen](https://github.com/vivaria/tja2fumen) を使用してください。

> [!NOTE]
> `tja2bin` の置き換えに使用可能です。ただし、出力がビッグエンディアンコンソール向けになることに留意してください。

## 特徴

`tja2fumen` をベースにビッグエンディアン専用にしました。
本来は様々なロジックを組み大規模な改造になると思っていたのですが……なんと、`src/tja2fumen/classes.py` 内の `FumenHeader` の `order: str = "<"` の項目の `<` を `>` に変更するだけで動いてしまいました。

拍子抜けですが、正常に動作したので公開します。内部の処理ロジックは変更しておらず、ヘッダのみをビッグエンディアンに変更しています。

## 動作確認済みコンソール

- Wii U クロ プレミアムセット 32GB（日本リージョン）+ 太鼓の達人 あつめて★ともだち大作戦！（日本リージョン）

のみとなっています。理論上は Wii、そして業務用基板（System357 / PS3ベース）でも動作するはずですが、あいにくソフトやコンソールを持っていません。

もしお持ちで、かつこのツールを使用して動作した場合は Issue にてご報告をお願いします。

## 使用方法

### TJA変換

`.tja` ファイルを `.bin` ファイルに変換するには、`tja2fumen-for-BE.exe` をダウンロードして実行します。

```bash
tja2fumen-for-BE.exe "file.tja"
```

### Pythonスクリプトで譜面を解読する

`.bin` ファイルや `.tja` ファイルの構造を調べたい場合は、以下を実行してください。

```shell
pip install tja2fumen-for-BE
```

> [!NOTE]
> Python API の使用方法に関しては本家の [Decoding fumen charts in Python scripts](https://github.com/vivaria/tja2fumen/tree/main#decoding-fumen-charts-in-python-scripts) をご覧ください。動作確認を行っていないため、正常に動作するかは不明です。

## TJAのサポート

TJA のサポートに関しては本家 `tja2fumen` の内容と全く変わりません。`tja2fumen` の [TJA Support](https://github.com/vivaria/tja2fumen/tree/main#tja-support) をご覧ください。

## 帰属表示

@vivaria 氏が作成してくださった `tja2fumen` に感謝します。ソースコードを公開してくださったからこそのこのツールとなっています。
