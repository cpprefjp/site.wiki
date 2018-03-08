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
| [P0329R4][p0329] | Designated initialization | |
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
| [P0550R2][p0550] | Transformation trait `remove_cvref` | 完了 |
| [P0777R1][p0777] | Treating unnecessary `decay` | |
| [P0600R1][p0600] | `[[nodiscard]]` in the Library | |
| [P0439R0][p0439] | Make `std::memory_order` a scoped enumeration | 完了 |
| [P0053R7][p0053] | Synchronized buffered `ostream` | |
| [P0653R2][p0653] | Utility to convert a pointer to a raw pointer | 完了 |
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
[p0439]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0439r0.html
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

## Library Issueへの対応

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|------------|
