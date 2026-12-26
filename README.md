# co-light

[Web版を開く](https://yassan8.github.io/co-light/) · [co-opt](https://yassan8.github.io/co-opt/) · [第三者の権利表示](https://yassan8.github.io/co-light/third-party.txt)

co-light は、光学系の最終面とセンサーの間に置いた鏡筒と遮光板の効果を比較するツールです。計算はブラウザー内の Rust と WebAssembly で実行します。

## 試し方

1. 起動時の LED Collimator で、機構なし、鏡筒のみ、鏡筒と遮光板の3条件の受光効率と迷光を比較します。
2. ［鏡筒・遮光板］で内半径や反射率を変更し、［比較を実行］を押します。比較表から条件を選ぶと光線経路が切り替わります。
3. ［ファイル］から co-opt の設計 JSON を開き、機構設定を含む設計 JSON と比較 CSV を保存できます。

対応する co-opt から別タブとして開いた場合、使用中の構成だけを受け取り、比較後に［co-optに戻す］で機構設定を返せます。元のタブで確認して［設計に適用］を選びます。単独で開いた場合はファイルを利用してください。

## 解析範囲

- 光学系を順に伝搬した光線について、像側の円筒・テーパー鏡筒と環状遮光板での鏡面反射と拡散反射を追跡します。設計寸法の単位は mm です。
- 迷光は機構で1回以上反射して受光した光です。レンズ内ゴーストや任意形状の3D部品は対象外です。
- 光学系データは解析サーバーへアップロードしません。連携するタブ同士は同一オリジンの一時的な通信を使います。［解析条件JSON］は1構成の再計算用です。
- このリポジトリは Web 配布用です。第三者の素材やライブラリには個別の条件が適用されます。

## English

Open the [web app](https://yassan8.github.io/co-light/) and select **EN**. Compare collection efficiency, irradiance and housing stray light on the LED collimator, then adjust a barrel or a baffle and select **Compare**. Open and save sequential co-opt JSON files under **File**. When launched from a compatible co-opt tab, use **Return to co-opt**, review and apply the housing there.

This repository hosts the web distribution. Rays are traced locally in the browser. The model covers the housing after the last optical surface. It excludes lens ghosts and arbitrary CAD parts.
