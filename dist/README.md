# Create: Large Lights 1.1.1

**[最新の配布JAR（1.1.1）をダウンロード](../releases/create_large_lights-1.1.1.jar)** · [変更履歴・検証記録](../docs/cms-1.7.1-2026-12-16.md) · [説明](../README.md)

クライアントとサーバーの両方に同じ版を入れ、旧CLL JARをmodsから取り除いてください。CLLは [Create: Media Systems](https://github.com/haruyq/Create-Media-Systems)（CMS）のアドオンなので、CMSも必要です。

SHA-256: `a7f6b141051572f85d62a31db110162b9da134910e2dfee535e1f2ba27d5cb3d`

## 必須MOD

無いとCLLは起動しません。依存MODの版はすべて「その版以降」で、上限はありません。

| MOD | 版 | 用途 |
| --- | --- | --- |
| Java | 21 | |
| Minecraft | 1.21.1 | |
| NeoForge | 21.1.219以上 | |
| Create | 6.0.10以上 | Ponder・Createの部品 |
| Create: Media Systems（CMS） | 1.7.1以上 | 照明の制御卓・光線・照射面の描画 |

## 任意連携

| MOD | 使用機能 |
| --- | --- |
| Sable | 動くSable構造物の上の投光器（実際の明るさは出しません） |
| Iris | シェーダーパック使用中はCMSの表面描画で照らします |

## 旧版から更新するとき

旧版が配置した光源ブロックは、保存された所有情報に従って取り除きます。
