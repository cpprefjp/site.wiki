# C++14の対応状況

本Webサイトが提供する、ライブラリリファレンスの、C++14への対応状況です。

以下のページを参考に、対応状況の表を作りました。

- [libc++ C++1Y Status](http://libcxx.llvm.org/cxx1y_status.html)


## 大きな機能追加・変更

| 提案文書       | 説明                                 | 対応状況(空 or 完了 or 対応しない) |
|----------------|--------------------------------------|----------------------|
| [N3421][n3421] | 比較関数オブジェクトのジェネリック化 | 完了 |
| [N3462][n3462] | `result_of`をSFINAEフレンドリーに      | 完了 |
| [N3469][n3469] | `chrono`の`constexpr`対応                | 完了 |
| [N3470][n3470] | `array`の`constexpr`対応              | 完了 |
| [N3471][n3471] | ユーティリティの`constexpr`対応(ムーブ関係、`pair`、`tuple`、`initializer_list`が対象) | 完了 |
| [N3302][n3302] | `complex`の`constexpr`対応               | 完了 |
| [N3545][n3545] | `integral_constant`を改善し、関数呼び出し演算子を追加      | 完了 |
| [N3644][n3644] | Null Forward Iterators                               | 対応しない<br/> 現状、イテレータの要件を書く場所がない |
| [N3668][n3668] | `std::exchange()`                                    | 完了 |
| [N3658][n3658] | コンパイル時の整数シーケンス                       | 完了 |
| [N3670][n3670] | 型を指定して、タプルの要素を取得する                    | 完了 |
| [N3671][n3671] | 2つのシーケンス範囲を扱うアルゴリズムに、<br/>`last2`を受け取るオーバーロードを追加 | 完了 |
| [N3656][n3656] | `make_unique`                                        | 完了 |
| [N3654][n3654] | 文字列のクォート修飾                                   | 完了 |
| [N3642][n3642] | `basic_string`と`duration`のリテラル               | 完了 |
| [N3655][n3655] | Type Traitsのエイリアステンプレート版を追加 (part 4以外)        | 完了 |
| [N3657][n3657] | 連想コンテナに、異種混合の比較を追加する | 完了 |
| [N3669][n3669] | `constexpr`メンバ関数に`const`修飾を<br/>付けられるようになったので、<br/>標準ライブラリに適用 | 完了 |
| [N3659][n3659] | 共有ロック機能として、`<shared_mutex>`ヘッダを追加                | 完了 |
| [N3779][n3779] | `std::complex`のユーザー定義リテラル                             | 完了 |
| [N3789][n3789] | `<functional>`ライブラリに`constexpr`を追加                      | 完了 |
| [N3778][n3778] | サイズ付きのデアロケート                                          | 完了 |
| [N3924][n3924] | `rand()`の非推奨化                                       | 完了 |
| [N3887][n3887] | `tuple_element`のエイリアステンプレート対応                  | 完了 |
| [N3891][n3891] | `shared_mutex`クラスを`shared_timed_mutex`に改名   | 完了 |


[n3421]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3421.htm
[n3462]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3462.html
[n3469]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3469.html
[n3470]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3470.html
[n3471]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3471.html
[n3302]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3302.html
[n3545]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3545.pdf
[n3642]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3642.pdf
[n3644]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3644.pdf
[n3654]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3654.html
[n3655]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3655.pdf
[n3656]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3656.htm
[n3657]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3657.htm
[n3658]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3658.html
[n3659]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3659.html
[n3668]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3668.html
[n3669]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3669.pdf
[n3670]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3670.html
[n3671]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3671.html
[n3778]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3778.html
[n3779]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3779.pdf
[n3789]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3789.htm
[n3887]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n3887.pdf
[n3891]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n3891.pdf
[n3924]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n3924.htm


## 小さな変更

| [LWG DR](http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html) | 説明                                 | 対応状況(空 or 完了 or 対応しない) |
|------|--------------------------------------|----------------------|
| [1214][lwg1214] | キーの不変性に関する連想コンテナの要件が<br/>不足している & 一貫していない | 対応しない<br/>文面整理のため、こちらのサイトに影響がない |
| [2009][lwg2009] | 数値-文字列間の変換での、範囲外の値が発生した<br/>エラー報告に、`ERANGE`を考慮する | 完了 |
| [2010][lwg2010] | `is_bind_expression`と`is_placeholder`が<br/>特殊化できないように読める | 完了 |
| [2015][lwg2015] | いくつかの型特性の要件が間違っている | 完了 |
| [2021][lwg2021] | `result_of`の使い方が間違っている | 完了<br/>bind側はとくに対応していない |
| 2028 | messages_base::catalog overspecified | 完了<br/>`messages_base`の`catalog`を未規定の符号付き整数型に変更 |
| [2033][lwg2033] | `reserve()`、`shrink_to_fit()`、<br/>`resize()`メンバ関数の事前条件 | 完了 |
| [2039][lwg2039] | `std::reverse`の効果が間違っている。<br/>`std::copy_if`に戻り値の仕様がない。 | 完了 |
| [2044][lwg2044] | copy関係のアルゴリズムについて、<br/>「Stable」の定義がない | 対応しない |
| [2045][lwg2045] | `forward_list`の`merge()`と`splice_after()`に、<br/>アロケータが等価であることの要件を追加 | 完了 |
| [2047][lwg2047] | `unique_ptr`のムーブ代入演算子の、効果が間違っている | 完了 |
| [2050][lwg2050] | 非順序連想コンテナがデータメンバ型の定義に<br/>`allocator_traits`を使用していない | 完了 |
| [2053][lwg2053] | `regex_constants`のビットマスク定数に、<br/>不要な`static`が付いている | 完了 |
| [2061][lwg2061] | `make_move_iterator()`関数に配列を渡すと、<br/>ポインタに推論されない問題 | 完了 |
| [2064][lwg2064] | `basic_string`の`noexcept`仕様に問題あり | 完了 |
| [2065][lwg2065] | アロケータインタフェースの最小要件 | 対応しない<br/>現状、アロケータの要件を書く場所がない |
| [2067][lwg2067] | `packaged_task`と`basic_ostream`の<br/>コピー不可指定が間違っている | `packaged_task`は完了 |
| [2069][lwg2069] | `basic_string`のムーブコンストラクタについて、<br/>例外の仕様が不整合を起こしている | 完了 |
| [2096][lwg2096] | `future::get`の制約が不正 | 完了 |
| [2102][lwg2102] | `std::launch`が「実装定義のビットマスク型」という<br/>仕様になっているが、実装定義である必要はない | 完了 |
| [2071][lwg2071] | `std::valarray`のムーブ代入について、計算量が<br/>定数時間と記載していたが、線形時間の間違い | 完了 |
| [2074][lwg2074] | `std::reverse_copy`の効果が間違っている | 完了 |
| [2081][lwg2081] | `Allocator`要件は、`CopyConstructible`要件をincludeすべき | 対応しない<br/>現状、アロケータの要件を書く場所がない |
| [2083][lwg2083] | `weak_ptr::owner_before()`の`const`修飾 | 対応しない(ぎりぎりC++11から) |
| [2086][lwg2086] | Overly generic type support for math functions | 完了<br/>ヘッダページに記載 |
| [2099][lwg2099] | `va_start()`の用途に、不要な制約がある | 対応しない<br/>C互換ライブラリの対応は任意 |
| [2103][lwg2103] | `propagate_on_container_move_assignment`を<br/>デフォルトで`true`に | 完了 |
| [2105][lwg2105] | `const_iterator`の`value_type`に、不要な要件。 | 対応しない<br/>現状、イテレータの要件を書く場所がない |
| [2110][lwg2110] | `remove`と`remove_if`は、アルゴリズムの要件に<br/>反するswap操作はできない | 完了 |
| [2123][lwg2123] | `forward_list::merge()`のアロケータ要件を<br/>満たさなかった場合の挙動を、`list`に合わせて記載 | 完了 |
| [2005][lwg2005] | `unordered_map::insert(T&&)`の効果を、`map`と同様に簡易化 | 完了 |
| 2011 | Unexpected output required of strings | 完了<br/>`basic_string`の`<<`演算子で、パディングの決定方法を自己完結した規定として明記 |
| [2048][lwg2048] | `mem_fn`の不要なオーバーロードを削除 | 完了 |
| [2049][lwg2049] | `is_destructible`の仕様が不十分 | 完了 |
| [2056][lwg2056] | `future_errc`の列挙値が0から始まってしまっている | 完了 |
| [2058][lwg2058] | `valarray`のイテレータが無効になる条件 | 完了 |
| [2091][lwg2091] | `m.try_lock_for()`の要件に、効果が書いていた | 完了 |
| [2092][lwg2092] | `condition_variable_any`のエラー文言があいまい | 完了 |
| [2093][lwg2093] | wait系関数の「例外」節を見直し | 完了 |
| [2094][lwg2094] | `duration`の変換コンストラクタのオーバーロード解決条件に、<br/>オーバーフローしないことを追加 | 完了 |
| [2122][lwg2122] | `list`と`forward_list`における`merge()`の安定性 | 完了<br/>安定の定義については未対応 |
| [2128][lwg2128] | イテレータを取得する非メンバ関数として、<br/>`cbegin`/`cend`, `rbegin`/`rend`, `crbegin`/`crend`を追加 |  完了 |
| [2145][lwg2145] | `error_category`クラスのデフォルトコンストラクタが定義されていない | 完了 |
| 2147 | Unclear hint type in Allocator's allocate function | 対応しない<br/>アロケータ要件の表の文面整理で、名前付き要件のページがないため記載場所がない |
| [2148][lwg2148] | `std::hash`で`enum`を直接サポートするべき | 完了 |
| [2149][lwg2149] | 関数オブジェクトに、`argument_type`と`result_type`を要求していたが、<br/>持っていないものも多いため、要件から外した | 対応しない |
| [2162][lwg2162] | `allocator_traits::max_size()`に`noexcept`が付いていない | 完了 |
| [2163][lwg2163] | `nth_element`の事後状態に、`operator>`ではなく<br/>`operator<`を使用する | 完了 |
| [2169][lwg2169] | `unique_ptr::reset()`の`nullptr_t`バージョンに、効果が記載されていない | 完了 |
| [2172][lwg2172] | `shared_ptr`の`atomic_compare_exchange_*`関数に、<br/>ヌルポインタを受け付けない要件が漏れている | 完了 |
| [2080][lwg2080] | `once_flag`は無効にならない | 完了 |
| [2098][lwg2098] | `promise::set_value()`、`set_value_at_thread_exit()`の<br/>例外節を見直し | 完了 |
| [2109][lwg2109] | `hash`特殊化の要件が間違っている | 対応しない<br/>元々、要件については特に書いていなかった |
| 2130 | missing ordering constraints for fences | 完了<br/>`atomic_thread_fence`に、seq_cstフェンスが片側のみの場合の順序制約を追記 |
| [2138][lwg2138] | `atomic_flag::clear`の制限として、<br/>`consume`メモリオーダーを受け付けないようにする | 完了 |
| 2140 | notify_all_at_thread_exit synchronization | 完了<br/>`notify_all_at_thread_exit`に同期操作を追加（暗黙の`unlock()`がスレッドストレージ期間のオブジェクト破棄より後に順序付けられる） |
| [2144][lwg2144] | `type_index`の仕様に`noexcept`が抜けている | 完了 |
| [2174][lwg2174] | `wstring_convert::converted()`は`noexcept`にすべき | 完了 |
| [2175][lwg2175] | `wstring_convert`と`wbuffer_convert`のコンストラクタ要件 | `wstring_convert`は完了 |
| [2176][lwg2176] | `wstring_convert`と`wbuffer_convert`の特殊メンバ関数 | `wstring_convert`は完了 |
| 2177 | Requirements on Copy/MoveInsertable | 対応しない<br/>Copy/MoveInsertableの定義の文面整理で、名前付き要件のページがないため記載場所がない |
| [2185][lwg2185] | `future`と`shared_future`の`wait_for`/`wait_until`に、<br/>例外仕様が漏れている | 完了 |
| [2187][lwg2187] | `vector<bool>`に`emplace`と`emplace_back`が追加されていない | 完了 |
| 2190 | ordering of condition variable operations, reflects Posix discussion | 完了<br/>`condition_variable`に、操作がhappens beforeと一貫した単一の全順序で行われる旨を追記 |
| [2196][lwg2196] | `is_*[copy/move]_[constructible/assignable]`の<br/>非参照型に対する振る舞いを明確化 | 完了 |
| [2197][lwg2197] | `is_[un]signed`の算術型以外が渡された場合の仕様が明確でない | 完了 |
| [2200][lwg2200] | Container requirementsの「データ競合の回避」のところに<br/>「シーケンスコンテナ」と書いてあるが、正しい対象は全てのコンテナ | 対応しない<br/>cpprefjpに影響なし |
| 2203 | scoped_allocator_adaptor uses wrong argument types for piecewise construction | 完了<br/>`scoped_allocator_adaptor::construct`の`piecewise_construct`版で、引数を`move`で渡し内側アロケータに`inner_allocator()`を使うよう修正 |
| [2207][lwg2207] | `basic_string::at`には要件節が必要ない | 完了 |
| 2209 | assign() overspecified for sequence containers | 対応しない<br/>各コンテナの`assign`の重複した効果規定を削除する文面整理で、こちらのサイトに影響がない |
| [2210][lwg2210] | コンテナに、アロケータを伝搬させるコンストラクタが不足している | 完了 |
| 2211 | Replace ambiguous use of "Allocator" in container requirements | 対応しない<br/>コンテナのアロケータ引数を`const allocator_type&`と明記する文面整理で、宣言は既にその形で記載済み |
| [2222][lwg2222] | `forward_list`の単一要素版`splice_after()`について、<br/>ポインタと参照の有効性を説明する対象が間違っている | 完了 |
| [2225][lwg2225] | ヘッダのインクルードチェックに関する要件が現実的ではない | 対応しない |
| 2229 | Standard code conversion facets underspecified | 完了<br/>`codecvt_utf8`／`codecvt_utf16`／`codecvt_utf8_utf16`の宣言に、コンストラクタとデストラクタを明記 |
| [2231][lwg2231] | DR 704で削除された、シーケンスコンテナの<br/>`clear()`メンバ関数の計算量保証を再度入れる | 完了 |
| [2235][lwg2235] | `basic_string`のコンストラクタに、<br/>適切な要件を設定して未定義動作をなくす | 完了 |
| [2141][lwg2141] | `common_type`は参照型を返すべきではない | 完了 |
| [2246][lwg2246] | `unique_ptr`のデリータを代入する文言が曖昧 | 完了 |
| [2247][lwg2247] | `is_null_pointer`型特性を追加 | 完了 |
| 2085 | Wrong description of effect 1 of basic_istream::ignore | 完了<br/>`basic_istream::ignore`の効果に、`n`文字入力による終了条件を明記 |
| [2087][lwg2087] | `iostream_category()`と`noexcept` | 完了 |
| [2143][lwg2143] | `ios_base::xalloc`はスレッドセーフにすべき | 完了 |
| [2150][lwg2150] | `find_end`の仕様が明確でない | 対応しない<br/>cpprefjpの解説には影響がなかった |
| [2180][lwg2180] | `std::seed_seq`オブジェクトの操作から投げられる例外 | 完了 |
| [2194][lwg2194] | コンテナアダプタが「シーケンスコンテナの要件を満たす」とあるが、そんなことはないので間違い | 対応しない<br/>cpprefjpに影響なし |
| 2013 | Do library implementers have the freedom to add constexpr? | 完了<br/>`constexpr`のページに、処理系が規格の要求を超えて標準ライブラリ関数に`constexpr`を付けられない旨を追記 |
| [2018][lwg2018] | `regex_traits::isctype`の戻り値節がおかしい | 完了 |
| [2078][lwg2078] | `async()`の例外節が不完全 | 対応しない<br/>意味はとくに変わっていない |
| [2097][lwg2097] | `thread`と`packaged_task`の関数テンプレート版コンストラクタに<br/>制約を設けるべき | 完了 |
| [2100][lwg2100] | Timed waiting functions cannot timeout if launch::async policy used | 対応しない<br/>現状、同期節を取り扱っていない |
| [2120][lwg2120] | `async()`関数に`async`と`deferred`以外の<br/>ポリシーが設定されていたら、どういう挙動をすべきか | 完了 |
| [2159][lwg2159] | `atomic_flag`の初期化 | 完了 |
| [2275][lwg2275] | `forward_as_tuple()`が`constexpr`になっていない | 完了 |
| [2284][lwg2284] | `allocator_traits::max_size`のパラメータに`const`が付いていない | 完了 |
| [2298][lwg2298] | `add_rvalue_reference`のコード例に、`noexcept`を追加<br/>`std::declval()`と同じ定義であるため | 対応しない |
| [2300][lwg2300] | `map`と`multimap`のメンバ関数の節を削減 | 対応しない<br/>規格書の書き方整理 |
|  | NB comment: GB9	Remove gets from C++14 | 完了<br/>`gets`のページを新規作成し、`<cstdio>`の一覧表へC++14で削除された旨とともに追加 |
| [2135][lwg2135] | `condition_variable::wait()`の例外送出する仕様が明確でない | 完了 |
| [2291][lwg2291] | `std::hash`が衝突DoS攻撃に対して脆弱である | 完了 |
| 2142 | packaged_task::operator() synchronization too broad? | 完了<br/>`packaged_task::operator()`の広すぎた同期の規定が削除された旨を参照に記載 |
| 2240 | Probable misuse of term "function scope" in [thread.condition] | 対応しない<br/>LWG 2135で解決済み（Status: Resolved） |
| [2252][lwg2252] | `vector`と`deque`の挿入操作において、例外に対する保証が強すぎる | 完了 |
| [2257][lwg2257] | コンテナの等値比較を、新たなアルゴリズムを使ってシンプルにする | 完了<br/>非順序連想コンテナは非対応。 |
| [2268][lwg2268] | `std::basic_string`の`append`, `assign`,<br/> `insert`, `replace`, `compare`に、デフォルト引数を追加 | 完了 |
| 2271 | regex_traits::lookup_classname specification unclear | 完了<br/>`regex_traits::lookup_classname`の、名前が認識できない場合の戻り値を`char_class_type()`と記載 |
| [2272][lwg2272] | `quoted`は文字の比較に`char_traits::eq`を使用すべき | 完了 |
| [2278][lwg2278] | `duration`のリテラルを、`std::chrono`名前空間でも<br/>使用できるようにする | 完了 |
| [2280][lwg2280] | 組み込み配列版の`begin()`と`end()`は<br/>`constexpr`と`noexcept`を付けるべき | 完了 |
| [2285][lwg2285] | `make_reverse_iterator()`関数を追加 | 完了 |
| [2299][lwg2299] | `key_compare::is_transparent`型へのアクセスに<br/>ついての効果が明確ではない | 完了 |
| [1450][lwg1450] | `regex_constants`の矛盾 | 対応しない<br/>cpprefjpには、とくに影響がなかった |
| [2003][lwg2003] | `basic_string::erase`の、例外仕様が矛盾している | 完了 |
| [2112][lwg2112] | 派生できないユーザー定義クラスの判定用に、`is_final`を追加 | 完了 |
| [2132][lwg2132] | `std::function`に、シグニチャが異なる<br/>関数オブジェクトが渡された場合の挙動があいまい | 完了 |
| 2182 | Container::[const_]reference types are misleadingly specified | 対応しない<br/>コンテナ要件の表で`X::reference`を`T&`とする文面整理で、各コンテナのメンバ型は既にその形で記載済み |
| [2188][lwg2188] | `reverse_iterator`を、`operator&`のオーバーロードに対応する | 完了 |
| [2193][lwg2193] | コンテナのデフォルトコンストラクタを非explicitにする | 完了 |
| [2205][lwg2205] | `regex_match`/`regex_search` の事後条件の表の表記は問題がある | 完了 |
| [2213][lwg2213] | `regex_replace` の戻り値は引数のコピーではない | 完了 |
| [2258][lwg2258] | 順序付き連想コンテナの`a.erase(q1, q2)`が、<br/>`q2`を直接返せない場合がある | 完了 |
| 2263 | Comparing iterators and allocator pointers with different const-character | 対応しない<br/>アロケータのポインタ型の等値関係を定義する文面整理で、名前付き要件のページがないため記載場所がない |
| 2293 | Wrong facet used by num_put::do_put | 完了<br/>`num_put::do_put`の`bool`版が`numpunct`のファセットを使うことを参照に記載 |
| [2301][lwg2301] | `std::tie()`が`constexpr`になっていない | 完了 |
| [2304][lwg2304] | 非順序連想コンテナの`count()`メンバ関数について、<br/>計算量が間違っている | 完了 |
| [2306][lwg2306] | `match_results::reference`が`const value_type&`になっているが、<br/>`value_type&`が正しい | 完了 |
| [2308][lwg2308] | コンテナのデストラクタの要件を、<br/>動的メモリ確保しない`std::array`を考慮したものにする | 対応しない |
| [2313][lwg2313] | `tuple_size`は常に`integral_constant`から派生すべき | 完了 |
| [2314][lwg2314] | `apply()`は`decltype(auto)`を返し、<br/>`tuple_size`の前に`decay_t`を使うべき | 対応しない<br/>規格書中のサンプルコードの問題 |
| [2315][lwg2315] | `weak_ptr`をムーブ可能にすべき   | 完了 |
| [2316][lwg2316] | `weak_ptr::lock()`をアトミックに | 完了 |
| [2317][lwg2317] | 型のクエリに関する特性クラスは、<br/>`size_t`を返す`UnaryTypeTraits`であるべき | 対応しない |
| [2320][lwg2320] | `select_on_container_copy_construction()`によって<br/>返されるアロケータオブジェクトを、コンテナのコピーコンストラクタの第1パラメータに使用する、<br/>と書かれていたが、アロケータのパラメータ位置は任意なので間違い | 対応しない |
| [2322][lwg2322] | `Associative(initializer_list, stuff)`の<br/>コンストラクタ仕様が不十分 | 完了 |
| [2323][lwg2323] | `vector::resize(n, t)`と`deque::resize(n, t)`の<br/>仕様を簡易化すべし | 完了 |
| [2324][lwg2324] | 挿入イテレータのコンストラクタは、ポインタ取得に`addressof()`関数を使用すべき | 完了 |
| [2329][lwg2329] | `match_results` を伴う `regex_match()`/`regex_search()` は一時`string`オブジェクトを禁止すべし | 完了 |
| [2330][lwg2330] | `regex("meow", regex::icase)` のような文法指定が無いものは禁止されてるが、許可すべきだ | 完了 |
| [2332][lwg2332] | `regex_iterator`と`regex_token_iterator`は、一時`regex`オブジェクトを禁止すべし | 完了 |
| 2339 | Wording issue in nth_element | 完了<br/>`nth_element`に`nth == last`の場合の除外を追記 |
| 2341 | Inconsistency between basic_ostream::seekp(pos) and basic_ostream::seekp(off, dir) | 完了<br/>`basic_ostream::seekp`の相対位置指定版も失敗時に`failbit`を設定することを記載 |
| [2344][lwg2344] | `quoted()`が、パディングとの相互作用について不明確 | 完了 |
| [2346][lwg2346] | `integral_constant`のメンバ関数に、`noexcept`指定を付けるべき | 完了 |
| [2350][lwg2350] | `min`、`max`、`minmax`の`constexpr`化 | 完了 |
| 2356 | Stability of erasure in unordered associative containers | 完了<br/>`unordered_*`の`erase`に、削除されなかった要素の相対順序が保たれる旨を追記 |
| 2357 | Remaining "Assignable" requirement | 完了<br/>`partition_copy`の要件を`Assignable`から*CopyAssignable*へ |
| [2359][lwg2359] | `regex_constants::nosubs` は `basic_regex::mark_count()` にどのような影響を与えるのか？ | 完了<br/>`regex_constants::nosubs`が、いかなる部分式もマークされたものとして扱わない指定であることを明記 |
| [2360][lwg2360] | `reverse_iterator`の間接参照演算子が、<br/>データ競合を考慮していない | 完了 |
| [2104][lwg2104] | `unique_lock`のムーブ代入演算子から`noexcept`を外すべき | 完了 |
| 2186 | Incomplete action on async/launch::deferred | 完了<br/>`async`の`launch::deferred`でも、戻り値と例外が共有状態へ格納される旨を追記 |
| [2075][lwg2075] | 進行保証、ロックフリーのプロパティ、仮定のスケジューリング | 対応なし(ロックフリーという言葉の定義を追加) |
| [2288][lwg2288] | shared mutexの要件に不整合 | 完了 |
| [2396][lwg2396] | `underlying_type`に完全型であることの要件が明記された | 完了 |

[lwg1214]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#1214
[lwg1450]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#1450
[lwg2003]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2003
[lwg2005]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2005
[lwg2009]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2009
[lwg2010]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2010
[lwg2015]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2015
[lwg2018]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2018
[lwg2021]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2021
[lwg2033]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2033
[lwg2039]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2039
[lwg2044]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2044
[lwg2045]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2045
[lwg2047]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2047
[lwg2048]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2048
[lwg2049]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2049
[lwg2050]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2050
[lwg2053]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2053
[lwg2056]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2056
[lwg2058]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2058
[lwg2061]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2061
[lwg2064]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2064
[lwg2065]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2065
[lwg2067]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2067
[lwg2069]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2069
[lwg2071]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2071
[lwg2074]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2074
[lwg2075]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2075
[lwg2078]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2078
[lwg2080]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2080
[lwg2081]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2081
[lwg2083]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2083
[lwg2086]: http://cplusplus.github.io/LWG/lwg-defects.html#2086
[lwg2087]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2087
[lwg2091]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2091
[lwg2092]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2092
[lwg2093]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2093
[lwg2094]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2094
[lwg2096]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2096
[lwg2097]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2097
[lwg2098]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2098
[lwg2099]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2099
[lwg2100]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2100
[lwg2102]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2102
[lwg2103]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2103
[lwg2104]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2104
[lwg2105]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2105
[lwg2109]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2109
[lwg2110]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2110
[lwg2112]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2112
[lwg2120]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2120
[lwg2122]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2122
[lwg2123]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2123
[lwg2128]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2128
[lwg2132]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2132
[lwg2135]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2135
[lwg2138]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2138
[lwg2141]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2141
[lwg2143]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2143
[lwg2144]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2144
[lwg2145]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2145
[lwg2148]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2148
[lwg2149]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2149
[lwg2150]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2150
[lwg2159]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2159
[lwg2162]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2162
[lwg2163]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2163
[lwg2169]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2169
[lwg2172]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2172
[lwg2174]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2174
[lwg2175]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2175
[lwg2176]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2176
[lwg2180]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2180
[lwg2185]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2185
[lwg2187]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2187
[lwg2188]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2188
[lwg2193]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2193
[lwg2194]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2194
[lwg2196]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2196
[lwg2197]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2197
[lwg2200]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2200
[lwg2205]: http://cplusplus.github.io/LWG/lwg-defects.html#2205
[lwg2207]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2207
[lwg2210]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2210
[lwg2213]: http://cplusplus.github.io/LWG/lwg-defects.html#2213
[lwg2222]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2222
[lwg2225]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2225
[lwg2235]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2235
[lwg2246]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2246
[lwg2247]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2247
[lwg2252]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2252
[lwg2257]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2257
[lwg2258]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2258
[lwg2268]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2268
[lwg2272]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2272
[lwg2275]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2275
[lwg2278]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2278
[lwg2280]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-active.html#2280
[lwg2231]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2231
[lwg2284]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2284
[lwg2285]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2285
[lwg2288]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2288
[lwg2291]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2291
[lwg2298]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2298
[lwg2299]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2299
[lwg2300]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2300
[lwg2301]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2301
[lwg2315]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2315
[lwg2316]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2316
[lwg2304]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2304
[lwg2306]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2306
[lwg2308]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2308
[lwg2313]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2313
[lwg2314]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2314
[lwg2317]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2317
[lwg2320]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2320
[lwg2322]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2322
[lwg2323]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2323
[lwg2324]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2324
[lwg2329]: http://cplusplus.github.io/LWG/lwg-defects.html#2329
[lwg2330]: http://cplusplus.github.io/LWG/lwg-defects.html#2330
[lwg2332]: http://cplusplus.github.io/LWG/lwg-defects.html#2332
[lwg2344]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2344
[lwg2346]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2346
[lwg2350]: http://cplusplus.github.io/LWG/lwg-defects.html#2350
[lwg2359]: http://cplusplus.github.io/LWG/lwg-defects.html#2359
[lwg2360]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2360
[lwg2396]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2396