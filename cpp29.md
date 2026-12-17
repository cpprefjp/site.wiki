# C++29の対応状況
## 参照文書

## Editor's Report
- [N5051 Editors’ Report: Programming Languages — C++ (2026年7月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/n5051.html)
- [N5055 Editors’ Report: Programming Languages — C++ (2026年7月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/n5055.html)
- [N5071 Editors’ Report: Programming Languages — C++ (2026年12月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/n5071.html)
    - ワーキングドラフトが[N5070](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/n5070.pdf)へ更新された。C++26 DIS Version 2の作成にともない、`__cplusplus`が`202611L`へ更新された

## 言語機能の提案文書への対応

以下N5055

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P4271R0](https://wg21.link/P4271R0) | Core Language Working Group "ready" Issues for the June, 2026 meeting | |
| [P3596R3](https://wg21.link/P3596R3) | Undefined Behavior and IFNDR Annexes | 完了 |
| [P2287R6](https://wg21.link/P2287R6) | Designated-initializers for Base Classes | 完了 |
| [P3899R3](https://wg21.link/P3899R3) | Clarify the behavior of floating-point overflow | 完了 |
| [P3668R4](https://wg21.link/P3668R4) | Defaulting Postfix Increment and Decrement Operations | 完了 |
| [P2953R5](https://wg21.link/P2953R5) | Adding restrictions to defaulted assignment operator functions | 完了 |
| [P2434R5](https://wg21.link/P2434R5) | Nondeterministic pointer provenance | 完了 |
| [P3347R6](https://wg21.link/P3347R6) | Invalid Pointer Operations | 完了 |
| [P3658R1](https://wg21.link/P3658R1) | Adjust `identifier` following new Unicode recommendations | 完了 |
| [P3950R1](https://wg21.link/P3950R1) | `return_value` & `return_void` Are Not Mutually Exclusive | 完了 |
| [P3733R1](https://wg21.link/P3733R1) | More named universal character escapes | 完了 |
| [P3847R1](https://wg21.link/P3847R1) | Lexical order for lambdas | 完了 |
| [P2243R0](https://wg21.link/P2243R0) | Language linkage for templates | 完了 |
| [P3424R2](https://wg21.link/P3424R2) | Deallocation Functions with Throwing Exception Specification Are Ill-formed | 完了 |
| [P3822R2](https://wg21.link/P3822R2) | Conditional `noexcept` specifiers in compound requirements | 完了 |
| [P3097R3](https://wg21.link/P3097R3) | Contracts for C++: Virtual functions | 完了 |
| [P4101R1](https://wg21.link/P4101R1) | Consteval-only Values for C++26 | 完了 |
| [P2414R12](https://wg21.link/P2414R12) | Pointer lifetime-end zap proposed solutions | 完了 |
| [P3670R4](https://wg21.link/P3670R4) | Pack Indexing for Template Names | 完了 |
| [P3540R3](https://wg21.link/P3540R3) | `#embed` offset parameter | 完了 |

以下N5071

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P4488R0](https://wg21.link/P4488R0) | Core Language Working Group "ready" Issues for the November, 2026 meeting | |
| [P4466R2](https://wg21.link/P4466R2) | Selectively transparent `using-declarator`s (response to FI-067) | |
| [P4451R2](https://wg21.link/P4451R2) | Early Adoption of an Always-Enforced Label | |
| [P0085R5](https://wg21.link/P0085R5) | Oo… adding a coherent character sequence to begin octal-literals | |
| [P2952R5](https://wg21.link/P2952R5) | Deduced return types for defaulted operator functions | |
| [P4176R2](https://wg21.link/P4176R2) | Grammar non-terminals for postfix-expressions | |
| [P4284R2](https://wg21.link/P4284R2) | Addenda to the Undefined Behavior and IFNDR Annexes | |
| [P3568R4](https://wg21.link/P3568R4) | `break label;` and `continue label;` | |


## ライブラリ機能の提案文書への対応

以下N5055

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P4258R0](https://wg21.link/P4258R0) | C++ Standard Library Ready Issues to be moved in Brno, Jun. 2026 | 完了<br/>この提案文書が適用したLibrary Issue 18件の対応状況は「[Library Issueへの対応](#library-issueへの対応)」を参照 |
| [P3319R6](https://wg21.link/P3319R6) | Add an `iota` object for SIMD (and more) | 完了 |
| [P3798R1](https://wg21.link/P3798R1) | The unexpected in `std::expected` | 完了 |
| [P3052R2](https://wg21.link/P3052R2) | `view_interface::at()` | 完了 |
| [P4206R0](https://wg21.link/P4206R0) | Revert string support in `std::constant_wrapper` | 完了 |
| [P3395R6](https://wg21.link/P3395R6) | Fix encoding issues and add a formatter for `std::error_code` | 完了 |
| [P3505R4](https://wg21.link/P3505R4) | Fix the default floating-point representation in `std::format` | 完了 |
| [P3154R3](https://wg21.link/P3154R3) | Deprecating signed character types in iostreams | 完了 |
| [P3428R4](https://wg21.link/P3428R4) | Hazard Pointer Batches | 完了 |
| [P3248R5](https://wg21.link/P3248R5) | Require [`u`]`intptr_t` | 完了 |
| [P3793R2](https://wg21.link/P3793R2) | Better shifting | 完了 |
| [P3242R4](https://wg21.link/P3242R4) | Copy and fill for `mdspan` | 完了 |
| [P3692R4](https://wg21.link/P3692R4) | How to Avoid OOTA Without Really Trying | 完了（`memory_order`ページの備考に「relaxed操作とout-of-thin-air（無から生じる）値」として記載。非規範的な注記の追加のみで新規ページは不要） |
| [P3104R6](https://wg21.link/P3104R6) | Bit permutations | 完了 |
| [P3772R2](https://wg21.link/P3772R2) | `std::simd` overloads for bit permutations | 完了 |
| [P3091R6](https://wg21.link/P3091R6) | Better Lookups for `map`, `unordered_map`, and `flat_map` | 完了 |
| [P3125R6](https://wg21.link/P3125R6) | constexpr pointer tagging | 完了 |
| [P2019R9](https://wg21.link/P2019R9) | Thread attributes | 完了 |
| [P3785R1](https://wg21.link/P3785R1) | Library Wording Changes for Defaulted Postfix Increment and Decrement Operations | 完了（`basic_const_iterator`・`move_iterator`・`common_iterator`・`counted_iterator`・`istream_iterator`・`regex_iterator`・`regex_token_iterator`・`filter_view`のイテレータの後置`++`／`--`ページ12件の宣言にC++29の`= default`形式を追記し、備考と参照を追加。動作は変わらない。<br>その他のrangesビューのイテレータは演算子の個別ページがないため対応不要） |

以下N5071

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P4453R1](https://wg21.link/P4453R1) | Memory allocation with senders/receivers; a response to IE-133 | C++26にも適用された。対応しない（規範的な文言変更を含まない応答文書） |
| [P3861R1](https://wg21.link/P3861R1) | Pragmatic approach to standard structural types | C++26にも適用された |
| [P4485R0](https://wg21.link/P4485R0) | C++ Standard Library Issues to be moved in Búzios, Nov. 2026 | |
| [P3427R9](https://wg21.link/P3427R9) | Hazard Pointer Synchronous Reclamation | |
| [P3411R7](https://wg21.link/P3411R7) | `any_view` | |
| [P4354R0](https://wg21.link/P4354R0) | No More `transform_sender` Workarounds | 対応しない（`let_value`・`let_error`・`let_stopped`の規定方法を整理する文言のみの変更で、利用者から見た仕様は変わらない） |
| [P3216R6](https://wg21.link/P3216R6) | `views::slice` | |
| [P4189R0](https://wg21.link/P4189R0) | `get()`ing the pointer from `optional` | 完了 |
| [P3642R8](https://wg21.link/P3642R8) | Carry-less product: `std::clmul` | 完了 |


## Library Issueへの対応

[P4258R0](https://wg21.link/P4258R0)「C++ Standard Library Ready Issues to be moved in Brno, Jun. 2026」によって、C++29のワーキングドラフトへ適用されたLibrary Issue18件。

多くは旧バージョンの欠陥修正であり、規格としてはC++29に入るが、対象機能が追加されたバージョンへ遡及して適用される。各行の「遡及」の記載を参照。

対応状況: 完了17件 / 対応しない1件

| issue | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|----------------------------------------------|
| [3417](https://cplusplus.github.io/LWG/issue3417) | Missing `volatile` atomic deprecations | 完了<br/>`atomic`の`wait`/`notify_one`/`notify_all`に`volatile`版の制約を追記。記載漏れの修正のためC++20へ遡及 |
| [4121](https://cplusplus.github.io/LWG/issue4121) | `ranges::to` constructs associative containers via `c.emplace(c.end(), *it)` | 完了<br/>`ranges::to`の説明専用コンセプトを`emplace_hint`へ修正。誤記の修正のためC++23へ遡及 |
| [4125](https://cplusplus.github.io/LWG/issue4125) | `move_iterator`'s default constructor should be constrained | 完了<br/>`move_iterator`のデフォルトコンストラクタに制約付き`= default`宣言を追加。`default_initializable`の判定が変わるため遡及適用とは限らない旨も記載 |
| [4158](https://cplusplus.github.io/LWG/issue4158) | `packaged_task::operator=` should abandon its shared state | 完了<br/>`packaged_task`/`promise`の`operator=`に、共有状態を放棄する規定へ整理された旨を追記。矛盾した文言の修正のためC++11へ遡及 |
| [4182](https://cplusplus.github.io/LWG/issue4182) | Definition of `NULL` is too broad | 完了<br/>`NULL`に、ヌルポインタ定数がリテラルであることを追記。明文化のためC++98へ遡及 |
| [4218](https://cplusplus.github.io/LWG/issue4218) | Constraint recursion in `basic_const_iterator`'s relational operators due to ADL + CWG 2369 | 完了<br/>`basic_const_iterator`の関係演算子4ページの宣言を修正。実装不可能な規定の修正のためC++23へ遡及 |
| [4249](https://cplusplus.github.io/LWG/issue4249) | The past end issue for `lazy_split_view` | 完了<br/>`lazy_split_view`に末尾の空Rangeに関する記述を追加。欠陥修正のためC++20へ遡及 |
| [4267](https://cplusplus.github.io/LWG/issue4267) | Uses-allocator construction is meaningless for tuple of references | 完了<br/>`tuple`コンストラクタにアロケータ構築の対象を追記。明文化のためC++11へ遡及 |
| [4359](https://cplusplus.github.io/LWG/issue4359) | `as_awaitable(expr, p)` does not define semantics of call if `p` is not an lvalue | 完了<br/>`as_awaitable`に`p`が左辺値でない場合の規定を追記。明文化のためC++26へ遡及 |
| [4385](https://cplusplus.github.io/LWG/issue4385) | Including `<simd>` doesn't provide `std::begin/end` | 完了<br/>`std::begin`等12ページにヘッダ一覧を整備し`<simd>`を追加。記載漏れの修正のためC++26へ遡及 |
| [4471](https://cplusplus.github.io/LWG/issue4471) | Remove test for `get_env noexcept`-ness from `inline_scheduler` | 完了<br/>`run-loop-sender`から冗長な例外送出の規定が削除された旨を追記。動作不変のためC++26へ遡及 |
| [4487](https://cplusplus.github.io/LWG/issue4487) | Is member `is_steady` of a Cpp17Clock type required to be usable in constant expressions? | 完了<br/>`is_clock`の要件表に`is_steady`が定数式で使える要求を追記。明文化のためC++11へ遡及 |
| [4490](https://cplusplus.github.io/LWG/issue4490) | Allow calling `std::ranges::size` in ranges algorithms | 対応しない<br/>Rangeアルゴリズムの範囲版オーバーロードが番兵引数をどう初期化するかという規定方法の変更で、サイトに要件の記載がない |
| [4521](https://cplusplus.github.io/LWG/issue4521) | Improve [atomics.order] p10 to have a consistent way with [intro.races] | 完了<br/>`memory_order`にRead-Modify-Write操作が読み取る値の規定を新設。文言の明確化のためC++11へ遡及 |
| [4531](https://cplusplus.github.io/LWG/issue4531) | Should there be a feature-test macro update for constexpr `std::to_(w)string`? | 完了<br/>C++26の機能テストマクロ表に`__cpp_lib_constexpr_string`を追加。規格上はC++29だがC++26への遡及適用である旨も記載 |
| [4567](https://cplusplus.github.io/LWG/issue4567) | Feature test macro value for `apply_result`, `is_applicable` | 完了<br/>C++26の機能テストマクロ表の`__cpp_lib_apply`を`202603L`へ更新。規格上はC++29だがC++26への遡及適用である旨も記載 |
| [4568](https://cplusplus.github.io/LWG/issue4568) | `std::execution::spawn_future` is mishandling dependent senders | 完了<br/>`spawn_future`の説明専用実装に`env<>`を追加。実装不可能な規定の修正のためC++26へ遡及 |
| [4579](https://cplusplus.github.io/LWG/issue4579) | `make-state<Rcvr>::state-type::complete` uses `Env` which is not in scope | 完了<br/>`when_all`の説明専用実装を`env_of_t<Rcvr>`ベースへ修正。記述上の誤りの修正のためC++26へ遡及 |
