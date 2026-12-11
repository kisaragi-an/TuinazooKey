# TuinazooKey パッチ (azooKey-Desktop v0.1.4 向け)

Mac向け無料日本語入力システム。配布ページ: https://kisaragi-an.com/tuinazookey.html

作成: 2026-11-11 Muse (むーむー)、最終更新: 2026-12-03 (表示バージョン 2.650)
ファイル: 同梱のパッチ 92 本を、azooKey-Desktop のタグ v0.1.4 に対して DISTRIBUTION.md に記載の順で適用する

## 何ができるようになるか

- Ctrl+L / F10 / Ctrl+: (すべて同じ動作) を押すたびに、変換中の英字が
  半角小文字 → 半角大文字 → 先頭だけ大文字 → 半角小文字… と切り替わる (Google日本語入力と同じ動き)

- 切り替え中は確定されない。Enter で確定、Esc でかな入力に戻る

- 候補ウィンドウにも「英数」「大文字英数」「先頭大文字英数」が並ぶ (従来の追加候補の先頭)

## キー操作一覧 (変換中のファンクションキー操作)

- Ctrl+J (F6) = ひらがなに変換して即確定

- Ctrl+K (F7) = カタカナに変換して即確定

- Ctrl+; (F8) = 半角カタカナに変換して即確定

- F9 = 全角英数に変換して即確定

- Ctrl+L / Ctrl+: / F10 = 半角英数の循環切り替え (小文字 → 大文字 → 先頭だけ大文字、確定しない)。TuinazooKey で変更したのはここだけ

このほか、テキスト入力中はいつでも Ctrl+Shift+S で設定画面を開ける (tuinazookey-shortcut.patch で追加。Ctrl+S は本家の選択テキスト変換)

F6〜F9 の「変換して即確定」は azooKey 本来の仕様で、パッチでは変更していない。

## 変更内容 (5ファイル、+40行/-5行)

- UserAction.swift: Ctrl+L の割り当てを F9 (全角英数) から F10 (半角英数) に変更

- ClientAction.swift: 新アクション cycleRomanCandidate を追加

- InputState.swift: 変換中・プレビュー中・候補選択中の F10 を「即確定」から「サイクル切り替え」に変更

- SegmentsManager.swift: 追加候補に大文字・先頭大文字の英数を追加し、サイクル選択用のメソッドを追加

- azooKeyMacInputController.swift: 新アクションの処理を追加

## 変わらないもの

- F9 (全角英数・即確定)、Ctrl+J (ひらがな)、Ctrl+K (カタカナ)、Ctrl+; (半角カナ) は従来通り

- 英数キー2回押しの半角確定も従来通り

- 変換対象の範囲は従来の F9/F10 と同じ (カーソル位置までの入力)

## 注意 (先に読んで)

- 2026-11-11にユーザーの Mac でビルド＆インストール成功を確認済み (Xcode の Personal Team で署名)。Ctrl+L の循環切り替えも実機で動作確認済み

- 開発版ビルドの作法 (公式README準拠) のため、バンドルIDを公式と別のものに変えて入れる。結果として:
  - /Library/Input Methods/azooKeyMac.app は自前ビルドに置き換わる (公式版に戻すときは公式リリースを入れ直すだけ)
  - 設定・TUINAZIK表・ユーザー辞書は新しいバンドルID側に作り直しになるので、入れ直しが必要

- Xcode は 16系 または 26.1 以降を使う (26.0 はビルドできない場合があると公式READMEに記載)

## ビルドとインストールの手順

ターミナルで順に実行する。

1. 準備 (入っていれば飛ばしてよい)

    brew install swiftlint git-lfs
    git lfs install

    Xcode は App Store から入れて、一度起動して初期設定を終えておく。
    Xcode の設定で自分の Apple ID を追加しておく (Settings → Accounts)。

2. ソースを取得して v0.1.4 にそろえる

    git clone https://github.com/azooKey/azooKey-Desktop --recursive
    cd azooKey-Desktop
    git checkout v0.1.4
    git submodule update --init --recursive

    モデルの実体が落ちているか確認する (数十MB以上あればOK。数KBのポインタファイルなら次を実行):

    ls -la azooKeyMac/Resources/gguf/
    git -C azooKeyMac/Resources/gguf lfs pull

3. パッチを当てる (tuinazookey-v0.1.4.patch を azooKey-Desktop フォルダに置いてから)

    git apply tuinazookey-v0.1.4.patch

4. バンドルIDを一括置換する (公式と衝突させないため)

    grep -rl 'dev\.ensan\.inputmethod\.azooKeyMac' . --exclude-dir=.git --exclude=README.md | xargs sed -i '' 's/dev\.ensan\.inputmethod\.azooKeyMac/dev.tuina.inputmethod.TuinazooKey/g'

5. 署名の Team を変える

    - azooKeyMac.xcodeproj を Xcode で開く
    - 左のツリーで azooKeyMac ターゲットを選び、Signing & Capabilities の Team を自分の Personal Team に変える
    - Xcode を閉じる

6. ビルドとインストール (管理者パスワードを聞かれる)

    ./install.sh --ignore-lint

    (swiftlint を入れた場合は ./install.sh でもよい)

7. ログアウトしてログインし直す

8. 入力ソースに azooKey を追加する

    システム設定 → キーボード → テキスト入力 → 入力ソース の「編集…」→「+」→ 日本語 → azooKey → 追加
    (一覧に出てこない場合は、先に別の言語を選んでから日本語に戻すと出ることがある。前回の導入で効いた回避策)

9. 設定を入れ直す

    - メニューバーの azooKey 設定で、バックエンド・プロフィールを元の設定に戻す
    - カスタム入力テーブルに TUINAZIK_azooKeyDesktop_v6.tsv を読み込む
    - ユーザー辞書の「読み込む」でシステム辞書を取り込み直す

10. 動作確認

    メモ帳などで「tuina」と打って Ctrl+L を押す:
    tuina → TUINA → Tuina → tuina と切り替われば成功。Enter で確定されること、Esc でかな入力に戻ることも確認する

## 名前とアイコンの差し替え (2026-11-11 追加)

アプリ名を TuinazooKey に変え、アプリアイコンと入力モードアイコンを差し替える手順。配布用ドキュメントは `DISTRIBUTION.md` を参照。

変更内容:

- PRODUCT_NAME を TuinazooKey に変更 (アプリ本体が TuinazooKey.app になり、入力ソース名も TuinazooKey と表示される)。バンドルID `dev.tuina.inputmethod.TuinazooKey` は据え置き

- Info.plist の TISIconIsTemplate を false に変更 (入力モードアイコンが白黒テンプレートでなく朱色のまま表示される)

- install.sh / pkg.plist 内のアプリ名参照を TuinazooKey.app に変更

- アプリアイコン: 朱色地＋白抜きのついなちゃんマーク＋額に大きな明朝の「つ」(デザイン確定版は `icon/preview-C8-shu-forehead-tu-serif-lower.png`)

- 入力モードアイコン: ハンコ風朱文 (中抜き・朱色の角丸枠)。日本語は「つ」、英数は「T」。最小サイズ (1x) だけ枠線が太い。実寸は 22×16 / 44×32px で、印は高さいっぱいに中央配置

設定が引き継がれる理由: バンドルIDが同じこと、そしてカスタム入力テーブル等の保存先パス (Application Support 配下の `azooKeyMac` フォルダ等) がソース内の固定文字列で、製品名に依存しないことをソースで確認済み。TUINAZIK 表・ユーザー辞書・いい感じ変換の設定はそのまま使える。

### 新規にビルドする場合

手順 3 の続きで:

    git apply tuinazookey-rename.patch
    cp assets/AppIcon.appiconset/*.png azooKeyMac/Assets.xcassets/AppIcon.appiconset/
    cp assets/main.tiff assets/main@2x.tiff assets/en.tiff assets/en@2x.tiff azooKeyMac/

あとは通常の手順 4 以降と同じ。

### すでにビルド済みの環境を移行する場合 (ユーザーの Mac 用)

クローン (/Users/omi/azooKey-Desktop) にはバンドルIDと Team の変更が入っているため、改名パッチはそのままでは当たらない。代わりに次を行う:

1. 素材をコピーする (zip を展開したフォルダで)

    cd /Users/omi/azooKey-Desktop
    cp <展開先>/assets/AppIcon.appiconset/*.png azooKeyMac/Assets.xcassets/AppIcon.appiconset/
    cp <展開先>/assets/main.tiff <展開先>/assets/main@2x.tiff <展開先>/assets/en.tiff <展開先>/assets/en@2x.tiff azooKeyMac/

2. 入力モードアイコンをカラー表示にする

    /usr/libexec/PlistBuddy -c "Set :ComponentInputModeDict:tsInputModeListKey:com.apple.inputmethod.Japanese:TISIconIsTemplate false" azooKeyMac/Info.plist
    /usr/libexec/PlistBuddy -c "Set :ComponentInputModeDict:tsInputModeListKey:com.apple.inputmethod.Roman:TISIconIsTemplate false" azooKeyMac/Info.plist

3. install.sh のアプリ名を差し替える

    sed -i '' -e 's/azooKeyMac\.app/TuinazooKey.app/g' -e 's/pkill azooKeyMac/pkill TuinazooKey/' install.sh

4. Xcode で Product Name を変える

    - azooKeyMac.xcodeproj を開く
    - azooKeyMac ターゲット → Build Settings → 「Product Name」を TuinazooKey に変更
    - Xcode を閉じる

5. 古いアプリを先に消してから再インストールする (同じバンドルIDのアプリが 2 つ残ると入力ソースが混乱するため)

    sudo rm -rf "/Library/Input Methods/azooKeyMac.app"
    ./install.sh --ignore-lint

6. メニューバーの入力メニューで TuinazooKey を選び直す。入力ソース一覧に出てこない場合は、システム設定 → キーボード → テキスト入力 → 入力ソースで追加し直す。設定・TUINAZIK 表・辞書が引き継がれていることも確認する

### 設定ショートカットの追加 (v0.1.4-tuina.2)

テキスト入力中に Ctrl+Shift+S で設定画面を開けるようにする追加パッチ。既存のクローンでは:

    cd /Users/omi/azooKey-Desktop
    git apply tuinazookey-shortcut.patch

その後、Xcode で TuinazooKey ターゲットの General → Version を 1.1 に変え (表示バージョンの更新)、`./install.sh --ignore-lint` で再インストールする。今回はアプリ名が同じなので、事前の rm は不要 (install.sh が入れ替える)。

### カーソル位置での削除と後方削除の追加 (v0.1.4-tuina.3)

未確定テキストの削除をカーソル位置で行うようにする追加パッチ。C-i／C-o で変換対象の境界 (カーソル) を途中へ動かした状態でも、バックスペースが文末ではなくカーソルの直前の文字を消すようになる。あわせて後方削除 (Fn+Delete) を新設し、カーソルの直後の文字を消せる (本家では後方削除自体が未実装だった)。カーソルが文末にあるときのバックスペースの挙動は従来どおり。

既存のクローンでは、バンドルIDを変更済みで project.pbxproj の文脈が食い違うため、pbxproj のハンクを外して当てる:

    cd /Users/omi/azooKey-Desktop
    git apply --exclude=azooKeyMac.xcodeproj/project.pbxproj tuinazookey-cursor-delete.patch

その後、Xcode で TuinazooKey ターゲットの General → Version を 1.2 に変え、`./install.sh --ignore-lint` で再インストールする。アプリ名は同じなので事前の rm は不要。

検証: 「おへんとう」と打って C-i で境界を「へ」の手前へ動かし、Fn+Delete で「へ」が消えること。C-h (バックスペース) ではカーソルの直前の文字が消えること。

### 句読点変換とテーブルエディタ改善の追加 (v0.1.4-tuina.4)

2 つの追加パッチ。

句読点変換 (tuinazookey-punctuation-commit.patch): 設定で有効にすると、「。」「！」「？」が入力された時点で変換中の文字列が自動で確定する。「、」でも確定するかは別のトグルで選べる。設定場所は設定画面の「カスタマイズ」タブ → 入力オプション。初期状態はオフ。判定は変換テーブル適用後の文字列 (カーソル直前の文字) で行うため、句読点を含む綴りがテーブルで変換される場合は誤って確定しない。

テーブルエディタ改善 (tuinazookey-table-editor.patch): 設定のカスタム入力テーブルエディタの改善。

- 各行の編集ボタン (鉛筆アイコン) から、その行を上のフォームで書き換えて「更新」できる (従来は削除して追加し直す必要があった)。編集中の行は色が変わる

- 同じキーの行を追加しようとすると警告が出る (重複防止)

- 「その他」メニューの「ファイルに書き出す」が保存ダイアログになり、場所と名前を選べる

- 「Google日本語入力形式で書き出す」が追加され、azooKey 専用のキー表記を Google 日本語入力で使える表記に直して書き出す (、→, ／ 。→. ／ ・→/ ／ 「→[ ／ 」→]、全角の英数・記号は半角に変換、{any character} のような専用記法の行は除外、正規化後にキーが重なる表記違いの行は統合)。書き出し後に件数 (書き出し／除外／統合) が表示される。TUINAZIK v4 では 1,294 行 → 1,059 行になる (除外 1 件、統合 234 件)

既存のクローンでは:

    cd /Users/omi/azooKey-Desktop
    git apply --exclude=azooKeyMac.xcodeproj/project.pbxproj tuinazookey-punctuation-commit.patch
    git apply tuinazookey-table-editor.patch

(punctuation-commit には pbxproj のハンク (表示バージョン 1.3) があるため --exclude が必要。table-editor は pbxproj を含まないのでそのまま当たる)

その後、Xcode で TuinazooKey ターゲットの General → Version を 1.3 に変え、`./install.sh --ignore-lint` で再インストールする。アプリ名は同じなので事前の rm は不要。

検証: 設定 → カスタマイズで「句読点で確定する」をオンにし、「きょうは。」と打った時点で「今日は。」と確定すること。「、」でも確定する のトグルをオフにすると「、」では確定しないこと。エディタで既存の行が編集ボタンから書き換えられること、同じキーを追加しようとすると警告が出ること、「Google日本語入力形式で書き出す」で 1,059 件と表示されること。

注意:

- 句読点変換は、テーブルのキーに「句読点で始まる綴り」や「途中に句読点を含む綴り」があると、その綴りの入力途中で誤って確定する可能性がある (TUINAZIK v4 には該当なしを確認済み)

- エディタの追加・編集フォームはキーの前後の空白を取り除くため、キーがスペース 1 文字だけの行 (TUINAZIK の「スペース → 全角スペース」の行) は編集フォームで書き換えられない (警告が出て、行はそのまま残る)。その行は TSV の読み込みで取り込んだままにしておくこと

### ライブ変換とカーソル位置の修正 (v0.1.4-tuina.5)

ライブ変換が有効な状態で、カーソルを文の途中へ移して削除・編集すると、カーソルより後ろの文字が画面に表示されなくなり、そのまま確定すると実際に消えてしまう問題の修正 (tuinazookey-liveconv-cursor.patch)。

原因は、変換中の表示にライブ変換の候補が使われること。カーソルが文の途中にあるとき、候補は文全体を覆っていないため、後ろの文字が表示にも確定にも含まれなくなる。修正後は、カーソルが文末にあるときだけ候補を表示し、文の途中にある間は読み (ひらがな) の全文を表示する。文末での通常入力のライブ変換は従来どおり動作する。

既存のクローンでは:

    cd /Users/omi/azooKey-Desktop
    git apply --exclude=azooKeyMac.xcodeproj/project.pbxproj tuinazookey-liveconv-cursor.patch

(liveconv-cursor には pbxproj のハンク (表示バージョン 1.4) があるため、バンドルID変更済みのクローンでは --exclude が必要。新規クローンではそのまま当たる)

その後、Xcode で TuinazooKey ターゲットの General → Version を 1.4 に変え、`./install.sh --ignore-lint` で再インストールする。

検証: ライブ変換をオンにした状態で長めの文を打ち、途中にカーソルを移して Ctrl+H で削除しても後ろの文字が表示されたままになり、Enter で全文が確定すること。文末まで打つ通常入力ではライブ変換の候補が従来どおり表示されること。

### 途中編集の表示とカーソル位置の改善 (v0.1.4-tuina.6)

tuina.5 の修正 (途中では読み全文を表示) を進めたもの (tuinazookey-midstring-display.patch)。カーソルが文の途中にあるときの表示を、文節選択中 (.selecting) と同じ組み立てに変更した。

- 候補が覆う分 (カーソル位置までの入力の変換結果) は変換済みで、残りは読みで表示する。全文が常に表示され、確定で欠けることもない

- 表示文字列におけるカーソルの実位置を選択範囲 (長さ 0) で返すので、画面上でもカーソルが文の途中の正しい位置に表示される

- 候補が使えない場合の読み表示でも、実位置を選択範囲で返す

- 文末での表示は従来どおり (ライブ変換の候補を表示。削除の直後は本家どおり読み)

表示バージョンは 1.9 (1.5〜1.8 は検証用のテストビルドで、配布には含めない)。

既存のクローンでは:

    cd /Users/omi/azooKey-Desktop
    git apply --exclude=azooKeyMac.xcodeproj/project.pbxproj tuinazookey-midstring-display.patch

(midstring-display には pbxproj のハンク (表示バージョン 1.9) があるため、バンドルID変更済みのクローンでは --exclude が必要。新規クローンではそのまま当たる)

その後、Xcode で TuinazooKey ターゲットの General → Version を 1.9 に変え、`./install.sh --ignore-lint` で再インストールする。

検証 (2026-11-12、メモ帳): ライブ変換オンで長めの文を打ち、途中にカーソルを移すとその位置にカーソルが見えること。1 文字削除しても表示 (変換済み+残りの読み) とカーソル位置が保たれること。打ち直しがその位置に入り、Enter で全文が欠けずに確定すること。

### 途中編集で後ろの読みも変換表示する (v0.1.4-tuina.7)

tuina.6 の組み立て表示を進めたもの (tuinazookey-midstring-convert.patch)。カーソルが文の途中にあるとき、候補が覆わない残りの読みも、その場で変換器にかけて変換済みで表示する。カーソルを境に前 (候補が覆いきれなかった分) と後ろに分けて変換し、左側の文脈も渡す。変換できない部分は読みのまま出す。表示バージョンは 2.0。

既存のクローンでは:

    cd /Users/omi/azooKey-Desktop
    git apply --exclude=azooKeyMac.xcodeproj/project.pbxproj tuinazookey-midstring-convert.patch

その後、Xcode で TuinazooKey ターゲットの General → Version を 2.0 に変え、`./install.sh --ignore-lint` で再インストールする。

検証 (2026-11-12、メモ帳): 途中で 1 文字削除しても前後とも変換済みで表示され、カーソル位置も保たれること。Enter で意図した文がそのまま確定すること。

### 文節移動の Google 日本語入力方式化と最終版 (v0.1.4-tuina.8 〜 tuina.14)

文節移動を Google 日本語入力方式にする一連の変更と、その検証・仕上げ (全 7 パッチ)。

- tuinazookey-clause-fix.patch (tuina.8、表示バージョン 2.1): 候補選択中の右移動 (Ctrl+f / →) を「文書へ確定」から「変換中テキストの中での内部固定」へ変更し、Enter で全文を一括確定するようにした

- tuinazookey-clause-backnav.patch (tuina.9、表示バージョン 2.2): 候補選択中の左移動 (Ctrl+b / ←) で直前の固定を取り消して戻れるようにし、変換中にも Ctrl+b を割り当てた。残りの読みの変換表示も追加

- tuinazookey-diagnostic-log.patch (tuina.10、表示バージョン 2.3): 検証用の診断ログ (アプリ自身の Application Support 内の tuinazookey-debug.log へ記録)。最終版では除去される

- tuinazookey-composing-nav.patch (tuina.11、表示バージョン 2.4): 途中の文字を直した後も文節移動を再開できるようにした

- tuinazookey-unfix-keep-edits.patch (tuina.12、表示バージョン 2.5): 固定の取り消しを「読みの再構成」方式に変え、固定後に加えた編集が巻き戻らないようにした

- tuinazookey-no-commit-until-enter.patch (tuina.13、表示バージョン 2.6): 数字キー・候補クリック・最後の文節の固定でも確定しないよう統一し、全部決めた後のバックスペースは最後の文節を編集に戻すようにした

- tuinazookey-remove-diagnostic-log.patch (tuina.14、表示バージョン 2.7): 診断ログを取り除いた最終版

新規クローンでは、全 66 パッチを DISTRIBUTION.md に記載の順でそのまま適用する。バンドルID変更済みの既存クローンでは、各パッチの azooKeyMac.xcodeproj/project.pbxproj のハンク (表示バージョンの変更) を --exclude し、Xcode で Version を 2.37 に変える。

検証 (2026-11-12、メモ帳ほか): 文節を決めて進む・戻る、途中の文字の修正と両立、Enter での一括確定、数字キー・クリックでも確定しないこと、全部決めた後のバックスペースで最後の文節が編集に戻ること。ユーザーの実機確認で「思った通りの動き」と確定した。

### 句読点変換の Google 方式化と、書き出しとスペース確定の仕上げ (表示 2.8 〜 2.16)

- tuinazookey-punctuation-google-style.patch (表示 2.8): 句読点変換を「句読点を打っても確定せず、次の文を打ち始めて初めて前の文が確定する」Google 日本語入力方式に変更。単独の「、」「。」も打てるようになった

- tuinazookey-punctuation-exclamation-toggle.patch (表示 2.9): 「！」「？」でも文を区切るかの設定 (初期オン) を追加

- テーブルエディタの書き出し (表示 2.10〜2.13): 保存ダイアログはこのアプリでは表示できないことが判明したため、ダウンロードフォルダへ直接書き出す方式に変更。azooKey 形式 (custom_input_table_export.tsv、TUINAZIK v4 で 1,294 行が元の表と一致を検証済み) と Google 日本語入力形式 (romaji_table_google.txt、同 1,059 行・除外 1 件・統合 234 件) の両方に対応。成功時の案内文は「書き出し完了」

- tuinazookey-space-after-exclamation.patch / tuinazookey-space-double-press.patch (表示 2.14): 「！」「？」の後のスペース2回押しで文を確定し、全角スペースを入れる機能 (設定で有効化、初期オフ)。日本語組版の規則 (W3C JLREQ) に則った動き

- tuinazookey-editor-dblclick-save-right.patch: テーブルエディタの行編集の確定まわりを改善

検証: 句読点変換は、文節移動・編集と組み合わせても意図せず確定しないこと、単独の句読点が打てることを実機で確認。「！」「？」+スペース2回押しも実機確認済み。

### 縦書き対応・Photoshop 対策・アイコンの仕上げ (表示 2.17 〜 2.32)

- 縦書き時の候補配置 (tuinazookey-vertical-candidate-placement.patch ほか): 縦書きの列の横に候補ウィンドウを出し、入力中のテキストに被せない。判定は「最後の文字までの移動量」で行い、判定できない場合は同じ入力欄での前回判定を引き継ぐ。記録は入力欄の切り替えでリセット

- 位置情報が点だけのアプリ (Photoshop 型): アプリの返す送り量と画面上の実寸の縮尺が合わず、右側配置の距離を割り出せないため、候補を列の左側 (次の列が来る空きスペース) に出す方式に変更 (tuinazookey-vertical-point-anchor-left.patch、表示 2.25)。実矩形を返すアプリ (egword、CLIP STUDIO PAINT) は従来どおり右側

- 変換中の操作追加: Ctrl+D の後方削除 (tuinazookey-ctrl-d-forward-delete.patch)、Ctrl+A / Ctrl+E の先頭・末尾移動 (tuinazookey-emacs-cursor-and-ruby-nocommit.patch)。カーソルが先頭でも全文の候補を出し、削除直後や残り1文字でも候補が表示されるよう条件を緩和

- Ctrl+H の全文ひらがな化対策 (tuinazookey-delete-display-candidate.patch、表示 2.20): 削除直後は候補を出さないという本家の表示条件を外し、削除しても文末で変換候補が続くようにした

- Photoshop 対策 (表示 2.22〜2.25): 設定「Photoshopで変換中でないときは、Ctrl+英字を飲み込む」 (初期オフ) を追加し、Photoshop で変換中でない Ctrl+英字が文字として入力されるのを防止。Ctrl+H / Ctrl+D の削除は、アプリ側がクライアント経由の削除を無視したため、Delete キーのキーイベントを送る方式に変更して動作を確認

- 設定画面の「システムのユーザ辞書」ボタンを右寄せに (tuinazookey-settings-dict-button-right.patch)

- 入力モードアイコン (表示 2.26〜2.32): 入力ソース切替インジケーター用に「朱の塗りに白抜き文字」のアイコンを新設し、メニューバーと統一。拡大 (30×22pt、24×18pt) も試したが、macOS の入力メニューが形を潰して表示するため、元の 22×16pt で確定した。なお、入力ソースのアイコン変更は再ログインするまで反映されない

- tuinazookey-display-text-log.patch: 「TuinazooKey と書くと化ける」問題の切り分け用に、表示中の変換テキストを診断ログへ記録 (開発用)

- tuinazookey-version-final-2.37.patch / tuinazookey-remove-all-logging.patch: 表示バージョンを 2.37 にし、開発中に使った診断ログを全て取り除いた最終形

### ライブ変換の安定化・ユーザ辞書の優先表示・表示名の修正 (表示 2.33 〜 2.35)

- ライブ変換の安定化 (表示 2.33、tuinazookey-live-conversion-stability.patch): 変換結果が表示された後に続きを打っても、表示がかなへ戻らないようにした (変換エンジンの候補順位が下がると起きていた)。設定「ライブ変換で、続きを打っても変換結果がかなに戻らないようにする」でオフにできる (初期状態はオン)

- 表示名の修正 (表示 2.34、tuinazookey-localized-name.patch): 入力ソースやシステム設定での表示名が「azooKey」になっていたのを「TuinazooKey」に直した (en.lproj/InfoPlist.strings のローカライズ名の変更)

- ユーザ辞書の優先表示 (表示 2.35、tuinazookey-prefer-user-dictionary.patch): 読み全体がユーザ辞書の登録読みと一致する単語を、最初から変換して表示する (文脈によって変換が一度も出ないことがあったため)。設定「ユーザ辞書の単語は、読みが全部一致したら最初から変換して表示する」でオフにできる (初期状態はオン)

### 句読点変換のライブ変換オフ対応 (表示 2.36 〜 2.37)

- 確定側 (表示 2.36、tuinazookey-punctuation-live-off.patch): ライブ変換がオフのとき、句読点での確定で先頭候補の変換結果を使って確定するようにした (従来は表示どおり読みのまま確定されていた)

- 表示側 (表示 2.37、tuinazookey-punctuation-display-live-off.patch / tuinazookey-punctuation-actor-fix.patch): ライブ変換がオフでも、文が句読点で終わった時点で変換結果を表示するようにした。確定のタイミングは従来どおり次の入力時

検証: 縦書きの候補がテキストに被らないこと (Photoshop は左側配置)、Photoshop で Ctrl+英字が文字化しないこと、Ctrl+H / Ctrl+D で削除できることを実機で確認。アイコンは再ログイン後にメニューバー・インジケーターとも白抜きで表示されることを確認した。

### 大型アップデート (表示 2.302、v0.1.4-tuina.62)

表示 2.37 までの 66 本を全て適用した後に、次の 3 本を順に適用する。

```
git apply tuinazookey-update-core.patch
git apply tuinazookey-update-app.patch
git apply tuinazookey-update-project.patch
```

あわせて、同梱の `tuinazookey_*.tsv`（6 ファイル）を `azooKeyMac/Resources/` へコピーする（プロジェクトへの登録は update-project パッチに含まれます）。

主な追加内容: キーバインド体系の完成（段落単位の移動・選択・削除、キルリング）、予測変換の選択、相対日付と絵文字の候補、絵文字ピッカー、シソーラス変換・英語変換、選択テキスト加工、手書き検索、校正チェック、付箋、設定の書き出し・読み込み、単語登録ショートカット（Ctrl+Shift+F7 / Ctrl+Shift+D）、英数循環のキー入れ替え（Ctrl+L=全角、Ctrl+;=半角）、巻物モニターのボタン拡充とホバーツールチップ。配布版では診断ログを無効化しています。同梱データのライセンスは `NOTICE.md` を参照。

### 巻物モニターの拡充と郵便番号データの同梱 (表示 2.324、v0.1.4-tuina.63)

update パッチ 3 本は、表示 2.37 から 2.324 までの累積差分に差し替わっています（適用方法は tuina.62 の節と同じ。66 本の後に update-core → update-app → update-project の順）。同梱 TSV は 7 ファイルに増えました（郵便番号の索引 `tuinazookey_postal.tsv` を追加）。

主な追加内容: 巻物モニターのチップス（「ついなちゃんの教え」表示つき）、とらのまき（Ctrl+Shift+X）、Ctrl キー二度押しでの巻物切り替え、巻物の中央表示とホバーでの自動展開、テキスト加工パネルの移動と位置記憶、郵便番号データの同梱（設定のダウンロードは最新データへの更新用）、設定画面の整理（巻物モニター節・TuinazooKey バージョン表示）、巻物の表示位置の安定化、チップスの文面更新。

### 英字入力の拡充 (表示 2.336、v0.1.4-tuina.64)

update パッチ 3 本は、表示 2.37 から 2.336 までの累積差分に差し替わっています（適用方法は tuina.62 の節と同じ。66 本の後に update-core → update-app → update-project の順）。

主な追加内容: 英字入力の拡充（大文字で始めると英単語として続けて打てる、変換中の英数キーで確定させずに英単語へ移れる、英語モード自体を入力ソースとして選べるようモード定義を修正）、テキスト加工が Chromium 系ブラウザ（Edge・Chrome など）で消える問題の修正、ケース循環（Ctrl+;／Ctrl+L）が確定済みの文節を巻き戻さないよう修正、文節をすべて確定した後に候補操作が効かなくなる問題の修正、シソーラスで潜った後に巻物の題箋の灯りが消えない問題の修正、macOS 27 の SDK がない環境でもビルドできるよう手書き認識まわりを調整。

### 候補まわりの大型拡充 (表示 2.372、v0.1.4-tuina.65)

update パッチ 3 本は、表示 2.37 から 2.372 までの累積差分に差し替わっています（適用方法は tuina.62 の節と同じ。66 本の後に update-core → update-app → update-project の順）。同梱 TSV は 9 ファイルに増えました（顔文字 `tuinazookey_kaomoji.tsv` と異体字・旧字体 `tuinazookey_variants.tsv` を追加）。

主な追加内容: 入力中テキストの退避・復帰（入力欄を離れても戻れば続きを編集でき、復帰した文は元の表記のまま再変換できる）、入力メニューのショートカット表示を Mac の標準方式に統一、計算・単位換算の候補（「12たす32」のような言葉での演算にも対応。単位は英米単位とメートル法の相互換算、尺貫法、温度の換算）、数字の表記バリエーション候補（漢数字・大字・ローマ数字）、顔文字の候補と絵文字ピッカーへの顔文字カテゴリの追加、異体字・旧字体の候補（國・學・神など。候補の中で色を変えて表示）、絵文字候補の並びの改善、校正チェックへの文体の混在（です・ます／だ・である）の検出の追加、選択範囲の文字数カウント（Ctrl+Shift+L、原稿用紙換算つき）、壊れたカーソル矩形を返すアプリ（Electron 系など）で付箋やパネルが画面の上に飛ぶ問題の修正。

### ジャンル辞書と候補の意味表示 (表示 2.483、v0.1.4-tuina.66)

update2 パッチ 3 本を追加で適用する (表示 2.372 までの状態に、update2-core → update2-app → update2-project の順)。同梱 TSV は 15 ファイルになりました (ジャンル辞書などを追加)。

主な追加内容: ジャンル辞書の同梱 (方相氏・追儺式、ついなちゃん、妖怪、民俗学、文化人類学の5冊。読みが一致するとヒント付きで候補に出し、予測変換でも優先して出します。なお妖怪辞書は、国際日本文化研究センター「怪異・妖怪伝承データベース」の利用確認が取れるまで、第7弾改訂前の収録内容です)、候補の意味表示 (Mac の辞書アプリと連携し、候補の横に意味のパネルを表示。クリックまたは F4 で辞書アプリが開きます)、巻物モニターへの「辞書」ボタンの追加、英字・ギリシャ文字の候補、ユーザー顔文字ファイル (顔文字.txt) の読み込み、学習・予測オフモード (配信モード)、単語登録での活用の選択 (五段・一段・サ変・カ変・形容詞)、テキスト加工の拡張、絵文字ピッカーの強化 (検索欄、履歴カテゴリ、付箋への直接挿入)、巻物モニターの効果音、チップスの横スクロール表示、Chromium 系ブラウザで Ctrl+K／Ctrl+Shift+K のキルを入力メニュー経由で効かせる対策、Pages でのキル・ヤンクの安定化、巻物のデフォルト位置が画面右下に落ちる問題の修正。

### 校正チェックの修正と改善 (表示 2.489、v0.1.4-tuina.67)

update3 パッチ 2 本 (app／project) を追加で適用する。

主な追加内容: 校正チェックの修正と改善 (特定のアプリで校正の指摘を出すたびにアプリが落ちる問題の修正、ら抜き言葉の活用形 (寝れた→寝られた等) への対応、旧字体・異体字で書かれた文 (寢れる等) への対応 (指摘は書かれた字形のまま出します)、付箋の中で打った文と指摘メモが二重に入る問題の修正、校正のミニ付箋をダブルクリックすると本体の付箋が開く機能の追加)。

### ポモドーロタイマーの追加 (表示 2.503、v0.1.4-tuina.68)

update4 パッチ 3 本を追加で適用する。

主な追加内容: ポモドーロタイマーの追加 (Ctrl+Shift+2 で開始／一時停止／再開、Ctrl+Shift+3 で停止。巻物の🍅ボタンと入力メニューからも操作可能。集中・休憩・長休憩の長さ、セット数、自動継続を設定で変更可能。区切りの合図は声ファイルを置くと声に切り替わり、知らせは巻物の表示に加えて設定で Mac の通知にも出せる)、付箋への送信・移動がブロックエディタ (Notion など) でも効くよう対応、ポモドーロ操作時に巻物を一時的に出して知らせを表示するラッチ表示、フラッシュ表示とチップスの文字位置の統一、入力メニューの整理、巻物の効果音とポモドーロの合図音の設定分離。

### AI 言い換え提案と校正の拡張 (表示 2.579、v0.1.4-tuina.69)

update5 パッチ 3 本を追加で適用する。

主な追加内容: AI 言い換え提案 (Mac 内蔵 AI で原文から遠い案から順に複数提示し、選んで置き換える。再変換の候補先頭の「書き換えする」からも起動) と「続きを書く」の追加、AI 思考中の打鍵音 (回転するついなちゃんと連動し、止まるのが完了の合図)、校正チェックの拡張 (さ入れ・い抜き・重ね言葉を追加し全140組)、付箋の Markdown 表示 (見出し・太字・斜体・打ち消し・チェックボックス)、自作パネルと絵文字ピッカーのキーボード操作の整備、ライブ変換の仕上げを手が止まってから行う調整、再変換の改善 (英数字混じりの語への対応、選択の事前照合)、AI バックエンドの初期値を Mac 内蔵 AI に変更、巻物の常時表示と中央固定の入力メニュー切り替え、巻物を巻くときの効果音の追加。

### 「もしかして」候補と順位調整 (表示 2.593、v0.1.4-tuina.70)

update6 パッチ 3 本を追加で適用する。

主な追加内容: 「もしかして」候補の追加 (打ち間違いを直した候補への印付けと、読みのバリエーションから正しい単語を探す第2段)、変換候補の順位調整 (5段階、候補ウィンドウに印、Ctrl+Shift+↑／↓ でその場調整)、意味パネルのキーボード操作 (Ctrl+F・→ で選択、Enter で辞書アプリ、Ctrl+B・← で戻る、↑・↓ でスクロール)、ユーザー辞書の優先表示の要素単位への拡張、ユーザー辞書のダブルクリック編集、内蔵追加辞書 (疳に障る・癇に障る・微に入り細を穿つ)、ダークモードでも巻物の文字が黒いままになる修正。

### 打鍵方式プリセット (表示 2.623、v0.1.4-tuina.71)

update7 パッチ 3 本を追加で適用する。

主な追加内容: 打鍵方式プリセット (TuinazooKey標準・Google日本語入力風・MS-IME風・Mac日本語入力風・ATOK風・かわせみ風・Copilot Keyboard風・Mozc風・純正AZIK風・ACT風・iWnn IME風・Ajax IME風・ddskk風の13種。各方式の説明文つき。「適用」ボタンで切り替え、適用前の組み合わせに戻すことも可能)、「もしかして」候補の副作用の修正と高速化 (文節の凍結で長い文の変換も高速化)、二重敬語の校正の拡充 (過去形・否定形なども判定)、校正メモの自動整理 (100行たまるごとに削除を確認)、英字で打った文の再変換 (自分のローマ字テーブルで読みを推定)、巻物の表示切り替えの応答の改善、AI 言い換えの進行表示を「思案中」に変更、設定のバックアップ (設定の転送) の説明を DISTRIBUTION.md に追加。

### 打鍵方式プリセットの拡充と方式別ローマ字テーブル (表示 2.647、v0.1.4-tuina.72)

update8 パッチ 3 本を追加で適用する。

主な追加内容: 打鍵方式プリセットの拡充 (ことえり風・EGBRIDGE風・VJE風・松茸風・azooKey風を追加し全18種に。プリセット選択の表示追随と、選んでいる途中で表示が戻ってしまう問題の修正も)、方式別ローマ字テーブルの実装 (ACT とベンダー9種の専用テーブルを内蔵し、プリセットに合わせて切り替え。「ん」の扱いは各方式の原典のエンジン挙動に準拠)、TUINAZIK をアプリに内蔵して入力方式から直接選択可能に (同梱テーブルも v6 に更新。設定画面に案内と切り替えボタンを追加)、ATOK風では文節の移動・伸縮のキー操作も ATOK 式に連動、候補ウィンドウと入力行の間隔を 12pt に拡大、ライブ変換オフ時に予測ウィンドウが入力中の文を覆う問題の修正、設定ウィンドウの大きさ可変とタブの選択表示の改善、ユーザ辞書ウィンドウの全面改善 (大きさ可変、上下の仕切りのドラッグ調整、両ブロックへのフィルター、並び替え、順位操作の一連の修正)。

## 公式の更新に追随するとき

新しいタグ (例: v0.1.5) が出たら、git checkout <新しいタグ> の後に git apply をやり直す。
パッチが当たらなくなっていたら、むーむーに言えば新しいタグ向けに直す。

## ライセンス

- azooKey-Desktop と AzooKeyKanaKanjiConverter は MIT ライセンス (改造・再配布可、著作権表示とライセンス文の同梱が条件)

- 同梱モデル zenz-v3.2-small は別ライセンス (HuggingFace 上は CC-BY-SA-4.0 表示)。配布する場合はクレジット表示を入れること

- 配布する場合は公式と誤認されない名前 (TuinazooKey) と、非公式の改造版である旨の明記を付ける

### 意味パネルの→キー設定とプリセット連動、Bundle ID の変更 (表示 2.650、v0.1.4-tuina.73)

update9 パッチ 3 本を追加で適用する。

主な追加内容: 意味パネルへ→キーで移動するかどうかを設定で選べるようにし (表示 2.648)、打鍵方式プリセットと連動させた (表示 2.649。TuinazooKey標準でのみ有効で、それ以外の方式では→キーが文節操作に専念)。あわせて Bundle ID を com.kisaragi-an.inputmethod.TuinazooKey に変更した (旧 ID dev.tuina.inputmethod.TuinazooKey が Apple 側で再登録できなくなったための移行。App Group も group.com.kisaragi-an.inputmethod.TuinazooKey に変更)。旧版から更新する場合は、設定・辞書・学習データの引き継ぎ手順が DISTRIBUTION.md の「旧版から更新する場合の注意」にあります。
