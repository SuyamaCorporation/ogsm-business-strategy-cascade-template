# OGSM ビジネス戦略 カスケードテンプレート

Objective/Goals/Strategies/Measuresを構造入力し四半期ごとの進捗を記録するOGSMテンプレート。ツリー形式でカスケード構造を可視化する。

## Features

- OGSM構造: 1 Objective → N Goals → N Strategies per Goal → N Measures per Strategy
- 各レベルにテキスト・説明フィールドを入力（プロンプトダイアログ）
- 進捗追跡: 各Measureに現在値 / 目標値を入力し達成率(%)を自動計算
- 色分けステータス: 緑（≥80%）/ 黄（50-79%）/ 赤（<50%）
- カスケードツリービジュアライゼーション（展開/折りたたみ）
- Markdownエクスポート（コピー機能付きモーダル）
- Q1-Q4期間セレクタ（四半期別に現在値を別管理）
- 複数OGSMセットをLocalStorageに保存・切り替え・削除
