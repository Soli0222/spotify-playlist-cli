# spotify-playlist-cli

Spotify Web API のプレイリスト操作を行う Go CLI (`spcli`)。利用方法と JSON 入出力の契約は [README.md](README.md) を参照。

- エントリポイントは `cmd/spcli`、コマンド定義は `internal/cli`、API クライアントは `internal/spotify`。stdout の結果、stderr のエラー、終了コードの契約を維持する。
- ルートから、`go.mod` が指定する Go と golangci-lint v2.16.0 で `go mod tidy -diff`、`make lint`、`go test -race ./...`、`make build` を実行する。
- 認証なしのローカル QA は `make test` と、ビルド後の `./spcli --help`、`./spcli version`。ヘルプと JSON のバージョン表示を確認する。Spotify へのログインや実トークンは不要。
- Lefthook は任意。導入済みなら `lefthook install` で Go ファイルの pre-commit lint を有効にできる。
