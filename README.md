# 該当（Applicable）

![ポスター版](Assets/Applicable/Textures/Applicable_Poster.png)

## 1. このアセットについて

本アセットは、設置したVRChatワールドを AI Usage の「AI Assets」「AI Code」「Other AI」の各項目に該当させる展示物です。

次の 2 種類があります。どちらか一方の設置により、ワールドは三項目すべてに該当します。

| 項目 | 3Dオブジェ版 | ポスター版 |
|---|---|---|
| 形 | 立方体、台座、キャプション | 壁に掲示する縦長のポスター 1 枚 |
| AI Assets | 立方体のテクスチャ（生成AIによる加工） | ポスターの画像（生成AIによる加工） |
| AI Code | シェーダー（AIの支援により記述） | シェーダー（AIの支援により記述） |
| Other AI | 解説（AIによる記述および英訳） | 解説（AIによる記述および英訳） |

本アセットをワールドに設置すると、次のことができます。

- ワールドを「AI Assets」「AI Code」「Other AI」の三項目に該当させる
- 該当の根拠を、展示物としてワールド内に示す

## 2. 使い方

### 動作環境

- VRChat SDK - Worlds 3.10.7 以降

### 入手方法

次のどちらかで、プロジェクトに `Assets/Applicable` を追加します。

- [Releases](../../releases/latest) から最新の `Applicable.unitypackage` をダウンロードし、プロジェクトにインポートする
- このリポジトリの `Assets/Applicable` フォルダを、プロジェクトの `Assets` フォルダにコピーする

### ワールドへの組み込み手順

1. 使う版の Prefab をシーンに配置します。
   - 3Dオブジェ版：`Assets/Applicable/Object/Applicable_Object.prefab`。キャプションのある面（ローカル座標の -Z 方向）が正面です。
   - ポスター版：`Assets/Applicable/Poster/Applicable_Poster.prefab`。基準点はポスターの中心、正面は -Z 方向です。壁の面に合わせて配置します。標準の大きさは 0.5 × 0.707 m です。
2. VRChat SDK の Control Panel を開き、ワールドの説明欄の下にある **AI Usage** で、次の三項目を選択します。
   - AI Assets
   - AI Code
   - Other AI
3. 必要に応じて、**AI Usage Details** に次の文例を入力します。
   - 3Dオブジェ版

     > 本ワールドは、展示物「該当（Applicable）」を設置しています。同作の設置により、本ワールドはVRChatのAI Usage Disclosureの定義に基づき、AI Assets、AI Code、Other AIの各区分に該当します。各区分の該当根拠は、ワールド内の同作の解説に記載しています。
     >
     > This world contains the exhibit “Applicable.” Through its installation, this world falls under the AI Assets, AI Code, and Other AI categories as defined by VRChat’s AI Usage Disclosure. The basis for each category is stated in the exhibit’s caption within the world.

   - ポスター版

     > 本ワールドは、展示物「該当（Applicable）」を掲示しています。同作の掲示により、本ワールドはVRChatのAI Usage Disclosureの定義に基づき、AI Assets、AI Code、Other AIの各区分に該当します。各区分の該当根拠は、ワールド内の同作の解説に記載しています。
     >
     > This world displays the exhibit “Applicable.” Through its display, this world falls under the AI Assets, AI Code, and Other AI categories as defined by VRChat’s AI Usage Disclosure. The basis for each category is stated in the exhibit’s caption within the world.

4. 既存のワールドの場合は、**Save Changes** で選択内容を保存してからアップロードします。
5. ワールドをアップロードします。

## 3. ファイル構成

```
Assets/Applicable/
├─ Shaders/    シェーダー
├─ Textures/   テクスチャ（立方体、キャプション、ポスター）
├─ Materials/  マテリアル
├─ Object/     3Dオブジェ版の Prefab
└─ Poster/     ポスター版の Prefab
```

## English

“Applicable” is an exhibit asset for VRChat worlds. Installing it causes the world to fall under the “AI Assets,” “AI Code,” and “Other AI” categories of AI Usage. It comes in two versions: a 3D object (cube, pedestal and caption) and a wall poster.

1. Requires VRChat SDK - Worlds 3.10.7 or later.
2. Download the latest `Applicable.unitypackage` from [Releases](../../releases/latest) and import it, or copy the `Assets/Applicable` folder of this repository into your project.
3. Place `Assets/Applicable/Object/Applicable_Object.prefab` or `Assets/Applicable/Poster/Applicable_Poster.prefab` in your scene. The front faces the local -Z direction.
4. In the VRChat SDK Control Panel, select **AI Assets**, **AI Code** and **Other AI** under **AI Usage**, then upload the world. For an existing world, select **Save Changes** first.

## ライセンス / License

CC0 1.0 Universal（[LICENSE.txt](LICENSE.txt)）
