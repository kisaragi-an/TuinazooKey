# TuinazooKey 配布ドキュメント

バージョン: v0.1.4-tuina.73（表示バージョン 2.650／2026-12-03）
作者: 如月ついな（with 大辺璃 紗季）／「鬼っ子ハンターついなちゃん」プロジェクト

## TuinazooKey とは

macOS 用日本語入力アプリ「azooKey-Desktop」v0.1.4 をベースにした、非公式フォーク（派生版）です。azooKey 公式とは無関係の個人制作物であり、公式のサポート対象外です。

本家 azooKey からの変更点は次のとおりです。

- 半角英数のケース循環切り替えを追加：変換中に Ctrl+L / F10 / Ctrl+: を押すたびに、半角小文字 → 半角大文字 → 先頭だけ大文字 と切り替わります（Google 日本語入力と同じ動き）。切り替え中は確定されず、Enter で確定、Esc でかな入力に戻ります

- 設定画面のショートカットを追加：テキスト入力中に Ctrl+Shift+S で設定画面を直接開けます

- 未確定テキストの削除をカーソル位置で行うよう変更：C-i／C-o で変換対象の境界（カーソル）を途中へ動かした状態でバックスペースを押しても、文末ではなくカーソルの直前の文字が消えます。あわせて後方削除（Fn+Delete）を新設し、カーソルの直後の文字を消せます（本家では後方削除自体が未実装でした）。カーソルが文末にあるときのバックスペースの挙動は従来どおりです

- 句読点変換を追加：設定で有効にすると、文末の「。」などを打ってもその場では確定せず、次の文を打ち始めた時点で前の文が確定します（Google 日本語入力と同じ方式）。単独の「、」「。」も打てます。「、」でも区切るか、「！」「？」でも区切るかは、それぞれ設定で選べます（設定の「カスタマイズ」タブ → 入力オプションにあります）。判定は変換テーブル適用後の文字列で行うため、句読点を含む綴りがテーブルで別の文字列に変換される場合は誤って確定しません。ライブ変換がオフでも、句読点を打った時点で文が変換表示され、次の文を打ち始めた時点で変換済みの文が確定します

- カスタム入力テーブルエディタの改善：各行をその場で編集できるようにし、同じキーの行を追加しようとすると警告を出すようにしました。書き出しは、ダウンロードフォルダへ直接ファイルを作る方式で、azooKey 形式と Google 日本語入力のローマ字テーブル形式の両方に対応します（Google 形式では、azooKey 専用のキー表記は Google 日本語入力で使える表記に変換され、変換できない行は除外されます。書き出し時に件数が表示されます）

- 名前とアイコンの変更：アプリ名を TuinazooKey にし、入力ソースやシステム設定での表示名も TuinazooKey になるようローカライズ名も変更しました。アプリアイコンと入力モードアイコンを「ついなちゃん」デザインに差し替えました。入力モードアイコンは「朱の塗りに白抜き文字」のハンコで、日本語モードは「つ」、英数モードは「T」。メニューバーと、入力ソース切り替え時にキャレット付近に出るインジケーターの両方で同じアイコンを使います

- 文の途中での編集表示を改善：ライブ変換が有効な状態でカーソルを文の途中へ移して編集しても、後ろの文字が表示から消えたり確定時に実際に消えたりしないようになりました。途中では「候補が覆う分は変換済み、残りは読み」で全文を表示し、カーソル位置も画面に表示されます

- 文節移動を Google 日本語入力方式に変更：変換中に Ctrl+f（→）で文節を決めて次の文節へ進み、Ctrl+b（←）で前の文節に戻れます。文節を決めても文書へは確定されず、数字キーや候補ウィンドウのクリックで候補を選んだ場合も同様で、最後に Enter を押した時点で表示中の全文がまとめて確定します。全部の文節を決めた後にバックスペースを押すと、最後の文節が編集に戻ります。文節を決めた後に途中の文字を直しても、戻る操作で直した文字が消えることはありません

- 「！」「？」の後のスペース2回押しで確定：設定で有効にすると、「！」「？」の文の後にスペースを2回押した時点で文が確定し、全角スペースが入ります（日本語組版の標準的な規則、W3C の JLREQ に則った動きです。初期状態はオフ）

- 簡易的な縦書き対応：縦書きで入力している間、変換候補のウィンドウを縦書きの列の横に配置し、入力中のテキストに被らないようにします（候補ウィンドウ自体は横書き表示のままです）。縦書きの判定は、文字の位置の変化量と入力欄ごとの記録から行います。位置情報を点でしか返さないアプリ（Photoshop など）では、候補を列の左側（次の列が来る空きスペース）に出します。egword、CLIP STUDIO PAINT、Photoshop で動作確認済みです

- 変換中のキー操作の追加：Ctrl+D でも後方削除（カーソルの直後の文字を消す）ができ、Ctrl+A / Ctrl+E で変換中テキストの先頭・末尾へカーソルを移せます。削除した直後や、残り1文字の状態でも変換候補が表示されるようになりました

- Photoshop 向けの対策（設定で有効化）：Photoshop で変換中でないときに Ctrl+英字が文字として入力されてしまうのを防ぎます。また、Photoshop では Ctrl+H / Ctrl+D の削除を、キーイベントを送る方式で確実に効くようにしています

- ライブ変換の表示の安定化（設定でオフにできます。初期状態はオン）：変換結果が表示された後に続きを打っても、表示がかなへ戻らないようにします（ユーザ辞書の語などで、変換エンジンの候補順位が下がると起きていました）。あわせて、読み全体がユーザ辞書の登録読みと一致する単語は、最初から変換して表示します（文脈によっては変換が一度も出ないことがあったため。こちらも設定でオフにできます）

- 独自ローマ字テーブル「TUINAZIK」での利用を前提に調整しています（テーブル本体は別添の TSV ファイルです）。表示 2.647 からは、TUINAZIK（v6）をアプリにも内蔵し、設定の「入力方式」から直接選べるようになりました。TUINAZIK を選んでいないときは、設定画面に案内と切り替えボタンが出ます

- キーバインド体系の完成（表示 2.243〜2.260）：Ctrl は文字単位、Option は文節・段落単位、Shift は選択の層、という直交した体系に整理しました。段落単位の移動・選択・削除、キルリング（Ctrl+K でキル、Ctrl+Y でヤンク、Option+Y でヤンクポップ）などが使えます

- 予測変換の選択：変換候補の予測を Tab で最大3件まで選べるようにしました

- 相対日付の候補：「きょう」「あす」「らいねん」「さらいげつ」などを変換すると、その日付を西暦・令和など12形式で候補に出します

- 絵文字候補と絵文字ピッカー：読みが絵文字の読みと一致すると絵文字が候補に出ます。Ctrl+Shift+C（または巻物の「絵文字」ボタン）で、カテゴリ別の絵文字ピッカーも開けます

- シソーラス変換と英語変換：Ctrl+Shift+A で日本語 WordNet による言い換え候補、Ctrl+Shift+E で英単語の候補（WordNet＋JMdict）を出します

- 選択テキスト加工（Ctrl+Shift+J）：選択中のテキストに、連番・行頭記号・囲みなどの加工を適用できます。加工の定義は設定で編集できます

- 手書き検索（Ctrl+Shift+W）：読めない漢字をマウスで書いて調べ、そのまま入力できます。照合には KanjiVG の筆順データを使います（漢字のみ）

- 郵便番号から住所候補：7桁の数字（ハイフンあり・なし両対応）を入力すると、住所が候補に出ます。住所データ（日本郵便の郵便番号データ）はアプリに同梱済みで、設定の「住所データをダウンロード／更新」ボタンは最新データへの更新用です

- 校正チェック：確定した文章に、ら抜き・さ入れ・い抜き・重ね言葉・誤変換らしい箇所・助詞の重なりなどがあると、付箋紙風の小さなパネルで知らせます。文章を勝手に書き換えることはしません

- 付箋（Ctrl+Shift+Q、または巻物の「付箋」ボタン）：ちょっとしたメモを残せる黄色い付箋紙です。TuinazooKey 自身の窓で、原稿ファイルには触りません。校正チェックの指摘もここへ溜まります。見出し（#〜###）・太字・斜体・打ち消し・チェックボックス（- [ ]、クリックで切り替え）の Markdown 表示に対応します（表示のみで、編集は通常のテキスト編集です）

- AI 言い換え提案（表示 2.506 以降）：選択した文、またはカーソルのある文を、Mac 内蔵の AI（Foundation Models）で別の言い方に書き換える案を複数出します。原文からいちばん遠い案から順に表示し、数字キーやクリックで選んで置き換えます（AI が勝手に書き換えることはしません）。外部 API は、パネルの専用ボタンを押したときだけ使います。あわせて、文の続きを AI に書かせる「続きを書く」も使えます。再変換の候補の先頭にも「書き換えする」の行が出ます。AI が考えている間は、パネル右上のついなちゃんが回転し、高速な打鍵音が流れます（音が止まるのが生成完了の合図になります）

- パネルと絵文字ピッカーのキーボード操作（表示 2.556 以降）：自作パネル（言い換え、テキスト加工、とらのまき、手書き検索）のボタンへ Tab や矢印キー、Ctrl+P／N／F／B で移動して Enter で押せます。絵文字ピッカーは、検索欄→カテゴリタブ→絵文字一覧の梯子式の移動と、Ctrl+Tab でのカテゴリ切り替えに対応します

- 巻物の効果音の拡充（表示 2.578 以降）：巻物を広げる音に加えて、巻く（畳む）ときの専用音も鳴ります

- 巻物の表示の切り替え（表示 2.570 以降）：「画面の中央に固定」と「消さない（自分で消すまで表示し続ける）」を、入力メニューからその場で切り替えられます

- 候補の意味を辞書で表示（表示 2.401 以降）：変換候補を選んでいる間、候補ウィンドウの横に、その単語の意味を Mac の辞書アプリの内容で表示します。クリックすると「辞書」アプリでその単語が開きます。詳しくは下の「候補の意味表示（辞書連携）について」を読んでください

- ジャンル辞書（表示 2.404 以降）：方相氏・追儺式などの専門語を、変換候補にヒント付きで出します

  ※この辞書の説明テキストは簡易的な内容となっております。可能な限り正確を期しておりますが、もし記述の内容に誤りが含まれていた場合は、即座に修正いたしますので、運営までご連絡ください

- 設定の書き出し・読み込み：設定一式（ユーザー辞書・カスタム入力テーブルを含む）を JSON ファイルに書き出し、別の環境で読み込めます

- 単語登録のショートカット：Ctrl+Shift+F7（egword など F キーが届かないアプリでは Ctrl+Shift+D、または巻物の「単語登録」ボタン）

- 英数ケース循環のキーを入れ替え：Ctrl+L が全角英数、Ctrl+; が半角英数の循環になりました

- 巻物モニターの拡充：ボタンが増え（絵文字・手書き・TEXT加工・付箋・とらのまき）、ボタンにカーソルを重ねると、その機能のショートカットキーが表示されます

- とらのまき（Ctrl+Shift+X、または巻物のボタン）：よく使う定型文をテキストファイルとしてフォルダに置いておき、その場で呼び出して挿せる棚です。ファイル名が項目名、その中身が挿入される文字列になります

- 巻物モニターのチップス：入力していない空き時間に、使い方のヒント（チップス）を巻物へ表示します（25 秒ごとに切り替え）。表示文は「ついなちゃんの教え」（関西弁＋顔文字）が初期状態で、設定で通常表示（「今日のTips」）に切り替えられます。設定でチップス自体を消すこともできます

- 巻物の開き方と置き方：Ctrl キーの二度押しでも表示を切り替えられます（設定でオフにできます）。小さい巻物にカーソルを置いたままにすると、自動で開きます。設定で「画面の中央に表示する」を選ぶと、入力位置によらず常に画面の中央に出ます

- テキスト加工のパネルをドラッグで移動できるようにし、次回も前回の位置に出るようにしました

- 巻物の表示位置の安定化：アプリから返る行の位置がおかしいときは、その位置を採用せず、前回正常だった位置に留まります

- 設定画面の整理：巻物関係の設定を「巻物モニター」セクションにまとめました。「アプリ情報」には azooKey のバージョンと TuinazooKey のバージョンを並べて表示します

- ポモドーロタイマー（表示 2.492 以降）：巻物モニターに組み込んだ集中タイマーです。Ctrl+Shift+2 で開始／一時停止／再開、Ctrl+Shift+3 で停止。巻物の🍅ボタンや入力メニューからも操作できます。集中・休憩・長休憩の長さ、長休憩までのセット数、自動継続は設定で変更できます。区切りには合図が鳴り、巻物に知らせが表示されます（設定で、Mac の通知にも出せます）。「ライブラリ/Application Support/TuinazooKey/voice」フォルダに pomodoro_start.wav のような名前で声ファイルを置くと、合図がその声に切り替わります（_2、_3 のバリエーションがあればランダムに選ばれます）。なお、巻物の効果音のオン・オフ（Ctrl+Shift+4）とポモドーロの合図は別々の設定です

- 付箋への送信・移動の改善（表示 2.490）：ブロックエディタ（Notion など）でも、選択したテキストを付箋へ送ったり移動したりできるようになりました

- 入力メニューの整理（表示 2.502〜2.503）：付箋関係の項目（付箋／選択テキストを付箋に送る／選択テキストを付箋へ移動）をセパレータで区切ってまとめ、「単語登録…」を「いい感じ変換」の下へ移しました

- ユーザー辞書の優先表示を要素単位に拡張（表示 2.580 以降）：読み全体が登録と一致しなくても、文の途中にユーザー辞書の登録語があれば、その語を優先して候補に出します

- ユーザー辞書の編集（表示 2.581 以降）：単語一覧の行をダブルクリックしても編集を始められます

- 内蔵追加辞書（表示 2.582 以降）：「疳に障る」「癇に障る」「微に入り細を穿つ」などを、五段活用の展開つきでアプリに同梱しました

- 変換候補の順位調整（表示 2.583 以降）：候補の順位を5段階（▼▼〜▲▲）で調整できます。よく使う候補は上げ、邪魔な候補は消さずに沈める（元に戻せる）方式です。ユーザー辞書ウィンドウの「順位」欄で操作でき、辞書に無い単語は「そのほかの単語の順位」に登録して調整します。候補ウィンドウにも印が表示され、候補の選択中に Ctrl+Shift+↑／↓ でその場で調整できます。対象は変換候補のみで、予測変換には効きません

- 「もしかして」候補（表示 2.585 以降）：打ち間違いを変換エンジンが直して候補を出した場合、その候補に「もしかして」の印と、候補ウィンドウ下部のヒント表示が付きます。さらに、拗音の位置のずれ・小書きと大書き・濁点と半濁点・長音の付け外しといった読みのバリエーションをこちらでも探し、正しい単語の候補を印つきで出します（例：「しゅみれーしょん」→「シミュレーション」）。本文を勝手に書き換えることはしません。設定でオフにできます

- 意味パネルのキーボード操作（表示 2.592 以降）：候補の横に出る意味パネルを、Ctrl+F・→ で選べるようになりました（枠が朱色になります）。選んでいる間は ↑・↓・Ctrl+P・Ctrl+N でパネルの文章をスクロールでき、Enter・Ctrl+M で「辞書」アプリがその単語で開きます。Ctrl+B・← で候補に戻ります

- 意味パネルへの→キー移動の選択とプリセット連動（表示 2.649 以降）：意味パネルへ→キーで移動するかどうかを、設定の「入力オプション」で選べます。打鍵方式プリセットとも連動し、TuinazooKey標準でのみ有効、それ以外の方式（○○風）では→キーが文節の移動・伸縮に専念します（矢印キーで文節を操作するのは、ATOK に限らず、かわせみ・Google日本語入力・ことえりなど、ほぼ全ての IME に共通する作法のため）。Ctrl+F でのパネル移動は常に使えます

- ダークモードでの巻物の表示（表示 2.593）：Mac をダークモードにしていても、巻物の文字は黒文字のまま表示されます

- 打鍵方式プリセット（表示 2.623 以降、表示 2.647 で拡充）：他の入力方式の打鍵感に寄せた設定の組み合わせを、「適用」ボタンで一括で切り替えます。全18種（TuinazooKey標準・azooKey風・Google日本語入力風・MS-IME風・Mac日本語入力風・ことえり風・ATOK風・かわせみ風・EGBRIDGE風・Copilot Keyboard風・Mozc風・純正AZIK風・ACT風・iWnn IME風・Ajax IME風・ddskk風・VJE風・松茸風）で、各方式の説明文つき。適用前の組み合わせに戻すこともできます

- 方式別ローマ字テーブル（表示 2.647 以降）：打鍵方式プリセットに合わせて、ローマ字テーブルも方式専用のものに切り替わります。ACT（AZIK on Dvorak。キーボード配列も Dvorak に切り替えます）と、Google日本語入力／MS-IME／Mac日本語入力／ATOK／かわせみ／EGBRIDGE／Copilot Keyboard／Mozc／VJE の各方式のテーブルを内蔵しています。「ん」の扱いなど、元の入力方式のエンジンの挙動も可能な限り再現しています

- ユーザー辞書ウィンドウの改善（表示 2.647 以降）：ウィンドウを好きな大きさに変えられ、上下の仕切りをドラッグして高さ配分を調整できます。単語リストと「そのほかの単語の順位」の両方にフィルターを付け、「そのほかの単語の順位」には並び替え（登録順／読み順／段階順）も付けました。順位の段階を 0 に戻しても項目は消えず、消去はゴミ箱ボタンで行います

- 設定ウィンドウの改善（表示 2.647 以降）：ウィンドウの大きさを自由に変えられます。タブ（基本／カスタマイズ／詳細設定）は、選択中のものにアクセント色の枠が付いて、切り替えに追随します

## ユーザー顔文字ファイルの編集の仕方（表示 2.399 以降）

顔文字の候補と、絵文字ピッカーの顔文字カテゴリには、あらかじめ用意された顔文字（同梱分）のほかに、自分で用意した顔文字を足せます。

足し方は、Application Support フォルダにある「顔文字.txt」というテキストファイルに書くだけです。設定画面の「入力オプション」にある「自分の顔文字を編集する（顔文字.txt を開く）」ボタンを押すと、ファイルが無いときは書式の説明入りで新規作成され、既定のテキストエディタで開きます。

書式は、1行につき「読み（ひらがな）」と「顔文字」をタブで区切って書きます。顔文字はタブ区切りで複数並べられます。# で始まる行は無視されます。

```
ねこ	(=^･ω･^=)	(=^･ｪ･^=)
おはよう	( ´ ▽ ` )ﾉ	(｡･ω･)ﾉﾞ
```

Q. 既存のジャンル（読み）に顔文字を追加するには？

A. その読みで新しい行を書くだけです。同梱分の顔文字を全部書き写す必要はなく、足したい分だけを書けば、同梱分の後ろに足されます。変換候補でも絵文字ピッカーでも、新しい見出しはできず、既存の読みの中身が増える形になります。すでに同梱分（またはユーザーファイル）にある顔文字は、重複して足されることはありません。ユーザーファイルの中で同じ読みを複数行に分けて書いても、1つにまとまります。

Q. 新しい読み（ジャンル）を増やすには？

A. 新しい読みで1行書くだけです。絵文字ピッカーでは、末尾に新しい見出しとして足されます。

Q. 編集したのに反映されません。

A. ファイルの読み込みは TuinazooKey の起動時に行われます。編集したら、TuinazooKey を再起動（Mac の再ログイン、または killall TuinazooKey）してください。

Q. 読みはカタカナで書いてもいいですか？

A. はい。読みは自動でひらがなに直して登録されます。

Q. 同梱の顔文字を消したり、並べ替えたりできますか？

A. ユーザーファイルでできるのは「足す」だけです。同梱分を消したり並べ替えたりはできません。

Q. 「顔文字.txt」を消してしまったら？

A. 同梱分だけの状態に戻ります。設定画面のボタンからいつでも作り直せます。

## 候補の意味表示（辞書連携）について（表示 2.401 以降）

変換候補を選んでいるとき、候補ウィンドウの横に小さなパネルが出て、選んでいる単語の意味を表示します。意味は Mac の「辞書」アプリが持っている辞書（大辞林・ウィズダムなど、あなたが辞書アプリで有効にしているもの）から引いています。パネルをクリックすると、「辞書」アプリでその単語が開きます。

### 仕組みと約束

- 辞書引きは、macOS が公開している仕組み（Dictionary Services）を使って、あなたの Mac の中だけで行います。入力した文字も、引いた意味も、外部に送ることはありません

- 外部に文字を送る機能についての補足です。TuinazooKey で追加した機能は、外部に文字を送りません。唯一の例外は、本家 azooKey から引き継いだ「いい感じ変換」です。自分の API キーを設定してこの機能を使う場合に限り、選択中（または変換中）のテキストと指示文が、あなたが設定した OpenAI 互換 API の接続先へ送られます。API キーを設定しなければ、この機能で外部に送られることはありません

- 辞書アプリで有効にしている辞書が対象です。有効にしている辞書が無ければ、意味は表示されません。どの辞書を引くかは TuinazooKey 側では選べません（macOS 側の仕組みに任せています）

- 意味の文章は表示するだけです。取り出して保存したり、別のデータとして使ったりはしません

- 表示が不要なときは、設定の「入力オプション」にある「候補の意味を辞書で表示する（Macの辞書アプリと連携）」をオフにしてください

### 重くなりません（実測値）

辞書引きは入力とは別の裏側の処理で行うため、打鍵が止まることはありません。実測では、辞書引きにかかる時間は次のとおりです。

- 初回：約56〜70ミリ秒（裏側で処理するため、体感には出ません）

- 2回目以降（同じ単語）：約3〜11ミリ秒

TuinazooKey の動作が重く感じるとき、その主因は AI 変換（zenz）の方で、辞書引きではありません。

### 他の IME との違い

候補のそばに辞書の意味を出す IME は、実は多くありません。あっても、有料プランのクラウド辞典（ネット経由）を使うものや、連携する辞書を別途購入するものがほとんどです。TuinazooKey は、Mac に最初から入っている辞書アプリをそのまま使うので、辞書の追加購入は要らず、ネットにもつながりません。

## 設定のバックアップ（設定の転送）について

TuinazooKey の設定は、設定ウィンドウの「設定の転送」から、1つのファイルに書き出して控えておくことができます。大きな設定変更をする前や、時々のバックアップにお使いください。

### 書き出し方

1. 設定ウィンドウを開き、「設定の転送」の「書き出す」を押します

2. ダウンロードフォルダに「TuinazooKey-settings.json」というファイルができます。これが設定の控えです

### 読み込み方（元に戻す）

1. 設定ウィンドウの「設定の転送」で「読み込む」を押します

2. 控えのファイル（TuinazooKey-settings.json）を選びます

3. 設定とローマ字テーブルが、控えを取った時点の状態に戻ります。画面の表示が古いままのときは、設定ウィンドウを開き直してください

### 控えに含まれるもの

- 設定値のほぼすべて（変換設定、巻物、ポモドーロ、候補の順位調整など）

- ユーザー辞書と、テキスト加工の定義

- カスタム入力テーブル（ローマ字テーブル）も一緒に入ります。テーブルだけを別に書き出す必要はありません

### 控えに含まれないもの

- 学習データ（変換を重ねて覚えた内容そのもの）

- 取り込み済みのシステムユーザ辞書

- 言い換えなどのプロンプト履歴

- APIキー

## 配布形態について（先に読んでください）

現行の配布形態は「ソースコードへのパッチ＋ビルド手順」です。ビルド済みアプリそのものは配布していません。

理由：このアプリは macOS の入力メソッドであり、動作にはコード署名が必要です。現在の署名は作者個人の Apple ID（Personal Team）によるもので、他の Mac ではそのまま動かすことができません。受け取った方が各自の環境でビルドし、各自の署名でインストールする形になります。

将来、Apple Developer Program の Developer ID 署名が用意できれば、ビルド済みアプリの配布に切り替える可能性があります。

## 同梱ファイル

- `tuinazookey-v0.1.4.patch`：ケース循環切り替えの機能パッチ（5 ファイル、+40 行／-5 行）

- `tuinazookey-rename.patch`：アプリ名（PRODUCT_NAME）・入力モードアイコンのカラー表示・インストールスクリプトの差し替えパッチ

- `tuinazookey-shortcut.patch`：設定画面のショートカット（Ctrl+Shift+S）を追加するパッチ

- `tuinazookey-version.patch`：アプリの表示バージョンを 1.1 にするパッチ

- `tuinazookey-cursor-delete.patch`：未確定テキストの削除をカーソル位置で行う変更と後方削除の新設パッチ（表示バージョンを 1.2 にする変更を含みます）

- `tuinazookey-punctuation-commit.patch`：句読点変換を追加するパッチ（表示バージョンを 1.3 にする変更を含みます）

- `tuinazookey-table-editor.patch`：カスタム入力テーブルエディタの改善パッチ（行のその場編集・重複キーの警告・書き出しの拡張）

- `tuinazookey-liveconv-cursor.patch`：ライブ変換の候補表示をカーソル位置で切り替える修正パッチ（表示バージョンを 1.4 にする変更を含みます）。カーソルが文の途中にあるときは候補でなく読み全文を表示し、後ろの文字が表示・確定から落ちる問題を防ぎます

- `tuinazookey-midstring-display.patch`：途中編集の表示を「変換済み＋残りの読み」の組み立てにし、カーソルの実位置を表示できるようにする改善パッチ（表示バージョンを 1.9 にする変更を含みます）

- `tuinazookey-midstring-convert.patch`：途中編集で残りの読みも変換して表示する改善パッチ（表示バージョンを 2.0 にする変更を含みます）

- `tuinazookey-clause-fix.patch`：文節移動の内部固定を導入するパッチ（表示バージョンを 2.1 にする変更を含みます）

- `tuinazookey-clause-backnav.patch`：前の文節へ戻る操作と、候補選択中の残りの読みの変換表示を追加するパッチ（表示バージョンを 2.2 にする変更を含みます）

- `tuinazookey-diagnostic-log.patch`：開発中の切り分け用に、動作ログの記録を追加するパッチ（表示バージョンを 2.3 にする変更を含みます）。最終版では `tuinazookey-remove-diagnostic-log.patch` で取り除かれるため、全部のパッチを順に適用した最終状態には残りません

- `tuinazookey-composing-nav.patch`：途中の文字を直した後も文節移動を再開できるようにし、変換中にも Ctrl+b で前の文節へ戻れるようにするパッチ（表示バージョンを 2.4 にする変更を含みます）

- `tuinazookey-unfix-keep-edits.patch`：文節の固定を取り消すときに、固定した後に加えられた編集を保持するパッチ（表示バージョンを 2.5 にする変更を含みます）

- `tuinazookey-no-commit-until-enter.patch`：Enter を押すまで確定しないよう統一するパッチ（数字キー・候補クリック・最後の文節の固定を含む。表示バージョンを 2.6 にする変更を含みます）

- `tuinazookey-remove-diagnostic-log.patch`：診断ログを取り除く最終パッチ（表示バージョンを 2.7 にする変更を含みます）

- `tuinazookey-punctuation-google-style.patch`：句読点変換を Google 日本語入力方式に変更するパッチ（句読点を打っても確定せず、次の文を打ち始めて初めて確定する。単独の「、」「。」も打てる。表示バージョンを 2.8 にする変更を含みます）

- `tuinazookey-punctuation-exclamation-toggle.patch`：「！」「？」でも文を区切るかを選ぶ設定を追加するパッチ（初期状態はオン。表示バージョンを 2.9 にする変更を含みます）

- `tuinazookey-editor-panel-fix.patch`：テーブルエディタの書き出しで、設定画面のポップオーバーを閉じてから保存ダイアログを出すよう試みたパッチ

- `tuinazookey-editor-savepanel-runmodal.patch`：同じく保存ダイアログの表示方法を変えたパッチ（このアプリでは保存ダイアログ自体が表示できないことが判明し、次のパッチで方式を変更）

- `tuinazookey-editor-direct-export.patch`：書き出しを、ダウンロードフォルダへ直接ファイルを作る方式に変更するパッチ。成功時の案内文も「書き出し完了」に修正（表示バージョンを 2.13 にする変更を含みます）

- `tuinazookey-space-after-exclamation.patch`：「！」「？」の後にスペースで確定し、全角スペースを入れる機能の初版パッチ

- `tuinazookey-space-double-press.patch`：同機能を「スペース2回押し」に改めたパッチ（1回目は通常の変換、2回目で確定＋全角スペース。表示バージョンを 2.14 にする変更を含みます）

- `tuinazookey-editor-dblclick-save-right.patch`：テーブルエディタで、行のダブルクリック編集を確定しやすくする改善パッチ

- `tuinazookey-vertical-candidate-placement.patch`：縦書き時、候補ウィンドウを列の右側に出す簡易縦書き対応の初版パッチ

- `tuinazookey-ctrl-d-forward-delete.patch`：Ctrl+D を後方削除に割り当てるパッチ

- `tuinazookey-editor-inline-edit.patch`：テーブルエディタの行のその場編集を仕上げるパッチ

- `tuinazookey-vertical-detection-fix.patch`：縦書き判定の改善パッチ

- `tuinazookey-emacs-cursor-and-ruby-nocommit.patch`：Ctrl+A / Ctrl+E で変換中テキストの先頭・末尾へ移動できるようにし、ルビ用途で意図せず即確定しないよう直すパッチ

- `tuinazookey-vertical-placement-gap.patch`：縦書き時の候補と列の間隔の調整パッチ

- `tuinazookey-cursor-zero-candidates.patch`：カーソルが先頭にある状態でも全文の候補を出すパッチ

- `tuinazookey-vertical-placement-gap-mid.patch`：縦書き時の候補の間隔の追加調整パッチ

- `tuinazookey-cursor-move-display.patch`：カーソル移動直後の表示の更新パッチ

- `tuinazookey-vertical-placement-gap-near.patch`：縦書き時の候補の間隔の追加調整パッチ

- `tuinazookey-delete-display-candidate.patch`：削除直後も文末で変換候補を出すよう、本家の表示条件を外すパッチ（Ctrl+H で削除すると全文がひらがなに戻る問題の対策。表示バージョンを 2.20 にする変更を含みます）

- `tuinazookey-vertical-advance-size.patch`：縦書き時、文字の送り量に応じて候補ウィンドウの大きさを調整するパッチ

- `tuinazookey-single-char-candidate.patch`：ライブ変換の候補表示の条件を「1文字以上」に緩めるパッチ

- `tuinazookey-vertical-detection-lastchar-cache.patch`：縦書き判定を「最後の文字までの移動量」で行い、判定できない場合は同じ入力欄での前回判定を引き継ぐパッチ

- `tuinazookey-vertical-point-anchor-gap.patch`：位置情報が点だけのアプリで、候補の右ずらしを1文字分まるごとに変えるパッチ

- `tuinazookey-swallow-ctrl-config.patch`：「Photoshopで変換中でないときは Ctrl+英字を飲み込む」設定を追加するパッチ

- `tuinazookey-swallow-ctrl-photoshop.patch`：その設定がオンで Photoshop が前面のとき、変換中でない Ctrl+英字を飲み込む処理のパッチ

- `tuinazookey-swallow-ctrl-settings-ui.patch`：同設定を設定画面の入力オプションに追加するパッチ

- `tuinazookey-vertical-cache-scope.patch`：縦書き判定の記録を、入力欄の切り替え時にリセットするよう範囲を絞るパッチ

- `tuinazookey-vertical-point-offset-uncapped.patch`：点アンカー時の候補のずらし量を、実測の送り量そのまま（上限を広げて）使うパッチ

- `tuinazookey-vertical-win-log.patch`：候補ウィンドウの最終位置を診断ログに残すパッチ（開発用。最終版では `tuinazookey-remove-all-logging.patch` で取り除かれます）

- `tuinazookey-photoshop-ctrl-hd-delete.patch`：Photoshop で Ctrl+H / Ctrl+D の削除を行う初版パッチ（アプリ側に無視されたため、次の方式に置き換え）

- `tuinazookey-settings-dict-button-right.patch`：設定画面の「システムのユーザ辞書」ボタンを右寄せにするパッチ

- `tuinazookey-photoshop-delkey-event.patch`：Photoshop での Ctrl+H / Ctrl+D の削除を、Delete キーのキーイベントを送る方式に切り替えるパッチ

- `tuinazookey-vertical-point-anchor-left.patch`：位置情報が点だけのアプリ（Photoshop 型）では、候補を列の左側に出すパッチ（右側はアプリの返す数字から距離を割り出せないため。実矩形を返すアプリは従来どおり右側。表示バージョンを 2.25 にする変更を含みます）

- `tuinazookey-indicator-icons.patch`：入力ソース切替インジケーター用に、白抜きハンコのアイコン（22×16pt）を新設し、パレットアイコンの指定だけ差し替えるパッチ（二進データを含みます）

- `tuinazookey-indicator-all-icons.patch`：インジケーター用アイコンを、メニューバー用など他のアイコン指定にも広げるパッチ（結果として両方とも白抜きハンコに統一）

- `tuinazookey-indicator-icons-large.patch`：アイコンを 30×22pt に拡大する試行パッチ（macOS の入力メニューが形を潰して表示したため、最終的には採用せず）

- `tuinazookey-indicator-icons-dpi.patch`：アイコンの TIFF に解像度情報（144dpi）を明記する試行パッチ（同上）

- `tuinazookey-display-text-log.patch`：画面に表示されている変換中テキストそのものを診断ログに残すパッチ（開発用。最終版では `tuinazookey-remove-all-logging.patch` で取り除かれます）

- `tuinazookey-indicator-icons-pristine-tags.patch`：アイコンの TIFF を、本家ファイルと同一のタグ構成で作り直す試行パッチ（同上）

- `tuinazookey-indicator-icons-24x18.patch`：アイコンを 24×18pt に一段小さくする試行パッチ（同上）

- `tuinazookey-indicator-icons-revert-22x16.patch`：アイコンを、実績のある 22×16pt の白抜きハンコに戻すパッチ

- `tuinazookey-live-conversion-stability.patch`：ライブ変換で、続きを入力しても変換結果がかなへ戻らないよう安定させるパッチ（表示バージョンを 2.33 にする変更を含みます）

- `tuinazookey-localized-name.patch`：入力ソースやシステム設定での表示名を「azooKey」から「TuinazooKey」に直すパッチ（ローカライズ名の変更。表示バージョンを 2.34 にする変更を含みます）

- `tuinazookey-prefer-user-dictionary.patch`：読み全体がユーザ辞書の登録読みと一致する単語を、最初から変換して表示するパッチ（表示バージョンを 2.35 にする変更を含みます）

- `tuinazookey-punctuation-live-off.patch`：句読点変換がライブ変換オフでも変換して確定するようにするパッチ（オフでは従来、読みのまま確定されていた。表示バージョンを 2.36 にする変更を含みます）

- `tuinazookey-punctuation-display-live-off.patch`：ライブ変換オフでも、文が句読点で終わった時点で変換結果を表示するようにするパッチ（表示バージョンを 2.37 にする変更を含みます）

- `tuinazookey-punctuation-actor-fix.patch`：句読点判定の呼び出し方法を直すパッチ（コンパイルエラーの修正）

- `tuinazookey-version-final-2.37.patch`：アプリの表示バージョンを 2.37 にするパッチ

- `tuinazookey-remove-all-logging.patch`：開発中に使った診断ログ（コントローラの記録呼び出しと、候補ウィンドウ位置の記録機能）を全て取り除く最終パッチ。これを適用した状態が配布用の最終形です


- `tuinazookey-update-core.patch`：表示 2.37 から 2.372 までの累積差分（その1）。変換まわり（Core）の変更

- `tuinazookey-update-app.patch`：同（その2）。画面・パネル類（絵文字ピッカー、手書き検索、校正チェック、付箋、巻物モニター、とらのまき、チップスなど）の変更と追加

- `tuinazookey-update-project.patch`：同（その3）。表示バージョンを 2.372 にし、同梱 TSV をリソースとして登録する変更

- `tuinazookey-update2-core.patch`：表示 2.372 から 2.483 までの累積差分（その1）。変換まわり（Core）の変更（ジャンル辞書の予測への組み込み、単語登録の活用展開など）

- `tuinazookey-update2-app.patch`：同（その2）。画面・パネル類（候補の意味表示、巻物の「辞書」ボタン、絵文字ピッカーの検索と履歴、テキスト加工の拡張など）の変更と追加

- `tuinazookey-update2-project.patch`：同（その3）。表示バージョンを 2.483 にし、ジャンル辞書など同梱 TSV 6 ファイルをリソースとして追加登録する変更

- `tuinazookey-update3-app.patch`：表示 2.483 から 2.489 までの差分（その1）。校正チェックの修正と改善（アプリが落ちる問題の修正、ら抜き言葉の活用形への対応、旧字体・異体字で書かれた文への対応、付箋内での二重入力の修正、校正のミニ付箋のダブルクリックで本体の付箋を開く機能）

- `tuinazookey-update3-project.patch`：同（その2）。表示バージョンを 2.489 にする変更

- `tuinazookey-update4-core.patch`：表示 2.489 から 2.503 までの差分（その1）。設定まわり（Core）の変更（ポモドーロの設定項目など）

- `tuinazookey-update4-app.patch`：同（その2）。ポモドーロタイマーの追加、付箋への送信・移動のブロックエディタ対応、入力メニューの整理など

- `tuinazookey-update4-project.patch`：同（その3）。表示バージョンを 2.503 にする変更

- `tuinazookey-update5-core.patch`：表示 2.503 から 2.579 までの差分（その1）。設定まわり（Core）の変更（巻物の常時表示の設定、AI バックエンドの初期値を Mac 内蔵 AI に変更、ライブ変換の仕上げを少し待ってから行う調整など）

- `tuinazookey-update5-app.patch`：同（その2）。AI 言い換え提案と「続きを書く」、校正チェックの拡張（さ入れ・い抜き・重ね言葉）、付箋の Markdown 表示、パネルと絵文字ピッカーのキーボード操作、巻く音と AI 思考中の打鍵音、再変換の改善など

- `tuinazookey-update5-project.patch`：同（その3）。表示バージョンを 2.579 にする変更

- `tuinazookey-update6-core.patch`：表示 2.579 から 2.593 までの差分（その1）。設定まわり（Core）の変更（「もしかして」候補の設定、候補の順位調整の保存など）

- `tuinazookey-update6-app.patch`：同（その2）。「もしかして」候補、変換候補の順位調整（候補ウィンドウの印と Ctrl+Shift+↑／↓ のその場調整）、ユーザー辞書の優先表示の要素単位への拡張とダブルクリック編集、内蔵追加辞書、意味パネルのキーボード操作、ダークモードでも巻物の文字を黒く保つ修正など

- `tuinazookey-update6-project.patch`：同（その3）。表示バージョンを 2.593 にする変更

- `tuinazookey-update7-core.patch`：表示 2.593 から 2.623 までの差分（その1）。変換まわり（Core）の変更（「もしかして」候補の探索の高速化と、文の断片では探索を打ち切る調整、文節の凍結による長い文の変換の高速化など）

- `tuinazookey-update7-app.patch`：同（その2）。「もしかして」候補の副作用の修正（挿入位置の適正化と探索時間の上限）、校正メモの自動整理（100行ごとの確認）、英字で打った文の再変換（自分のローマ字テーブルで読みを推定）、二重敬語の校正の拡充、打鍵方式プリセット、巻物の表示切り替えの応答の改善、AI 言い換えの進行表示を「思案中」に変更など

- `tuinazookey-update7-project.patch`：同（その3）。表示バージョンを 2.623 にする変更

- `tuinazookey-update8-core.patch`：表示 2.623 から 2.647 までの差分（その1）。変換まわり（Core）の変更（方式別ローマ字テーブルと TUINAZIK の内蔵、ATOK式の文節キー操作の設定、候補ウィンドウと入力行の間隔の調整など）

- `tuinazookey-update8-app.patch`：同（その2）。打鍵方式プリセットの拡充（ことえり風・EGBRIDGE風・VJE風・松茸風・azooKey風を追加し全18種に）、方式別ローマ字テーブルの配線、TUINAZIK の入力方式への追加と設定画面の案内、ライブ変換オフ時の予測ウィンドウの重なりの修正、候補ウィンドウと入力行の間隔の拡大、設定ウィンドウの大きさ可変とタブの選択表示の改善、ユーザ辞書ウィンドウの全面改善（大きさ可変・仕切りのドラッグ・フィルター・並び替え・順位操作の修正）など

- `tuinazookey-update8-project.patch`：同（その3）。表示バージョンを 2.647 にする変更

- `tuinazookey-update9-core.patch`：表示 2.647 から 2.650 までの差分（その1）。設定まわり（Core）の変更（意味パネルへ→キーで移動するかの設定の追加、App Group の変更など）

- `tuinazookey-update9-app.patch`：同（その2）。意味パネルの→キー設定の設定画面への追加と打鍵方式プリセットとの連動、入力モード ID の変更など

- `tuinazookey-update9-project.patch`：同（その3）。表示バージョンを 2.650 にし、Bundle Identifier を `com.kisaragi-an.inputmethod.TuinazooKey` に、署名の Team を変更する

- `tuinazookey_synonyms.tsv`：シソーラス変換のデータ（日本語 WordNet 由来）。`azooKeyMac/Resources/` へコピーして使います

- `tuinazookey_english.tsv`：英語変換のデータ（WordNet＋JMdict 由来）。同上

- `tuinazookey_emoji.tsv` / `tuinazookey_emoji_picker.tsv`：絵文字候補と絵文字ピッカーのデータ（Unicode 絵文字＋CLDR 注釈由来）。同上

- `tuinazookey_kanjivg.tsv`：手書き検索の照合データ（KanjiVG 由来）。同上

- `tuinazookey_proofread.tsv`：校正チェックの対照表。同上

- `tuinazookey_postal.tsv`：郵便番号→住所の索引データ（日本郵便の郵便番号データ由来）。同上

- `tuinazookey_kaomoji.tsv`：顔文字候補と絵文字ピッカーの顔文字カテゴリのデータ（自作の収集データ）。同上

- `tuinazookey_variants.tsv`：異体字・旧字体候補の対照表（自作の収集データ）。同上

- `tuinazookey_letters.tsv`：英字・ギリシャ文字候補の対照表（自作の収集データ）。同上

- `tuinazookey_housoushi.tsv`：ジャンル辞書「方相氏・追儺式」のデータ（自作の収集データ）。同上

- `tuinazookey_tuina.tsv`：ジャンル辞書「ついなちゃん」のデータ（自作の収集データ）。同上

- `tuinazookey_yokai.tsv`：ジャンル辞書「妖怪」のデータ（Wikipedia などの公開資料をもとに作成）。同上

- `tuinazookey_folklore.tsv`：ジャンル辞書「民俗学」のデータ（同上）。同上

- `tuinazookey_anthropology.tsv`：ジャンル辞書「文化人類学」のデータ（同上）。同上

- `NOTICE.md`：同梱データのライセンス表記

- `assets/AppIcon.appiconset/`：アプリアイコン（16〜1024px の 7 ファイル。Contents.json は本家のものをそのまま使います）

- `assets/main.tiff` / `main@2x.tiff`：日本語モード用アイコン（22×16 / 44×32px）

- `assets/en.tiff` / `en@2x.tiff`：英数モード用アイコン（22×16 / 44×32px）

- `assets/main-indicator.tiff` / `main-indicator@2x.tiff`：日本語モード用アイコン（白抜きハンコ。メニューバーと切替インジケーターで使用。22×16 / 44×32px）

- `assets/en-indicator.tiff` / `en-indicator@2x.tiff`：英数モード用アイコン（同上）

- `TUINAZIK_azooKeyDesktop_v6.tsv`：ローマ字入力テーブル TUINAZIK（1,342 行）

- `README.md`：ビルドとインストールの手順書

- `DISTRIBUTION.md`：このファイル

## 動作環境

- macOS（azooKey-Desktop v0.1.4 の動作環境に準じます）

- ビルドには Xcode 16 系、または 26.1 以降が必要です（26.0 ではビルドできない場合があると本家 README に記載されています）。なお、macOS 27 の SDK を含まない Xcode でビルドした場合、手書き検索の Apple の手書き認識は組み込まれず、KanjiVG 照合のみで動作します（機能自体は使えます）

## 旧版から更新する場合の注意（表示 2.650 での Bundle ID 変更）

表示 2.650 から、Bundle ID が `dev.tuina.inputmethod.TuinazooKey` から `com.kisaragi-an.inputmethod.TuinazooKey` に変わりました（旧 ID が Apple 側で再登録できなくなったための移行です）。App Group も `group.com.kisaragi-an.inputmethod.TuinazooKey` に変わっています。

設定・ユーザー辞書・学習データは Bundle ID ごとの保存場所（コンテナ）に分かれているため、旧版から更新しても、これらは自動では引き継がれません。新しい TuinazooKey は初期状態で起動します。引き継ぐ場合は、次の手順で旧コンテナから新コンテナへデータをコピーしてください。

1. 新しい TuinazooKey を一度起動し、入力メニューで選べる状態にする（新しいコンテナが作られます。入力ソースに追加できない場合は、一度ログアウトしてログインし直してください）

2. ターミナルで次を実行する

```
pkill TuinazooKey; sleep 1
OLD=~/Library/Containers/dev.tuina.inputmethod.TuinazooKey/Data
NEW=~/Library/Containers/com.kisaragi-an.inputmethod.TuinazooKey/Data
mkdir -p "$NEW/Library/Preferences" "$NEW/Library/Application Support"
cp "$OLD/Library/Preferences/dev.tuina.inputmethod.TuinazooKey.plist" "$NEW/Library/Preferences/com.kisaragi-an.inputmethod.TuinazooKey.plist"
cp -R "$OLD/Library/Application Support/." "$NEW/Library/Application Support/"
mkdir -p ~/Library/Group\ Containers/group.com.kisaragi-an.inputmethod.TuinazooKey
cp -R ~/Library/Group\ Containers/group.dev.tuina.inputmethod.TuinazooKey/. ~/Library/Group\ Containers/group.com.kisaragi-an.inputmethod.TuinazooKey/
killall cfprefsd
```

3. 入力方式を一度ほかに切り替えてから TuinazooKey に戻し、設定・ユーザー辞書・学習が引き継がれているか確認する

なお、設定とユーザー辞書だけなら、旧版で「設定の転送」から書き出したファイル（TuinazooKey-settings.json）を新版で読み込む方法でも移せます（学習データは含まれません）。

## インストールの流れ（概要）

詳細は `README.md` の手順に従ってください。流れは次のとおりです。

1. azooKey-Desktop の v0.1.4 を取得する（`git clone https://github.com/azooKey/azooKey-Desktop` して `v0.1.4` をチェックアウト）

2. 同梱のパッチ 92 本を、次の順で適用する

```
git apply tuinazookey-v0.1.4.patch
git apply tuinazookey-rename.patch
git apply tuinazookey-shortcut.patch
git apply tuinazookey-version.patch
git apply tuinazookey-cursor-delete.patch
git apply tuinazookey-punctuation-commit.patch
git apply tuinazookey-table-editor.patch
git apply tuinazookey-liveconv-cursor.patch
git apply tuinazookey-midstring-display.patch
git apply tuinazookey-midstring-convert.patch
git apply tuinazookey-clause-fix.patch
git apply tuinazookey-clause-backnav.patch
git apply tuinazookey-diagnostic-log.patch
git apply tuinazookey-composing-nav.patch
git apply tuinazookey-unfix-keep-edits.patch
git apply tuinazookey-no-commit-until-enter.patch
git apply tuinazookey-remove-diagnostic-log.patch
git apply tuinazookey-punctuation-google-style.patch
git apply tuinazookey-punctuation-exclamation-toggle.patch
git apply tuinazookey-editor-panel-fix.patch
git apply tuinazookey-editor-savepanel-runmodal.patch
git apply tuinazookey-editor-direct-export.patch
git apply tuinazookey-space-after-exclamation.patch
git apply tuinazookey-space-double-press.patch
git apply tuinazookey-editor-dblclick-save-right.patch
git apply tuinazookey-vertical-candidate-placement.patch
git apply tuinazookey-ctrl-d-forward-delete.patch
git apply tuinazookey-editor-inline-edit.patch
git apply tuinazookey-vertical-detection-fix.patch
git apply tuinazookey-emacs-cursor-and-ruby-nocommit.patch
git apply tuinazookey-vertical-placement-gap.patch
git apply tuinazookey-cursor-zero-candidates.patch
git apply tuinazookey-vertical-placement-gap-mid.patch
git apply tuinazookey-cursor-move-display.patch
git apply tuinazookey-vertical-placement-gap-near.patch
git apply tuinazookey-delete-display-candidate.patch
git apply tuinazookey-vertical-advance-size.patch
git apply tuinazookey-single-char-candidate.patch
git apply tuinazookey-vertical-detection-lastchar-cache.patch
git apply tuinazookey-vertical-point-anchor-gap.patch
git apply tuinazookey-swallow-ctrl-config.patch
git apply tuinazookey-swallow-ctrl-photoshop.patch
git apply tuinazookey-swallow-ctrl-settings-ui.patch
git apply tuinazookey-vertical-cache-scope.patch
git apply tuinazookey-vertical-point-offset-uncapped.patch
git apply tuinazookey-vertical-win-log.patch
git apply tuinazookey-photoshop-ctrl-hd-delete.patch
git apply tuinazookey-settings-dict-button-right.patch
git apply tuinazookey-photoshop-delkey-event.patch
git apply tuinazookey-vertical-point-anchor-left.patch
git apply tuinazookey-indicator-icons.patch
git apply tuinazookey-indicator-all-icons.patch
git apply tuinazookey-indicator-icons-large.patch
git apply tuinazookey-indicator-icons-dpi.patch
git apply tuinazookey-display-text-log.patch
git apply tuinazookey-indicator-icons-pristine-tags.patch
git apply tuinazookey-indicator-icons-24x18.patch
git apply tuinazookey-indicator-icons-revert-22x16.patch
git apply tuinazookey-live-conversion-stability.patch
git apply tuinazookey-localized-name.patch
git apply tuinazookey-prefer-user-dictionary.patch
git apply tuinazookey-punctuation-live-off.patch
git apply tuinazookey-punctuation-display-live-off.patch
git apply tuinazookey-punctuation-actor-fix.patch
git apply tuinazookey-version-final-2.37.patch
git apply tuinazookey-remove-all-logging.patch
git apply tuinazookey-update-core.patch
git apply tuinazookey-update-app.patch
git apply tuinazookey-update-project.patch
git apply tuinazookey-update2-core.patch
git apply tuinazookey-update2-app.patch
git apply tuinazookey-update2-project.patch
git apply tuinazookey-update3-app.patch
git apply tuinazookey-update3-project.patch
git apply tuinazookey-update4-core.patch
git apply tuinazookey-update4-app.patch
git apply tuinazookey-update4-project.patch
git apply tuinazookey-update5-core.patch
git apply tuinazookey-update5-app.patch
git apply tuinazookey-update5-project.patch
git apply tuinazookey-update6-core.patch
git apply tuinazookey-update6-app.patch
git apply tuinazookey-update6-project.patch
git apply tuinazookey-update7-core.patch
git apply tuinazookey-update7-app.patch
git apply tuinazookey-update7-project.patch
git apply tuinazookey-update8-core.patch
git apply tuinazookey-update8-app.patch
git apply tuinazookey-update8-project.patch
git apply tuinazookey-update9-core.patch
git apply tuinazookey-update9-app.patch
git apply tuinazookey-update9-project.patch
```

3. `assets/` のアイコン素材を所定の場所にコピーし、同梱の `tuinazookey_*.tsv`（15 ファイル）を `azooKeyMac/Resources/` へコピーする

4. Xcode でプロジェクトを開き、Signing の Team を自分の Apple ID に、Bundle Identifier を自分のものに変更する（後述の注意参照）

5. `./install.sh --ignore-lint` でビルドとインストールを行う

6. システム設定の「キーボード → 入力ソース」に TuinazooKey を追加する

7. （TUINAZIK を使う場合）設定の「カスタマイズ」タブから `TUINAZIK_azooKeyDesktop_v6.tsv` を読み込む

## Bundle Identifier についての注意

パッチ適用後のプロジェクトには、作者の Bundle Identifier `com.kisaragi-an.inputmethod.TuinazooKey` の設定例が含まれます（Xcode 上で各自変更する前提です）。旧版（表示 2.647 以前）から更新する場合は、先に「旧版から更新する場合の注意（表示 2.650 での Bundle ID 変更）」を読んでください。

- 設定やユーザー辞書は Bundle Identifier ごとに分かれます。他人の識別子をそのまま使うと、将来の配布物と設定が衝突するおそれがあります

- ビルドする際は、必ず自分の Bundle Identifier（例：`dev.<あなたの名前>.inputmethod.TuinazooKey`）に変更してください

- 本家 azooKey 公式版とは別の Bundle Identifier にしておけば、公式版と併用・切り替えが可能です

## キー操作一覧（変換中）

- Ctrl+f / →（候補選択中）：文節を決めて次の文節へ進む（確定はしません）

- Ctrl+b / ←（候補選択中・変換中）：前の文節に戻る

- Enter（候補選択中）：表示中の全文をまとめて確定する

- 数字キー・候補ウィンドウのクリック（候補選択中）：候補を決める（確定はしません）

- Ctrl+J（F6）：ひらがなに変換して即確定

- Ctrl+K（F7）：カタカナに変換して即確定

- Ctrl+;（F8）：半角カタカナに変換して即確定

- F9：全角英数に変換して即確定

- Ctrl+L：全角英数の循環切り替え、Ctrl+; / Ctrl+: / F10：半角英数の循環切り替え（小文字 → 大文字 → 先頭だけ大文字。確定しない）

F6〜F9 の「変換して即確定」は azooKey 本来の仕様で、パッチでは変更していません。

このほか、テキスト入力中（変換中でなくても可）はいつでも Ctrl+Shift+S で設定画面を開けます。これは TuinazooKey で追加したショートカットです。なお Ctrl+S は本家 azooKey の「選択テキスト変換」に割り当てられています。

そのほか TuinazooKey で追加した主なショートカット：Ctrl+Shift+R（再変換）、Ctrl+Shift+A（シソーラス変換）、Ctrl+Shift+E（英語変換）、Ctrl+Shift+J（テキスト加工）、Ctrl+Shift+C（絵文字ピッカー）、Ctrl+Shift+W（手書き検索）、Ctrl+Shift+Q（付箋）、Ctrl+Shift+X（とらのまき）、Ctrl+Shift+F7 / Ctrl+Shift+D（単語登録）、Ctrl+Shift+2（ポモドーロの開始／一時停止／再開）、Ctrl+Shift+3（ポモドーロの停止）、Ctrl+Shift+4（巻物の効果音のオン・オフ）。巻物のボタンにカーソルを重ねると、そのボタンのショートカットが表示されます

## アイコンについて

- アプリアイコン：朱色の地に、白抜きのついなちゃんマーク。額には「つ」の字（明朝太字）を入れています

- 入力モードアイコン：朱色のハンコ（朱文）を模したデザイン。最小サイズ（1x）だけ枠線を太くして視認性を確保しています

- 入力モードアイコンは、Info.plist の `TISIconIsTemplate` を false に変更し、朱色のまま表示されるようにしています（通常の入力メソッドは白黒のテンプレート表示です）。白黒表示に戻したい場合は、この項目を true に戻してください

## ライセンスとクレジット

- azooKey-Desktop および変換エンジン AzooKeyKanaKanjiConverter は MIT License で公開されています。再配布の際は、本家リポジトリの LICENSE の表示を同梱してください。本パッチの変更部分も、同じく MIT License の条件で扱います

- 内蔵の変換モデル「zenz」は azooKey 本体とは別のライセンスです（Hugging Face 上の表示は CC-BY-SA-4.0）。zenz を含む形で再配布する場合は、モデルのライセンスを別途確認してください

- 「ついなちゃん」のキャラクターおよびマークは、「鬼っ子ハンターついなちゃん」プロジェクト（合同会社如月庵）の著作物です。アイコン素材の扱いはプロジェクトの利用条件に従ってください

- 本フォークは azooKey の公式プロジェクトとは関係ありません。azooKey 本体への感謝を込めて、本家リポジトリへのリンクを明記します：https://github.com/azooKey/azooKey-Desktop

- 同梱データのライセンス：シソーラス変換と英語変換には日本語 WordNet（国立研究開発法人情報通信研究機構）と Princeton WordNet を、英語変換には JMdict（EDRDG、CC BY-SA 4.0）を、絵文字には Unicode の絵文字データと CLDR 注釈を、手書き検索には KanjiVG（CC BY-SA 3.0、https://kanjivg.tagaini.net）の筆順データを使っています。詳細は同梱の `NOTICE.md` を見てください

## 既知の制限

- ベースは v0.1.4 固定です。本家の新バージョンへの追随は保証しません

- 縦書き対応は簡易的なもので、候補ウィンドウ自体を縦に表示する機能はありません。また、入力モードアイコンを元の 22×16pt より大きくすると、macOS の入力メニューが形を潰して表示する場合があるため、アイコンは 22×16pt に固定しています

- 句読点変換は、入力テーブルのキーに「句読点で始まる綴り」や「途中に句読点を含む綴り」があると、その綴りの入力途中で意図せず確定することがあります（同梱の TUINAZIK には該当する綴りはありません）

- 「いい感じ変換」（AI 変換）の API キーは各自で用意してください。設定方法は azooKey 本家のドキュメントに従います

- インストール後、入力ソースの再追加や再選択が必要になる場合があります

- システムのユーザ辞書の取り込みについて（開発版 2.262 以降の機能）：設定の「ユーザ辞書」にある「システムのユーザ辞書」の「読み込む」は、macOS のテキスト置換（`~/Library/KeyboardServices/TextReplacements.db`）を取り込む機能です。アプリのサンドボックスの都合で、**初回だけ**フォルダ選択のパネルが出て、「KeyboardServices」フォルダを選ぶ必要があります。パネルはそのフォルダを開いた状態で出るのが本来の動作ですが、macOS のパネルの仕様で、前回ほかの場所を開いていた場合はそちらが開くことがあります。そのときは KeyboardServices へ移動して選んでください。一度選ぶと許可がブックマークとして保存され、**2回目以降はパネルなしで自動的に取り込めます**。「リセット」ボタンは取り込んだ単語を消すだけで、フォルダの許可は残ります（次回もパネルなしで取り込めます）。なお、テキスト置換を一度も使ったことがない環境など、`TextReplacements.db` 自体が存在しない場合は取り込めません

- 文書に対する操作（段落移動・キル・ヤンクなど）は、egword と標準的な Cocoa アプリ（テキストエディット等）で動作を確認しています。Pages・Word では一部または全部が効かない場合があります。Photoshop・Illustrator は文書のテキストを入力メソッドへ公開しないため、文書操作は原理的に対象外です

- egword では F キーのイベントが入力メソッドに届きません。単語登録は Ctrl+Shift+D か巻物のボタンを使ってください。また Ctrl+Shift+V は egword が先に使うため、付箋のショートカットは Ctrl+Shift+Q にしています

- 手書き検索は、Apple の端末上認識が働く環境ではそれを使い、働かない環境では同梱の KanjiVG データとの照合で候補を出します。対象は漢字のみで、かなは含まれません

- 郵便番号の住所データは、アプリに同梱済みの索引（日本郵便の 2026-10-30 時点のデータから作成）でそのまま使えます。設定の「住所データをダウンロード／更新」は最新データへの更新用で、環境によってはダウンロードに失敗することがありますが、その場合も同梱データで機能します

- 再変換（文章を選んで Ctrl+Shift+R、かなキーの2回押し（設定で有効にした場合）、または巻物の「再変換」ボタン）について：TuinazooKey で入力したのではない文章を再変換するときは、読みを自動で推定してから処理します。読みを推定できない漢字（人名・地名のような難しい読みや、珍しい漢字）が1つでも含まれていると、その文章全体の再変換ができません。そういう場合は、難しい漢字を含まない範囲に区切って選び直してください。なお、TuinazooKey で入力して確定した文章は読みが記録されているため、難しい漢字が含まれていても再変換できます（ただし記録は入力メソッドの再起動で消えます）

## バージョン履歴

- 表示 2.650（v0.1.4-tuina.73、2026-12-03）：Bundle ID を `com.kisaragi-an.inputmethod.TuinazooKey` に変更（旧 ID `dev.tuina.inputmethod.TuinazooKey` が Apple 側で再登録できなくなったための移行。App Group も `group.com.kisaragi-an.inputmethod.TuinazooKey` に変更。旧版からの更新では設定・辞書・学習データが自動では引き継がれないため、更新前に「旧版から更新する場合の注意」を読むこと）。あわせて、意味パネルへ→キーで移動するかどうかを設定で選べるようにし（表示 2.648）、打鍵方式プリセットと連動させた（表示 2.649。TuinazooKey標準でのみ有効で、それ以外の方式では→キーが文節操作に専念します）

- 表示 2.647（v0.1.4-tuina.72、2026-12-03）：打鍵方式プリセットの拡充（ことえり風・EGBRIDGE風・VJE風・松茸風・azooKey風を追加し全18種に。プリセット選択の表示追随と、選んでいる途中で表示が戻ってしまう問題の修正も）、方式別ローマ字テーブルの実装（ACT とベンダー9種の専用テーブルを内蔵し、プリセットに合わせて切り替え。「ん」の扱いは各方式の原典のエンジン挙動に準拠）、TUINAZIK をアプリに内蔵して入力方式から直接選択可能に（同梱テーブルも v6 に更新。設定画面に案内と切り替えボタンを追加）、ATOK風では文節の移動・伸縮のキー操作も ATOK 式に連動、候補ウィンドウと入力行の間隔を 12pt に拡大、ライブ変換オフ時に予測ウィンドウが入力中の文を覆う問題の修正、設定ウィンドウの大きさ可変とタブの選択表示の改善、ユーザ辞書ウィンドウの全面改善（大きさ可変、上下の仕切りのドラッグ調整、両ブロックへのフィルター、並び替え、順位操作の一連の修正）

- 表示 2.623（v0.1.4-tuina.71、2026-12-02）：打鍵方式プリセット（TuinazooKey標準・Google日本語入力風・MS-IME風・Mac日本語入力風・ATOK風・かわせみ風・Copilot Keyboard風・Mozc風・純正AZIK風・ACT風・iWnn IME風・Ajax IME風・ddskk風の13種。各方式の説明文つき。「適用」ボタンで切り替え、適用前の組み合わせに戻すことも可能）、「もしかして」候補の副作用の修正と高速化（文節の凍結で長い文の変換も高速化）、二重敬語の校正の拡充（過去形・否定形なども判定）、校正メモの自動整理（100行たまるごとに削除を確認）、英字で打った文の再変換（自分のローマ字テーブルで読みを推定）、巻物の表示切り替えの応答の改善、AI 言い換えの進行表示を「思案中」に変更、設定のバックアップ（設定の転送）の説明を追加

- 表示 2.593（v0.1.4-tuina.70、2026-12-01）：「もしかして」候補の追加（打ち間違いを直した候補への印付けと、読みのバリエーションから正しい単語を探す第2段）、変換候補の順位調整（5段階、候補ウィンドウに印、Ctrl+Shift+↑／↓ でその場調整）、意味パネルのキーボード操作（Ctrl+F・→ で選択、Enter で辞書アプリ、Ctrl+B・← で戻る、↑・↓ でスクロール）、ユーザー辞書の優先表示の要素単位への拡張、ユーザー辞書のダブルクリック編集、内蔵追加辞書（疳に障る・癇に障る・微に入り細を穿つ）、ダークモードでも巻物の文字が黒いままになる修正

- 表示 2.579（v0.1.4-tuina.69、2026-11-30）：AI 言い換え提案（Mac 内蔵 AI で原文から遠い案から順に複数提示し、選んで置き換える。再変換の候補先頭の「書き換えする」からも起動）と「続きを書く」の追加、AI 思考中の打鍵音（回転するついなちゃんと連動し、止まるのが完了の合図）、校正チェックの拡張（さ入れ・い抜き・重ね言葉を追加し全140組）、付箋の Markdown 表示（見出し・太字・斜体・打ち消し・チェックボックス）、自作パネルと絵文字ピッカーのキーボード操作の整備、ライブ変換の仕上げを手が止まってから行う調整（体感の改善）、再変換の改善（英数字混じりの語への対応、選択の事前照合）、AI バックエンドの初期値を Mac 内蔵 AI に変更（新規導入でも言い換えがそのまま使える）、巻物の常時表示と中央固定の入力メニュー切り替え、巻物を巻くときの効果音の追加

- 表示 2.503（v0.1.4-tuina.68、2026-11-27）：ポモドーロタイマーの追加（Ctrl+Shift+2 で開始／一時停止／再開、Ctrl+Shift+3 で停止。巻物の🍅ボタンと入力メニューからも操作可能。集中・休憩・長休憩の長さ、セット数、自動継続を設定で変更可能。区切りの合図は声ファイルを置くと声に切り替わり、知らせは巻物の表示に加えて設定で Mac の通知にも出せる）、付箋への送信・移動がブロックエディタ（Notion など）でも効くよう対応、ポモドーロ操作時に巻物を一時的に出して知らせを表示するラッチ表示、フラッシュ表示とチップスの文字位置の統一、入力メニューの整理（付箋関係の項目をセパレータでまとめ、「単語登録…」を「いい感じ変換」の下へ移動）、巻物の効果音とポモドーロの合図音の設定分離（Ctrl+Shift+4 は巻物の効果音専用）

- 表示 2.489（v0.1.4-tuina.67、2026-11-25）：校正チェックの修正と改善（特定のアプリで校正の指摘を出すたびにアプリが落ちる問題の修正、ら抜き言葉の活用形（寝れた→寝られた等）への対応、旧字体・異体字で書かれた文（寢れる等）への対応（指摘は書かれた字形のまま出します）、付箋の中で打った文と指摘メモが二重に入る問題の修正、校正のミニ付箋をダブルクリックすると本体の付箋が開く機能の追加）

- 表示 2.483（v0.1.4-tuina.66、2026-11-25）：ジャンル辞書の同梱（方相氏・追儺式、ついなちゃん、妖怪、民俗学、文化人類学の5冊。読みが一致するとヒント付きで候補に出し、予測変換でも優先して出します。なお妖怪辞書は、国際日本文化研究センター「怪異・妖怪伝承データベース」の利用確認が取れるまで、第7弾改訂前の収録内容です）、候補の意味表示（Mac の辞書アプリと連携し、候補の横に意味のパネルを表示。クリックまたは F4 で辞書アプリが開きます）、巻物モニターへの「辞書」ボタンの追加（選択中のテキストをその場で辞書引き）、英字・ギリシャ文字の候補、ユーザー顔文字ファイル（顔文字.txt）の読み込み、学習・予測オフモード（配信モード。切り替え時に通知も出ます）、単語登録での活用の選択（五段・一段・サ変・カ変・形容詞。活用形でも変換でき、再変換でも登録した読みを使います）、テキスト加工の拡張（元に戻す（Ctrl+Shift+U）、Markdown 囲みの専用セクション、全角スペースの字下げ、ブロック型エディタ（Notion・Craft など）でブロックをまたぐ選択へのクリップボード経由の対応（書式は保持されません））、絵文字ピッカーの強化（検索欄、履歴カテゴリ、付箋への直接挿入、Esc で閉じる操作の統一）、巻物モニターの効果音（ボタンの音とパネルを閉じる音。設定と Ctrl+Shift+2 で切り替え）、チップスの横スクロール表示、Chromium 系ブラウザで Ctrl+K／Ctrl+Shift+K のキルを入力メニュー経由で効かせる対策、Pages でのキル・ヤンクの安定化、巻物のデフォルト位置が画面右下に落ちる問題の修正など

- 表示 2.372（v0.1.4-tuina.65、2026-11-19）：入力中テキストの退避・復帰（入力欄を離れても戻れば続きを編集でき、復帰した文は元の表記のまま再変換できる）、入力メニューのショートカット表示を Mac の標準方式に統一、計算・単位換算の候補（「12たす32」のような言葉での演算にも対応。単位は英米単位とメートル法の相互換算、尺貫法、温度の換算）、数字の表記バリエーション候補（漢数字・大字・ローマ数字）、顔文字の候補と絵文字ピッカーへの顔文字カテゴリの追加、異体字・旧字体の候補（國・學・神など。候補の中で色を変えて表示）、絵文字候補の並びの改善、校正チェックへの文体の混在（です・ます／だ・である）の検出の追加、選択範囲の文字数カウント（Ctrl+Shift+L、原稿用紙換算つき）、壊れたカーソル矩形を返すアプリ（Electron 系など）で付箋やパネルが画面の上に飛ぶ問題の修正

- 表示 2.336（v0.1.4-tuina.64、2026-11-19）：英字入力の拡充（大文字で始めると英単語として続けて打てる、変換中の英数キーで確定させずに英単語へ移れる、英語モード自体を入力ソースとして選べるようモード定義を修正）、テキスト加工が Chromium 系ブラウザ（Edge・Chrome など）で消える問題の修正、ケース循環（Ctrl+;／Ctrl+L）が確定済みの文節を巻き戻さないよう修正、文節をすべて確定した後に候補操作が効かなくなる問題の修正、シソーラスで潜った後に巻物の題箋の灯りが消えない問題の修正、macOS 27 の SDK がない環境でもビルドできるよう手書き認識まわりを調整

- 表示 2.324（v0.1.4-tuina.63、2026-11-18）：巻物モニターのチップス（「ついなちゃんの教え」表示つき）、とらのまき（Ctrl+Shift+X）、Ctrl キー二度押しでの巻物切り替え、巻物の中央表示とホバーでの自動展開、テキスト加工パネルの移動と位置記憶、郵便番号データの同梱（ダウンロードは更新用に）、設定画面の整理（巻物モニター節・TuinazooKey バージョン表示）、巻物の表示位置の安定化などを追加。チップスの文面も更新

- 表示 2.302（v0.1.4-tuina.62、2026-11-17）：大型アップデート。キーバインド体系の完成（段落単位の移動・選択・削除、キルリング）、予測変換の選択、相対日付と絵文字の候補、絵文字ピッカー、シソーラス変換・英語変換、選択テキスト加工、手書き検索、校正チェック、付箋、設定の書き出し・読み込み、巻物ボタンのツールチップなどを追加。TUINAZIK を更新（1,342 行）。配布版では診断ログを無効化しています

- 表示 2.37（v0.1.4-tuina.61、2026-11-12）：最終版。句読点変換がライブ変換オフでも効くようにした（2.36 で確定側、2.37 で表示側を対応。オフでは句読点を打った時点で文が変換表示され、次の文を打ち始めた時点で変換済みの文が確定する）

- 表示 2.35（v0.1.4-tuina.56、2026-11-12）：ライブ変換の安定化（2.33）とユーザ辞書の優先表示（2.35）を追加し、入力ソースやシステム設定での表示名を「TuinazooKey」に修正（2.34）。開発中に使った診断ログ（表示テキストの記録を含む）は全て取り除いた

- 表示 2.32（v0.1.4-tuina.50、2026-11-12）：開発中に使った診断ログ（表示テキストの記録を含む）を全て取り除いた。入力モードアイコンは「朱の塗りに白抜き文字、22×16pt」で確定

- 表示 2.25〜2.31（2026-11-12）：Photoshop 型アプリでの候補の左側配置と、Ctrl+H / Ctrl+D のキーイベント削除を実装（2.25）。入力ソース切替インジケーター用に白抜きアイコンを新設し、メニューバーと統一（2.26〜2.27）。アイコンの拡大（30×22pt、24×18pt）も試したが、macOS の入力メニューが形を潰すため不採用（2.28〜2.31）

- 表示 2.22〜2.24（2026-11-12）：Photoshop で変換中でないときの Ctrl+英字を飲み込む設定を追加（2.22）。縦書き判定の記録範囲を入力欄単位に絞り、点アンカー時の候補のずらしを実測どおりに（2.23）。設定画面の辞書ボタンを右寄せに（2.24）

- 表示 2.20〜2.21（2026-11-12）：削除直後も文末で変換候補を出すよう修正し、Ctrl+H で全文がひらがなに戻る問題に対処（2.20）。縦書き判定を最終文字の移動量と入力欄ごとの記録で改善し、候補表示の条件を1文字以上に（2.21）

- 表示 2.14〜2.19（2026-11-12）：「！」「？」の後のスペース2回押しで確定＋全角スペース（2.14）。テーブルエディタの書き出しをダウンロードフォルダへの直接書き出しに仕上げ（2.13〜2.16 の間に実施）。簡易的な縦書き対応（候補を列の横に配置）と、Ctrl+D の後方削除、Ctrl+A / Ctrl+E の移動を追加（2.15〜2.19）

- 表示 2.8〜2.12（2026-11-12）：句読点変換を Google 日本語入力方式に変更（2.8）。「！」「？」で区切るかの設定を追加（2.9）。テーブルエディタの書き出し方式を試行（2.10〜2.12）


- v0.1.4-tuina.14（2026-11-12）：最終版。開発中の切り分け用ログを取り除いた。アプリの表示バージョンを 2.7 に

- v0.1.4-tuina.13（2026-11-12）：候補の決定は Enter を押すまで確定しないよう統一した（数字キー・候補クリック・最後の文節の固定を含む）。全部の文節を決めた後のバックスペースは、最後の文節を編集に戻すようにした。アプリの表示バージョンを 2.6 に

- v0.1.4-tuina.12（2026-11-12）：文節を決めた後に途中の文字を直してから前の文節に戻ると、直した文字が元に戻ってしまう問題を修正。アプリの表示バージョンを 2.5 に

- v0.1.4-tuina.11（2026-11-12）：途中の文字を直した後も Ctrl+f で文節移動を再開できるようにし、変換中にも Ctrl+b で前の文節へ戻れるようにした。アプリの表示バージョンを 2.4 に

- v0.1.4-tuina.10（2026-11-12）：切り分け用の診断ログを追加した検証用ビルド（最終版には残らない）。アプリの表示バージョンを 2.3 に

- v0.1.4-tuina.9（2026-11-12）：候補選択中に残りの読みも変換して表示するよう修正。アプリの表示バージョンを 2.2 に

- v0.1.4-tuina.8（2026-11-12）：文節移動を Google 日本語入力方式にした（Ctrl+f で文節を決めて次の文節へ進み、Enter で全文を確定）。アプリの表示バージョンを 2.1 に

- v0.1.4-tuina.7（2026-11-12）：途中編集の表示で、候補が覆わない残りの読みもその場で変換して表示するようにした。アプリの表示バージョンを 2.0 に

- v0.1.4-tuina.6（2026-11-12）：文の途中での編集表示を改善。候補が覆う分は変換済み、残りは読みで全文を表示し、カーソル位置も画面に表示されるようにした。アプリの表示バージョンを 1.9 に（1.5〜1.8 は検証用テストビルド）

- v0.1.4-tuina.5（2026-11-12）：ライブ変換が有効な状態でカーソルを文の途中へ移して編集すると、後ろの文字が表示されず、確定時に実際に消えてしまう問題を修正。カーソルが文の途中にある間は、ライブ変換の候補ではなく読み全文を表示するようにした。アプリの表示バージョンを 1.4 に

- v0.1.4-tuina.4（2026-11-11）：句読点変換（句読点の入力で自動確定）を追加。カスタム入力テーブルエディタを改善（行のその場編集、重複キーの警告、書き出し場所の選択、Google 日本語入力形式での書き出し）。アプリの表示バージョンを 1.3 に

- v0.1.4-tuina.3（2026-11-11）：未確定テキストの削除をカーソル位置で行うよう変更し、後方削除（Fn+Delete）を追加。アプリの表示バージョンを 1.2 に

- v0.1.4-tuina.2（2026-11-11）：設定画面のショートカット（Ctrl+Shift+S）を追加。アプリの表示バージョンを 1.1 に

- v0.1.4-tuina.1（2026-11-11）：初版。ケース循環切り替え、名前・アイコンの差し替え、TUINAZIK v4 同梱
