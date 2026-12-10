# ogura-hidetsugu.github.io

小倉英嗣（Ogura Hidetsugu）のポートフォリオサイトと、制作ツールの公開デモを配信する GitHub Pages リポジトリです。

🔗 公開URL: <https://ogura-hidetsugu.github.io/>

## ページ構成

| ページ | ファイル | 内容 |
|---|---|---|
| トップ（ポートフォリオ） | `index.html` | 「Creative to DX.」をテーマにしたWebエンジニアポートフォリオ。Case Study 4件を掲載 |
| AI Bento Studio vNext | `AI-Bento-Studio-vNext.html` | AIと人が往復しながらレイアウトを整えるデザインツール |
| Creative Asset Hub v1.6.0 | `Creative-Asset-Hub-v1.6.0-Reveal-In-Folder.html` | ローカルの制作素材を検索・確認する資産ブラウザー |
| Plancraft v1.3 | `Plancraft-v1.3_Portfolio.html` | 企画・要件・画面設計を1つのHTMLにまとめるワークスペース |

※ 各ツールとも開発継続中です。

## 掲載ツール

### AI Bento Studio（vNext）

AIと人が往復しながら、画面上でレイアウトを整えるデザインツール。

- AI互換APIによるテキスト・画像生成・画像加工に対応
- 生成と加工は手動受け渡し。最後の承認まで本体には反映されません
- AIの提案（AIパッチJSON）は自動適用せず、依存単位で確認して採用します
- 編集結果はHTMLとして保存可能。すべてUndoできます

### Creative Asset Hub（v1.6.0）

原本を動かさず、ローカルの制作素材を検索・確認する資産ブラウザー。

- Windowsの実フォルダ（Obsidian Vaultなど）を選んで登録
- IndexedDBに保存し、原本へは書き込みません
- 1万件規模の表示・検索に対応
- サムネイル生成（1フォルダ500件／100MB、画像1枚2MBを上限）

### Plancraft（v1.3）

考えを練って、使える企画に。企画・要件・画面設計を、1つのHTMLでまとめて共有するワークスペース。

- 機械チェックとAIの確認候補は別々に提示し、AIの候補は人が判断するまで設計に反映されません
- 採否・時期・担当・期限・結果・状態は、AIが決められない項目として保護
- AIとの往復は手動コピー＆ペーストで、AI提供のHTML/JSは実行しません

## 設計思想

- ビルド環境不要。単一のHTMLファイルで動作し、GitHub Pagesでそのまま公開できます
- AI活用は「提案」と「採用」を分離し、人が最終判断を持ちます
- 公開デモには公開可能な範囲のデータのみ含めています

## ローカルで確認する

```bash
git clone https://github.com/ogura-hidetsugu/ogura-hidetsugu.github.io.git
cd ogura-hidetsugu.github.io
```

`index.html` または各ツールのHTMLファイルをブラウザで開いてください。

## 作者

小倉英嗣（Ogura Hidetsugu） — [@ogura-hidetsugu](https://github.com/ogura-hidetsugu)
