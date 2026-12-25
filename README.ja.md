# public-docs

[English](README.md) | 日本語

公開・共有してよいドキュメントの置き場です。

いまあるのは、個人開発のエコシステム（Go の公開ライブラリ群と、それを統合した Cloud Run 上の
アプリケーション）についての**リファレンス**と、複数のリポジトリが揃えるべき**規約**です。

## Documents

### リファレンス

| Path | Description |
| --- | --- |
| [docs/libraries.md](docs/libraries.md) | 公開 Go ライブラリの境界の地図（担当範囲、隣との線引き、層の位置） |
| [docs/applications.md](docs/applications.md) | アプリケーションと MCP サーバーのリファレンス |

### 規約

| Path | Description |
| --- | --- |
| [docs/url-naming-convention.md](docs/url-naming-convention.md) | Web アプリケーションの URL 命名規約（リソースの骨格、採らなかった案、外れたルートの見つけ方） |
| [docs/worker-convention.md](docs/worker-convention.md) | Cloud Tasks ワーカーの規約（ジョブの一生の順序、ペイロード、タスク名、採らなかった案） |
| [docs/repository-docs-convention.md](docs/repository-docs-convention.md) | リポジトリに置く文書の規約（README / CLAUDE.md / `docs/` の役割分担、固定のファイル名、CLAUDE.md の長さ） |
| [docs/app-readme-convention.md](docs/app-readme-convention.md) | アプリ README の規約（README と CLAUDE.md の役割分担、固定の骨格、書かないもの） |
| [docs/library-readme-convention.md](docs/library-readme-convention.md) | ライブラリ README の規約（godoc / README / CLAUDE.md の三分割、見出しの語彙、書かないもの、言語） |

### 書き方

| Path | Description |
| --- | --- |
| [docs/documentation-guideline.md](docs/documentation-guideline.md) | このリポジトリに置くドキュメントの書き方（構成、決定の残し方、公開前チェック） |

## 置くもの・置かないもの

**迷ったら「複数のリポジトリから引かれるか」で決めます。** 1 つのリポジトリでしか使わない説明は、
そこに置いたほうがコードと一緒に直せるぶん腐りません。使い方は各リポジトリの README、API は
godoc（pkg.go.dev）、内部の設計判断は各リポジトリの CLAUDE.md か `docs/` が持ちます。

**公開リポジトリです。** 非公開のリポジトリ名、認証情報、個人情報は置きません。書き方の決まりと
公開前のチェックリストは [documentation-guideline.md](docs/documentation-guideline.md) が持ちます。

`docs/` の文書は英語で書きます。日本語版を持つのはこの README だけで（`README.ja.md`）、
`README.md` と同じコミットで直します。

新しい文書を足したら、上の表にも 1 行足してください。表と実ファイルが一致しているかは
次で確かめられます。

```bash
diff <(grep -o 'docs/[a-z-]*\.md' README.md | sort -u) <(ls -1 docs/ | sed 's|^|docs/|' | sort)
```

## License

このリポジトリのドキュメントは [クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja) で公開しています。作成者名とこのリポジトリへのリンクを示せば、商用を含めて共有・改変できます。全文は [LICENSE](LICENSE) にあります。

ほかのリポジトリのコードは、それぞれのライセンス（MIT）のままです。
