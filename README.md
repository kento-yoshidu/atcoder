# AtCoder

[cargo-compete](https://github.com/qryxip/cargo-compete) で問題のダウンロードとテストを行い、提出はブラウザから行う。
コマンドはすべて PowerShell 用。

## 流れ

```powershell
# 1. ダウンロード(リポジトリ直下で)
cargo compete new abc490

# 2. 以降はコンテストのフォルダで
cd contests/abc490

# 3. src/bin/a.rs を編集してテスト
cargo compete test a

# 4. コードをクリップボードにコピー
Get-Content src/bin/a.rs -Raw -Encoding UTF8 | Set-Clipboard
```

提出ページで「Rust (rustc 1.89.0)」を選び、貼り付けて提出する。

> 開催中のコンテストで `new` を実行すると、未登録の場合は自動で参加登録される。

## テスト・実行

コンテストのフォルダで実行する。

```powershell
# 特定のケースだけテスト(ケース名は testcases/a.yml の name)
cargo compete test a --testcases sample1 sample3

# 手入力で実行(Enter → Ctrl+Z → Enter で入力終了)
cargo run --bin abc490-a

# ファイルから入力
Get-Content in.txt | cargo run --bin abc490-a
```

## ログイン

`new` でユーザー名を聞かれたら、Cookie が未設定か期限切れ。`cargo compete login` は Cloudflare Turnstile のため使えない見込みなので、ブラウザの Cookie を渡す。

1. 入力待ちのコマンドを `Ctrl+C` で止める
2. ブラウザで AtCoder にログインし、F12 → Application → Cookies → `https://atcoder.jp` → `REVEL_SESSION` の値をコピー
3. 以下を実行し、値を貼り付ける

```powershell
$v = (Read-Host "REVEL_SESSION").Trim()
$exp = (Get-Date).ToUniversalTime().AddDays(30)
$raw = "REVEL_SESSION=$v; HttpOnly; Secure; Path=/; Expires=" + $exp.ToString('r')
$json = @{ raw_cookie = $raw; path = @('/', $true); domain = @{ HostOnly = 'atcoder.jp' }; expires = @{ AtUtc = $exp.ToString('yyyy-MM-ddTHH:mm:ssZ') } } | ConvertTo-Json -Compress
[IO.File]::WriteAllText("$env:LOCALAPPDATA\cargo-compete\cookies.jsonl", $json + "`n")
```

`REVEL_SESSION` はパスワード同然なので、コミットや共有をしないこと。

## 補完が効かないとき

`Ctrl+Shift+P` →「rust-analyzer: Restart server」
