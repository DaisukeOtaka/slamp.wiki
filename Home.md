# よくあるIssue
以下のようなメッセージでエラーが返される
```
"enterprise_id" is not allowed. "enterprise_name" is not allowed
```

これは、pyaloadのバリデーションで引っかかっているので、`app.js`の以下の箇所のスキーマを修正してあげれば良い。
```
const payloadValidationSchema = {
...
}
```
