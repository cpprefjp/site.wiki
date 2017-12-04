# C++20の対応状況
## 参照記事
- [Trip report: Summer ISO C++ standards meeting (Toronto)](https://herbsutter.com/2017/07/15/trip-report-summer-iso-c-standards-meeting-toronto/)
- [2017 Toronto ISO C++ Committee Discussion Thread (Concepts in C++20; Coroutines, Ranges and Networking TSes published)](https://www.reddit.com/r/cpp/comments/6ngkgc/2017_toronto_iso_c_committee_discussion_thread/)
- [2017 Albuquerque ISO C++ Committee Reddit Trip Report](https://www.reddit.com/r/cpp/comments/7ca2sh/2017_albuquerque_iso_c_committee_reddit_trip/)

## Editor's Report
- [N4688 2017年06月 Toronto会議](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/n4688.html)
- [N4714 2017年12月 Albuquerque会議](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/n4714.html)


## 言語機能の提案文書への対応

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|------------|
| [P0683R1][p0683] | ビットフィールドのメンバ変数初期化 | 完了 |
| [P0704R1][p0704] | `const`修飾されたメンバポインタの制限を修正 | 完了 |
| [P0409R2][p0409] | ラムダ式のキャプチャとして`[=, this]`を許可する | 完了 |
| [P0306R4][p0306] | 可変引数が空でない場合のトークン置換 | 完了 |
| [P0329R4][p0329] | Designated initialization | faithandbrave |
| [P0428R2][p0428] | ジェネリックラムダのテンプレート構文 | 完了 |
| [P0734R0][p0734] | Wording Paper, C++ extensions for Concepts | |
| [P0614R1][p0614] | 範囲for文で初期化式を記述できるようにする | |
| [P0588R1][p0588] | 暗黙のラムダキャプチャを簡略化 | |
| [P0846R0][p0846] | 関数テンプレートに明示的に型指定した場合にADLで見つからない問題を修正 | |
| [P0641R2][p0641] | デフォルトのコピーコンストラクタと非`const`なコンストラクタが衝突する問題を修正 | |
| [P0859R0][p0859] | 評価されない文脈で`constexpr`関数が定数式評価されることを規定 | |
| [P0515R3][p0515] | 一貫性ある比較 | |
| [P0857R0][p0857] | ラムダ式の制約 | |
| [P0692R1][p0692] | 特殊化のアクセスチェック | |
| [P0624R2][p0624] | 状態を持たないラムダ式を、デフォルト構築可能、代入可能とする | |
| [P0767R1][p0767] | PODを非推奨化 | |
| [P0315R4][p0315] | 評価されない文脈でのラムダ式 | |

[p0683]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0683r1.html
[p0704]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0704r1.html
[p0409]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0409r2.html
[p0306]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0306r4.html
[p0329]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0329r4.pdf
[p0428]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0428r2.pdf
[p0734]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0734r0.pdf
[p0614]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0614r1.html
[p0588]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0588r1.html
[p0846]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0846r0.html
[p0641]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0641r2.html
[p0859]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0859r0.html
[p0515]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0515r3.pdf
[p0857]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0857r0.html
[p0692]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0692r1.html
[p0624]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0624r2.pdf
[p0767]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0767r1.html
[p0315]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0315r4.pdf


## ライブラリ機能の提案文書への対応

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|------------|
| [P0463R1][p0463] | Endian, just endian | 完了 |
| [P0674R1][p0674] | Extending `make_shared` to support arrays | |
| [P0768R1][p0768] | 宇宙船演算子をライブラリサポート | |
| [P0550R2][p0550] | Transformation trait `remove_cvref` | |
| [P0777R1][p0777] | Treating unnecessary `decay` | |
| [P0600R1][p0600] | `[[nodiscard]]` in the Library | |
| [P0439R0][p0439] | Make `std::memory_order` a scoped enumeration | |
| [P0053R7][p0053] | Synchronized buffered `ostream` | |
| [P0653R2][p0653] | Utility to convert a pointer to a raw pointer | |
| [P0202R3][p0202] | Add `constexpr` modifiers to functions in `<algorithm>` and `<utility>` Headers | |
| [P0415R1][p0415] | `constexpr` for `std::complex` | |
| [P0718R2][p0718] | Atomic `shared_ptr` | |
| [P0020R6][p0020] | Floating point atomic | |
| [P0616R0][p0616] | De-pessimize legacy `<numeric>` algorithms with `std::move` | |
| [P0457R2][p0457] | String prefix and suffix checking | |

[p0463]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0463r1.html
[p0674]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0674r1.html
[p0768]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0768r1.pdf
[p0550]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0550r2.pdf
[p0777]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0777r1.pdf
[p0600]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0600r1.pdf
[p0429]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0439r0.html
[p0053]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0053r7.pdf
[p0653]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0653r2.html
[p0202]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0202r3.html
[p0415]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0415r1.html
[p0718]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0718r2.html
[p0020]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0020r6.html
[p0616]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0616r0.pdf
[p0457]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0457r2.html


## Core Issueへの対応

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|------------|
| [2342][cwg2342] | Reference reinterpret_cast and pointer-interconvertibility | |
| [1862][cwg1862] | Determining "corresponding members" for friendship | |
| [2177][cwg2177] | Placement operator delete and parameter copies | |
| [2305][cwg2305] | Explicit instantiation of constexpr or inline variable template | |
| [2307][cwg2307] | Unclear definition of "equivalent to a nontype template parameter" | |
| [2313][cwg2313] | Redeclaration of structured binding reference variables | |
| [2315][cwg2315] | What is the "corresponding special member" of a variant member? | |
| [2338][cwg2338] | Undefined behavior converting to short enums with fixed underlying types | |

[cwg2342]: http://wg21.cmeerw.net/cwg/issue2342
[cwg1862]: http://wg21.cmeerw.net/cwg/issue1862
[cwg2177]: http://wg21.cmeerw.net/cwg/issue2177
[cwg2305]: http://wg21.cmeerw.net/cwg/issue2305
[cwg2307]: http://wg21.cmeerw.net/cwg/issue2307
[cwg2313]: http://wg21.cmeerw.net/cwg/issue2313
[cwg2315]: http://wg21.cmeerw.net/cwg/issue2315
[cwg2338]: http://wg21.cmeerw.net/cwg/issue2338


## Library Issueへの対応

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|------------|
| [2870][lwg2870] | Default value of parameter theta of polar should be dependent | |
| [2935][lwg2935] | What should create_directories do when p already exists but is not a directory? | |
| [2941][lwg2941] | [thread.req.timing] wording should apply to both member and namespace-level functions | |
| [2944][lwg2944] | LWG 2905 accidentally removed requirement that construction of the deleter doesn't throw an exception | |
| [2945][lwg2945] | Order of template parameters in optional comparisons | |
| [2948][lwg2948] | `unique_ptr` does not define `operator<<` for stream output | |
| [2950][lwg2950] | `std::byte` operations are misspecified | |
| [2952][lwg2952] | `iterator_traits` should work for pointers to cv `T` | |
| [2953][lwg2953] | LWG 2853 should apply to `deque::erase` too | |
| [2964][lwg2964] | Apparently redundant requirement for `dynamic_pointer_cast` | |
| [2965][lwg2965] | Non-existing `path::native_string()` in `filesystem_error::what()` specification | |
| [2972][lwg2972] | What is `is_trivially_destructible_v<int>`? | |
| [2976][lwg2976] | Dangling `uses_allocator` specialization for `packaged_task` | |
| [2977][lwg2977] | `unordered_meow::merge()` has incorrect Throws: clause | |
| [2978][lwg2978] | Hash support for `pmr::string` and friends | |
| [2979][lwg2979] | `aligned_union` should require complete object types | |
| [2980][lwg2980] | Cannot `compare_exchange` empty pointers | |
| [2981][lwg2981] | Remove redundant deduction guides from standard library | |
| [2982][lwg2982] | Making `size_type` consistent in associative container deduction guides | |
| [2988][lwg2988] | Clause 32 cleanup missed one typename
| [2993][lwg2993] | `reference_wrapper<T>` conversion from `T&&` | |
| [2998][lwg2998] | Requirements on function objects passed to `{forward_,}list`-specific algorithms | |
| [3001][lwg3001] | `weak_ptr::element_type` needs `remove_extent_t` | |
| [3024][lwg3024] | variant's copies must be deleted instead of disabled via SFINAE | |
| [2958][lwg2958] | Moves improperly defined as deleted | |

[lwg2870]: http://wg21.cmeerw.net/lwg/issue2870
[lwg2935]: http://wg21.cmeerw.net/lwg/issue2935
[lwg2941]: http://wg21.cmeerw.net/lwg/issue2941
[lwg2944]: http://wg21.cmeerw.net/lwg/issue2944
[lwg2945]: http://wg21.cmeerw.net/lwg/issue2945
[lwg2948]: http://wg21.cmeerw.net/lwg/issue2948
[lwg2950]: http://wg21.cmeerw.net/lwg/issue2950
[lwg2952]: http://wg21.cmeerw.net/lwg/issue2952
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