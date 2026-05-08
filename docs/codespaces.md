# GitHub Codespaces での起動手順

## 1. Codespace 名を確認する

Codespaces のターミナルで以下を実行します。

```bash
echo $CODESPACE_NAME
```

表示された値が `<codespace-name>` です。

例:

```text
super-duper-acorn-g4x54p4gq9w4c9g9q
```

ブラウザで開いている Codespaces の URL からも確認できます。

```text
https://super-duper-acorn-g4x54p4gq9w4c9g9q.github.dev
```

この場合の `<codespace-name>` は `super-duper-acorn-g4x54p4gq9w4c9g9q` です。

## 2. フロントエンドを起動する

```bash
cd /workspace/frontend
rm -rf node_modules
npm ci
REACT_APP_API_BASE=https://<codespace-name>-8080.app.github.dev/mt_library/api npm start
```

例:

```bash
REACT_APP_API_BASE=https://super-duper-acorn-g4x54p4gq9w4c9g9q-8080.app.github.dev/mt_library/api npm start
```

`react-scripts: not found` が出る場合は、依存パッケージが入っていません。`npm ci` を実行してから再度 `npm start` してください。

## 3. バックエンドを起動する

別ターミナルで以下を実行します。

```bash
cd /workspace/backend
mvn spring-boot:run
```

## 4. Ports 設定を確認する

Codespaces の `Ports` タブで以下を確認します。
Visibilityがprivateになっている場合はpublicにしてください

| Port | Visibility |
| ---- | ---------- |
| 3000 | Public     |
| 8080 | Public     |

画面は 3000 の URL を開きます。

```text
https://<codespace-name>-3000.app.github.dev
```

## 5. 動作確認

バックエンドが起動しているか確認します。

```bash
curl -i http://localhost:8080/mt_library/api/auth/authorization-types
```

以下のような JSON が返れば OK です。

```json
[{"code":0,"label":"一般"},{"code":1,"label":"管理者"}]
```

## 注意点

`REACT_APP_API_BASE` の `<codespace-name>` は、今開いている 3000 の URL と同じ名前にしてください。

OK:

```text
https://super-duper-acorn-g4x54p4gq9w4c9g9q-3000.app.github.dev
https://super-duper-acorn-g4x54p4gq9w4c9g9q-8080.app.github.dev
```

NG:

```text
https://super-duper-acorn-g4x54p4gq9w4c9g9q-3000.app.github.dev
https://different-codespace-name-8080.app.github.dev
```

3000 と 8080 で Codespace 名が違うと、フロントエンドからバックエンドに接続できません。
