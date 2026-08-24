# C++17の対応状況

## 参照記事
- [C++17の新機能予定, 2014年11月](http://faithandbrave.hateblo.jp/entry/2014/11/25/145617)
- [C++17 progress update! (Oct 2015)](https://gist.github.com/StephanTLavavej/996c41f7d3732c968ede)
    - MicrosoftのStephan T. Lavavejによる投稿
- [What we added to the C++17 working draft](https://www.reddit.com/r/cpp/comments/48zp05/what_we_added_to_the_c17_working_draft/)
    - [Happy with C++17](http://jfbastien.github.io/papers/2016-02.html)
    - [Trip report: C++ meeting at Jacksonville - Jornadas using std::cpp](http://usingstdcpp.org/2016/03/05/trip-report-c-meeting-at-jacksonville/)
    - [Trip report: Winter ISO C++ standards meeting - Sutter's Mill](http://herbsutter.com/2016/03/11/trip-report-winter-iso-c-standards-meeting/)
- [C++ Defect Report Support in Clang](http://clang.llvm.org/cxx_dr_status.html)
- [libc++ C++1z Status](http://libcxx.llvm.org/cxx1z_status.html)
- [cplusplus/draftリポジトリのコミットログ](https://github.com/cplusplus/draft)
- [What the ISO C++ committee added to the C++17 working draft at the Oulu 2016 meeting](https://www.reddit.com/r/cpp/comments/4pmlpz/what_the_iso_c_committee_added_to_the_c17_working/?compact=true)
    - [C++17: will it be great or just ok?](https://codeplay.com/public/uploaded/filehost/0cbdaf_c++17post-oulu2016.pdf)
    - [Final features of C++17 - Meeting C++](https://meetingcpp.com/index.php/br/items/final-features-of-c17.html)
    - [Trip report: Summer ISO C++ standards meeting (Oulu) - Sutter's Mill](https://herbsutter.com/2016/06/30/trip-report-summer-iso-c-standards-meeting-oulu/)
    - [Red Hat at the ISO C++ Standards Meeting (June 2016, Oulu): Core Language](http://developerblog.redhat.com/2016/07/13/red-hat-iso-c-standards-meeting-june-2016-core-language/)
    - [Red Hat at the ISO C++ Standards Meeting (June 2016, Oulu): Library](http://developerblog.redhat.com/2016/07/18/red-hat-at-the-iso-c-standards-meeting-june-2016-oulu-library/)
- [What are the new features in C++17? - StackOverflow](https://stackoverflow.com/questions/38060436/what-are-the-new-features-in-c17)
- [Trip Report: C++ Standards Meeting in Issaquah, November 2016 - There's Waldo!](https://botondballo.wordpress.com/2016/11/25/trip-report-c-standards-meeting-in-issaquah-november-2016/)
    - [The view from Nov 2016 C++ Standard Meeting Issaquah](https://www.codeplay.com/portal/12-09-16-the-view-from-nov-2016-cpp-standard-meeting-issaquah)
    - [Trip Report: C++ Standards Meeting in Kona, February 2017](https://botondballo.wordpress.com/2017/03/27/trip-report-c-standards-meeting-in-kona-february-2017/)
    - [Trip report: Winter ISO C++ standards meeting (Kona), C++17 is complete - Sutter's Mill](https://herbsutter.com/2017/03/24/trip-report-winter-iso-c-standards-meeting-kona-c17-is-complete/)
- [C++1zの言語拡張まとめ - Faith and Brave - C++で遊ぼう](http://faithandbrave.hateblo.jp/entry/2017/02/02/121702)
- [C++17 is formally approved - Sutter's Mill](https://herbsutter.com/2017/09/06/c17-is-formally-approved/)


## Editor's Report
- [N4297 Editor's Report -- Working Draft, Standard for Programming Language C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4297.html)
- [N4432 Editor's Report -- Working Draft, Standard for Programming Language C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4432.html)
- [N4583 Editor's Report -- Working Draft, Standard for Programming Language C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/n4583.html)
- [N4593 Editor's Report -- Working Draft, Standard for Programming Language C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/n4593.html)
- [N4603 Editor's Report -- Committee Draft, Standard for Programming Language C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/n4603.html)
- [N4619 Editors' Report -- Working Draft, Standard for Programming Language C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/n4619.html)
- [N4661 Editors' Report -- Programming Languages -- C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/n4661.html)
- [N4688 Editor's Report](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/n4688.html)
- [N4714 Editor's Report](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/n4714.html)


## 言語機能で採択されたもの
[コンパイラの実装状況](http://cpprefjp.github.io/implementation-status.html#cpp1z)ページにまとめた

- [N4262](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4262.pdf) Wording for Forwarding References

## ライブラリで採択されたもの

| paper | 説明 | 対応状況(空 or 完了 or 対応しない) |
|-------|------|------|
| [N3911](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n3911.pdf) | `void_t` | 完了 |
| [N4089](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4089.pdf) | Safe conversions in `unique_ptr<T[]>`, revision 2 | 完了 |
| [N4169](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4169) | INVOKEコンセプトに従った関数呼び出しをする`invoke()`関数 | 完了 |
| [N4190](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4190.htm) | 非推奨になっていた`auto_ptr`, `random_shuffle`, 古い`<functional>`の機能を削除 | 完了 |
| [N4258](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4258.pdf) | 標準ライブラリの`noexcept`指定を整理 | 完了 |
| [N4259](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4259.pdf) | `std::uncaught_exceptions()` | 完了 |
| [N4277](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4277.html) | TriviallyCopyable `reference_wrapper` | 完了 |
| [N4279](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4279) | unique-key mapのインタフェース改善 | 完了 |
| [N4280](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4280) | コンテナの要素情報にアクセスする非メンバ関数版 | 完了 |
| [N4284](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4284) | 連続イテレータ | |
| [N4285](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4285) | 例外仕様と送出式の仕様を整理 | |
| [N4387](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4387) | `pair`と`tuple`を改善 | 完了 |
| [N4389](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4389) | `bool_constant` | 完了 |
| [N4508](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4508.html) | `shared_mutex` | 完了 |
| [N4366](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4366) | `unique_ptr`のテンプレート代入演算子にSFINAEルールが不足していたので追加 | 完了 |
| [N4510](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4510) | 標準コンテナに不完全型の最小サポートを追加 | 完了 |
| [P0004R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0004r1.html) | 非推奨だったiostreamsのエイリアスを削除 | |
| [P0006R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0006r0.html) | 値を返す型特性クラスの`constexpr`変数テンプレート版 | 完了 |
| [P0092R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0092r1.html) | `<chrono>`の`duration`と`time_point`に対する丸め演算関数 `floor()`, `ceil()`, `round()`。 および`duration`に対する絶対値関数 `abs()` | 完了 |
| [P0007R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0007r1.html) | オブジェクトを`const`にする`as_const()`関数 | 完了 |
| [P0156R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0156r2.html) | `lock_guard`の可変引数版として`scoped_lock`を新設 | 完了 |
| [P0074R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0074r0.html) | `owner_less`で任意の要素型を持つ`shared_ptr`同士を比較できるようにする | 完了 |
| [P0013R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0013r1.html) | コンパイル時条件の論理演算を行う型特性 `conjunction`, `disjunction`, `negation`を追加 | 完了 |
| [P0024R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0024r2.html) | Parallelism TS | 完了<br/> サンプルコードはコンパイラが実装したら適時足す |
| [P0226R1](http://isocpp.org/files/papers/P0226R1.pdf) | 数学の特殊関数 | 完了 |
| [P0220R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0220r1.html) | `any` | 完了 |
| [P0220R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0220r1.html) | `optional` | 完了 |
| [P0220R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0220r1.html) | `string_view` | 完了 |
| [P0220R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0220r1.html) | メモリプール | 完了 |
| [P0220R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0220r1.html) | 検索アルゴリズム | 完了 |
| [P0220R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0220r1.html) | サンプリングアルゴリズム | 完了 |
| [P0220R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0220r1.html) | タプルを展開して関数呼び出しする`apply`関数 | 完了 |
| [P0218R1](http://isocpp.org/files/papers/P0218r1.html) | Filesystem TS | 完了 |
| [P0033R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0033r1.html) | `shared_from_this`の指す先が書き換わらないことを規定 | 完了 |
| [P0005R4](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0005r4.html) | `not_fn` | 完了 |
| [P0152R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0152r1.html) | `constexpr atomic<T>::is_always_lock_free` | 完了 |
| [P0185R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0185r1.html) | swap可能かを判定する型特性クラス | 完了 |
| [P0253R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0253r1.pdf) | 検索アルゴリズムインタフェースの設計ミスを修正 | 完了 |
| [P0025R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0025r0.html) | 値を範囲内に収める`clamp()`関数 | 完了 |
| [P0154R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0154r1.html) | false sharingとtrue sharingを制御する定数 | 完了 |
| [P0030R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0030r1.pdf) | `std::hypot()`関数に3引数版のオーバーロードを追加 | 完了 |
| [P0031R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0031r0.html) | `reverse_iterator`, `move_iterator`, `array`の変更操作とランダムアクセスに`constexpr`を追加 | 完了 |
| [P0272R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0272r1.html) | `basic_string`の非`const`版`data()`メンバ関数 | 完了 |
| [P0077R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0077r2.html) | `is_callable`と`is_nothrow_callable` | 完了 |
| [P0063R3](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0063r3.html) | Cの参照をC99からC11に変更 | 完了 |
| [P0175R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0175r1.html) | C互換ライブラリの概要を記載する | 完了 |
| [P0088R3](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0088r3.html) | `variant` | 完了 |
| [P0307R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0307r2.pdf) | `optional`の`>=`比較 | 完了 |
| [P0393R3](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0393r3.html) | `variant`の`>=`比較 | 完了 |
| [P0032R3](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0032r3.pdf) | `variant`と`any`と`optional`を一様のインタフェースにする | 完了 |
| [P0067R5](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0067r5.html) | ロケール依存なし、フォーマット解析なしの高速な文字列・数値変換 | 完了 |
| [P0254R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0254r2.pdf) | `basic_string`側に`basic_string_view`をパラメータとして受け取るオーバーロードを追加 | 完了 |
| [P0258R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0258r2.html) | `has_unique_object_representations`型特性 | 完了 |
| [P0040R3](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0040r3.html) | 未初期化メモリのアルゴリズムと、デストラクタ呼び出しの関数 | 完了 |
| [P0084R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0084r2.pdf) | `emplace_front()`と`emplace_back()`の戻り値として追加した要素への参照を返す | 完了 |
| [P0302R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0302r1.html) | `std::function`のアロケータサポートを削除 | 完了 |
| [P0083R3](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0083r3.pdf) | 連想コンテナのsplice | 完了 |
| [P0163R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0163r0.html) | `shared_ptr::weak_type` | 完了 |
| [P0209R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0209r2.pdf) | タプルから`T`型オブジェクトを構築する`make_from_tuple()`関数 | 完了 |
| [P0295R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0295r0.pdf) | `gcd()`と`lcm()` | 完了 |
| [P0174R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0174r2.html) | `std::iterator`を非推奨化 | 完了 |
| [P0174R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0174r2.html) | `std::allocator<void>`の特殊化を非推奨化 | 完了 |
| [P0174R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0174r2.html) | `std::allocator`の以下のメンバを非推奨化。`size_type`, `difference_type`, `pointer`, `const_pointer`, `reference`, `const_reference`, `rebind`, `address()`, `allocate()`メンバ関数の`hint`パラメータ, `max_size()`, `construct()`, `destroy()` | 完了 |
| [P0174R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0174r2.html) | `std::raw_storage_iterator`を非推奨 | 完了 |
| [P0174R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0174r2.html) | `get_temporary_buffer()`、`return_temporary_buffer()`を非推奨化 | 完了 |
| [P0174R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0174r2.html) | `is_literal_type`を非推奨化 | 完了 |
| [P0337R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0337r0.html) | `polymorphic_allocator`の代入演算子を`delete`定義 | 完了 |
| [P0358R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0358r1.html) | `not_fn`の仕様整理 | 完了 |
| [P0219R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0219r1.html) | パス同士の関係演算 | 完了 |
| [P0392R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0392r0.pdf) | `path`クラスによる`string_view`のアダプト | 完了 |
| [P0394R4](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0394r4.html) | 並列アルゴリズムでの`terminate()`のハンドリング | 完了 |
| [P0336R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0336r1.pdf) | 並列アルゴリズムの実行ポリシーを名称変更 | 完了 |
| [P0371R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0371r1.html) | `memory_order_consume`を一時的に非推奨化 | 完了 |
| [P0346R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0346r1.pdf) | 乱数ライブラリの言葉づかいを変更。 UniformRandomNumberGenerator を UniformRandomBitGenerator に変更。URNGをURBGに変更 | 完了 |
| [P0180R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0180r2.html) | `std[0-9]+`名前空間を将来のために予約 | 完了 |
| [P0426R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0426r0.html) | `char_traits`の`constexpr`対応 | 完了 |
| [P0403R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0403r0.html) | `basic_string_view`のリテラル | 完了 |
| [P0505R0](http://wg21.link/p0505r0) | Chronoライブラリ `duration`クラスと`time_point`クラスの変更操作を`constexpr`対応 | 完了 |
| [P0418R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0418r1.html) | atomicメモリオーダーの調整 | |
| [P0508R0](http://wg21.link/p0508r0) | `node_handle`の構造化束縛対応 | 完了 |
| [P0414R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0414r1.html), [P0497R0](http://wg21.link/p0497) | `shared_ptr`の配列対応 | 完了 |
| [P0504R0](http://wg21.link/p0504r0) | `in_place`タグの見直し | 完了 |
| [P0510R0](http://wg21.link/p0510r0) | `variant`のテンプレート引数に指定する型として、参照、不完全型、配列を許可しない。および空の`variant`を許可しない | 完了 |
| [P0509R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0509r1.pdf) | 例外ハンドリングの制限を更新 | |
| [P0502R0](http://wg21.link/p0502r0) | 並列アルゴリズムからの例外脱出の処理を更新 | 完了 |
| [P0503R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0503r0.html) | "literal type"の使い方を正す | |
| [P0521R0](http://wg21.link/p0521r0) | `shared_ptr::use_count()`の仕様を明確化。デバッグでしか使用しない`shared_ptr::unique()`メンバ関数を非推奨化 | 完了 |
| [P0513R0](http://wg21.link/p0513r0) | `hash`の特殊化をやめて、文章仕様としてハッシュ化できる条件を記載 | |
| [P0517R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0517r0.html) | `future_error`のオブジェクトを作れるようにする | 完了 |
| [P0435R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0435r1.pdf) | `common_type`の問題を修正 | 完了|
| [P0298R3](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0298r3.pdf) | `std::byte`型を追加 | 完了 |
| [P0317R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0317r1.html) | Directory entry caching for filesystem | 完了 |
| [P0492R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0492r2.html) | Proposed resolution of C++17 National Body comments for filesystems | 完了 |
| [P0430R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0430r2.pdf) | File system library on non-POSIX-like operating systems | 完了 |
| [P0452R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0452r1.html) | Unifying `<numeric>` parallel algorithms | 完了 |
| [P0518R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0518r1.html) | Allowing copies as arguments to function objects given to parallel algorithms | 完了 |
| [P0523R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0523r1.html) | Complexity of parallel algorithms | 完了 |
| [P0574R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0574r1.html) | Algorithm complexity constraints and parallel overloads | 完了 |
| [P0467R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0467r2.html) | Iterator concerns for parallel algorithms | 完了 |
| [P0623R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0623r0.html) | Final C++17 parallel algorithms fixes | 完了 |
| [P0604R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0604r0.html) | Resolving GB 55, US 84, US 85, US 86 | 完了 |
| [P0607R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0607r0.html) | inline variables for the standard library | 完了 |
| [P0618R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0618r0.html) | Deprecating `<codecvt>` | 完了 |
| [P0599R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0599r1.pdf) | `noexcept` for `hash` functions | |
| [P0433R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0433r2.html) | Integrating template deduction for class templates into the standard library | 完了 |
| [P0558R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0558r1.pdf) | Resolving `atomic<T>` named base class inconsistencies | 完了 |
| [P0548R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0548r1.pdf) | `common_type` and `duration` | 完了 |


## 採択されたCore Issue

| CWG DR | 説明 | 対応状況(空 or 完了 or 対応しない) |
|--------|------|------------------------------------|
| [1274][cwg1274] | Common nonterminal for expression and braced-init-list | |
| [1391][cwg1391] | Conversions to parameter types with non-deduced template arguments | |
| [1722][cwg1722] | `noexcept`付きのラムダ式から変換する関数ポインタに`noexcept`を付加する | [完了](https://github.com/cpprefjp/site/commit/4f5907fe48a808306b0b4ffde6ab9c0436a7341e) |
| [1847][cwg1847] | Clarifying compatibility during partial ordering | |
| [1863][cwg1863] | Requirements on thrown object type to support `std::current_exception()` | |
| [1949][cwg1949] | "sequenced after" instead of "sequenced before" | |
| [1975][cwg1975] | Permissible declarations for exception-specifications | |
| [1981][cwg1981] | Implicit contextual conversions and `explicit` | |
| [1990][cwg1990] | Ambiguity due to optional decl-specifier-seq | |
| [2000][cwg2000] | header-name outside `#include` directive | |
| [2004][cwg2004] | Unions with mutable members in constant expressions | |
| [2006][cwg2006] | Cv-qualified `void` types | |
| [2015][cwg2015] | odr-use of deleted virtual functions | |
| [2016][cwg2016] | Confusing wording in description of conversion function | |
| [2019][cwg2019] | Member references omitted from description of storage duration | |
| [2024][cwg2024] | Dependent types and unexpanded parameter packs | |
| [2026][cwg2026] | Zero-initialization and `constexpr` | |
| [2027][cwg2027] | Unclear requirements for multiple alignas specifiers | |
| [2031][cwg2031] | Missing incompatibility for `&&` | |
| [2052][cwg2052] | Template argument deduction vs overloaded operators | |
| [2075][cwg2075] | Passing short initializer lists to array reference parameters | |
| [2101][cwg2101] | Incorrect description of type- and value-dependence | |
| [2120][cwg2120] | Array as first non-static data member in standard-layout class | |
| [1734][cwg1734] | Nontrivial deleted copy functions | |
| [1895][cwg1895] | Deleted conversions in conditional operator operands | |
| [1930][cwg1930] | init-declarator-list vs member-declarator-list | |
| [1932][cwg1932] | Bit-field results of conditional operators (no changes, resolved by 1895) | |
| [1955][cwg1955] | `#elif` with invalid controlling expression | |
| [2001][cwg2001] | non-directive is underspecified | |
| [2008][cwg2008] | Default template-arguments underspecified | |
| [2017][cwg2017] | Flowing off end is not equivalent to no-expression return (with normative correction, see below) | |
| [2082][cwg2082] | Referring to parameters in unevaluated operands of default arguments | |
| [2084][cwg2084] | NSDMIs and deleted union default constructors | |
| [2093][cwg2093] | Qualification conversion for pointer-to-member handler matching | |
| [2099][cwg2099] | Inferring the bound of an array static data member | |
| [2124][cwg2124] | Signature of constructor template | |
| [2130][cwg2130] | Over-aligned types in new-expressions | |
| [2157][cwg2157] | Further disambiguation of enumeration elaborated-type-specifier | |
| [212][cwg212]   | Implicit instantiation is not described clearly enough | |
| [238][cwg238]   | Precision and accuracy constraints on floating point | |
| [242][cwg242]   | Interpretation of old-style casts | |
| [1284][cwg1284] | Should the lifetime of an array be independent of that of its elements? | |
| [1315][cwg1315] | Restrictions on non-type template arguments in partial specializations | |
| [1496][cwg1496] | Triviality with deleted and missing default constructors | |
| [1638][cwg1638] | Declaring an explicit specialization of a scoped enumeration | |
| [1872][cwg1872] | Instantiations of constexpr templates that cannot appear in constant expressions | |
| [1992][cwg1992] | `new (std::nothrow) int[N]` can throw | |
| [2012][cwg2012] | Lifetime of references | |
| [2032][cwg2032] | 変数テンプレートのデフォルトテンプレート引数 | 完了 |
| [2033][cwg2033] | Redundant restriction on partial specialization argument | |
| [2038][cwg2038] | `auto`の波括弧初期化による型推論規則について、C++14との非互換をドキュメント化 | 完了 |
| [2039][cwg2039] | Constant conversions to `bool` | |
| [2040][cwg2040] | trailing-return-type no longer ambiguous | |
| [2041][cwg2041] | Namespace for explicit class template specialization | |
| [2044][cwg2044] | `decltype(auto)` and `void` | |
| [2047][cwg2047] | Coordinating “throws anything” specifications | |
| [2061][cwg2061] | Inline namespace after simplifications | |
| [2063][cwg2063] | Type/nontype hiding in class scope | |
| [2064][cwg2064] | Conflicting specifications for dependent decltype-specifiers | |
| [2066][cwg2066] | Does type-dependent imply value-dependent? (no changes, resolved by 2109) | |
| [2068][cwg2068] | When can/must a defaulted virtual destructor be defined? | |
| [2069][cwg2069] | Do destructors have names? | |
| [2071][cwg2071] | `typedef` with no declarator | |
| [2079][cwg2079] | `[[` appearing in a balanced-token-seq | |
| [2085][cwg2085] | Invalid example of adding special member function via default argument | |
| [2095][cwg2095] | Capturing rvalue references to functions by copy | |
| [2096][cwg2096] | Constraints on literal unions | |
| [2098][cwg2098] | Is `uncaught_exceptions()` per-thread? | 完了 |
| [2104][cwg2104] | Internal-linkage constexpr references and ODR requirements | |
| [2106][cwg2106] | Unclear restrictions on use of function-type template arguments | |
| [2107][cwg2107] | Lifetime of temporaries for default arguments in array copying | |
| [2109][cwg2109] | Value dependence underspecified | |
| [2113][cwg2113] | Incomplete specification of types for declarators | |
| [2122][cwg2122] | Glvalues of `void` type | |
| [2129][cwg2129] | Non-object prvalues and constant expressions | |
| [2140][cwg2140] | Lvalue-to-rvalue conversion of `std::nullptr_t` | |
| [2141][cwg2141] | Ambiguity in new-expression with elaborated-type-specifier | |
| [2146][cwg2146] | Scalar object vs memory location in definition of “unsequenced” | |
| [2147][cwg2147] | Initializer-list arguments and pack deduction | |
| [2153][cwg2153] | pure-specifier in friend declaration | |
| [2154][cwg2154] | Ambiguity of pure-specifier | |
| [2156][cwg2156] | Definition of enumeration declared by using-declaration | |
| [2163][cwg2163] | Labels in constexpr functions | |
| [2167][cwg2167] | Non-member references with lifetimes within the current evaluation | |
| [2175][cwg2175] | Ambiguity with attribute in conversion operator declaration | |
| [2176][cwg2176] | Destroying the returned object when a destructor throws | |
| [2180][cwg2180] | Virtual bases in destructors and defaulted assignment operators | |
| [1861][cwg1861] | Values of a bit-field | |
| [2022][cwg2022] | Copy elision in constant expressions (example updated to match P0135R1) | |
| [2076][cwg2076] | List-initialization of arguments for constructor parameters | |
| [2091][cwg2091] | Deducing reference non-type template arguments | |
| [2137][cwg2137] | List-initialization from object of same type | |
| [2145][cwg2145] | Parenthesized declarator in function definition | |
| [2171][cwg2171] | Triviality of copy constructor with less-qualified parameter | |
| [1395][cwg1395] | Partial ordering of variadic templates reconsidered | |
| [1825][cwg1825] | Partial ordering between variadic and non-variadic function templates (no changes, resolved by 1395) | |
| [1961][cwg1961] | Potentially-concurrent actions within a signal handler | |
| [2143][cwg2143] | Value-dependency via injected-class-name | |
| [2155][cwg2155] | Defining classes and enumerations via using-declarations | |
| [2271][cwg2271] | Aliasing this | |
| [2100][cwg2100] | Value-dependent address of static data member of class template | |
| [2094][cwg2094] | Trivial copy/move constructor for class with volatile member | |
| [1677][cwg1677] | Constant initialization via aggregate initialization | |
| [1860][cwg1866] | What is a "direct member?" | |
| [2174][cwg2174] | Unclear rules for friend definitions in templates | |
| [2205][cwg2205] | Restrictions on use of alignas | |
| [2218][cwg2218] | Ambiguity and namespace aliases | |
| [2201][cwg2201] | Cv-qualification of array types | |
| [2206][cwg2206] | Composite type of object and function pointers | |
| [2214][cwg2214] | Missing requirement on representation of integer values | |
| [2220][cwg2220] | Hiding index variable in range-based for | |
| [2224][cwg2224] | Member subobjects and base-class casts | |
| [2259][cwg2259] | Unclear context describing ambiguity | |
| [2262][cwg2262] | Attributes for asm-definition | |
| [426][cwg426]   | Identically-named variables, one internally and one externally linked, allowed? | |
| [727][cwg727]   | In-class explicit specializations | |
| [1622][cwg1622] | Empty aggregate initializer for union (no changes, resolved by 2272) | |
| [1710][cwg1710] | Missing template keyword in class-or-decltype | |
| [2196][cwg2196] | Zero-initialization with virtual base classes | |
| [2198][cwg2198] | Linkage of enumerators | |
| [2211][cwg2211] | Hiding by lambda captures and parameters | |
| [2247][cwg2247] | Lambda capture and variable argument list | |
| [2248][cwg2248] | Problems with sized delete | |
| [2251][cwg2251] | Unreachable enumeration list-initialization | |
| [2268][cwg2268] | Unions with mutable members in constant expressions revisited | |
| [2272][cwg2272] | Implicit initialization of aggregate members of reference type | |
| [2276][cwg2276] | Dependent noexcept and function type-dependence | |
| [P0612R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0612r0.html) | NB comment CH 2: volatile | |
| [P0613R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0613r0.html) | NB comment GB15: Resolution of Core Issue 2011 | |
| [P0615R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0615r0.html) | Renaming for structured bindings | 完了 |
| [P0620R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0620r0.html) | Drafting for class template argument deduction issues | 完了 |
| [P0270R3](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0270r3.html) | Removing C dependencies from signal handler wording | |
| [P0250R3](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0250r3.html) | Wording improvements for initialization and thread ids | |
| | `__cplusplus`マクロの値を`201402L`から`201703L`に更新 | 完了 |
| コミット[8baa18c](https://github.com/cplusplus/draft/commit/8baa18cbbf33a9b73711638b13a4960e15179c6d) | ECMAScript商標の謝辞を追加 | |
| コミット[42c5a2c](https://github.com/cplusplus/draft/commit/42c5a2ce36d7403ca37cb8b038aa37065c353ba4) | 基準となるLIA-1とIEEE 754の参照を追加 | |

C++17の規格書には入らないが、実際にはC++17に含まれる変更：

| CWG DR | 説明 | 対応状況(空 or 完了 or 対応しない) |
|--------|------|------------------------------------|
| [2253][cwg2253] | Unnamed bit-fields and zero-initialization | |
| [1523][cwg1523] | Point of declaration in range-based for | |
| [1704][cwg1704] | Type checking in explicit instantiation of variable templates | |
| [1728][cwg1728] | Type of an explicit instantiation of a variable template (no changes, resolved by 1704) | |
| [1836][cwg1836] | Use of class type being defined in trailing-return-type | |
| [2273][cwg2273] | Inheriting constructors vs implicit default constructor | |
| [2277][cwg2277] | Ambiguity inheriting constructors with default arguments (no changes, resolved by 2273) | |
| [2287][cwg2287] | Pointer-interconvertibility in non-standard-layout unions | |
| [2290][cwg2290] | Unclear specification for overload resolution and deleted special member functions | |
| [P0702R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0702r1.html) | Language support for constructor template argument deduction | 完了 |
| [P0727R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0727r0.html) | Temporary objects vs temporary expressions | |
| [2342][cwg2342] | Reference reinterpret_cast and pointer-interconvertibility | |
| [1862][cwg1862] | Determining "corresponding members" for friendship | |
| [2177][cwg2177] | Placement operator delete and parameter copies | |
| [2305][cwg2305] | Explicit instantiation of constexpr or inline variable template | |
| [2307][cwg2307] | Unclear definition of "equivalent to a nontype template parameter" | |
| [2313][cwg2313] | Redeclaration of structured binding reference variables | |
| [2315][cwg2315] | What is the "corresponding special member" of a variant member? | |
| [2338][cwg2338] | Undefined behavior converting to short enums with fixed underlying types | |

[cwg212]: http://wg21.cmeerw.net/cwg/issue212
[cwg238]: http://wg21.cmeerw.net/cwg/issue238
[cwg242]: http://wg21.cmeerw.net/cwg/issue242
[cwg426]: http://wg21.cmeerw.net/cwg/issue426
[cwg727]: http://wg21.cmeerw.net/cwg/issue727
[cwg1274]: http://wg21.cmeerw.net/cwg/issue1274
[cwg1284]: http://wg21.cmeerw.net/cwg/issue1284
[cwg1315]: http://wg21.cmeerw.net/cwg/issue1315
[cwg1343]: http://wg21.cmeerw.net/cwg/issue1343
[cwg1391]: http://wg21.cmeerw.net/cwg/issue1391
[cwg1395]: http://wg21.cmeerw.net/cwg/issue1395
[cwg1496]: http://wg21.cmeerw.net/cwg/issue1496
[cwg1622]: http://wg21.cmeerw.net/cwg/issue1622
[cwg1638]: http://wg21.cmeerw.net/cwg/issue1638
[cwg1677]: http://wg21.cmeerw.net/cwg/issue1677
[cwg1710]: http://wg21.cmeerw.net/cwg/issue1710
[cwg1722]: http://wg21.cmeerw.net/cwg/issue1722
[cwg1734]: http://wg21.cmeerw.net/cwg/issue1734
[cwg1825]: http://wg21.cmeerw.net/cwg/issue1825
[cwg1847]: http://wg21.cmeerw.net/cwg/issue1847
[cwg1861]: http://wg21.cmeerw.net/cwg/issue1861
[cwg1863]: http://wg21.cmeerw.net/cwg/issue1863
[cwg1866]: http://wg21.cmeerw.net/cwg/issue1866
[cwg1872]: http://wg21.cmeerw.net/cwg/issue1872
[cwg1895]: http://wg21.cmeerw.net/cwg/issue1895
[cwg1930]: http://wg21.cmeerw.net/cwg/issue1930
[cwg1932]: http://wg21.cmeerw.net/cwg/issue1932
[cwg1949]: http://wg21.cmeerw.net/cwg/issue1949
[cwg1955]: http://wg21.cmeerw.net/cwg/issue1955
[cwg1961]: http://wg21.cmeerw.net/cwg/issue1961
[cwg1975]: http://wg21.cmeerw.net/cwg/issue1975
[cwg1981]: http://wg21.cmeerw.net/cwg/issue1981
[cwg1990]: http://wg21.cmeerw.net/cwg/issue1990
[cwg1992]: http://wg21.cmeerw.net/cwg/issue1992
[cwg2000]: http://wg21.cmeerw.net/cwg/issue2000
[cwg2001]: http://wg21.cmeerw.net/cwg/issue2001
[cwg2004]: http://wg21.cmeerw.net/cwg/issue2004
[cwg2006]: http://wg21.cmeerw.net/cwg/issue2006
[cwg2008]: http://wg21.cmeerw.net/cwg/issue2008
[cwg2012]: http://wg21.cmeerw.net/cwg/issue2012
[cwg2015]: http://wg21.cmeerw.net/cwg/issue2015
[cwg2016]: http://wg21.cmeerw.net/cwg/issue2016
[cwg2017]: http://wg21.cmeerw.net/cwg/issue2017
[cwg2019]: http://wg21.cmeerw.net/cwg/issue2019
[cwg2022]: http://wg21.cmeerw.net/cwg/issue2022
[cwg2024]: http://wg21.cmeerw.net/cwg/issue2024
[cwg2026]: http://wg21.cmeerw.net/cwg/issue2026
[cwg2027]: http://wg21.cmeerw.net/cwg/issue2027
[cwg2031]: http://wg21.cmeerw.net/cwg/issue2031
[cwg2032]: http://wg21.cmeerw.net/cwg/issue2032
[cwg2033]: http://wg21.cmeerw.net/cwg/issue2033
[cwg2038]: http://wg21.cmeerw.net/cwg/issue2038
[cwg2039]: http://wg21.cmeerw.net/cwg/issue2039
[cwg2040]: http://wg21.cmeerw.net/cwg/issue2040
[cwg2041]: http://wg21.cmeerw.net/cwg/issue2041
[cwg2044]: http://wg21.cmeerw.net/cwg/issue2044
[cwg2047]: http://wg21.cmeerw.net/cwg/issue2047
[cwg2052]: http://wg21.cmeerw.net/cwg/issue2052
[cwg2061]: http://wg21.cmeerw.net/cwg/issue2061
[cwg2063]: http://wg21.cmeerw.net/cwg/issue2063
[cwg2064]: http://wg21.cmeerw.net/cwg/issue2064
[cwg2066]: http://wg21.cmeerw.net/cwg/issue2066
[cwg2068]: http://wg21.cmeerw.net/cwg/issue2068
[cwg2069]: http://wg21.cmeerw.net/cwg/issue2069
[cwg2071]: http://wg21.cmeerw.net/cwg/issue2071
[cwg2075]: http://wg21.cmeerw.net/cwg/issue2075
[cwg2076]: http://wg21.cmeerw.net/cwg/issue2076
[cwg2079]: http://wg21.cmeerw.net/cwg/issue2079
[cwg2082]: http://wg21.cmeerw.net/cwg/issue2082
[cwg2084]: http://wg21.cmeerw.net/cwg/issue2084
[cwg2085]: http://wg21.cmeerw.net/cwg/issue2085
[cwg2091]: http://wg21.cmeerw.net/cwg/issue2091
[cwg2093]: http://wg21.cmeerw.net/cwg/issue2093
[cwg2094]: http://wg21.cmeerw.net/cwg/issue2094
[cwg2095]: http://wg21.cmeerw.net/cwg/issue2095
[cwg2096]: http://wg21.cmeerw.net/cwg/issue2096
[cwg2098]: http://wg21.cmeerw.net/cwg/issue2098
[cwg2099]: http://wg21.cmeerw.net/cwg/issue2099
[cwg2100]: http://wg21.cmeerw.net/cwg/issue2100
[cwg2101]: http://wg21.cmeerw.net/cwg/issue2101
[cwg2104]: http://wg21.cmeerw.net/cwg/issue2104
[cwg2106]: http://wg21.cmeerw.net/cwg/issue2106
[cwg2107]: http://wg21.cmeerw.net/cwg/issue2107
[cwg2109]: http://wg21.cmeerw.net/cwg/issue2109
[cwg2113]: http://wg21.cmeerw.net/cwg/issue2113
[cwg2120]: http://wg21.cmeerw.net/cwg/issue2120
[cwg2122]: http://wg21.cmeerw.net/cwg/issue2122
[cwg2124]: http://wg21.cmeerw.net/cwg/issue2124
[cwg2129]: http://wg21.cmeerw.net/cwg/issue2129
[cwg2130]: http://wg21.cmeerw.net/cwg/issue2130
[cwg2137]: http://wg21.cmeerw.net/cwg/issue2137
[cwg2140]: http://wg21.cmeerw.net/cwg/issue2140
[cwg2141]: http://wg21.cmeerw.net/cwg/issue2141
[cwg2143]: http://wg21.cmeerw.net/cwg/issue2143
[cwg2145]: http://wg21.cmeerw.net/cwg/issue2145
[cwg2146]: http://wg21.cmeerw.net/cwg/issue2146
[cwg2147]: http://wg21.cmeerw.net/cwg/issue2147
[cwg2153]: http://wg21.cmeerw.net/cwg/issue2153
[cwg2154]: http://wg21.cmeerw.net/cwg/issue2154
[cwg2155]: http://wg21.cmeerw.net/cwg/issue2155
[cwg2156]: http://wg21.cmeerw.net/cwg/issue2156
[cwg2157]: http://wg21.cmeerw.net/cwg/issue2157
[cwg2163]: http://wg21.cmeerw.net/cwg/issue2163
[cwg2167]: http://wg21.cmeerw.net/cwg/issue2167
[cwg2171]: http://wg21.cmeerw.net/cwg/issue2171
[cwg2174]: http://wg21.cmeerw.net/cwg/issue2174
[cwg2175]: http://wg21.cmeerw.net/cwg/issue2175
[cwg2176]: http://wg21.cmeerw.net/cwg/issue2176
[cwg2180]: http://wg21.cmeerw.net/cwg/issue2180
[cwg2196]: http://wg21.cmeerw.net/cwg/issue2196
[cwg2198]: http://wg21.cmeerw.net/cwg/issue2198
[cwg2201]: http://wg21.cmeerw.net/cwg/issue2201
[cwg2205]: http://wg21.cmeerw.net/cwg/issue2205
[cwg2206]: http://wg21.cmeerw.net/cwg/issue2206
[cwg2211]: http://wg21.cmeerw.net/cwg/issue2211
[cwg2214]: http://wg21.cmeerw.net/cwg/issue2214
[cwg2218]: http://wg21.cmeerw.net/cwg/issue2218
[cwg2220]: http://wg21.cmeerw.net/cwg/issue2220
[cwg2224]: http://wg21.cmeerw.net/cwg/issue2224
[cwg2247]: http://wg21.cmeerw.net/cwg/issue2247
[cwg2248]: http://wg21.cmeerw.net/cwg/issue2248
[cwg2251]: http://wg21.cmeerw.net/cwg/issue2251
[cwg2259]: http://wg21.cmeerw.net/cwg/issue2259
[cwg2262]: http://wg21.cmeerw.net/cwg/issue2262
[cwg2268]: http://wg21.cmeerw.net/cwg/issue2268
[cwg2271]: http://wg21.cmeerw.net/cwg/issue2271
[cwg2272]: http://wg21.cmeerw.net/cwg/issue2272
[cwg2276]: http://wg21.cmeerw.net/cwg/issue2276
[cwg2253]: http://wg21.cmeerw.net/cwg/issue2253
[cwg1523]: http://wg21.cmeerw.net/cwg/issue1523
[cwg1704]: http://wg21.cmeerw.net/cwg/issue1704
[cwg1728]: http://wg21.cmeerw.net/cwg/issue1728
[cwg1836]: http://wg21.cmeerw.net/cwg/issue1836
[cwg2273]: http://wg21.cmeerw.net/cwg/issue2273
[cwg2277]: http://wg21.cmeerw.net/cwg/issue2277
[cwg2287]: http://wg21.cmeerw.net/cwg/issue2287
[cwg2290]: http://wg21.cmeerw.net/cwg/issue2290
[cwg2342]: http://wg21.cmeerw.net/cwg/issue2342
[cwg1862]: http://wg21.cmeerw.net/cwg/issue1862
[cwg2177]: http://wg21.cmeerw.net/cwg/issue2177
[cwg2305]: http://wg21.cmeerw.net/cwg/issue2305
[cwg2307]: http://wg21.cmeerw.net/cwg/issue2307
[cwg2313]: http://wg21.cmeerw.net/cwg/issue2313
[cwg2315]: http://wg21.cmeerw.net/cwg/issue2315
[cwg2338]: http://wg21.cmeerw.net/cwg/issue2338


## 採択されたLibrary Issue

| LWG DR | 説明 | 対応状況(空 or 完了 or 対応しない) |
|--------|------|------------------------------------|
| [1169][lwg1169] | `num_get` not fully compatible with `strto*` | 完了: `num_get`の`get`/`do_get`ページを新規作成し、`strtoll`/`strtoull`/`strtof`等に整合する解析仕様・範囲外の格納値を反映（クラスページからリンク） |
| [2072][lwg2072] | Unclear wording about capacity of temporary buffers | 完了: `get_temporary_buffer`が要求どおりの容量を返すとは限らない旨は本文・参照とも反映済み |
| [2101][lwg2101] | Some transformation types can produce impossible types | 完了: `add_lvalue_reference`/`add_rvalue_reference`/`add_pointer`が参照可能でない型で不適格な型を生成しないよう整理（各ページの効果・参照に反映） |
| [2111][lwg2111] | Which unexpected/terminate handler is called from the exception handling runtime? | 完了: 例外がアクティブな状態でハンドラが変更された場合どのハンドラが呼ばれるかは未規定、と`terminate`ページの備考・参照に反映（`unexpected`機構はC++17で削除済み） |
| [2119][lwg2119] | Missing hash specializations for extended integer types | 完了: 拡張整数型を含む全整数型に特殊化がある旨を`hash`ページの表・参照に追記 |
| [2127][lwg2127] | Move-construction with `raw_storage_iterator` | 完了: `raw_storage_iterator::operator=`にムーブ代入(2)を追記 |
| [2133][lwg2133] | Attitude to overloaded comma for iterators | 対応しない: アルゴリズムの等価コード中でユーザー定義のカンマ演算子を呼ばないための内部的な字句修正（`(void)`キャスト）で、観測可能なAPI/挙動の変更ではない |
| [2156][lwg2156] | 非順序連想コンテナの`reserve(n)`がn-1個の要素を予約してしまう | 完了 |
| [2218][lwg2218] | Unclear how containers use `allocator_traits::construct()` | 対応しない: 一般コンテナ要件（アロケータのrebind利用）の明確化で、個別ページで扱う粒度ではない |
| [2219][lwg2219] | INVOKE-ing a pointer to member with a `reference_wrapper` as the object expression | 完了: `INVOKE`要件ページのC++17定義に`reference_wrapper`のケースが反映済み、`invoke`ページにも例あり（参照追記） |
| [2224][lwg2224] | Ambiguous status of access to non-live objects | 対応しない: ライブラリ全体の一般要件[res.on.objects]（生存期間外アクセスは未定義動作）で、個別ページで扱う粒度ではない |
| [2234][lwg2234] | `assert()`は定数式内での使用を許可すべき | 完了 |
| [2244][lwg2244] | Issue on `basic_istream::seekg` | 完了: `(off_type, seekdir)`版でも初めにeofbitを消去する旨を`seekg`の効果・実装例・参照に反映 |
| [2250][lwg2250] | Follow-up On Library Issue 2207 | 対応しない: `bitset`/`basic_string`/`thread`の矛盾したRequires句を削除する文言整理で、観測可能な挙動変更はなく、各ページは既に例外送出を記載済み |
| [2259][lwg2259] | Issues in 17.6.5.5 rules for member functions | 対応しない: 実装がメンバ関数にデフォルト引数やcv/参照修飾を追加できる、というライブラリ全体の一般要件の明確化で、個別ページで扱う粒度ではない |
| [2273][lwg2273] | `regex_match` ambiguity | 完了: 文字列全体にマッチする候補のみを考慮する旨は`regex_match`概要に反映済み（参照追記） |
| [2336][lwg2336] | `is_trivially_constructible`/`is_trivially_assignable` traits are always `false` | 完了: 文言欠陥の修正で挙動不変（両ページは正しい挙動を記載済み、参照追記） |
| [2353][lwg2353] | `std::next`が制限しすぎ | 完了 |
| [2367][lwg2367] | `pair` and `tuple` are not correctly implemented for `is_constructible` with no args | 完了: デフォルトコンストラクタ(1)の条件付き参加は`pair`/`tuple`の制約表に反映済み（参照追記） |
| [2380][lwg2380] | May `<cstdlib>` provide long `::abs(long)` and `long long` `::abs(long long)`? | 対応しない: C++ヘッダの名前をグローバル名前空間にまとめて注入してよい、というヘッダの名前注入に関する一般規則の明確化で、個別ページで扱う粒度ではない |
| [2384][lwg2384] | Allocator's deallocate function needs better specification | 完了: `allocator::deallocate`の事前条件は既に「`allocate`の戻り値であること」を正しく記載済み（オブジェクト破棄要件の削除も反映済み） |
| [2385][lwg2385] | `function::assign` allocator argument doesn't make sense | 完了 |
| [2435][lwg2435] | `reference_wrapper::operator()`の備考は役に立たないので削除すべき | 対応しない |
| [2447][lwg2447] | Allocators and volatile-qualified value types | 対応しない: アロケータ要件で`value_type`等がcv修飾されないオブジェクト型であることを要求する一般要件の明確化で、個別ページで扱う粒度ではない |
| [2462][lwg2462] | `std::ios_base::failure` is overspecified | 完了: `system_error`派生クラスへのシノニムとして定義してよい旨を`ios_base::failure`の参照に追記（派生の柔軟性は備考で既出） |
| [2466][lwg2466] | `allocator_traits::max_size()`のデフォルト挙動が間違っている | 完了 |
| [2469][lwg2469] | Wrong specification of Requires clause of `operator[]` for `map` and `unordered_map` | 完了: `map`/`unordered_map`の`operator[]`を`try_emplace`で規定する旨を備考・参照に反映 |
| [2473][lwg2473] | `basic_filebuf`'s relation to C FILE semantics | 完了: `basic_filebuf::seekpos`（`fsetpos`相当）/`sync`（`fflush`相当）のページを新規作成し、クラスページからリンク |
| [2476][lwg2476] | `scoped_allocator_adaptor` is not assignable | 完了: デフォルト定義のコピー/ムーブ代入演算子(C++17)をメンバ関数表・参照に追記 |
| [2477][lwg2477] | Inconsistency of wordings in `std::vector::erase()` and `std::deque::erase()` | 対応しない: `deque`/`vector`のerase効果の文言（どの型の代入演算子か）を統一するeditorialな整理で、観測可能な挙動変更はない |
| [2483][lwg2483] | `throw_with_nested()` should use `is_final` | 完了: `final`クラス対応のための`is_final`判定を`throw_with_nested`の効果・参照に反映 |
| [2484][lwg2484] | `rethrow_if_nested()` is doubly unimplementable | 完了: 非多相型では何もしない・静的型/動的型で判定する旨を`rethrow_if_nested`の効果・参照に反映 |
| [2485][lwg2485] | `get()`関数に`const tuple&&`のオーバーロードを追加 | 完了 |
| [2486][lwg2486] | `mem_fn()` should be required to use perfect forwarding | 完了: 返すオブジェクトが完全転送する*simple call wrapper*である旨を`mem_fn`の参照に反映（C++20戻り値には完全転送の記述あり） |
| [2487][lwg2487] | `bind()` should be const-overloaded, not cv-overloaded | 対応しない: `bind`が返す呼び出しラッパーの`operator()`が`volatile`修飾されないという仕様詳細で、個別ページで扱う粒度ではない |
| [2489][lwg2489] | `mem_fn()` should be `noexcept` | 完了 |
| [2492][lwg2492] | Clarify requirements for comp | 対応しない: 比較関数`comp`が狭義弱順序を満たさない場合は未定義動作、というソートアルゴリズムの一般要件の明確化で、個別ページで扱う粒度ではない |
| [2495][lwg2495] | There is no such thing as an Exception Safety element | 対応しない: `shared_ptr`コンストラクタの「例外安全性」記述をEffectsへ統合するeditorialな整理で、観測可能な挙動変更はない |
| [2192][lwg2192] | Validity and return type of `std::abs(0u)` is unclear | 完了: `int`へ昇格できない符号なし整数に対する`abs`が不適格である旨を`<cstdlib>`/`<cmath>`の`abs`に反映（cstdlibは既出、参照追記） |
| [2276][lwg2276] | Missing requirement on `std::promise::set_exception` | 完了: 引数`p`がヌルでないことを`set_exception`/`set_exception_at_thread_exit`の事前条件・参照に追記 |
| [2296][lwg2296] | `std::addressof()`を`constexpr`にすべき | 完了 |
| [2450][lwg2450] | (`greater`&#x7C;`less`&#x7C;`greater_equal`&#x7C;`less_equal`)`<void>` do not yield a total order for pointers | 完了: `<void>`特殊化がポインタ比較で全順序を与える旨を`less`/`greater`/`greater_equal`/`less_equal`の備考・参照に反映 |
| [2520][lwg2520] | N4089 broke initializing `unique_ptr<T[]>` from a `nullptr` | 完了 |
| [2522][lwg2522] | [fund.ts.v2] Contradiction in `set_default_resource` specification | 対応しない: [fund.ts.v2]のTS向けissue（Status: TS）。C++17標準での同等修正はLWG 2961で対応済み |
| [2523][lwg2523] | `std::promise` synopsis shows two `set_value_at_thread_exit()` for no apparent reason | 対応しない: クラス概要から冗長なオーバーロード表記を削除するeditorialな整理で、cpprefjpは表形式のため該当なし |
| [2537][lwg2537] | Constructors for `priority_queue` taking allocators should call `make_heap` | 完了: アロケータ付きコンストラクタが`make_heap`を呼ぶ旨は効果に反映済み（参照追記） |
| [2539][lwg2539] | [fund.ts.v2] `invocation_trait` definition definition doesn't work for surrogate call functions | 対応しない: [fund.ts.v2]のTS向けissue（Status: TS）。C++17標準ではない |
| [2545][lwg2545] | Simplify wording for `bind` without explicitly specified return type | 対応しない: `bind`の効果の文言を簡略化するeditorialな整理で、観測可能な挙動変更はない |
| [2557][lwg2557] | Logical operator traits are broken in the zero-argument case | 完了: 引数0個の場合の扱いは`conjunction`/`disjunction`の効果に反映済み（参照追記） |
| [2558][lwg2558] | [fund.ts.v2] Logical operator traits are broken in the zero-argument case | 対応しない: [fund.ts.v2]のTS向けissue（Status: TS）。C++17標準の同等修正はLWG 2557で対応済み |
| [2559][lwg2559] | Error in LWG 2234's resolution | 完了: `assert(E)`が定数部分式となる条件（NDEBUGの判定時点）は`assert`の効果に反映済み（参照追記） |
| [2560][lwg2560] | `is_constructible`に関数型を適用した場合の仕様が未規定 | 完了 |
| [2565][lwg2565] | `std::function`'s move constructor should guarantee nothrow for reference_wrappers and function pointers | 完了: ムーブコンストラクタ(4)の`reference_wrapper`/関数ポインタに対するnothrow保証を`function`コンストラクタの例外・参照に反映 |
| [2566][lwg2566] | Requirements on the first template parameter of container adaptors | 完了: `T`が`Container::value_type`と同じ型である要件を`stack`/`queue`/`priority_queue`の概要・参照に反映 |
| [2571][lwg2571] | §[map.modifiers]/2 imposes nonsensical requirement on `insert(InputIterator, InputIterator)` | 対応しない: 範囲版insertに無関係なテンプレート制約(`P`)が適用されていた文言を除く整理でeditorial、観測可能な挙動変更はない |
| [2572][lwg2572] | `shared_ptr::operator*`の備考で、CV修飾された`void`に対しても正しく適用できるようにした | 完了 |
| [2574][lwg2574] | [fund.ts.v2] `std::experimental::function::operator=(F&&)` should be constrained | 対応しない: [fund.ts.v2]のTS向けissue（Status: TS）。C++17標準ではない |
| [2575][lwg2575] | [fund.ts.v2] `experimental::function::assign` should be removed | 完了 |
| [2576][lwg2576] | `istream_iterator`と`ostream_iterator`は、ポインタの取得に`std::addressof()`を使用するべき | 対応しない |
| [2577][lwg2577] | {`shared`,`unique`}`_lock`はポインタ取得に`std::addressof()`を使用すべき | 対応しない<br/> 説明用変数の事後条件は書いていなかった |
| [2579][lwg2579] | Inconsistency wrt Allocators in `basic_string` assignment vs. `basic_string::assign` | 完了: `assign(const basic_string&)`(1)を`*this = str`と等価に変更しアロケータ伝播を一貫させた旨を効果・参照に反映 |
| [2581][lwg2581] | `<type_traits>`の変数テンプレートの特殊化を禁止すべき | 完了 |
| [2582][lwg2582] | §[res.on.functions]/2's prohibition against incomplete types shouldn't apply to type traits | 対応しない: 型特性ライブラリには不完全型を渡してよい、という一般要件の明確化で、個別ページで扱う粒度ではない |
| [2583][lwg2583] | `basic_string(str, pos)`のアロケータを渡す方法がない | 完了 |
| [2585][lwg2585] | `forward_list::resize(size_type, const value_type&)` effects incorrect | 対応しない: 効果の文言を`vector`/`deque`の`resize`と統一する整理でeditorial、観測可能な挙動変更はない |
| [2586][lwg2586] | Wrong value category used in `scoped_allocator_adaptor::construct()` | 対応しない: `construct`内部の`is_constructible`判定の値カテゴリ（lvalue参照）を初期化式と一致させる仕様修正で、cpprefjpの記述粒度では該当箇所がない |
| [2590][lwg2590] | Aggregate initialization for `std::array` | 完了: 集成体初期化一般で初期化可能な旨を`array`の参照に反映 |
| [2181][lwg2181] | Exceptions from seed sequence operations | 対応しない: 乱数エンジン全般（[rand.eng]/[rand.adapt]）に対し、ユーザー定義`Sseq`の`generate`が投げる例外を伝播するという一般規定で、個別エンジンページで扱う粒度ではない |
| [2309][lwg2309] | `mutex::lock()`は`device_or_resource_busy`を送出すべきではない | 完了 |
| [2310][lwg2310] | Public exposition only member in `std::array` | 完了: 説明専用メンバ`elems`がpublicである旨・`data()`規定の整理を`array`の参照に反映 |
| [2328][lwg2328] | Rvalue stream extraction should use perfect forwarding | 完了: 右辺値ストリーム版`operator>>`(7)が被入力対象を`T&&`で受け取り完全転送する旨を反映（宣言・効果・参照） |
| [2393][lwg2393] | `std::function`'s Callable definition is broken | 完了: 格納要件が*Lvalue-Callable*である旨を`function`コンストラクタの参照に反映 |
| [2426][lwg2426] | Issue about `compare_exchange` | 対応しない: `expected`更新の非原子性・データ競合非発生・成功時は不変、といった仕様明確化で、cpprefjpの既存記述（成功時は変更しない／失敗時に現在値を格納）で足りる |
| [2436][lwg2436] | Comparators for associative containers should always be CopyConstructible | 対応しない: 連想コンテナの比較関数が`CopyConstructible`であることを要求する一般要件で、個別ページで扱う粒度ではない |
| [2441][lwg2441] | 固定幅整数の`atomic`クラスの別名を提供すべき | 完了 |
| [2542][lwg2542] | Missing `const` requirements for associative containers | 対応しない: 連想コンテナの比較関数が`const`で呼び出せることを要求する一般要件で、個別ページで扱う粒度ではない |
| [2549][lwg2549] | `tuple` EXPLICIT constructor templates that take tuple parameters end up taking references to temporaries and will create dangling references | 完了 |
| [2550][lwg2550] | 非順序連想コンテナの`clear()`メンバ関数の計算量が、なにに対して線形時間を明記する | 対応しない |
| [2667][lwg2667] | `path::root_directory()` description is confusing | 完了: 戻り値の規定は既に反映済み（矛盾文言の修正、参照追記） |
| [2669][lwg2669] | `recursive_directory_iterator` effects refers to non-existent functions | 対応しない: incrementの効果で`this->status()`を`(*this)->status()`に直す字句修正でeditorial、観測可能な挙動変更はない |
| [2670][lwg2670] | `system_complete` refers to undefined variable base | 対応しない: `system_complete`の効果の未定義変数`base`を`current_path()`に直すeditorialな整理で、観測可能な挙動変更はない |
| [2671][lwg2671] | Errors in `copy` | 対応しない: `copy`の規定文中の関数シグネチャ・const性の字句修正でeditorial、観測可能な挙動変更はない |
| [2673][lwg2673] | `status()` effects cannot be implemented as specified | 対応しない: `status()`の効果の疑似コード（`result == file_type` → `result.type() == file_type`）の修正でeditorial、観測可能な挙動変更はない |
| [2596][lwg2596] | `vector::data()`はポインタの取得に`addressof()`を使用するべき | 完了 |
| [2674][lwg2674] | Bidirectional iterator requirement on `path::iterator` is very expensive | 対応しない: `path::iterator`の「等しいイテレータが同一オブジェクトに束縛される」要件を外し実装自由度を広げる規定で、cpprefjpの記述粒度では該当箇所がない |
| [2683][lwg2683] | `filesystem::copy()` says "no effects" (see below) | 完了 |
| [2684][lwg2684] | `priority_queue` lacking comparator `typedef` | 完了: メンバ型`value_compare`(C++17)を`priority_queue`のメンバ型表・参照に追加 |
| [2685][lwg2685] | `shared_ptr` deleters must not throw on move construction | 完了: 削除子の非throw構築要件がムーブ構築にも及ぶ旨を`shared_ptr`コンストラクタの要件・参照に反映 |
| [2688][lwg2688] | `clamp` misses preconditions and has extraneous condition on result | 完了: 事前条件（low<=high）・戻り値は`clamp`に反映済み（参照追記） |
| [2689][lwg2689] | Parallel versions of `std::copy` and `std::move` shouldn't be in order | 対応しない: 並列版copy/moveが逐次順序を要求しないという仕様明確化で、観測可能な結果は変わらず、cpprefjpの記述粒度では扱わない |
| [2698][lwg2698] | Effect of `assign()` on iterators/pointers/references | 対応しない: シーケンスコンテナの`assign`が全イテレータ・参照を無効化する（vector/dequeは終端も）という一般要件の明確化で、各コンテナのassignページは既に無効化を記載 |
| [2706][lwg2706] | Error reporting for `recursive_directory_iterator::pop()` is under-specified | 完了: `pop(error_code&)`オーバーロードは`pop`の宣言に反映済み（参照追記） |
| [2707][lwg2707] | path construction and assignment should have `string_type&&` overloads | 完了: `string_type&&`版のコンストラクタ・代入・assignは`path`に反映済み（参照追記） |
| [2710][lwg2710] | "Effects: Equivalent to ..." doesn't count "Synchronization:" as determined semantics | 対応しない: 「Equivalent to」が同期(Synchronization)セマンティクスも含むという一般的な記述規約の明確化で、個別ページで扱う粒度ではない |
| [2687][lwg2687] | `{inclusive,exclusive}_scan` misspecified | 完了: 出力範囲境界のoff-by-one修正は`inclusive_scan`/`exclusive_scan`の効果に反映済み（参照追記） |
| [2704][lwg2704] | `recursive_directory_iterator`'s members should require '`*this` is dereferenceable' | 完了: `*this`がデリファレンス可能である事前条件を`options`/`depth`/`recursion_pending`/`pop`/`disable_recursion_pending`に追加（参照はpopに集約） |
| [2711][lwg2711] | `path` is convertible from approximately everything under the sun | 完了: `EcharT`/`Source`の制約は`path`コンストラクタに反映済み（参照追記） |
| [2725][lwg2725] | `filesystem::exists(const path&, error_code&)` error reporting | 完了 |
| [2312][lwg2312] | `tuple`'s constructor constraints need to be phrased more precisely | 完了: コンストラクタ制約の厳密化は`tuple`コンストラクタの制約に反映済み（参照追記） |
| [2422][lwg2422] | `std::numeric_limits<T>::is_modulo`の符号あり整数型に対する仕様が間違っている | 完了 |
| [2709][lwg2709] | `offsetof` is unnecessarily imprecise | 完了: 非標準レイアウト型での`offsetof`が「条件付きサポート」となる旨は本文に反映済み（参照追記） |
| [2716][lwg2716] | Specification of `shuffle` and `sample` disallows lvalue URNGs | 完了: 左辺値の乱数生成器を渡せる旨を`shuffle`/`sample`の参照に反映 |
| [2718][lwg2718] | Parallelism bug in [algorithms.parallel.exec] p2 | 対応しない: 逐次実行ポリシーで要素アクセス関数が呼び出しスレッドで非インターリーブに実行される、という並列アルゴリズム全般の一般規定の修正で、個別ページで扱う粒度ではない |
| [2719][lwg2719] | `permissions` function should not be `noexcept` due to narrow contract | 完了: `perm_options`版(3)が非noexceptである点は本文に反映済み（参照追記） |
| [2720][lwg2720] | `permissions` function incorrectly specified for symlinks | 完了: シンボリックリンクの扱いは`perm_options`で制御する形に反映済み（参照追記） |
| [2721][lwg2721] | `remove_all` has incorrect post conditions | 完了: `remove_all`に事後条件セクション`!exists(symlink_status(p))`を新設し、シンボリックリンク自体が削除される旨を効果にも追記 |
| [2723][lwg2723] | Do `directory_iterator` and `recursive_directory_iterator` become the end iterator upon error? | 完了: エラー時は終端イテレータと等しくなる旨を`directory_iterator`コンストラクタの参照に反映 |
| [2724][lwg2724] | The `protected virtual` member functions of `memory_resource` should be `private` | 完了: `do_allocate`等が`private`である点を`memory_resource`の参照に反映 |
| [2726][lwg2726] | `[recursive_]directory_iterator::increment(error_code&)` is underspecified | 対応しない: `increment`が前置インクリメントと同じ効果である旨の文言明確化でeditorial、観測可能な挙動変更はない |
| [2727][lwg2727] | Parallel algorithms with `constexpr` specifier | 対応しない: `min_element`等の並列オーバーロードから`constexpr`を除去する修正。cpprefjpの並列オーバーロードにconstexprは付いておらず既に整合 |
| [2728][lwg2728] | `status(p).permissions()` and `symlink_status(p).permissions()` are not specified | 完了: 返される`file_status`に権限が設定される旨を`status`/`symlink_status`の参照に反映 |
| [2770][lwg2770] | `tuple_size<const T>` specialization breaks decomposition declarations | 完了: cv修飾`tuple_size`がSFINAEフレンドリ（valueを持たない）である旨は`tuple_size`の効果・参照に反映済み |
| [2062][lwg2062] | Effect contradictions w/o no-throw guarantee of `std::function` swaps | 完了: 非メンバ`swap`に`noexcept`を追加（`function`のswap_free宣言・参照に反映） |
| [2166][lwg2166] | Heap property underspecified? | 対応しない: ヒープ性質を数式で厳密化する一般規定の明確化で、観測可能な挙動変更はなくcpprefjpの記述粒度では扱わない |
| [2221][lwg2221] | `nullptr`に対する出力ストリーム演算子を追加 | 完了 |
| [2223][lwg2223] | `shrink_to_fit`の効果に、イテレータの有効性を記載する | 完了 |
| [2261][lwg2261] | Are containers required to use their `pointer` type internally? | 対応しない: コンテナが内部でアロケータの`pointer`型を用いる、という一般コンテナ要件の注記追加で、個別ページで扱う粒度ではない |
| [2394][lwg2394] | `locale::name` specification unclear — what is implementation-defined? | 完了: 名前あり→等価ロケール生成/名前なし→"*"、の明確化は`locale::name`の戻り値に反映済み（参照追記） |
| [2458][lwg2458] | N3778 and new library deallocation signatures | 完了 |
| [2460][lwg2460] | LWG issue 2408 and value categories | 対応しない: `common_type`/`iterator_traits`の値カテゴリ・メンバ規定に関する文言明確化で、cpprefjpの記述粒度では該当箇所がない |
| [2468][lwg2468] | Self-move-assignment of library types | 対応しない: 自己ムーブ代入に関する`MoveAssignable`要件の一般規定の明確化で、個別ページで扱う粒度ではない |
| [2475][lwg2475] | Allow overwriting of `std::basic_string` terminator with `charT()` to allow cleaner interoperation with legacy APIs | 完了: `pos==size()`で返る参照に`charT()`を書ける旨は`operator[]`の備考に反映済み（参照追記） |
| [2503][lwg2503] | `multiline` option should be added to `syntax_option_type` | 完了 |
| [2510][lwg2510] | Tag types should not be `DefaultConstructible` | 完了: タグ型の明示的デフォルトコンストラクタは各タグ型ページに反映済み。`piecewise_construct_t`/`allocator_arg_t`/`nothrow_t`に参照追記 |
| [2514][lwg2514] | Type traits must not be `final` | 対応しない: 標準ライブラリの型は特に規定なき限りfinalでない、という一般要件の明確化で、個別ページで扱う粒度ではない |
| [2519][lwg2519] | Iterator `operator-=` has gratuitous undefined behaviour | 対応しない: `operator-=`に「nの絶対値が表現可能範囲」という事前条件を追加する一般イテレータ要件で、個別ページで扱う粒度ではない |
| [2531][lwg2531] | `future::get` should explicitly state that the shared state is released | 完了: 共有状態の解放は`future::get`の効果・事後条件に反映済み（参照追記） |
| [2534][lwg2534] | Constrain rvalue stream operators (with normative changes, see below) | 完了: 右辺値ストリーム版`operator<<`/`operator>>`のSFINAE制約を`op_ostream_free`/`op_istream_free`の参照に反映 |
| [2536][lwg2536] | What should <complex.h> do? | 対応しない: `<complex.h>`が`<ccomplex>`をインクルードするかのように振る舞う旨の規定で、cpprefjpの記述粒度では扱わない |
| [2540][lwg2540] | `unordered_multimap::insert` hint iterator | 対応しない: 要件表のヒント引数の記号（q→p）の誤記修正でeditorial、観測可能な挙動変更はない |
| [2544][lwg2544] | `istreambuf_iterator(basic_streambuf<charT, traits>* s)` effects unclear when `s` is `0` | 完了: `s`がヌルなら終端イテレータが構築される旨を`istreambuf_iterator`コンストラクタの参照に反映 |
| [2556][lwg2556] | Wide contract for `future::share()` | 完了: `future::share()`に`noexcept`を追加（宣言）し、例外セクション（投げない・広い契約）を新設 |
| [2562][lwg2562] | Consistent total ordering of pointers by comparison functors | 完了: 比較関数オブジェクトが一貫した全順序を与える旨を`less`/`greater`/`greater_equal`/`less_equal`の参照に反映 |
| [2567][lwg2567] | Specification of logical operator traits uses `BaseCharacteristic`, which is defined only for `UnaryTypeTraits` and `BinaryTypeTraits` | 完了: BaseCharacteristicの規定整理を`conjunction`/`disjunction`/`negation`の参照に反映 |
| [2569][lwg2569] | `conjunction` and `disjunction` requirements are too strict | 完了: `Bi::value`が実体化される型のみ基底として使用可能であればよい旨を`conjunction`/`disjunction`の参照に反映 |
| [2578][lwg2578] | Iterator requirements should reference iterator traits | 対応しない: イテレータ型が`iterator_traits`のネスト型要件を満たすべき、というイテレータ全般の一般要件の明確化で、個別ページで扱う粒度ではない |
| [2584][lwg2584] | `<regex>` ECMAScript `IdentityEscape` is ambiguous | 対応しない: ECMAScript文法の`IdentityEscape`の曖昧性を解消する文法規定の明確化で、cpprefjpの記述粒度では該当箇所がない |
| [2589][lwg2589] | `match_results` can't satisfy the requirements of a container | 完了: `operator==`の意味論がコンテナ要件と異なる旨を`match_results`の参照に反映 |
| [2591][lwg2591] | `std::function`'s member template `target()` should not lead to undefined behaviour | 完了: 削除された`要件`セクション（Tが呼び出し可能型であること）を本文から除去し、C++14までの要件と広い契約化を`備考`に記載 |
| [2598][lwg2598] | `addressof()`が一時オブジェクトに対して動作してしまう | 完了 |
| [2664][lwg2664] | `operator/` (and other append) semantics not useful if argument has root | 完了: issueが提案した事前条件`!p.has_root_name()`は最終C++17には入らず、ルート名を持つ場合は置き換えという効果として規定された（本文は既に正しい）。参照注記をその事実に合わせて修正 |
| [2672][lwg2672] | Should `is_empty` use `error_code` in its specification? | 完了: `error_code`版のエラー伝播の明確化を`is_empty`の参照に反映 |
| [2676][lwg2676] | Provide `filesystem::path` overloads for "File-based streams" | 完了: ファイルストリーム系のコンストラクタ・openへの`path`オーバーロード追加は各ページに反映済み（basic_fstreamコンストラクタに参照追記） |
| [2678][lwg2678] | `std::filesystem` `enum class`es overspecified | 完了 |
| [2679][lwg2679] | Inconsistent use of "Effects: Equivalent to" | 対応しない: 「Effects: Equivalent to」の一貫した適用に関するeditorialな整理で、観測可能な挙動変更はない |
| [2680][lwg2680] | Add "Equivalent to" to filesystem | 完了 |
| [2681][lwg2681] | `filesystem::copy()` cannot copy symlinks | 完了 |
| [2686][lwg2686] | Why is `std::hash` specialized for `error_code`, but not `error_condition`? | 完了: `error_condition`に「その他」表を新設し`hash`特殊化(C++17)を記載（`error_code`と対称に）・参照追記 |
| [2694][lwg2694] | Application of LWG 436 accidentally deleted definition of "facet" | 対応しない: 「facet」の定義復元とcv修飾facetの規則という一般規定で、cpprefjpの記述粒度では扱わない |
| [2696][lwg2696] | Interaction between `make_shared` and `enable_shared_from_this` is underspecified | 完了: `make_shared`が`shared_from_this`を有効にする旨は本文に反映済み（参照追記） |
| [2699][lwg2699] | Missing restriction in [numeric.requirements] | 対応しない: `complex`/`valarray`の要素型に関する意味的等価性の一般要件の明確化で、個別ページで扱う粒度ではない |
| [2712][lwg2712] | `copy_file(from, to, ...)` has a number of unspecified error conditions | 完了: エラー条件は`copy_file`の効果に反映済み（参照追記） |
| [2722][lwg2722] | `equivalent` incorrectly specifies throws clause | 完了: エラー報告を効果節へ移す整理を`equivalent`の参照に反映 |
| [2729][lwg2729] | Missing SFINAE on `std::pair::operator=` | 完了: 代入演算子の要素型代入可能性による制約は`pair`/`tuple`の`op_assign`に反映済み（参照追記） |
| [2732][lwg2732] | Questionable specification of `path::operator/=` and `path::append` | 完了 |
| [2735][lwg2735] | `std::abs(short)`, `std::abs(signed char)` and others should return `int` instead of `double` in order to be compatible with C++98 and C | 完了: `abs`が整数昇格で`int`を返す旨（追加オーバーロードの対象外）を`<cmath>`の`abs`に反映済み（参照追記） |
| [2736][lwg2736] | `nullopt_t` insufficiently constrained | 完了 |
| [2738][lwg2738] | `is_constructible`に`void`を適用した場合の仕様が未規定 | 完了 |
| [2739][lwg2739] | Issue with `time_point` non-member subtraction with an `unsigned` duration | 完了: (1)の戻り値を`CT(lhs.time_since_epoch() - rhs)`に修正（符号なしdurationのオーバーフロー回避）を`time_point`の`operator-`に反映 |
| [2740][lwg2740] | `constexpr optional<T>::operator->` | 完了 |
| [2742][lwg2742] | Inconsistent `string` interface taking `string_view` | 完了 |
| [2744][lwg2744] | `any`'s `in_place` constructors | 完了: `in_place_type_t`版コンストラクタのSFINAE制約は`any`コンストラクタに反映済み（参照追記） |
| [2747][lwg2747] | Possibly redundant `std::move` in [alg.foreach] | 対応しない: `for_each`の戻り値記述から冗長な`std::move`を除くeditorial整理で、観測可能な挙動変更はない |
| [2748][lwg2748] | swappable traits for `optional`s | 完了 |
| [2749][lwg2749] | swappable traits for `variant`s | 完了: `swap`要件（ムーブ構築可能かつswappable）は`variant::swap`に反映済み（参照追記） |
| [2752][lwg2752] | Throws: clauses of `async` and `packaged_task` are unimplementable | 完了: `async`に`bad_alloc`送出可能を追記、`packaged_task`は既に反映済み（参照追記） |
| [2754][lwg2754] | The `in_place` constructors and `emplace` functions added by P0032R3 don't require `CopyConstructible` | 完了: `any`の`in_place`コンストラクタ・`emplace`のコピー構築可能要件は制約に反映済み（参照追記） |
| [2755][lwg2755] | [string.view.io] uses non-existent `basic_string_view::to_string` function | 完了 |
| [2756][lwg2756] | `optional<T>` should 'forward' `T`'s implicit conversions | 完了 |
| [2758][lwg2758] | `std::string{}.assign("ABCDE", 0, 1)` is ambiguous | 完了 |
| [2759][lwg2759] | `gcd` / `lcm` and `bool` | 完了 |
| [2760][lwg2760] | non-`const` `basic_string::data` should not invalidate iterators | 完了: 非const版`data()`が無効化しない旨は`data`の備考に反映済み（参照追記） |
| [2765][lwg2765] | Did LWG 1123 go too far? | 対応しない: 「プログラム全体に少なくとも1つのios_base::Initがあるかのように振る舞う」要件を削除する規定（フリースタンディング配慮）で、個別ページで扱う粒度ではない |
| [2767][lwg2767] | `not_fn` `call_wrapper` can form invalid types | 完了 |
| [2771][lwg2771] | Broken Effects: of some `basic_string::compare` functions in terms of `basic_string_view` | 完了 |
| [2773][lwg2773] | Making `std::ignore` `constexpr` | 完了: `ignore`がC++17で`constexpr`になる点は宣言に反映済み（参照追記） |
| [2777][lwg2777] | `basic_string_view::copy` should use `char_traits::copy` | 完了 |
| [2778][lwg2778] | `basic_string_view` is missing `constexpr` | 完了 |
| [2260][lwg2260] | Missing requirement for `Allocator::pointer` | 対応しない: アロケータ要件表への`pointer_traits<X::pointer>::pointer_to`の追加という一般アロケータ要件で、個別ページで扱う粒度ではない |
| [2768][lwg2768] | `any_cast` and move semantics (no changes, resolved by 2769) | 完了: `any_cast(any&&)`のムーブ意味論を`any_cast`の参照に反映（リンク先をlwg2268→lwg2768に修正） |
| [2769][lwg2769] | Redundant const in the return type of `any_cast(const any&)` | 完了: 冗長なconst除去・`static_cast<ValueType>`化を`any_cast`の参照に反映（リンク先をlwg2269→lwg2769に修正） |
| [2781][lwg2781] | Contradictory requirements for `std::function` and `std::reference_wrapper` | 完了: 例外を投げない対象が`reference_wrapper`の特殊化である旨を`function`コンストラクタの参照に反映 |
| [2782][lwg2782] | `scoped_allocator_adaptor` constructors must be constrained | 完了: (2)(5)(6)が`is_constructible`で制約化される旨を`scoped_allocator_adaptor`コンストラクタの参照に反映（本文は要件として既出） |
| [2784][lwg2784] | Resolution to LWG 2484 is missing "otherwise, no effects" and is hard to parse | 完了: `rethrow_if_nested`の効果をポインタ版`dynamic_cast`+ヌルチェックの形に整理（効果・参照に反映） |
| [2785][lwg2785] | `quoted` should work with `basic_string_view` | 完了 |
| [2786][lwg2786] | Annex C should mention `shared_ptr` changes for array support | 対応しない: Annex C（互換性）への注記追加で、cpprefjpが扱う粒度ではない（`shared_ptr<T[]>`の`unique_ptr`変換制約自体は別途反映済み） |
| [2787][lwg2787] | [file_status.cons] doesn't match class definition | 完了: 非explicitデフォルト+explicit引数付きの形は`file_status`コンストラクタに反映済み（参照追記） |
| [2788][lwg2788] | `basic_string` range mutators unintentionally require a default constructible allocator | 対応しない: range版のappend/assign/insert/replaceが内部で作る一時オブジェクトに`get_allocator()`を使う、という実装内部の仕様修正で、cpprefjpの記述粒度では該当箇所がない |
| [2789][lwg2789] | Equivalence of contained objects | 対応しない: `any`の「等価なオブジェクト」の意味を構築規則で明確化する文言整理で、観測可能な挙動変更はない |
| [2790][lwg2790] | Missing specification of `istreambuf` | 完了: `istreambuf_iterator::operator->`がC++17で削除された旨をメンバ表・op_arrowページ・参照に反映 |
| [2794][lwg2794] | Missing requirements for allocator pointers | 対応しない: アロケータの`pointer`/`const_pointer`が隣接イテレータ要件を満たすべき、という一般アロケータ要件の明確化で、個別ページで扱う粒度ではない |
| [2795][lwg2795] | [global.functions] provides incorrect example of ADL use | 対応しない: 標準ライブラリ関数のADL不使用に関する例・文言の明確化でeditorial、観測可能な挙動変更はない |_iterator::operator->` | |
| [2796][lwg2796] | `tuple` should be a literal type | 完了: 全要素がトリビアルに破棄可能なら`tuple`/`pair`のデストラクタもトリビアル（リテラル型）になる旨を参照に反映 |
| [2804][lwg2804] | Unconditional constexpr default constructor for `istream_iterator` | 完了: デフォルトコンストラクタが無条件`constexpr`である点は宣言に反映済み（参照追記） |
| [2806][lwg2806] | Base class of `bad_optional_access` | 完了 |
| [2807][lwg2807] | `std::invoke` should use `std::is_nothrow_callable` | 完了: `invoke`の`noexcept(is_nothrow_invocable_v<...>)`は宣言に反映済み（参照追記） |
| [2824][lwg2824] | `list::sort` should say that the order of elements is unspecified if an exception is thrown | 完了: 例外送出時に順序が未規定となる旨を`list::sort`の効果に追記（規格もEffects節に規定）・参照追記 |
| [2826][lwg2826] | `string_view` iterators use old wording | 完了 |
| [2834][lwg2834] | Resolution to LWG 2223 is missing wording about end iterators | 完了: `shrink_to_fit`が終端イテレータも無効化する旨を`string`/`vector`/`deque`の参照に反映 |
| [2835][lwg2835] | Resolution to LWG 2536 seems to misspecify `<tgmath.h>` | 対応しない: `<tgmath.h>`の規定の字句修正でeditorial、観測可能な挙動変更はない（旧リンクlwg2836は別issueを指す誤りだったため2835に修正） |
| [2837][lwg2837] | `gcd` and `lcm` should support a wider range of input values | 完了 |
| [2838][lwg2838] | `is_literal_type` specification needs a little cleanup | 完了: 利用者による特殊化禁止の復元などを`is_literal_type`の参照に反映 |
| [2842][lwg2842] | `in_place_t` check for `optional::optional(U&&)` should decay `U` | 完了 |
| [2850][lwg2850] | `std::function` move constructor does unnecessary work | 完了: ムーブコンストラクタの効果緩和（所有権移動の最適化許容）を`function`コンストラクタの参照に反映 |
| [2853][lwg2853] | Possible inconsistency in specification of erase in [vector.modifiers] | 完了: `vector::erase`の例外規定（コンストラクタ言及なし）を`備考`から`例外`セクションへ移し、計算量の「ムーブ代入演算子」を規格通り「代入演算子」に修正 |
| [2855][lwg2855] | `std::throw_with_nested("string_literal")` | 完了: 判定に`decay_t`を用い文字列リテラル等を渡せる旨は`throw_with_nested`の効果に反映済み（参照追記） |
| [2866][lwg2866] | Incorrect derived classes constraints | 対応しない: 規格自身の派生クラス記述規約[derivation]の文言明確化で、cpprefjpが扱う粒度ではない |
| [2857][lwg2857] | `{variant,optional,any}::emplace` should return the constructed value | optional完了 |
| [2868][lwg2868] | Missing specification of `bad_any_cast::what()` | 完了 |
| [2872][lwg2872] | Add definition for "direct-non-list-initialization" | 対応しない: 規格用語「direct-non-list-initialization」の定義追加でeditorial、観測可能な挙動変更はない |
| [2890][lwg2890] | The definition of "object state" applies only to class types | 対応しない: 「オブジェクト状態」の定義をあらゆる型に適用できる用語（「オブジェクトの値」）へ変更する一般用語整理で、個別ページで扱う粒度ではない |
| [2801][lwg2801] | Default-constructibility of `unique_ptr` | 完了 |
| [2861][lwg2861] | `basic_string` should require that charT match `traits::char_type` | 完了: `value_type = traits::char_type`（charTと同一）である旨はメンバ型に反映済み（参照追記） |
| [2873][lwg2873] | `shared_ptr`の所有権ベース比較の関数に`noexcept`を追加 | 完了 |
| [2874][lwg2874] | Constructor `shared_ptr::shared_ptr(Y*)` should be constrained | 完了: ポインタ版コンストラクタの制約は`shared_ptr`コンストラクタの適格要件に反映済み（参照追記） |
| [2875][lwg2875] | <code>shared_ptr::shared_ptr(Y* &#x7C; D &#x7C; […])</code> constructors should be constrained | 完了: 削除子付きコンストラクタの制約は`shared_ptr`コンストラクタに反映済み（参照追記） |
| [2878][lwg2878] | Missing `DefaultConstructible` requirement for `istream_iterator` default constructor | 完了: 型Tの`DefaultConstructible`等の要件を`istream_iterator`の要件・参照に追記 |
| [2802][lwg2802] | `shared_ptr` constructor requirements for a deleter | 完了: 削除子の構築/ムーブ構築が例外を投げないこと等の整理を`shared_ptr`コンストラクタの参照に反映 |
| [2876][lwg2876] | `shared_ptr::shared_ptr(const weak_ptr<Y>&)` constructor should be constrained | 完了: `weak_ptr`版(12)の制約は`shared_ptr`コンストラクタに反映済み（参照追記） |
| [2900][lwg2900] | The copy and move constructors of `optional` are not constexpr | 完了: コピー/ムーブコンストラクタの`constexpr`化は`optional`コンストラクタに反映済み（参照追記） |
| [2903][lwg2903] | The form of initialization for the emplace-constructors is not specified | 完了: `variant`の`emplace`がdirect-non-list-initializationで初期化する旨を参照に反映（効果は既出） |
| [2904][lwg2904] | Make `variant` move-assignment more exception safe | 完了: `is_nothrow`系に基づくemplace化は`variant`の代入演算子の効果に反映済み（参照追記） |
| [2905][lwg2905] | <code>is_constructible_v&lt;unique_ptr&lt;P &#x7C; D&gt; &#x7C; P &#x7C; D const &&gt;</code> should be false when `D` is not copy constructible | 完了 |
| [2908][lwg2908] | The less-than operator for shared pointers could do more | 完了: `less<>`を用いる形は`shared_ptr`の`operator<`の戻り値に反映済み（参照追記） |
| [2911][lwg2911] | An `is_aggregate_type` trait is needed | 完了 |
| [2921][lwg2921] | `packaged_task` and type-erased allocators | 完了 |
| [2934][lwg2934] | `optional<const T>` doesn't compare with `T` | 完了 |

C++17の規格書には入らないが、実際にはC++17に含まれる変更：

| LWG DR | 説明 | 対応状況(空 or 完了 or 対応しない) |
|--------|------|------------------------------------|
| [2444][lwg2444] | Inconsistent complexity for `std::sort_heap` | 完了: 計算量を「2N log(N)回」に修正（DR、C++17へ遡及）を`sort_heap`に反映 |
| [2593][lwg2593] | Moved-from state of `Allocator`s | 対応しない: アロケータのムーブ構築後に等値性が保たれる（`u`が元の`a`と等しい）という一般アロケータ要件の明確化で、個別ページで扱う粒度ではない |
| [2597][lwg2597] | `std::log` misspecified for complex numbers | 完了: 分岐切断上の意味論をCの`clog`に委ねる旨（DR、C++17へ遡及）を`complex`の`log`/`sqrt`の参照に反映 |
| [2783][lwg2783] | `stack::emplace()` and `queue::emplace()` should return `decltype(auto)` | 完了: 戻り値型`decltype(auto)`は`stack`/`queue`の`emplace`に反映済み（備考・参照とも既出） |
| [2932][lwg2932] | Constraints on parallel algorithm implementations are underspecified | 対応しない: 並列アルゴリズム実装が要素アクセス関数で変更したオブジェクトへ非同期アクセスしない、という一般規定で、個別ページで扱う粒度ではない |
| [2937][lwg2937] | Is `equivalent("existing_thing", "not_existing_thing")` an error? | 完了: いずれか一方でも存在しない場合はエラー、と`equivalent`の効果・例外・参照に反映 |
| [2940][lwg2940] | `result_of` specification also needs a little cleanup | 完了: 利用者による特殊化禁止の復元を`result_of`の参照に反映 |
| [2942][lwg2942] | [LWG 2873][lwg2873]'s resolution missed `weak_ptr::owner_before` | 完了: `weak_ptr::owner_before`の`noexcept`は宣言に反映済み（参照追記） |
| [2954][lwg2954] | Specialization of the convenience variable templates should be prohibited | 対応しない: すべての標準ライブラリ変数テンプレート（`_v`）の特殊化を禁止する一般規定で、個別ページで扱う粒度ではない |
| [2961][lwg2961] | Bad postcondition for `set_default_resource` | 完了 |
| [2966][lwg2966] | Incomplete resolution of US 74 | 対応しない: filesystemのnativeフォーマット観測関数の戻り値文言を`native()`に統一するeditorial、観測可能な挙動変更はない |
| [2974][lwg2974] | Diagnose out of bounds `tuple_element` / `variant_alternative` | 完了: 範囲外インデックスで不適格（診断必須）となる旨を`pair`の`tuple_element`・`variant_alternative`の参照に反映 |
| [2901][lwg2901] | `variant`s cannot properly support allocators | 完了: 最終C++17ではvariantにアロケータ対応が無いため、variant.mdの「アロケータインタフェース」節（uses_allocator特殊化）を削除し参照追記 |
| [2956][lwg2956] | `filesystem::canonical()` still defined in terms of `absolute(p, base)` | 完了 |
| [2952][lwg2952] | `iterator_traits` should work for pointers to cv `T` | 完了 |
| [P0682R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0682r1.html) | Repairing elementary string conversions | 完了 |
| [P0739R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0739r0.html) | Some improvements to class template argument deduction integration into the standard library | 完了 |
| [2870][lwg2870] | Default value of parameter theta of polar should be dependent | 完了: `polar`の`theta`のデフォルト引数を`0`から`T()`に修正（宣言・備考・参照に反映） |
| [2935][lwg2935] | What should `create_directories` do when `p` already exists but is not a directory? | 完了: 既存ディレクトリで作成失敗をエラーとしない旨を`create_directory`/`create_directories`の参照に反映 |
| [2941][lwg2941] | [thread.req.timing] wording should apply to both member and namespace-level functions | 対応しない: `_for`/`_until`のタイミング要件をメンバ関数と名前空間スコープ関数の両方に適用する文言明確化でeditorial、観測可能な挙動変更はない |
| [2944][lwg2944] | LWG 2905 accidentally removed requirement that construction of the deleter doesn't throw an exception | 完了: デリータ構築の非throw要件は`unique_ptr`コンストラクタの制約に反映済み（参照追記） |
| [2945][lwg2945] | Order of template parameters in optional comparisons | 対応しない: `optional`比較演算子のテンプレートパラメータ宣言順の整理で、観測可能な挙動変更はない |
| [2948][lwg2948] | `unique_ptr` does not define `operator<<` for stream output | 完了: `unique_ptr`の`operator<<`(C++17)はページに反映済み（参照も既出） |
| [2950][lwg2950] | `std::byte` operations are misspecified | 完了 |
| [2953][lwg2953] | LWG 2853 should apply to `deque::erase` too | 完了: `deque::erase`に例外セクションを新設（`T`の代入演算子のみ・コンストラクタは呼ばれない）。あわせて戻り値に紛れていた代入演算子の記述を計算量へ移し規格通り（前後の要素数の少ない方以下）に修正 |
| [2964][lwg2964] | Apparently redundant requirement for `dynamic_pointer_cast` | 完了: `dynamic_cast`が適格でwell-definedである要件への整理を`dynamic_pointer_cast`の参照に反映 |
| [2965][lwg2965] | Non-existing `path::native_string()` in `filesystem_error::what()` specification | 完了 |
| [2972][lwg2972] | What is `is_trivially_destructible_v<int>`? | 完了: `remove_all_extents_t`を用いる条件への整理（intでtrue）を`is_trivially_destructible`の参照に反映 |
| [2976][lwg2976] | Dangling `uses_allocator` specialization for `packaged_task` | 完了: `uses_allocator<packaged_task>`特殊化がC++17で削除された旨を該当ページ・packaged_taskメンバ表・参照に反映 |
| [2977][lwg2977] | `unordered_meow::merge()` has incorrect Throws: clause | 完了: `merge`は「ハッシュ関数・キー等価述語以外は投げない」という誤った例外指定が**削除**されたのが実際の解決。4ページ（map/multimap/set/multiset）に例外セクションを新設し、multimap/multisetにも参照を追記 |
| [2978][lwg2978] | Hash support for `pmr::string` and friends | 対応しない: `pmr::string`等に対する`hash`特殊化の追加。cpprefjpの`hash`ページは`<string>`の特殊化として包括的に扱い、pmr版typedefを個別列挙しない方針 |
| [2979][lwg2979] | `aligned_union` should require complete object types | 完了 |
| [2980][lwg2980] | Cannot `compare_exchange` empty pointers | 対応しない: atomicな`shared_ptr`の等価性定義に「空ポインタ同士」を含める明確化で、cpprefjpの記述粒度では該当箇所がない |
| [2981][lwg2981] | Remove redundant deduction guides from standard library | 対応しない: コア言語のコピー推論候補と重複する冗長な推論補助（reference_wrapper/lock_guard等）の削除で、観測可能な挙動変更はない |
| [2982][lwg2982] | Making `size_type` consistent in associative container deduction guides | 対応しない: 非順序連想コンテナの推論補助における`size_type`の解釈統一で、cpprefjpの記述粒度では該当箇所がなく観測可能な影響も稀 |
| [2988][lwg2988] | Clause 32 cleanup missed one typename | 対応しない: `atomic_exchange`シグネチャへの`typename`補完でeditorial、観測可能な挙動変更はない |
| [2993][lwg2993] | `reference_wrapper<T>` conversion from `T&&` | 完了 |
| [2998][lwg2998] | Requirements on function objects passed to `{forward_,}list`-specific algorithms | 対応しない: `list`/`forward_list`のアルゴリズム系メンバに渡す関数オブジェクトが[algorithms.requirements]の要件を満たすべき、という一般要件の明確化で、個別ページで扱う粒度ではない |
| [3001][lwg3001] | `weak_ptr::element_type` needs `remove_extent_t` | 完了: `element_type`が`remove_extent_t<T>`となる旨を`weak_ptr`のメンバ型・参照に反映 |
| [3024][lwg3024] | variant's copies must be deleted instead of disabled via SFINAE | 完了: コピーがSFINAE除外ではなく`delete`定義される旨を`variant`コンストラクタの参照に反映 |
| [2958][lwg2958] | Moves improperly defined as deleted | 完了: `pair`/`tuple`のムーブ代入が`delete`ではなくオーバーロード解決不参加へ修正された旨を`op_assign`の参照に反映 |

[lwg1169]: http://wg21.cmeerw.net/lwg/issue1169
[lwg2062]: http://wg21.cmeerw.net/lwg/issue2062
[lwg2072]: http://wg21.cmeerw.net/lwg/issue2072
[lwg2101]: http://wg21.cmeerw.net/lwg/issue2101
[lwg2111]: http://wg21.cmeerw.net/lwg/issue2111
[lwg2119]: http://wg21.cmeerw.net/lwg/issue2119
[lwg2127]: http://wg21.cmeerw.net/lwg/issue2127
[lwg2133]: http://wg21.cmeerw.net/lwg/issue2133
[lwg2156]: http://wg21.cmeerw.net/lwg/issue2156
[lwg2166]: http://wg21.cmeerw.net/lwg/issue2166
[lwg2181]: http://wg21.cmeerw.net/lwg/issue2181
[lwg2192]: http://wg21.cmeerw.net/lwg/issue2192
[lwg2218]: http://wg21.cmeerw.net/lwg/issue2218
[lwg2219]: http://wg21.cmeerw.net/lwg/issue2219
[lwg2221]: http://wg21.cmeerw.net/lwg/issue2221
[lwg2223]: http://wg21.cmeerw.net/lwg/issue2223
[lwg2224]: http://wg21.cmeerw.net/lwg/issue2224
[lwg2234]: http://wg21.cmeerw.net/lwg/issue2234
[lwg2244]: http://wg21.cmeerw.net/lwg/issue2244
[lwg2250]: http://wg21.cmeerw.net/lwg/issue2250
[lwg2259]: http://wg21.cmeerw.net/lwg/issue2259
[lwg2260]: http://wg21.cmeerw.net/lwg/issue2260
[lwg2261]: http://wg21.cmeerw.net/lwg/issue2261
[lwg2268]: http://wg21.cmeerw.net/lwg/issue2268
[lwg2768]: http://wg21.cmeerw.net/lwg/issue2768
[lwg2269]: http://wg21.cmeerw.net/lwg/issue2269
[lwg2769]: http://wg21.cmeerw.net/lwg/issue2769
[lwg2273]: http://wg21.cmeerw.net/lwg/issue2273
[lwg2276]: http://wg21.cmeerw.net/lwg/issue2276
[lwg2296]: http://wg21.cmeerw.net/lwg/issue2296
[lwg2309]: http://wg21.cmeerw.net/lwg/issue2309
[lwg2310]: http://wg21.cmeerw.net/lwg/issue2310
[lwg2312]: http://wg21.cmeerw.net/lwg/issue2312
[lwg2328]: http://wg21.cmeerw.net/lwg/issue2328
[lwg2336]: http://wg21.cmeerw.net/lwg/issue2336
[lwg2353]: http://wg21.cmeerw.net/lwg/issue2353
[lwg2367]: http://wg21.cmeerw.net/lwg/issue2367
[lwg2380]: http://wg21.cmeerw.net/lwg/issue2380
[lwg2384]: http://wg21.cmeerw.net/lwg/issue2384
[lwg2385]: http://wg21.cmeerw.net/lwg/issue2385
[lwg2393]: http://wg21.cmeerw.net/lwg/issue2393
[lwg2394]: http://wg21.cmeerw.net/lwg/issue2394
[lwg2422]: http://wg21.cmeerw.net/lwg/issue2422
[lwg2426]: http://wg21.cmeerw.net/lwg/issue2426
[lwg2435]: http://wg21.cmeerw.net/lwg/issue2435
[lwg2436]: http://wg21.cmeerw.net/lwg/issue2436
[lwg2441]: http://wg21.cmeerw.net/lwg/issue2441
[lwg2542]: http://wg21.cmeerw.net/lwg/issue2542
[lwg2447]: http://wg21.cmeerw.net/lwg/issue2447
[lwg2450]: http://wg21.cmeerw.net/lwg/issue2450
[lwg2458]: http://wg21.cmeerw.net/lwg/issue2458
[lwg2460]: http://wg21.cmeerw.net/lwg/issue2460
[lwg2462]: http://wg21.cmeerw.net/lwg/issue2462
[lwg2466]: http://wg21.cmeerw.net/lwg/issue2466
[lwg2468]: http://wg21.cmeerw.net/lwg/issue2468
[lwg2469]: http://wg21.cmeerw.net/lwg/issue2469
[lwg2473]: http://wg21.cmeerw.net/lwg/issue2473
[lwg2475]: http://wg21.cmeerw.net/lwg/issue2475
[lwg2476]: http://wg21.cmeerw.net/lwg/issue2476
[lwg2477]: http://wg21.cmeerw.net/lwg/issue2477
[lwg2483]: http://wg21.cmeerw.net/lwg/issue2483
[lwg2484]: http://wg21.cmeerw.net/lwg/issue2484
[lwg2485]: http://wg21.cmeerw.net/lwg/issue2485
[lwg2486]: http://wg21.cmeerw.net/lwg/issue2486
[lwg2487]: http://wg21.cmeerw.net/lwg/issue2487
[lwg2489]: http://wg21.cmeerw.net/lwg/issue2489
[lwg2492]: http://wg21.cmeerw.net/lwg/issue2492
[lwg2495]: http://wg21.cmeerw.net/lwg/issue2495
[lwg2503]: http://wg21.cmeerw.net/lwg/issue2503
[lwg2510]: http://wg21.cmeerw.net/lwg/issue2510
[lwg2514]: http://wg21.cmeerw.net/lwg/issue2514
[lwg2519]: http://wg21.cmeerw.net/lwg/issue2519
[lwg2520]: http://wg21.cmeerw.net/lwg/issue2520
[lwg2522]: http://wg21.cmeerw.net/lwg/issue2522
[lwg2523]: http://wg21.cmeerw.net/lwg/issue2523
[lwg2531]: http://wg21.cmeerw.net/lwg/issue2531
[lwg2534]: http://wg21.cmeerw.net/lwg/issue2534
[lwg2536]: http://wg21.cmeerw.net/lwg/issue2536
[lwg2537]: http://wg21.cmeerw.net/lwg/issue2537
[lwg2539]: http://wg21.cmeerw.net/lwg/issue2539
[lwg2540]: http://wg21.cmeerw.net/lwg/issue2540
[lwg2544]: http://wg21.cmeerw.net/lwg/issue2544
[lwg2545]: http://wg21.cmeerw.net/lwg/issue2545
[lwg2549]: http://wg21.cmeerw.net/lwg/issue2549
[lwg2550]: http://wg21.cmeerw.net/lwg/issue2550
[lwg2556]: http://wg21.cmeerw.net/lwg/issue2556
[lwg2557]: http://wg21.cmeerw.net/lwg/issue2557
[lwg2558]: http://wg21.cmeerw.net/lwg/issue2558
[lwg2559]: http://wg21.cmeerw.net/lwg/issue2559
[lwg2560]: http://wg21.cmeerw.net/lwg/issue2560
[lwg2562]: http://wg21.cmeerw.net/lwg/issue2562
[lwg2565]: http://wg21.cmeerw.net/lwg/issue2565
[lwg2566]: http://wg21.cmeerw.net/lwg/issue2566
[lwg2567]: http://wg21.cmeerw.net/lwg/issue2567
[lwg2569]: http://wg21.cmeerw.net/lwg/issue2569
[lwg2571]: http://wg21.cmeerw.net/lwg/issue2571
[lwg2572]: http://wg21.cmeerw.net/lwg/issue2572
[lwg2574]: http://wg21.cmeerw.net/lwg/issue2574
[lwg2575]: http://wg21.cmeerw.net/lwg/issue2575
[lwg2576]: http://wg21.cmeerw.net/lwg/issue2576
[lwg2577]: http://wg21.cmeerw.net/lwg/issue2577
[lwg2578]: http://wg21.cmeerw.net/lwg/issue2578
[lwg2579]: http://wg21.cmeerw.net/lwg/issue2579
[lwg2581]: http://wg21.cmeerw.net/lwg/issue2581
[lwg2582]: http://wg21.cmeerw.net/lwg/issue2582
[lwg2583]: http://wg21.cmeerw.net/lwg/issue2583
[lwg2584]: http://wg21.cmeerw.net/lwg/issue2584
[lwg2585]: http://wg21.cmeerw.net/lwg/issue2585
[lwg2586]: http://wg21.cmeerw.net/lwg/issue2586
[lwg2589]: http://wg21.cmeerw.net/lwg/issue2589
[lwg2590]: http://wg21.cmeerw.net/lwg/issue2590
[lwg2591]: http://wg21.cmeerw.net/lwg/issue2591
[lwg2596]: http://wg21.cmeerw.net/lwg/issue2596
[lwg2598]: http://wg21.cmeerw.net/lwg/issue2598
[lwg2667]: http://wg21.cmeerw.net/lwg/issue2667
[lwg2669]: http://wg21.cmeerw.net/lwg/issue2669
[lwg2670]: http://wg21.cmeerw.net/lwg/issue2670
[lwg2671]: http://wg21.cmeerw.net/lwg/issue2671
[lwg2673]: http://wg21.cmeerw.net/lwg/issue2673
[lwg2696]: http://wg21.cmeerw.net/lwg/issue2696
[lwg2664]: http://wg21.cmeerw.net/lwg/issue2664
[lwg2672]: http://wg21.cmeerw.net/lwg/issue2672
[lwg2674]: http://wg21.cmeerw.net/lwg/issue2674
[lwg2676]: http://wg21.cmeerw.net/lwg/issue2676
[lwg2678]: http://wg21.cmeerw.net/lwg/issue2678
[lwg2679]: http://wg21.cmeerw.net/lwg/issue2679
[lwg2680]: http://wg21.cmeerw.net/lwg/issue2680
[lwg2681]: http://wg21.cmeerw.net/lwg/issue2681
[lwg2683]: http://wg21.cmeerw.net/lwg/issue2683
[lwg2684]: http://wg21.cmeerw.net/lwg/issue2684
[lwg2685]: http://wg21.cmeerw.net/lwg/issue2685
[lwg2686]: http://wg21.cmeerw.net/lwg/issue2686
[lwg2687]: http://wg21.cmeerw.net/lwg/issue2687
[lwg2688]: http://wg21.cmeerw.net/lwg/issue2688
[lwg2689]: http://wg21.cmeerw.net/lwg/issue2689
[lwg2694]: http://wg21.cmeerw.net/lwg/issue2694
[lwg2698]: http://wg21.cmeerw.net/lwg/issue2698
[lwg2699]: http://wg21.cmeerw.net/lwg/issue2699
[lwg2706]: http://wg21.cmeerw.net/lwg/issue2706
[lwg2707]: http://wg21.cmeerw.net/lwg/issue2707
[lwg2710]: http://wg21.cmeerw.net/lwg/issue2710
[lwg2704]: http://wg21.cmeerw.net/lwg/issue2704
[lwg2709]: http://wg21.cmeerw.net/lwg/issue2709
[lwg2711]: http://wg21.cmeerw.net/lwg/issue2711
[lwg2712]: http://wg21.cmeerw.net/lwg/issue2712
[lwg2716]: http://wg21.cmeerw.net/lwg/issue2716
[lwg2718]: http://wg21.cmeerw.net/lwg/issue2718
[lwg2719]: http://wg21.cmeerw.net/lwg/issue2719
[lwg2720]: http://wg21.cmeerw.net/lwg/issue2720
[lwg2721]: http://wg21.cmeerw.net/lwg/issue2721
[lwg2722]: http://wg21.cmeerw.net/lwg/issue2722
[lwg2723]: http://wg21.cmeerw.net/lwg/issue2723
[lwg2724]: http://wg21.cmeerw.net/lwg/issue2724
[lwg2725]: http://wg21.cmeerw.net/lwg/issue2725
[lwg2726]: http://wg21.cmeerw.net/lwg/issue2726
[lwg2727]: http://wg21.cmeerw.net/lwg/issue2727
[lwg2728]: http://wg21.cmeerw.net/lwg/issue2728
[lwg2729]: http://wg21.cmeerw.net/lwg/issue2729
[lwg2732]: http://wg21.cmeerw.net/lwg/issue2732
[lwg2735]: http://wg21.cmeerw.net/lwg/issue2735
[lwg2736]: http://wg21.cmeerw.net/lwg/issue2736
[lwg2738]: http://wg21.cmeerw.net/lwg/issue2738
[lwg2739]: http://wg21.cmeerw.net/lwg/issue2739
[lwg2740]: http://wg21.cmeerw.net/lwg/issue2740
[lwg2742]: http://wg21.cmeerw.net/lwg/issue2742
[lwg2744]: http://wg21.cmeerw.net/lwg/issue2744
[lwg2747]: http://wg21.cmeerw.net/lwg/issue2747
[lwg2748]: http://wg21.cmeerw.net/lwg/issue2748
[lwg2749]: http://wg21.cmeerw.net/lwg/issue2749
[lwg2752]: http://wg21.cmeerw.net/lwg/issue2752
[lwg2754]: http://wg21.cmeerw.net/lwg/issue2754
[lwg2755]: http://wg21.cmeerw.net/lwg/issue2755
[lwg2756]: http://wg21.cmeerw.net/lwg/issue2756
[lwg2758]: http://wg21.cmeerw.net/lwg/issue2758
[lwg2759]: http://wg21.cmeerw.net/lwg/issue2759
[lwg2760]: http://wg21.cmeerw.net/lwg/issue2760
[lwg2765]: http://wg21.cmeerw.net/lwg/issue2765
[lwg2767]: http://wg21.cmeerw.net/lwg/issue2767
[lwg2770]: http://wg21.cmeerw.net/lwg/issue2770
[lwg2771]: http://wg21.cmeerw.net/lwg/issue2771
[lwg2773]: http://wg21.cmeerw.net/lwg/issue2773
[lwg2777]: http://wg21.cmeerw.net/lwg/issue2777
[lwg2778]: http://wg21.cmeerw.net/lwg/issue2778
[lwg2781]: http://wg21.cmeerw.net/lwg/issue2781
[lwg2782]: http://wg21.cmeerw.net/lwg/issue2782
[lwg2784]: http://wg21.cmeerw.net/lwg/issue2784
[lwg2785]: http://wg21.cmeerw.net/lwg/issue2785
[lwg2786]: http://wg21.cmeerw.net/lwg/issue2786
[lwg2787]: http://wg21.cmeerw.net/lwg/issue2787
[lwg2788]: http://wg21.cmeerw.net/lwg/issue2788
[lwg2789]: http://wg21.cmeerw.net/lwg/issue2789
[lwg2790]: http://wg21.cmeerw.net/lwg/issue2790
[lwg2794]: http://wg21.cmeerw.net/lwg/issue2794
[lwg2795]: http://wg21.cmeerw.net/lwg/issue2795
[lwg2796]: http://wg21.cmeerw.net/lwg/issue2796
[lwg2801]: http://wg21.cmeerw.net/lwg/issue2801
[lwg2802]: http://wg21.cmeerw.net/lwg/issue2802
[lwg2804]: http://wg21.cmeerw.net/lwg/issue2804
[lwg2806]: http://wg21.cmeerw.net/lwg/issue2806
[lwg2807]: http://wg21.cmeerw.net/lwg/issue2807
[lwg2824]: http://wg21.cmeerw.net/lwg/issue2824
[lwg2826]: http://wg21.cmeerw.net/lwg/issue2826
[lwg2834]: http://wg21.cmeerw.net/lwg/issue2834
[lwg2835]: http://wg21.cmeerw.net/lwg/issue2835
[lwg2836]: http://wg21.cmeerw.net/lwg/issue2836
[lwg2837]: http://wg21.cmeerw.net/lwg/issue2837
[lwg2838]: http://wg21.cmeerw.net/lwg/issue2838
[lwg2842]: http://wg21.cmeerw.net/lwg/issue2842
[lwg2850]: http://wg21.cmeerw.net/lwg/issue2850
[lwg2853]: http://wg21.cmeerw.net/lwg/issue2853
[lwg2855]: http://wg21.cmeerw.net/lwg/issue2855
[lwg2857]: http://wg21.cmeerw.net/lwg/issue2857
[lwg2861]: http://wg21.cmeerw.net/lwg/issue2861
[lwg2866]: http://wg21.cmeerw.net/lwg/issue2866
[lwg2868]: http://wg21.cmeerw.net/lwg/issue2868
[lwg2872]: http://wg21.cmeerw.net/lwg/issue2872
[lwg2873]: http://wg21.cmeerw.net/lwg/issue2873
[lwg2874]: http://wg21.cmeerw.net/lwg/issue2874
[lwg2875]: http://wg21.cmeerw.net/lwg/issue2875
[lwg2876]: http://wg21.cmeerw.net/lwg/issue2876
[lwg2878]: http://wg21.cmeerw.net/lwg/issue2878
[lwg2890]: http://wg21.cmeerw.net/lwg/issue2890
[lwg2900]: http://wg21.cmeerw.net/lwg/issue2900
[lwg2903]: http://wg21.cmeerw.net/lwg/issue2903
[lwg2904]: http://wg21.cmeerw.net/lwg/issue2904
[lwg2905]: http://wg21.cmeerw.net/lwg/issue2905
[lwg2908]: http://wg21.cmeerw.net/lwg/issue2908
[lwg2911]: http://wg21.cmeerw.net/lwg/issue2911
[lwg2921]: http://wg21.cmeerw.net/lwg/issue2921
[lwg2934]: http://wg21.cmeerw.net/lwg/issue2934
[lwg2444]: http://wg21.cmeerw.net/lwg/issue2444
[lwg2593]: http://wg21.cmeerw.net/lwg/issue2593
[lwg2597]: http://wg21.cmeerw.net/lwg/issue2597
[lwg2783]: http://wg21.cmeerw.net/lwg/issue2783
[lwg2932]: http://wg21.cmeerw.net/lwg/issue2932
[lwg2937]: http://wg21.cmeerw.net/lwg/issue2937
[lwg2940]: http://wg21.cmeerw.net/lwg/issue2940
[lwg2942]: http://wg21.cmeerw.net/lwg/issue2942
[lwg2954]: http://wg21.cmeerw.net/lwg/issue2954
[lwg2961]: http://wg21.cmeerw.net/lwg/issue2961
[lwg2966]: http://wg21.cmeerw.net/lwg/issue2966
[lwg2974]: http://wg21.cmeerw.net/lwg/issue2974
[lwg2901]: http://wg21.cmeerw.net/lwg/issue2901
[lwg2956]: http://wg21.cmeerw.net/lwg/issue2956
[lwg2952]: http://wg21.cmeerw.net/lwg/issue2952
[lwg2870]: http://wg21.cmeerw.net/lwg/issue2870
[lwg2935]: http://wg21.cmeerw.net/lwg/issue2935
[lwg2941]: http://wg21.cmeerw.net/lwg/issue2941
[lwg2944]: http://wg21.cmeerw.net/lwg/issue2944
[lwg2945]: http://wg21.cmeerw.net/lwg/issue2945
[lwg2948]: http://wg21.cmeerw.net/lwg/issue2948
[lwg2950]: http://wg21.cmeerw.net/lwg/issue2950
[lwg2953]: http://wg21.cmeerw.net/lwg/issue2953
[lwg2964]: http://wg21.cmeerw.net/lwg/issue2964
[lwg2965]: http://wg21.cmeerw.net/lwg/issue2965
[lwg2972]: http://wg21.cmeerw.net/lwg/issue2972
[lwg2976]: http://wg21.cmeerw.net/lwg/issue2976
[lwg2977]: http://wg21.cmeerw.net/lwg/issue2977
[lwg2978]: http://wg21.cmeerw.net/lwg/issue2978
[lwg2979]: http://wg21.cmeerw.net/lwg/issue2979
[lwg2980]: http://wg21.cmeerw.net/lwg/issue2980
[lwg2981]: http://wg21.cmeerw.net/lwg/issue2981
[lwg2982]: http://wg21.cmeerw.net/lwg/issue2982
[lwg2988]: http://wg21.cmeerw.net/lwg/issue2988
[lwg2993]: http://wg21.cmeerw.net/lwg/issue2993
[lwg2998]: http://wg21.cmeerw.net/lwg/issue2998
[lwg3001]: http://wg21.cmeerw.net/lwg/issue3001
[lwg3024]: http://wg21.cmeerw.net/lwg/issue3024
[lwg2958]: http://wg21.cmeerw.net/lwg/issue2958