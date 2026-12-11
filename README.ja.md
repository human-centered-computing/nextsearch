[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextSearch

> この非公開リポジトリは Framework の仕様を基に作成しました。実装、リリース、運用準備は別途レビューが必要です。元の資料と履歴は Framework に残します。
>
> [元の仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextSearch/README.md) · [計画と分析](https://github.com/human-centered-computing/nextroadmap/tree/main/NextSearch)

英語が文書の正本かつ既定の言語です。翻訳でもコマンドやパスは変更しません。 [ローカライズ方針](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design).

## 関連リポジトリとモジュール

設計上の参考情報であり、実行時統合を証明するものではありません。

- [NextSearch](https://github.com/human-centered-computing/nextsearch)
- [Framework リポジトリ一覧](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)
- [NextDocs](https://github.com/human-centered-computing/nextdocs)
- [元の仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextDocs/README.md)
- [NextStorage](https://github.com/human-centered-computing/nextstorage)
- [元の仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextStorage/README.md)
- [NextData](https://github.com/human-centered-computing/nextdata)
- [元の仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextData/README.md)
- [NextRole](https://github.com/human-centered-computing/nextrole)
- [元の仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.md)

## 目的

NextLife のモジュール横断検索、索引作成、情報探索を担い、権限に応じた結果を返す作業領域です。

## 設計と受け入れ基準（案）

索引の情報源、鮮度、権限確認と言語に応じた検索方法を定めます。権限のない利用者の結果から制限付き情報を除外します。

## アーキテクチャ

アプリ固有の設定、インターフェース、統合はここで管理します。共通のオープンソース Core コンポーネントは独立して版を管理し、本モジュールに複製せず中央の Core 一覧から参照します。 [Core 一覧](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md).

## 既存の作業

個人用 NextLife リポジトリには既存の作業領域があります。今後の評価や移行の参考用で、ソースコードと設定はここにコピーしていません。移行前に依存関係、ライセンス、プライバシー、秘密情報の管理を審査してください。 [NextSearch](https://github.com/muratdelen/NextLife/tree/main/apps/NextSearch).

**状況:** 現在は文書のひな形のみです。移行済みアプリの実装は含みません。
