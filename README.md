# ts-mobile-input

TeamSpirit EX の勤務表ページ上で動く、勤怠・工数の入力補助スクリプト（スマホ Safari 用）。

- 勤務表ページ（`https://<組織>--tex.vf.force.com/apex/TimeAttendance`）をブラウザで開き、ブックマークから読み込んで使います。
- 処理はすべて端末内で行い、外部サーバーへデータを送りません。設定はその端末のブラウザにのみ保存されます。
- パスワード等の認証情報は扱いません（ログインは各自で行います）。
- 月次勤務確定は行いません。

## ブックマーク（読み込み用）

```
javascript:(()=>{var s=document.createElement('script');s.src='https://cdn.jsdelivr.net/gh/satoshiroid/ts-mobile-input@main/ts-mobile.js?t='+Date.now();document.body.appendChild(s)})()
```
