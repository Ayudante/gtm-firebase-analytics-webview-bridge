# Firebase Analytics WebView Bridge — GTM タグテンプレート

[English version](README.md)

アプリ内 WebView で表示した Web ページから、アプリの Firebase Analytics SDK へイベントとユーザープロパティを送信するための、Google タグマネージャー（GTM）用カスタムタグテンプレートです。

## 概要

モバイルアプリの WebView で Web ページを表示しているとき、通常の gtag.js や GA4 タグからは、アプリの Firebase Analytics SDK（GA4 のアプリストリーム）にイベントデータを送信できません。
このテンプレートで作成したタグは、アプリ側に実装された次のネイティブインターフェースを呼び出し、アプリストリームのイベントとして記録します。

- **Android**: `AnalyticsWebInterface.logEvent` / `AnalyticsWebInterface.setUserProperty`
- **iOS**: `webkit.messageHandlers.firebase.postMessage`

Android と iOS のどちらのインターフェースが使えるかは、タグの実行時に自動で判定します。
このテンプレートを利用するには、あらかじめアプリ側でネイティブインターフェースを実装しておく必要があります。

**Firebase 公式ドキュメント**: [WebView で Analytics を使用する](https://firebase.google.com/docs/analytics/webview?hl=ja)

## 要件

- Google タグマネージャーの Web コンテナ
- WebView を表示するアプリに Firebase Analytics SDK が導入されており、WebView 向けのネイティブインターフェースが実装されていること（[実装手順](https://firebase.google.com/docs/analytics/webview?hl=ja#implement-native-interface)）

公式ドキュメントでは Web ページ側に「JavaScript ハンドラ」も実装しますが、それに相当する処理はこのテンプレートが行うため、実装は不要です。

## インストール

コミュニティテンプレートギャラリーから追加できます。

1. GTM の Web コンテナで **テンプレート** を開きます
2. タグテンプレートの **検索ギャラリー** をクリックします
3. 「Firebase Analytics WebView Bridge by Ayudante」を検索して選択します
4. **ワークスペースに追加** をクリックします

## 設定

### Google タグ: 設定変数 *(省略可)*

有効にすると、「Google タグ: 設定」変数から共通のイベントパラメータとユーザープロパティを読み込みます。

- 同じ名前のパラメータ・ユーザープロパティが設定変数とこのタグの両方にある場合は、このタグで設定した値を優先します
- ただし、このタグで設定した値が `undefined` になる場合は、設定変数の値を使います（標準の GA4 イベントタグと同じ動作です）
- 選択した変数がオブジェクトを返さない場合、その変数は無視します
- 変数内の `user_properties` はイベントパラメータとしては送信せず、含まれる各項目をユーザープロパティとして設定します（[ユーザープロパティ](#ユーザープロパティ)を参照）
- 変数内の Web 専用の `gtag.js` 設定パラメータは Firebase へ送信しません。Cookie や送信先など、ブラウザでの計測を制御するための設定であり、アプリの計測には不要なためです。対象は次のとおりです: `allow_ad_personalization_signals`、`allow_google_signals`、`client_id`、`cookie_domain`、`cookie_expires`、`cookie_flags`、`cookie_path`、`cookie_prefix`、`cookie_update`、`first_party_collection`、`ignore_referrer`、`send_page_view`、`server_container_url`、`transport_url`、`update`（参考: [GA4 config リファレンス](https://developers.google.com/analytics/devguides/collection/ga4/reference/config?hl=ja)）

### イベント名

Firebase Analytics のイベント名（例: `screen_view`、`purchase`）。

- 英字で始まる必要があります
- 使用できるのは英字・数字・アンダースコアのみです
- 最大 40 文字です
- 空欄にするとイベントを記録せず、ユーザープロパティのみ送信します

**禁止プレフィックス**: `_`、`firebase_`、`ga_`、`google_`、`gtag.` で始めることはできません

参考: [Firebase のイベント名リファレンス](https://firebase.google.com/docs/reference/cpp/group/event-names)

### イベントパラメータ

イベントパラメータとして送信するキーと値のペアです。パラメータ名はイベント名と同じルール（最大 40 文字）に従います。パラメータ値が 100 文字を超える場合は、超えた分を切り捨てて送信します。

以下のキー名は特別に扱われます。

- `items`: 使用できません。専用の **Items（商品の配列）** フィールドを使用してください（GTM の管理画面で入力するとエラーになります）
- [設定変数のセクション](#google-タグ-設定変数-省略可)に列挙した Web 専用 `gtag.js` 設定パラメータ: 使用できません。GTM の管理画面で入力するとエラーになり、設定変数に含まれている場合は実行時に除去します
- `user_properties`: イベントパラメータとしては送信しません。オブジェクトを返す変数を値に指定すると、設定変数の `user_properties` と同様に、含まれる各項目をユーザープロパティとして設定します。同じ名前のプロパティが **ユーザープロパティ** の表にもある場合は、表の値を優先します。オブジェクト以外の値は無視します

#### ページ情報パラメータの自動付与 *(省略可)*

**イベントパラメータ** セクション上部のラジオボタンで、ページ情報をイベントパラメータとして自動付与するかどうかを選択できます。

- `page_location`: ページの URL（`#` 以降は除く）
- `page_title`: ページのタイトル
- `page_referrer`: 遷移元ページの URL（`document.referrer` に相当）

デフォルトは **Do not add automatically（自動的に付与しない）** です。

**Add automatically（自動的に付与する）** を選んだ場合の動作:

- 同じ名前のパラメータを設定変数またはイベントパラメータの表で設定している場合は、そちらの値を優先します
- 値が空のパラメータ（リファラーがないページの `page_referrer` など）は送信しません
- 他のパラメータと同様に、値は 100 文字までで切り捨てます。`page_location` は 100 文字を超えやすいため注意してください

#### utm からのキャンペーンパラメータの自動付与 *(省略可)*

**イベントパラメータ** セクションの 2 つ目のラジオボタンで、現在のページ URL の `utm_*` クエリパラメータをイベントパラメータとして自動付与するかどうかを選択できます。パラメータ名は GA4 の Web タグが記録するものと同じです。

| URL クエリパラメータ | イベントパラメータ |
|---|---|
| `utm_source` | `source` |
| `utm_medium` | `medium` |
| `utm_campaign` | `campaign` |
| `utm_id` | `campaign_id` |
| `utm_term` | `term` |
| `utm_content` | `content` |

デフォルトは **Do not add automatically（自動的に付与しない）** です。

**Add automatically（自動的に付与する）** を選んだ場合の動作:

- 同じ名前のパラメータを設定変数またはイベントパラメータの表で設定している場合は、そちらの値を優先します
- URL に存在しない、または値が空の `utm_*` パラメータは送信しません
- 値は 100 文字までで切り捨てます

**注意**: アプリのデータストリームでは、これらは通常のイベントパラメータとして記録されます。「セッションのソース / メディア」など、GA4 のトラフィック獲得に関するディメンションには反映されません。

#### Items（商品の配列）*(省略可)*

**items パラメータを送信する** を有効にすると、`items` 配列を Firebase に送信できます（`purchase` などの e コマースイベントに必要）。商品情報のオブジェクトを並べた配列を返す GTM 変数を選択してください。イベントパラメータの表では配列を送信できないため、専用のフィールドを設けています。

各商品の `quantity` と `index` が数値の場合は、小数点以下を切り捨てて整数にしてからネイティブインターフェースに渡します。Firebase Analytics SDK では、これらを整数（Android は `Long`、iOS は `Int`）で渡す必要があるためです。

選択した変数が空の配列、または配列以外の値を返した場合、`items` パラメータは送信しません。

#### items を使用するためのネイティブインターフェース カスタマイズ

[公式ドキュメント](https://firebase.google.com/docs/analytics/webview?hl=ja#implement-native-interface)に示されているネイティブインターフェースのサンプル実装は、`items` 配列の送信を考慮していません。`items` を使用する場合は、次のカスタマイズを行ってください。

##### Android

[公式サンプルの `bundleFromJson` メソッド](https://github.com/FirebaseExtended/analytics-webview/blob/79ca8cb28df94241ca64dc3324b5fec82e78e6c1/android/app/src/main/java/com/google/firebase/quickstart/analytics/webview/AnalyticsWebInterface.java#L61-L93)が処理するのは、String、Integer、Double の値だけで、配列は送信されません。`items` を `Bundle` の配列に変換できるように、`JSONArray` の処理を追加してください。

```java
private Bundle bundleFromJson(String json) {
    Bundle bundle = new Bundle();
    try {
        JSONObject jsonObject = new JSONObject(json);
        Iterator<String> keys = jsonObject.keys();
        while (keys.hasNext()) {
            String key = keys.next();
            Object value = jsonObject.get(key);
            if (value instanceof String) {
                bundle.putString(key, (String) value);
            } else if (value instanceof Integer) {
                bundle.putInt(key, (Integer) value);
            } else if (value instanceof Long) {
                bundle.putLong(key, (Long) value);
            } else if (value instanceof Double) {
                bundle.putDouble(key, (Double) value);
            } else if (value instanceof Boolean) {
                bundle.putBoolean(key, (Boolean) value);
            } else if (value instanceof JSONArray) {
                // items 配列の処理
                JSONArray array = (JSONArray) value;
                Bundle[] bundles = new Bundle[array.length()];
                for (int i = 0; i < array.length(); i++) {
                    bundles[i] = bundleFromJson(array.getJSONObject(i).toString());
                }
                bundle.putParcelableArray(key, bundles);
            }
        }
    } catch (JSONException e) {
        Log.e(TAG, "bundleFromJson failed", e);
    }
    return bundle;
}
```

##### iOS

JavaScript の数値を `postMessage` で渡すと、Swift 側では `NSNumber` として受け取ります。`quantity` と `index` は `Int` で渡す必要があり、中身が `Double` の `NSNumber` をそのまま SDK に渡すと、値が `0` として記録される場合があります。メッセージを受信したら、この 2 つのフィールドを `Int` に変換してください。

```swift
func userContentController(_ userContentController: WKUserContentController,
                           didReceive message: WKScriptMessage) {
    guard let body = message.body as? [String: Any] else { return }
    guard let command = body["command"] as? String else { return }
    guard let name = body["name"] as? String else { return }

    if command == "setUserProperty" {
        guard let value = body["value"] as? String else { return }
        Analytics.setUserProperty(value, forName: name)
    } else if command == "logEvent" {
        guard var params = body["parameters"] as? [String: NSObject] else { return }
        // 整数フィールド（quantity, index）が Double として渡され 0 になる問題を
        // 回避するため、Int に変換する
        if let items = params["items"] as? [[String: Any]] {
            let normalizedItems: [[String: Any]] = items.map { item in
                var normalized = item
                for field in ["quantity", "index"] {
                    if let value = item[field] as? NSNumber {
                        normalized[field] = value.intValue
                    }
                }
                return normalized
            }
            params["items"] = normalizedItems as NSObject
        }
        Analytics.logEvent(name, parameters: params)
    }
}
```

### ユーザープロパティ

Firebase Analytics ユーザープロパティとして設定するキーと値のペアです。プロパティ名は英字で始まる必要があり、使用できるのは英字・数字・アンダースコアのみ、最大 24 文字です。値が 36 文字を超える場合は、超えた分を切り捨てて送信します。

同じ名前のユーザープロパティを複数の場所で設定した場合の優先順位は、次のとおりです。

1. この表で設定した値
2. イベントパラメータの表の `user_properties`
3. 設定変数の `user_properties`

**禁止プレフィックス**: `_`、`firebase_`、`ga_`、`google_` で始めることはできません

### 値の型の扱い

イベントパラメータとユーザープロパティの値は、型に応じて次のように処理します。

| 値の型 | 動作 |
|---|---|
| string / number | そのまま送信します。ただしユーザープロパティに設定した数値は文字列に変換します（ネイティブインターフェースが文字列しか受け付けないため） |
| boolean | 文字列 `'true'` / `'false'` に変換します |
| object / 配列 / function | 送信しません（`items` は専用の Items フィールドで、`user_properties` は[イベントパラメータ](#イベントパラメータ)に記載の方法で設定できます） |
| `undefined` | 未設定として扱います。設定変数に同じ名前の値があれば、その値を使います |
| `null` | そのまま送信します。設定変数に同じ名前の値があっても `null` で上書きします |

## 実行時の動作

- まず Android インターフェースを探し、見つかればそれを使用します
- Android インターフェースが見つからない場合は iOS インターフェースを使用します
- どちらも見つからない場合は、何も送信せずに終了します（タグのステータスは成功になります）
- 値の切り捨てや除外を行った場合は、プレビューモードのときに限り、その内容をブラウザのコンソールに出力します
- イベント名が空欄で、送信するユーザープロパティも 1 件もない場合は、設定ミスとみなしてタグを失敗させます（プレビューモードで確認できます）

## 推奨設定 1: 意図しない GA4 プロパティへのデータ送信を防ぐ

このテンプレートのタグを設置した Web ページは、SNS アプリなど、第三者のアプリの WebView で開かれることもあります。そのアプリに同じ名前のネイティブインターフェースと Firebase Analytics が実装されていると、イベントデータが第三者の GA4 プロパティに送信される可能性があります。
これを防ぐため、User-Agent などで自社のアプリかどうかを判定し、第三者のアプリではタグが発火しないように設定することを推奨します。GTM のサンドボックスの制約により、テンプレート自体には User-Agent で動作を制限する機能がありません。

以下に設定例を示します。

### 変数 "cjs - Official App Verification" の作成

次の両方を満たすときに `true` を、それ以外のときに `false` を返す変数です。

- User-Agent に、自社のアプリを示す文字列が含まれている
- ネイティブインターフェースが使用できる（GTM から Firebase にイベントを送信できる）

#### 変数のタイプ

カスタム JavaScript 変数

#### カスタム JavaScript

`'INSERT HERE YOUR APP USER AGENT KEY'` は、計測対象のアプリの User-Agent だけに含まれる文字列に置き換えてください。

```js
function(){
  var USER_AGENT_KEY = 'INSERT HERE YOUR APP USER AGENT KEY';

  var isAccessFromOfficialApp = navigator.userAgent.indexOf(USER_AGENT_KEY) > -1;
  var isNativeInterfaceAvailable = !!(window.AnalyticsWebInterface || window.webkit && window.webkit.messageHandlers && window.webkit.messageHandlers.firebase);
  return isNativeInterfaceAvailable && isAccessFromOfficialApp;
}
```

### トリガー "event - .* - excl. Official App WebView" の作成

上の変数が `false` のとき、つまり対象アプリの WebView 以外でページが開かれているか、ネイティブインターフェースが使用できないときに発動するトリガーです。
このテンプレートで作成したタグに[例外トリガー](https://support.google.com/tagmanager/answer/7679318?hl=ja)（ヘルプでの表記は「除外トリガー」）として追加すると、第三者のアプリの WebView ではタグが発火しなくなります。

#### トリガーのタイプ

カスタムイベントトリガー

#### イベント名

```
.*
```

「正規表現一致を使用」にチェックを入れます。

#### このトリガーの発生場所

一部のイベント

イベント発生時にこれらすべての条件が true の場合にこのトリガーを配信します

`{{cjs - Official App Verification}}` 等しい `false`

## 推奨設定 2: GA4 での二重計測を防ぐ

WebView 内で通常の GA4 タグとこのテンプレートのタグが両方とも発火し、同じ GA4 プロパティにデータを送信すると、1 つのユーザー行動が Web ストリームとアプリストリームで二重に計測されます。これを防ぐため、通常の GA4 タグに次の例外トリガーを追加し、対象アプリの WebView では発火しないようにします。

### 変数 "cjs - Official App Verification" の作成

「推奨設定 1」で作成した変数を使います。

### トリガー "event - .* - Official App WebView" の作成

上の変数が `true` のとき、つまり対象アプリの WebView でページが開かれていて、ネイティブインターフェースも使用できるときに発動するトリガーです。
通常の GA4 タグに例外トリガーとして追加すると、対象アプリの WebView では GA4 の Web ストリームにデータが送信されなくなります。

#### トリガーのタイプ

カスタムイベントトリガー

#### イベント名

```
.*
```

「正規表現一致を使用」にチェックを入れます。

#### このトリガーの発生場所

一部のイベント

イベント発生時にこれらすべての条件が true の場合にこのトリガーを配信します

`{{cjs - Official App Verification}}` 等しい `true`

## 補足

- このテンプレートは GTM の Web コンテナ専用です
- タグが動作するには、WebView で表示したページで GTM の Web コンテナが読み込まれている必要があります。WebView では GTM を読み込まないようにしているアプリやサイトもあるため、事前に確認してください
- イベント名・パラメータ名・ユーザープロパティ名が命名規則に合っているかどうかは、GTM の管理画面で直接入力した値についてのみチェックします。変数で渡した名前はチェックしないため、Firebase の命名規則に合っていることを確認してください

## ライセンス

[Apache License, Version 2.0](LICENSE) のもとで公開しています。

## 作者

[Ayudante, inc.](https://ayudante.jp)