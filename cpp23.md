# C++23の対応状況
## 参照文書
- [N4852 Prague 2020 LEWG Summary](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4852.pdf)

## Editor's Report
- [N4879 Editors’ Report: Programming Languages — C++ (2022年12月)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4879.html)
- [N4886 Editors' Report -- Programming Languages -- C++ (2021年03月)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/n4886.html)
- [N4893 Editors' Report -- Programming Languages -- C++ (2021年06月)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/n4893.html)
- [N4902 Editors’ Report – Programming Languages – C++ (2021年10月)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/n4902.html)
- [N4911 Editors’ Report – Programming Languages – C++ (2022年03月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/n4911.html)
- [N4918 Editors’ Report – Programming Languages – C++ (2022年09月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/n4918.html)
- [N4929 Editors' Report -- Programming Languages -- C++ (2022年12月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/n4929.html)
- [N4945 Editors' Report -- Programming Languages -- C++ (2023年4月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/n4945.html)
- [N4951 Editors’ Report: Programming Languages — C++](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/n4951.html)

## 言語機能の提案文書への対応
| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P2238R0](https://wg21.link/p2238r0) | Core Language Working Group "tentatively ready" Issues for the November, 2020 virtual meeting | |
| [P0330R8](https://wg21.link/p0330r8) | Literal Suffix for (signed) `size_t`. | 完了 |
| [P2096R2](https://wg21.link/p2096r2) | Generalized wording for partial specializations. | 完了 |
| [P2029R4](https://wg21.link/p2029r4) | Numeric and universal character escapes in character and string literals. | 完了 |
| [P1787R6](https://wg21.link/p1787r6) | Declarations and where to find them. | 完了 |
| [P1102R2](https://wg21.link/p1102r2) | Down with `()`! | 完了 |
| [P1938R3](https://wg21.link/p1938r3) | if consteval | 完了 |
| [P1401R5](https://wg21.link/p1401r5) | Narrowing contextual conversions to `bool` | 完了 |
| [P2223R2](https://wg21.link/p2223r2) | Trimming whitespaces before line splicing | 完了 |
| [P1847R4](https://wg21.link/p1847r4) | Make declaration order layout mandated | 完了 |
| [P2201R1](https://wg21.link/p2201r1) | Mixed string literal concatenation | 完了 |
| [P2242R3](https://wg21.link/p2242r3) | Non-literal variables (and labels and gotos) in constexpr functions) | 完了 |
| [P0847R7](https://wg21.link/p0847r7) | Deducing `this` | 完了 |
| [P2316R2](https://wg21.link/p2316r2) | Consistent character literal encoding | 完了 |
| [P2334R1](https://wg21.link/p2334r1) | Add support for preprocessing directives `elifdef` and `elifndef` | 完了 |
| [P2246R1](https://wg21.link/p2246r1) | Character encoding of diagnostic text | 完了 |
| [P2360R0](https://wg21.link/p2360r0) | Extend init-statement to allow alias-declaration | 完了 |
| [P2128R6](https://wg21.link/p2128r6) | Multidimensional subscript operator | 完了 |
| [P2314R4](https://wg21.link/p2314r4) | Character sets and encodings | |
| [P0849R8](https://wg21.link/p0849r8) | `auto(x)`: decay-copy in the language | 完了 |

以下N4911

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P2173R1](https://wg21.link/p2173r1) | Attributes on Lambda-Expressions | 完了 |
| [P2493R0](https://wg21.link/p2493r0) | Missing feature test macros for C++20 core papers | |

以下N4918

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P2622R0](https://wg21.link/p2622r0) | Core Language Working Group "ready" Issues for the July, 2022 meeting | |
| [P2437R1](https://wg21.link/p2437r1) | Support for `#warning` | 完了 |
| [P2362R3](https://wg21.link/p2362r3) | Remove non-encodable wide character literals and multicharacter wide character literals | 完了 |
| [P2324R2](https://wg21.link/p2324r2) | Labels at the end of compound statements (C compatibility) | 完了 |
| [P2290R3](https://wg21.link/p2290r3) | Delimited escape sequences | 完了 |
| [P2448R2](https://wg21.link/p2448r2) | Relaxing some `constexpr` restrictions | 完了 |
| [P2266R3](https://wg21.link/p2266r3) | Simpler implicit move | 完了 |
| [P2071R2](https://wg21.link/p2071r2) | Named universal character escapes | 完了 |
| [P1169R4](https://wg21.link/p1169r4) | static `operator()` | 完了 |
| [P1467R9](https://wg21.link/p1467r9) | Extended floating-point types and standard names | 完了 |
| [P2582R1](https://wg21.link/p2582r1) | Wording for class template argument deduction from inherited constructors | 完了 |
| [P1774R8](https://wg21.link/p1774r8) | Portable assumptions | 完了 |
| [P2295R6](https://wg21.link/p2295r6) | Support for UTF-8 as a portable source file encoding | 完了 |


以下4929

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P2709R0](https://wg21.link/p2709r0) | Core Language Working Group "ready" Issues for the November, 2022 meeting | |
| [P2710R0](https://wg21.link/p2710r0) | Core Language Working Group NB comment resolutions for the November, 2022 meeting | |
| [P2589R1](https://wg21.link/p2589r1) | `static operator[]` | 完了 |
| [P2647R1](https://wg21.link/p2647r1) | Permitting `static constexpr` variables in `constexpr` functions | 完了 |
| [P2564R3](https://wg21.link/p2564r3) | `consteval` needs to propagate up | 完了 |
| [P2706R0](https://wg21.link/p2706r0) | US 26-061: Redundant specification for defaulted functions | |
| [P2615R1](https://wg21.link/p2615r1) | Meaningful exports | 完了 |
| [P2718R0](https://wg21.link/p2718r0) | Wording for P2644R1 Fix for Range-based for Loop | 完了 |

以下N4945

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P2796R0](https://wg21.link/p2796r0) | Core Language Working Group "ready" Issues for the February, 2023 meeting | |
| [P2647R1](https://wg21.link/p2647r1) | Permitting static constexpr variables in constexpr functions | 完了 |
| [P2736R2](https://wg21.link/p2736r2) | Referencing The Unicode Standard | 完了 |
| [P2788R0](https://wg21.link/p2788r0) | Linkage for modular constants | |
| [P2797R0](https://wg21.link/p2797r0) | Proposed resolution for CWG2692 Static and explicit object member functions with the same parameter-type-lists | |


## ライブラリ機能の提案文書への対応

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P1679R3](https://wg21.link/p1679r3) | string contains function. | 完了 |
| [P0881R7](https://wg21.link/p0881r7) | A proposal to add stacktrace library. | 完了 |
| [P2227R0](https://wg21.link/p2227r0) | Update normative reference to POSIX. | 完了 |
| [P1048R1](https://wg21.link/p1048r1) | A proposal for a type trait to detect scoped enumerations. | 完了 |
| [P0943R6](https://wg21.link/p0943r6) | Support C atomics in C++ | 完了 |
| [P2259R1](https://wg21.link/p2259r1) | Repairing input range adaptors and `counted_iterator` | `counted_iterator`部分は完了 |
| [P2212R2](https://wg21.link/p2212r2) | Relax Requirements for `time_point::clock` | |
| [P2162R2](https://wg21.link/p2162r2) | Inheriting from `std::variant` | 完了 |
| [P2160R1](https://wg21.link/p2160r1) | Locks lock lockables | |
| [P2017R1](https://wg21.link/p2017r1) | Conditionally borrowed ranges | 完了 |
| [P1682R2](https://wg21.link/p1682r2) | `std::to_underlying` for enumerations | 完了 |
| [P2186R2](https://wg21.link/p2186r2) | Removing Garbage Collection Support | 完了 |
| [P2385R0](https://wg21.link/p2385r0) | C++ Standard Library Issues to be moved in Virtual Plenary, June 2021 | 2774：`function`のコンストラクタ変更。本文・参照とも反映済み<br>2818：対応不要（規格の名前解決規約のeditorial変更）<br>2997：`{forward_,}list::unique`に`pred`が同値関係という事前条件を追記、効果・計算量を整理＋参照<br>3410：`lexicographical_compare_three_way`の簡潔化。本文・参照とも反映済み<br>3430：`fstream`系のコンストラクタ・`open`の`path`版を`is_same_v<T, path>`制約付きテンプレート化（filebuf/ifstream/ofstream/fstream の計7ページ）＋参照<br>3462：formatter要件の出力依存先に`fc.arg(n)`を追記＋参照<br>3481：`viewable_range`のモデル散文に`constructible_from`条件を反映＋参照サブ注記（コード・参照は反映済み）<br>3506：`priority_queue`のアロケータ拡張コンストラクタの参照を追加（本文反映済み）<br>3517：対応不要（説明専用イテレータのhidden friend `iter_swap`制約を扱っていない）<br>3518：char_traitsの例外要件（規定された式が例外を送出しない）を備考にバージョンごとに記載＋参照<br>3519：対応不要（`<random>`シノプシス完全化のeditorial。メンバは一覧に既出）<br>3520：対応不要（`transform_view::iterator`の`iter_swap`を文書化していない）<br>3521：qsort専用ページを新規作成し、bsearch/qsortにtrivially copyable事前条件（bsearchは要件削除）を反映＋参照<br>3522：`priority_queue`のイテレータ範囲コンストラクタの入力イテレータ制約を備考に追記＋参照<br>3523：`iota_view`のイテレータ対コンストラクタ(4)の第2引数型・効果の場合分けを反映＋参照 |
| [P1132R8](https://wg21.link/p1132r8) | `out_ptr` - a scalable output pointer abstraction | 完了 |
| [P1328R1](https://wg21.link/p1328r1) | Making `std::type_info::operator==` `constexpr` | 完了 |
| [P0448R4](https://wg21.link/p0448r4) | A `strstream` replacement using `span` as buffer | 完了 |
| [P1425R4](https://wg21.link/p1425r4) | Iterators pair constructors for `stack` and `queue` | 完了 |
| [P1518R2](https://wg21.link/p1518r2) | Stop overconstraining allocators in container deduction guides | 完了 |
| [P0401R6](https://wg21.link/p0401r6) | Providing size feedback in the Allocator interface | 完了 |
| [P1659R3](https://wg21.link/p1659r3) | `starts_with` and `ends_with` | 完了 |
| [P1951R1](https://wg21.link/p1951r1) | Default Arguments for `pair`'s Forwarding Constructor | 完了 |
| [P1989R2](https://wg21.link/p1989r2) | Range constructor for `std::string_view` 2: Constrain Harder | 完了 |
| [P2136R3](https://wg21.link/p2136r3) | `invoke_r` | 完了 |
| [P2166R1](https://wg21.link/p2166r1) | A Proposal to Prohibit `std::basic_string` and `std::basic_string_view` construction from `nullptr` | 完了 |
| [P0288R9](https://wg21.link/p0288r9) | `move_only_function` | 完了 |
| [P0798R8](https://wg21.link/p0798r8) | Monadic operations for `std::optional` | 完了 |
| [P1072R10](https://wg21.link/p1072r10) | `basic_string::resize_and_overwrite` | 完了 |
| [P1147R1](https://wg21.link/p1147r1) | Printing volatile Pointers | 完了 |
| [P1272R4](https://wg21.link/p1272r4) | Byteswapping for fun&&nuf | 完了 |
| [P1675R2](https://wg21.link/p1675r2) | `rethrow_exception` must be allowed to copy | 完了 |
| [P2077R3](https://wg21.link/p2077r3) | Heterogeneous erasure overloads for associative containers | 完了 |
| [P2251R1](https://wg21.link/p2251r1) | Require `span` & `basic_string_view` to be Trivially Copyable | 完了 |
| [P2301R1](https://wg21.link/p2301r1) | Add a pmr alias for `std::stacktrace` | 完了 |
| [P2321R2](https://wg21.link/p2321r2) | `zip` | 完了 |
| [P2340R1](https://wg21.link/p2340r1) | Clarifying the status of the "C headers" | |
| [P2393R1](https://wg21.link/p2393r1) | Cleaning up integer-class types | 完了 |
| [P2401R0](https://wg21.link/p2401r0) | Add a conditional noexcept specification to std::exchange | 完了 |
| [P2231R1](https://wg21.link/p2231r1) | Missing `constexpr` in `std::optional` and `std::variant` | 完了 |

以下N4911

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P2531R0](https://wg21.link/p2531r0) | C++ Standard Library Issues to be moved in Virtual Plenary, Feb. 2022 | 3088：`forward_list::merge`の自己マージがno-opであることを反映＋参照<br>3471：`memory_resource::allocate`の暗黙オブジェクト生成の参照を追加<br>3525：`uses_allocator_construction_args`の(10)追加の参照を追加（本文反映済み）<br>3598：`system_category().default_error_condition(0)`の特例を反映＋参照<br>3601：対応不要（説明専用型`postfix-proxy`の内部仕様を扱っていない）<br>3607：`contiguous_iterator`の`iter_move`/`iter_swap`意味論要件を反映＋参照<br>3610：`iota_view::size`の`is-integer-like`化の参照を追加（本文反映済み）<br>3612：ポインタ型のデフォルトアライメントが右寄せに統一されたことを反映＋参照<br>3616：`basic_syncbuf`非メンバ`swap`の`noexcept`除去を反映＋参照<br>3618：対応不要（`transform_view::iterator`の内部`iter_move`を扱っていない）<br>3619：`vformat_to`の出力文字数`N`の定義修正を反映＋参照<br>3621：`__cpp_lib_monadic_optional`削除・`__cpp_lib_optional`更新の参照を機能テストマクロページに追加（値は反映済み）<br>3632：`unique_ptr`のCTAD抑止wording変更の参照を追加（振る舞い反映済み）<br>3643：`counted_iterator`後置`++`への`constexpr`付与を反映＋参照<br>3648：`format`で`bool`に`c`不可を反映＋参照<br>3649：対応不要（`[fund.ts.v3]`のTS向け）<br>3650：対応不要（constexpr iterator要件をこの粒度で扱っていない）<br>3654：`basic_format_context::arg`の`noexcept`付与を反映＋参照<br>3657：`hash<path>`特殊化の個別ページを作成し、`path`クラスページにハッシュサポートとして記載＋参照<br>3660：対応不要（`operator->`の戻り値型として既に正しく記述）<br>3661：`atomic<shared_ptr<T>>`の`atomic(nullptr_t)`追加を反映＋参照 |
| [P0323R12](https://wg21.link/p0323r12) | `std::expected` | 完了 |
| [P0533R9](https://wg21.link/p0533r9) | constexpr for `<cmath>` and `<cstdlib>` | 完了 |
| [P0627R6](https://wg21.link/p0627r6) | Function to mark unreachable code | 完了 |
| [P1206R7](https://wg21.link/p1206r7) | ranges::to: A function to convert any range to a container | 完了 |
| [P1413R3](https://wg21.link/p1413r3) | Deprecate `std::aligned_storage` and `std::aligned_union` | 完了 |
| [P2255R2](https://wg21.link/p2255r2)  | A type trait to detect reference binding to temporary | 完了 |
| [P2273R3](https://wg21.link/p2273r3) | Making `std::unique_ptr` constexpr | 完了 |
| [P2387R3](https://wg21.link/p2387r3) | Pipe support for user-defined range adaptors | 完了 |
| [P2440R1](https://wg21.link/p2440r1) | `ranges::iota`, `ranges::shift_left` and `ranges::shift_right` | 完了 |
| [P2441R2](https://wg21.link/p2441r2) | `views::join_with` | 完了 |
| [P2442R1](https://wg21.link/p2442r1) | Windowing range adaptors: `views::chunk` and `views::slide` | 完了 |
| [P2443R1](https://wg21.link/p2443r1) | `views::chunk_by` | 完了 |

 以下N4918

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P2618R0](https://wg21.link/p2618r0)  | C++ Standard Library Issues to be moved in Virtual Plenary, Jul. 2022 | 完了（Related 1件 + Ready Issues 25件、計26件をissue単位で対応）。<br>LWG3564: `transform_view::iterator`の`value_type`/`iterator_category`が`const F&`を使うよう修正。イテレータの`value_type`/`iterator_category`定義式をcpprefjp未記載のため対応不要<br>LWG3617: `function`/`packaged_task`の推論補助制約に、deducing this対応の`R(*)(G, A...)`形式をC++23分として追加し、バージョン区分（C++17/23/26）を訂正（function/op_deduction_guide.md・packaged_task/op_deduction_guide.md）<br>LWG3656: `bit_width`の戻り値型を`T`から`int`に変更。本文・参照とも反映済み<br>LWG3659: `ATOMIC_FLAG_INIT`の非推奨解除（C++20でP0883R2により非推奨化→C++23で解除）。備考に非推奨化・解除の経緯を追記し、参照のURLを更新して両参照に説明を追記（atomic/atomic_flag_init.md）<br>LWG3670: `iota_view::iterator`の`iterator_category`を`iota_diff_t<W>`が整数型のときのみ`input_iterator_tag`とする条件追加。参照追記（iota_view/iterator.md）<br>LWG3671: `<stdatomic.h>`に`atomic_fetch_xor`/`atomic_fetch_xor_explicit`のusing宣言を追加。本文は包含済みのため参照追記（stdatomic.h.md）<br>LWG3672: `common_iterator::operator->()`の戻り値型を`decltype(auto)`から`auto`（値返し）に変更（common_iterator/op_arrow.md）<br>LWG3683: `polymorphic_allocator`にhidden friendの同次`operator==`を追加。反映済みのため参照にサブ説明追記（polymorphic_allocator/op_equal.md）<br>LWG3687: `expected<cv void, E>`のムーブ代入(2)でエラー値をムーブするよう修正。反映済みのため参照追記（expected.void/op_assign.md）<br>LWG3692: `zip_view::iterator`の`operator<=>`の過剰な`three_way_comparable`制約を除去。iteratorの比較演算子をcpprefjp未記載のため対応不要<br>LWG3701: 有効な標準特殊化一覧に`formatter<charT[N], charT>`を明示追加。反映済みのため参照追記（format/formatter.md）<br>LWG3702: `zip_transform_view::iterator`の冗長な関係演算子を削除。iteratorの比較演算子をcpprefjp未記載のため対応不要<br>LWG3703: `expected<void, E>`部分特殊化に型`E`の適格要件を明記。適格要件はプライマリ/void共通で反映済みのため参照追記（expected.md）<br>LWG3704: set系の`erase(iterator)`(1)に`!same_as<iterator, const_iterator>`制約を追加。参照追記（set・multiset・unordered_set・unordered_multisetのerase.md 4ページ）<br>LWG3705: `hash`の`basic_string`特殊化をアロケータ固定の明示的特殊化から任意アロケータの部分特殊化に変更。注記と参照追記（string.md）<br>LWG3707: `chunk_view::outer-iterator::value_type::size`を符号なし型に変更。説明専用の内部メンバでcpprefjp未記載のため対応不要<br>LWG3708: `take_while_view::sentinel`の変換コンストラクタでムーブするよう修正。説明専用sentinelをcpprefjp未記載のため対応不要<br>LWG3709: `optional`/`variant`の冗長な仕様文言削除（LWG3703の後追い）。editorialで観測可能な変化なくcpprefjp未記載のため対応不要<br>LWG3710: input range版`chunk_view::end`に`const`修飾を追加。反映済みのため参照追記（chunk_view/end.md）<br>LWG3711: `slide_view`コンストラクタに事前条件`n > 0`を追加。反映済みのため参照追記（slide_view/op_constructor.md）<br>LWG3712: `chunk_view`/`slide_view`のデフォルトコンストラクタを削除（事前条件`n > 0`を満たせないため）。本文修正＋参照追記（chunk_view・slide_viewのop_constructor.md）<br>LWG3713: 「sorted with respect to a comparator」の用語定義を再導入。規格内部の用語定義でcpprefjp未記載のため対応不要<br>LWG3715: `view_interface::empty`の制約を`sized_range || forward_range`に緩和。本文・参照とも反映済み<br>LWG3719: `directory_iterator`/`recursive_directory_iterator`に`default_sentinel_t`との比較演算子(2)を追加。本文修正＋参照追記（両op_equal.md・両クラスページ）<br>LWG3721: `std-format-spec`の幅を動的引数で指定する際に値0を許可。参照追記（format/format.md）<br>LWG3724: `decay-copy`に`convertible_to<T, decay_t<T>>`制約を追加。本文修正＋参照追記（exposition-only/decay-copy.md） |
| [P0009R18](https://wg21.link/p0009r18) | MDSPAN | 完了 |
| [P2599R2](https://wg21.link/p2599r2) | `index_type` & `size_type` in `mdspan` | 完了 |
| [P2604R0](https://wg21.link/p2604r0) | `mdspan`: rename `pointer` and `contiguous` | 完了 |
| [P2613R1](https://wg21.link/p2613r1) | Add the missing `empty` to `mdspan` | 完了 |
| [P0429R9](https://wg21.link/p0429r9) | A Standard `flat_map` | 完了 |
| [P1222R4](https://wg21.link/p1222r4) | A Standard `flat_set` | 完了 |
| [P1223R5](https://wg21.link/p1223r5) | `find_last` | 完了 |
| [P1642R11](https://wg21.link/p1642r11) | Freestanding Library: Easy [utilities], [ranges], and [iterators] | 完了。C++23で`<utility>`/`<tuple>`/`<memory>`/`<functional>`/`<ratio>`/`<iterator>`/`<ranges>`をフリースタンディング化する提案。各ヘッダのフリースタンディング節は既に反映済みのため、該当ヘッダページの参照にP1642R11を追記（`<utility>`/`<tuple>`/`<ratio>`=全機能、`<memory>`/`<functional>`/`<iterator>`/`<ranges>`=一部機能、`<atomic>`=要件整理）。`<cstdlib>`はコアの`abort`/`exit`等が本提案以前からフリースタンディングであり参照節も無いため追記せず |
| [P1899R3](https://wg21.link/p1899r3) | `stride_view` | 完了 |
| [P2093R14](https://wg21.link/p2093r14) | Formatted output | 完了 |
| [P2165R4](https://wg21.link/p2165r4) | Compatibility between `tuple`, `pair` and _tuple-like_ objects | 完了 |
| [P2278R4](https://wg21.link/p2278r4) | `cbegin` should always return a constant iterator | 完了 |
| [P2286R8](https://wg21.link/p2286r8) | Formatting Ranges | 完了 |
| [P2291R3](https://wg21.link/p2291r3) | Add Constexpr Modifiers to Functions `to_chars` and `from_chars` for Integral Types in `<charconv>` Header | 完了 |
| [P2302R4](https://wg21.link/p2302r4) | `std::ranges::contains` | 完了 |
| [P2322R6](https://wg21.link/p2322r6) | `ranges::fold` | 完了 |
| [P2374R4](https://wg21.link/p2374r4) | `views::cartesian_product` | 完了 |
| [P2540R1](https://wg21.link/p2540r1) | Empty Product for certain Views | 完了 |
| [P2404R3](https://wg21.link/p2404r3) | Move-only types for `equality_comparable_with`, `totally_ordered_with`, and `three_way_comparable_with` | 完了 |
| [P2408R5](https://wg21.link/p2408r5) | Ranges iterators as inputs to non-Ranges algorithms | |
| [P2417R2](https://wg21.link/p2417r2) | A more constexpr bitset | 完了 |
| [P2419R2](https://wg21.link/p2419r2) | Clarify handling of encodings in localized formatting of chrono types | 完了 |
| [P2438R2](https://wg21.link/p2438r2) | `std::string::substr() &&` | 完了 |
| [P2446R2](https://wg21.link/p2446r2) | `views::as_rvalue` | 完了 |
| [P2465R3](https://wg21.link/p2465r3) | Standard Library Modules `std` and `std.compat` | 完了 |
| [P2445R1](https://wg21.link/p2445r1) | `std::forward_like` | 完了 |
| [P2467R1](https://wg21.link/p2467r1) | Support exclusive mode for fstreams | 完了 |
| [P2474R2](https://wg21.link/p2474r2) | `views::repeat` | 完了 |
| [P2494R2](https://wg21.link/p2494r2) | Relaxing range adaptors to allow for move only types | 完了 |
| [P2499R0](https://wg21.link/p2499r0) | `string_view` range constructor should be `explicit` | 完了 |
| [P2502R2](https://wg21.link/p2502r2) | `std::generator`: Synchronous Coroutine Generator for Ranges | 完了 |
| [P2508R1](https://wg21.link/p2508r1) | Exposing <code>std::<em>basic-format-string</em>&lt;charT, Args...&gt;</code> | 完了 |
| [P2517R1](https://wg21.link/p2517r1) | Add a conditional `noexcept` specification to `std::apply` | 完了 |
| [P2520R0](https://wg21.link/p2520r0) | `move_iterator<T*>` should be a random access iterator | 完了 |
| [P2549R1](https://wg21.link/p2549r1) | `std::unexpected<E>` should have `error()` as member accessor | 完了 |
| [P2585R1](https://wg21.link/p2585r1) | Improving default container formatting | 完了 |
| [P2590R2](https://wg21.link/p2590r2) | Explicit lifetime management | 完了 |

以下N4929

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P2703R0](https://wg21.link/p2703r0) | C++ Standard Library Issues to be moved in Kona, Nov. 2022 | 完了（Ready Issues 44件をissue単位で対応）。<br>LWG3028: コンテナ要件表のconst/非const変数区別の記法整理。一般要件表のeditorialでcpprefjp未記載のため対応不要<br>LWG3118: `fpos`の`==`/`!=`の戻り値型を「boolに変換可能」から`bool`にし、等値の意味論を規定（ios/fpos.md）<br>LWG3177: 変数テンプレートの特殊化許可をプログラム定義型に制限。`[namespace.std]`一般規則で、許可する個別ページ側は既に「プログラム定義型」と反映済みのため対応不要<br>LWG3545: `pointer_traits`をSFINAEフレンドリ化（要素型を決定できない場合はメンバを持たない）（memory/pointer_traits.md）<br>LWG3594: `inout_ptr_t`のデストラクタで`release-statement`を`if(p)`の外へ移動し、ヌル時にも`release()`が呼ばれるよう修正（inout_ptr_t/op_destructor.md）<br>LWG3597: `iota_view`の1引数コンストラクタ(2)に`totally_ordered_with`の事前条件を追加（iota_view/op_constructor.md）<br>LWG3600: `istream_iterator`のコピーコンストラクタをC++23で非トリビアル・`constexpr`・`noexcept`化（ABI互換のためトリビアル化見送り）（istream_iterator/op_constructor.md）<br>LWG3629: `make_error_code`/`make_error_condition`がカスタマイゼーションポイントであることを明記。ADL挙動は既に反映済みのため参照追記（error_code/op_constructor.md）<br>LWG3636: `formatter`の`format`メンバを`const`修飾（chrono/zoned_time/formatter/format.md。他のformatter系は反映済み）<br>LWG3646: `view_interface::size`の戻り値を`to-unsigned-like`で符号なし型に変換（view_interface/size.md）<br>LWG3677: uses-allocator構築でcv修飾`pair`を`remove_cv_t`で扱う精緻化。cv修飾pairという稀なケースで、cpprefjpの説明粒度では影響軽微のため対応不要<br>LWG3732: `prepend_range`/`append_range`が償却定数時間の要件から除外される明確化。各個別ページの計算量は既に線形で正しく、一般要件表のためcpprefjp対応不要<br>LWG3736: `move_iterator`に対する`disable_sized_sentinel_for`特殊化を追加（iterator/disable_sized_sentinel_for.md）<br>LWG3738: `take_view`のコンストラクタ(2)に事前条件`count >= 0`を追加（take_view/op_constructor.md）<br>LWG3743: `ranges::to`の`reserve`で`static_cast<range_size_t<C>>`を用いるよう修正。反映済みのため参照追記（ranges/to.md）<br>LWG3745: `atomic_wait`/`atomic_wait_explicit`/`atomic_notify_one`/`atomic_notify_all`に`noexcept`を付加（4ページ）<br>LWG3746: `optional`の`operator<=>`(3)の制約を`is-optional`から`is-derived-from-optional`に変更し無限再帰を防止（optional/op_compare_3way.md。誤配置のLWG4072参照をLWG3746に差し替え）<br>LWG3747: `ranges::uninitialized_copy_n`/`uninitialized_move_n`/`destroy_n`で`counted_iterator`へ`std::move`で渡すよう修正（memory系3ページ）<br>LWG3750: `__cpp_lib_format`の複数paper衝突対策で`__cpp_lib_format_ranges`を追加。反映済みのため機能テストマクロページの参照追記<br>LWG3751: `flat_set`用の機能テストマクロ`__cpp_lib_flat_set`を追加。反映済みのため機能テストマクロページの参照追記<br>LWG3754: `expected`のsynopsisと詳細定義の不一致修正。cpprefjpはメンバ一覧表で別synopsisを持たず不一致が存在しないため対応不要<br>LWG3755: 説明専用`tuple-for-each`が`static_cast<void>`でユーザ定義`operator,`を避けるよう修正。反映済みのため参照追記（ranges/tuple-for-each.md）<br>LWG3757: `forward_like`に適格要件「`T`は参照可能型」を追加（utility/forward_like.md）<br>LWG3759: `ranges::rotate_copy`が`std::move(result)`で渡すよう修正。反映済みのため参照追記（algorithm/ranges_rotate_copy.md）<br>LWG3760: `cartesian_product_view`の`begin`/`end`が`iterator`構築時に`*this`を渡すよう修正。反映済みのため参照追記（begin.md・end.md）<br>LWG3761: `cartesian_product_view::iterator`の`operator-`/`distance-from`の参照渡し化。説明専用iterator内部でcpprefjp未記載のため対応不要<br>LWG3762: `generator::iterator::operator==`の参照渡し化。反映済みのため参照追記（generator/iterator/op_equal.md）<br>LWG3764: `reference_wrapper::operator()`に`noexcept(is_nothrow_invocable_v<T&, ArgTypes...>)`を付加（reference_wrapper/op_call.md）<br>LWG3765: `const_sentinel`/`make_const_sentinel`の制約を`semiregular S`に強化。反映済みのため参照追記（const_sentinel.md・make_const_sentinel.md）<br>LWG3770: `const_sentinel_t`の追加。既に存在し、後続のLWG3946で再定義済み（3946参照済み）のため対応不要<br>LWG3773: 空パック時の`views::zip_transform`の制約を`move_constructible`に緩和。反映済みのため参照追記（ranges/zip_transform_view.md）<br>LWG3774: `<flat_set>`が`<compare>`をインクルード。反映済みのため参照追記（flat_set.md）<br>LWG3775: Cpp17Allocator要件の依存関係修正。名前付き要件の内部表記整合(editorial)でcpprefjp未記載のため対応不要<br>LWG3778: `vector<bool>`の例外指定の欠落補完。cpprefjpは`vector<bool>`の別synopsisを持たず既存宣言が正しい例外指定を示すため対応不要<br>LWG3781: 説明専用エイリアス`cont-key-type`/`cont-mapped-type`の削除。説明専用エンティティでcpprefjp未記載のため対応不要<br>LWG3782: `<math.h>`が`::lerp`を宣言しない旨の明確化。C互換ヘッダのグローバル名前空間配置の規定でcpprefjp未記載のため対応不要<br>LWG3784: `std.compat`が`::byte`等を提供しない旨。名前付きモジュールのエクスポート粒度でcpprefjp未記載のため対応不要<br>LWG3785: `ranges::to`の変換先型がrangeであることへの過剰制約の緩和。反映済みのため参照追記（ranges/to.md）<br>LWG3788: `jthread`のムーブ代入に自己代入分岐を追加し、不成立の事後条件を削除（jthread/op_assign.md）<br>LWG3792: `__cpp_lib_constexpr_algorithms`を`<utility>`でも定義。定義ヘッダ欄に追記（cpp20/feature_test_macros.md）<br>LWG3795: `future`/`shared_future`のムーブ・コピー代入に自己代入分岐を追加し、事後条件を条件付き化（future/op_assign.md・shared_future/op_assign.md）<br>LWG3796: 説明専用`movable-box`メンバの冗長なデフォルトメンバ初期化子の削除。説明専用エンティティでcpprefjp未記載のため対応不要<br>LWG3798: `iterator_category`決定で`is_lvalue_reference_v`を`is_reference_v`に緩和。説明専用iteratorの内部算出式でcpprefjp未記載のため対応不要<br>LWG3801: `cartesian_product_view::iterator`の`distance-from`の境界修正。説明専用iterator内部でcpprefjp未記載のため対応不要 |
| [P2704R0](https://wg21.link/p2704r0) | C++ Standard Library Immediate Issues to be moved in Kona, Nov. 2022 | 完了（Immediate Issues 14件をissue単位で対応）。<br>LWG3515: `<stacktrace>`の`operator<<`を`charT`/`traits`でテンプレート化された`basic_ostream`ではなく非テンプレートの`ostream`を受け取り返す形に変更（stacktrace_entry版・basic_stacktrace版の2ページ）<br>LWG3569: `join_view`の説明専用内部イテレータの`inner_`を`optional`化しnon-default_initializable対応。説明専用イテレータの実装詳細でcpprefjp未記載のため対応不要<br>LWG3717: `common_view::end`の`random_access_range`かつ`sized_range`時の戻り値を`ranges::size`から`ranges::distance`（符号付き差分型）に修正（common_view/end.md）<br>LWG3737: `take_view`の`begin`/`end`に、`sized_range`ではないが`sized_sentinel_for`を満たす場合の分岐を追加（take_view/begin.md・end.md）<br>LWG3753: entity/freestanding entityの用語をfreestanding itemに整理。規格内部の用語・editorial変更でcpprefjp未記載のため対応不要<br>LWG3766: `view_interface::cbegin`/`cend`の制約強化（非const版に`input_range<D>`、const版を`input_range<const D>`に）。反映済みのため参照追記（cbegin.md・cend.md）<br>LWG3814: NB commentで要求されたフリースタンディング項目（`<memory>`の`start_lifetime_as`等・`<ranges>`の`repeat_view`/`stride_view`/`cartesian_product_view`等・`<atomic>`の`memory_order`定数等）の追加。ヘッダのフリースタンディング節が既に包含しており本文は反映済みのため、memory.md・ranges.md・atomic.mdの参照に追記<br>LWG3816: `flat_map`/`flat_multimap`のコンテナ要件をシーケンスコンテナ要件ベースに整理。反映済みのため参照追記（flat_map.md・flat_multimap.md）<br>LWG3817: `forward_list`の`insert_after`/`emplace_after`に要素型`T`の挿入可能性（`CopyInsertable`/`MoveInsertable`/`EmplaceConstructible`）の事前条件を追加（insert_after.md・emplace_after.md）<br>LWG3818: 説明専用エンティティがライブラリ導入部で説明される件の用語整理。規格導入部のeditorial変更でcpprefjp未記載のため対応不要<br>LWG3822: `filesystem::weakly_canonical`から非規範的な正規化回避の推奨(should)文を削除。cpprefjpに元から該当記述が無く対応不要<br>LWG3823: `is_aggregate`の事前条件を`remove_all_extents_t<T>`主語から`T`主語に整理し、配列型を明示的に許可（is_aggregate.md）<br>LWG3824: bindプレースホルダの個数が実装定義である旨を規範文へ格上げ。editorial変更で個数が処理系依存である旨は既述のため対応不要<br>LWG3826: `generator`の`yield_value`(範囲版)の冗長な仕様をRemarksからNoteへ格下げ。editorial変更で意味・動作不変のため対応不要 |
| [P2602R2](https://wg21.link/p2602r2) | Poison Pills are Too Toxic | 完了 |
| [P2167R3](https://wg21.link/p2167r3) | Improved Proposed Wording for LWG 2114 (contextually convertible to `bool`) | |
| [P2539R4](https://wg21.link/p2539r4) | Should the output of `std::print` to a terminal be synchronized with the underlying stream? | 完了 |
| [P1264R2](https://wg21.link/p1264r2) | Revising the wording of stream input operations | 完了 |
| [P2505R5](https://wg21.link/p2505r5) | Monadic Functions for `std::expected` | 完了 |
| [P2696R0](https://wg21.link/p2696r0) | Introduce Cpp17Swappable as additional convenience requirements | |

以下N4945

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P2789R0](https://wg21.link/p2789r0) | C++ Standard Library Issues to be moved in Issaquah, Feb. 2023 | 完了（Ready 12件・Tentatively Ready 19件をissue単位で対応）。<br>LWG2195: `match_results`にアロケータ拡張コピー/ムーブコンストラクタ(5)(6)を追加（参照追記）<br>LWG2295: `locale`の`Facet*`コンストラクタでヌルポインタ時に`other`と同名になることを明確化。op_constructor.mdを完全仕様に書き直し<br>LWG3032: `push_heap`/`make_heap`の`std`版で`RandomAccessIterator`が`ValueSwappable`を満たす事前条件を明記<br>LWG3085: `char_traits::copy`の事前条件を2範囲の非重複に強化（既に反映済み、参照追記）<br>LWG3204: `sub_match`に`matched`も交換する専用メンバ`swap`を追加（swap.md新設）<br>LWG3664: `ranges::distance`のイテレータ版を2オーバーロードに分割し配列を渡せるよう修正<br>LWG3720: `format`の幅・精度の動的引数を標準の符号付き/符号なし整数型に制限（`bool`・文字型は不可）<br>LWG3733: `ranges::to`のCpp17InputIterator判定を`iterator_traits`ベースに修正（既に反映済み、参照追記）<br>LWG3742: `deque::prepend_range`に`MoveInsertable`/`MoveConstructible`/`MoveAssignable`/`Swappable`の事前条件を追加<br>LWG3756: `atomic_flag`の操作がシグナルハンドラ内で安全（plainなロックフリー操作）であることを明確化<br>LWG3769: `basic_const_iterator`の比較演算子・`operator-`を無限再帰回避のためメンバ関数化（既に反映済み、参照追記）<br>LWG3790: `nexttoward`の第2引数を`long double`に戻し、第1引数が拡張浮動小数点数型なら不適格化<br>LWG3807: `find_last`系の機能テストマクロを`__cpp_lib_ranges_find_last`へ改名（既に反映済み）<br>LWG3811: `views::as_const`が`ref_view<X>`に対し`ref_view<const X>`相当を返す特殊化（既に反映済み、参照追記）<br>LWG3819: `reference_meows_from_temporary`の条件を`is_meowible`不使用の直接的な形に書き換え<br>LWG3820: `cartesian_product_view::iterator::prev`の修正。説明専用イテレータ内部でcpprefjp未記載のため対応不要<br>LWG3821: `uses_allocator_construction_args`に`pair-like`版オーバーロード(9)を追加。(9)のsubrange制約も訂正<br>LWG3825: `basic_format_parse_context::next_arg_id`のコンパイル時引数番号検証を備考に追記<br>LWG3834: `<cinttypes>`の`imaxabs`/`imaxdiv`/`abs`/`div`を`constexpr`化<br>LWG3839: `range_formatter`等の`set_separator`/`set_brackets`/`underlying`を`noexcept`化（6ファイル）<br>LWG3841: `<version>`の"all freestanding"を撤回。フリースタンディング節の記述を緩和<br>LWG3842: `chrono-format-spec`の`precision`が`rep`を浮動小数点型とする`duration`のみ有効であることを明確化<br>LWG3848: `adjacent_view`/`adjacent_transform_view`/`slide_view`に`base`アクセサを追加（既に反映済み、参照追記）<br>LWG3849: `cartesian_product_view::iterator`のデフォルトコンストラクタの過剰制約除去。説明専用イテレータ内部でcpprefjp未記載のため対応不要<br>LWG3850: `views::as_const`が`empty_view<X>`に対し`empty_view<const X>`相当を返す特殊化（既に反映済み、参照追記）<br>LWG3851: `chunk_view::inner-iterator`に`iter_move`/`iter_swap`を追加。説明専用イテレータでcpprefjp未記載のため対応不要<br>LWG3853: `basic_const_iterator::operator->`の戻り値型を`const auto*`化（既に反映済み、参照追記）<br>LWG3857: trait違いのみの`basic_string_view`の明示変換を許可（既に反映済み、参照記載済み）<br>LWG3860: `range_common_reference_t`を`<ranges>`に追加（range_common_reference_t.md新設）<br>LWG3866: `expected::transform_error`のMandatesを「`unexpected`の有効なテンプレート引数」に訂正<br>LWG3867: `basic_osyncstream`のムーブ代入演算子から`noexcept`を除去 |
| [P2790R0](https://wg21.link/p2790r0) | C++ Standard Library Immediate Issues to be moved in Issaquah, Feb. 2023 | 完了（Immediate Issues 30件をissue単位で対応）。<br>LWG3441: カスタマイゼーションポイントに関する注記の編集的修正。cpprefjpで当該Noteを記載しておらず対応不要<br>LWG3622: unordered連想コンテナ要件の推移性条件の修正。cpprefjpがこの粒度の規格文言を記載しておらず対応不要<br>LWG3631: `basic_format_arg`のコンストラクタがcvref除去後の型で判定するよう整理。本文は既に反映済み（`T&`+`remove_const`）のため参照追記<br>LWG3645: `resize_and_overwrite`のコールバックへ値を渡すよう明確化。cpprefjpは高い抽象度で記述しており実質反映済み、対応不要<br>LWG3655: *INVOKE*のメンバポインタ判定を`is_base_of_v`単独から`is_same_v || is_base_of_v`に変更しunion型対応（Invoke.md）<br>LWG3723: `priority_queue::push_range`の効果を`append_range`利用に明確化。反映済みのため参照追記<br>LWG3734: `out_ptr_t`のコンストラクタが既存値を`s.reset()`（不可なら`s = Smart()`）で解放するよう変更（out_ptr_t/op_constructor.md）<br>LWG3772: `repeat_view`のpiecewiseコンストラクタの効果を`make_from_tuple`利用に整理し事後条件を規定。UB条件の逆転を修正し参照追記<br>LWG3786: flat連想コンテナの`from_range_t`推論補助で`Allocator`をデフォルト化。反映済みのため4ページに参照追記<br>LWG3803: flat連想コンテナのコンテナを取るコンストラクタに`key_compare`引数を追加。反映済みのため4ページに参照追記<br>LWG3810: `basic_format_args`のCTAD推論補助を追加（op_deduction_guide.md新設、メンバ表に推論補助追加）<br>LWG3827: `<stdalign.h>`/`<stdbool.h>`のマクロを非推奨化。非推奨ヘッダでcpprefjpにページが無いため対応不要<br>LWG3828: C23同期のため`intmax_t`/`uintmax_t`が`long long`/`unsigned long long`より広い拡張整数型の全値を表現できる必要はない旨を明確化（cstdint/intmax_t・uintmax_t・cinttypes）<br>LWG3833: `formatter<const charT[N], charT>`特殊化を有効な標準特殊化から削除（`charT[N]`版を残す）（formatter.md）<br>LWG3836: `expected<bool, E>`で変換コンストラクタ(4)(5)が単一値コンストラクタ(6)に優先されるよう制約にcv bool条件を追加（expected/op_constructor.md）。optionalは`converts-from-any-cvref`をcpprefjpが記載しておらず本文対応不要<br>LWG3843: `expected::value()`に`E`のコピー構築可能性等の適格要件を追加し、(1)(2)の例外を`bad_expected_access(as_const(error()))`に修正（value.md）<br>LWG3847: `ranges::to`の(1)(3)に`C`がcv非修飾のクラス型であることの適格要件を追加。反映済みのため参照追記<br>LWG3862: `basic_const_iterator`の`common_type`特殊化に`input_iterator`制約を追加。反映済みのため参照追記<br>LWG3865: `pair`の`operator==`/`operator<=>`を異種比較（`pair<T1,T2>`と`pair<U1,U2>`）に変更しzip相当Rangeのソートを可能に（op_equal.md・op_compare_3way.md）<br>LWG3870: 説明専用関数`voidify`の本体を`const_cast`/`static_cast`から`return addressof(...)`に変更（memory系7ページの実装例/効果）<br>LWG3871: フリースタンディング実装のterminateに関するNoteを削除。cpprefjpに当該記述が無く対応不要<br>LWG3872: `basic_const_iterator`に専用の`iter_move`を追加。反映済みのため参照追記<br>LWG3875: `repeat_view`の`Bound`制約を`is-integer-like`から`integer-like-with-usable-difference-type`に変更（repeat_view.md・iterator.md）<br>LWG3876: `layout_left`/`layout_right`/`layout_stride`の`mapping`に全静的extents時の適格要件を追加。反映済みのため3ページに参照追記<br>LWG3877: `expected`のconst版モナド操作（and_then/or_else/transform/transform_error）の制約を`is_constructible_v<..., decltype(...)>`へ変更（4ページ）<br>LWG3878: `import std;`での標準iostream初期化保証。cpprefjpがモジュール初期化の細目を扱っておらず対応不要<br>LWG3879: `flat_set`/`flat_multiset`の`erase_if`の述語評価を`bool(pred(as_const(e)))`に修正（erase_if_free.md 2ページ）<br>LWG3880: `chunk_view`/`stride_view`のiteratorの`operator+=`の計算量明確化。説明専用iteratorをcpprefjpが記載しておらず対応不要<br>LWG3881: コンテナアダプタのformatter実装の修正。cpprefjpがアダプタのformatter特殊化を記載しておらず対応不要<br>LWG3869: STREAMS関連の`errc`定数を非推奨化。既に反映済み・参照も記載済み |
| [P2770R0](https://wg21.link/p2770r0) | Stashing stashing iterators for proper flattening | |
| [P2164R9](https://wg21.link/p2164r9) | `views::enumerate` | 完了 |
| [P2711R1](https://wg21.link/p2711r1) | Making multi-param constructors of views explicit | |
| [P2609R3](https://wg21.link/p2609r3) | Relaxing Ranges Just A Smidge | |
| [P2713R1](https://wg21.link/p2713r1) | Escaping improvements in `std::format` | |
| [P2675R1](https://wg21.link/p2675r1) | `format`'s width estimation is too approximate and not forward compatible | |
| [P2572R1](https://wg21.link/p2572r1) | `std::format` fill character allowances | |
| [P2693R1](https://wg21.link/p2693r1) | Formatting `thread::id` and `stacktrace` | 完了 |
| [P2679R2](https://wg21.link/p2679r2) | Fixing `std::start_lifetime_as` for arrays | 完了 |
| [P2674R1](https://wg21.link/p2674r1) | A trait for implicit lifetime types | 完了 |
| [P2655R3](https://wg21.link/p2655r3) | `common_reference_t` of reference_wrapper Should Be a Reference Type | 完了 |
| [P2652R2](https://wg21.link/p2652r2) | Disallow User Specialization of `allocator_traits` | |
| [P2787R1](https://wg21.link/p2787r1) | `pmr::generator` - Promise Types are not Values | 完了 |
| [P2614R2](https://wg21.link/p2614r2) | Deprecate `numeric_limits::has_denorm` | 完了 |
| [P2588R3](https://wg21.link/p2588r3) | `barrier`'s phase completion guarantees | 完了 |
| [P2763R1](https://wg21.link/p2763r1) | `layout_stride` static extents default constructor fix | 完了 |


## Core Issueへの対応

| issue | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|----------------------------------------------|
| [P2386R0](https://wg21.link/p2386r0) | Core Language Working Group "ready" Issues for the June, 2021 meeting | |
| [P1949R7](https://wg21.link/p1949r7) | C++ Identifier Syntax using Unicode Standard Annex 31 | |
| [P2156R1](https://wg21.link/p2156r1) | Allow Duplicate Attributes | |
| [P2462R0](https://wg21.link/p2462r0) | Core Language Working Group "ready" Issues for the October, 2021 meeting | |
| [P2036R3](https://wg21.link/p2036r3) | Change scope of lambda trailing-return-type | |
| [P2533R0](https://wg21.link/p2533r0) | Core Language Working Group "ready" Issues for the February, 2022 meeting | | <!-- N4911 -->
| [P2622R0](https://wg21.link/p2622r0) | Core Language Working Group "ready" Issues for the July, 2022 meeting | | <!-- 以下N4918 -->
| [P2468R2](https://wg21.link/p2468r2) | The Equality Operator You Are Looking For | |
| [P2327R1](https://wg21.link/p2327r1) | De-deprecating volatile compound operations | 完了 |
| [P2280R4](https://wg21.link/p2280r4) | Using unknown pointers and references in constant expressions | |
| [P2493R0](https://wg21.link/p2493r0) | Missing feature test macros for C++20 core papers | |
| [P2513R3](https://wg21.link/p2513r3) | `char8_t` Compatibility and Portability Fix | |
| [P2460R2](https://wg21.link/p2460r2) | Relax requirements on `wchar_t` to match existing practices | |
| [P2579R0](https://wg21.link/p2579r0) | Mitigation strategies for P2036 "Changing scope for lambda trailing-return-type" | | <!-- 以上N4918 -->

## Library Issueへの対応

| issue | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|----------------------------------------------|
| [P2450R0](https://wg21.link/p2450r0) | C++ Standard Library Issues to be moved in Virtual Plenary, Oct. 2021 | |
| [P2372R3](https://wg21.link/p2372r3) | Fixing locale handling in chrono formatters | 完了 |
| [P2415R2](https://wg21.link/p2415r2) | What is a view? | 完了 |
| [P2418R2](https://wg21.link/p2418r2) | Add support for `std::generator`-like types to `std::format` | 完了 |
| [P2432R1](https://wg21.link/p2432r1) | fix `istream_view` | |