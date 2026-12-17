# C++26の対応状況
## 参照文書

## Editor's Report
- [N4959 Editors' Report -- Programming Languages -- C++ (2023年08月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/n4959.html)
- [N4965 Editors’ Report — Programming Languages — C++ (2023年10月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/n4965.html)
- [N4972 Editors’ Report: Programming Languages — C++ (2023年12月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/n4972.html)
- [N4982 Editors’ Report: Programming Languages — C++ (2024年04月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/n4982.html)
- [N4987 Editors’ Report: Programming Languages — C++ (2024年07月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/n4987.html)
- [N4994 Editors’ Report: Programming Languages — C++ (2024年10月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/n4994.html)
    - 編集レベルの修正のみ
- [N5002 Editors’ Report: Programming Languages — C++ (2024年12月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/n5002.html)
- [N5009 Editors’ Report: Programming Languages — C++ (2025年3月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/n5009.html)
- [N5015 Editors' Report: Programming Languages — C++ (2025年8月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/n5015.html)
- [N5033 Editors' Report: Programming Languages — C++ (2025年12月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/n5033.html)
- [N5047 Editors' Report: Programming Languages — C++ (2026年5月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/n5047.html)
- [N5071 Editors’ Report: Programming Languages — C++ (2026年12月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/n5071.html)
    - C++26 DIS Version 1の投票が否決されたため、Version 2を作成することになった。それにともない`__cplusplus`が`202603L`から`202611L`へ更新された


## 言語機能の提案文書への対応

以下N4959

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P2922R0](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2922r0.html) | Core Language Working Group "ready" Issues for the June, 2023 meeting | |
| [P2621R2](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2621r2.pdf) | UB? In my Lexer? | |
| [P1854R4](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p1854r4.pdf) | Making non-encodable string literals ill-formed | 完了 |
| [P2361R6](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2361r6.pdf) | Unevaluated strings | 完了 |
| [P2558R2](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2558r2.html) | Add @, $, and \` to the basic character set | 完了 |
| [P2738R1](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2738r1.pdf) | `constexpr` cast from `void*`: towards `constexpr` type-erasure | 完了 |
| [P2915R0](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2915r0.pdf) | Proposed resolution for CWG1223 | |
| [P2552R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2552r3.pdf) | On the ignorability of standard attributes | 完了 |
| [P2752R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2752r3.html) | Static storage for braced initializers | 完了 |
| [P2741R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2741r3.pdf) | User-generated `static_assert` messages | 完了 |
| [P2169R4](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2169r4.pdf) | A nice placeholder with no name | 完了 |

以下N4972

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P3046R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p3046r0.html) | Core Language Working Group "ready" Issues for the November, 2023 meeting (as defect report) | |
| [P2308R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2308r1.html) | Template parameter initialization (as defect report) | |
| [P2662R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2662r3.pdf) | Pack Indexing | 完了 |
| [P2864R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2864r2.pdf) | Remove Deprecated Arithmetic Conversion on Enumerations From C++26 | 完了 |

以下N4982

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P3196R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3196r0.html) | Core Language Working Group "ready" Issues for the March, 2024 meeting | |
| [P2748R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2748r5.html) | Disallow Binding a Returned Glvalue to a Temporary | 完了 |
| [P3106R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3106r1.html) | Clarifying rules for brace elision in aggregate initialization | 完了 |
| [P0609R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p0609r3.pdf) | Attributes for Structured Bindings | 完了 |
| [P3034R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3034r1.html) | Module Declarations Shouldn’t be Macros | 完了 |
| [P2809R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2809r3.html) | Trivial infinite loops are not Undefined Behavior | 完了 |
| [P2795R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2795r5.html) | Erroneous behaviour for uninitialized reads | 完了 |
| [P2573R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2573r2.html) | `= delete("should have a reason");` | 完了 |
| [P2893R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2893r3.html) | Variadic friends | 完了 |

以下N4987

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P3345R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3345r0.html) | Core Language Working Group "ready" Issues for the June, 2024 meeting | |
| [P2747R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2747r2.html) | constexpr placement new | 完了 |
| [P3144R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3144r2.pdf) | Deleting a Pointer to an Incomplete Type Should be Ill-formed |  完了 |
| [P2963R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2963r3.pdf) | Ordering of constraints involving fold expressions | 完了 |
| [P0963R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p0963r3.html) | Structured binding declaration as a condition | 完了 |

以下N5002

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P3524R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3524r0.html) | Core Language Working Group "ready" Issues for the November, 2024 meeting | |
| [P3340R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3340r0.pdf) | A Consistent Grammar for Sequences | |
| [P2686R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2686r5.pdf) | `constexpr` structured bindings and references to `constexpr` variables | 完了 |
| [P3068R6](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3068r6.html) | Allowing exception throwing in constant-evaluation | 完了 |
| [P3247R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3247r2.html) | Deprecate the notion of trivial types | 完了 |
| [P2865R6](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2865r6.pdf) | Remove Deprecated Array Comparisons from C++26 | 完了 |
| [P1061R10](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p1061r10.html) | Structured Bindings can introduce a Pack | 完了 |
| [P3176R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3176r0.html) | The Oxford variadic comma | 完了 |

以下N5009

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P3638R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3638r0.html) | Core Language Working Group "ready" Issues for the February, 2025 meeting | |
| [P3542R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3542r0.html) | Abolish the term "converting constructor" | |
| [P3074R7](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3074r7.html) | trivial unions (was `std::uninitialized`) | 完了 |
| [P1494R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p1494r5.html) | Partial program correctness | 完了 |
| [P2900R14](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2900r14.pdf) | Contracts for C++ | 言語は一旦完了 (追記するかも？)、ライブラリはまだ |
| [P3475R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3475r2.pdf) | Defang and deprecate `memory_order::consume` | 完了 |
| [P2841R7](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2841r7.pdf) | Concept and variable-template template-parameters | 完了 |
| [P2786R13](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2786r13.html) | Trivial Relocatability For C++26 | 対応しない。C++29に先送り |
| [P1967R14](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p1967r14.html) | `#embed` - a simple, scannable preprocessor-based resource acquisition method | 完了 |

以下N5015

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P3752R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3752r0.html) | Core Language Working Group “ready” Issues for the June, 2025 meeting | |
| [P3618R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3618r0.html) | Allow attaching main to the global module | 完了 |
| [P2996R13](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2996r13.html) | Reflection for C++26 | 完了 |
| [P3394R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3394r4.html) | Annotations for Reflection | 完了 |
| [P3293R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3293r3.html) | Splicing a base class subobject | 完了 |
| [P3491R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3491r3.html) | `define_static_{string,object,array}` | 完了 |
| [P1306R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p1306r5.html) | Expansion Statements | 完了 |
| [P3096R12](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3096r12.pdf) | Function Parameter Reflection in Reflection for C++26 | 完了 |
| [P3533R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3533r2.html) | `constexpr` virtual inheritance | 完了 |
| [P2843R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2843r3.pdf) | Preprocessing is never undefined | 完了 |

以下N5033

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P3921R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3921r0.html) | Core Language Working Group "ready" Issues for the November, 2025 meeting | |
| [P3920R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3920r0.html) | Wording for NB comment resolution on trivial relocation | 完了。C++29に先送り |
| [P3868R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3868r1.html) | Allow `#line` before module declarations | 完了 |
| [P3684R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3684r1.html) | Fix erroneous behaviour termination semantics for C++26 | 完了 |

以下N5047

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P4160R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4160r0.html) | Core Language Working Group "ready" Issues for the March, 2026 meeting | |
| [P3924R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3924r1.html) | Fix inappropriate font choices for "declaration" | |
| [P4136R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4136r2.pdf) | `#line` is not in line with existing implementation | 完了 |
| [P4004R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4004r1.pdf) | Reconsider CWG 1395 "Partial ordering of variadic templates reconsidered" | 完了 |
| [P3865R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3865r3.pdf) | Class template argument deduction (CTAD) for type template template parameters | 完了 |
| [P3598R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3598r0.pdf) | CWG 3158 – `const`-ification of Splice Expressions | 完了 |
| [P3726R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3726r2.html) | Adjustments to Union Lifetime Rules | 完了 |
| [P4143R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4143r0.html) | Constant evaluation when? | |
| [P4149R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4149r1.html) | Define "immediate context" | 完了 |
| [P3769R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3769r1.html) | Clarification of placement new deallocation | 完了 |

以下N5071

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P4488R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4488r0.html) | Core Language Working Group "ready" Issues for the November, 2026 meeting | C++26に適用されたのはCWG 3241・3242のみ（残りはC++29のワーキングドラフトのみに適用） |
| [P4466R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4466r2.html) | Selectively transparent `using-declarator`s (response to FI-067) | |
| [P4451R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4451r2.pdf) | Early Adoption of an Always-Enforced Label | 完了 |


## ライブラリ機能の提案文書への対応

以下N4959

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P2910R0](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2910r0.html) | C++ Standard Library Issues to be moved in Varna, Jun. 2023 | LWG2994: `basic_string`/`basic_string_view`の`char_type`一致要件のUB→ill-formed化。cpprefjpでこの粒度の要件を記載しておらず対応不要<br>LWG3884: `flat_map`/`flat_multimap`/`flat_set`/`flat_multiset`にアロケータ拡張コピー/ムーブコンストラクタを追加（参照追記）<br>LWG3885: `op`を[zombie.names]に追加。cpprefjpで扱っておらず対応不要<br>LWG3887: `__cpp_lib_allocate_at_least`マクロ値の更新。当該マクロを記載しておらず対応不要<br>LWG3893: `atomic<shared_ptr<T>>`に`operator=(nullptr_t)`追加。特殊化固有の代入演算子を個別ページ化しておらず対応不要<br>LWG3894: `generator::promise_type::yield_value(elements_of<Rng, Alloc>)`から`noexcept`を削除<br>LWG3903: `span`のデストラクタの冗長な`noexcept`削除。デストラクタの個別ページ(op_destructor.md)を新設しバージョン差異(C++20/C++26)を記載<br>LWG3904: `lazy_split_view::outer-iterator`のconst変換コンストラクタが`trailing_empty_`を設定。当該メンバを記載しておらず対応不要<br>LWG3905: `fexcept_t`が整数型ではなくオブジェクト型である旨を追記<br>LWG3912: `enumerate_view::iterator::operator-`を`noexcept`に。当該イテレータの`operator-`を個別記載しておらず対応不要<br>LWG3914: `enumerate_view`の`template-head`をクラス定義と一致（参照追記）<br>LWG3915: 式のバリエーションに関する冗長な段落の削除。編集上の変更で対応不要<br>LWG3925: `formattable`コンセプトの`basic_format_context`に文字型`charT`を追加<br>LWG3927: シーケンスコンテナ`operator[]`の事前条件明確化。各コンテナのページで既に記載しており対応不要<br>LWG3935: `complex`の`operator=(const complex<X>&)`の仕様を規定（参照追記）<br>LWG3938: `expected`のモナド操作の効果で`value()`を`**this`に変更し、ムーブのみ可能な`error_type`でも使用可能に<br>LWG3940: `expected<void, E>::value()`に`E`のコピー/ムーブ構築可能性を要求する適格要件を追加 |
| [P2497R0](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2497r0.html) | Testing for success or failure of `<charconv>` functions | 完了 |
| [P2592R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2592r3.html) | Hashing support for `std::chrono` value classes | 完了 |
| [P2587R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2587r3.html) | `to_string` or not `to_string` | 完了 |
| [P2562R1](http://open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2562r1.pdf) | `constexpr` Stable Sorting | 完了 |
| [P2545R4](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2545r4.pdf) | Read-Copy Update (RCU) | 完了 |
| [P2530R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2530r3.pdf) | Hazard Pointers for C++26 | 完了 |
| [P2538R1](http://open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2538r1.html) | ADL-proof `std::projected` | 完了 |
| [P2495R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2495r3.pdf) | Interfacing `stringstreams` with `string_view` | 完了 |
| [P2510R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2510r3.pdf) | Formatting pointers | 完了 |
| [P2198R7](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2198r7.html) | Freestanding Feature-Test Macros and Implementation-Defined Extensions | 完了。フリースタンディング包括対応の一環。機能テストマクロページ(cpp26)の参照に追記 |
| [P2338R4](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2338r4.html) | Freestanding Library: Character primitives and the C library | 完了。フリースタンディング包括対応の一環。string(char_traits)/charconvの参照に追記。`<cstring>`は全関数の個別ページを新設し、各ページの備考にフリースタンディング可否を記載（ロケール依存のstrcoll/strxfrm/strerror、メモリ確保のstrdup/strndup、内部状態のstrtokは非対応） |
| [P2013R5](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2013r5.html) | Freestanding Language: Optional `::operator new` | 完了。フリースタンディング包括対応の一環。new.mdに参照追記（フリースタンディングで置換可能な大域operator new/deleteを省略可） |
| [P0493R4](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p0493r4.pdf) | Atomic maximum/minimum | (→P0493R5) |
| [P2363R5](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2363r5.html) | Extending associative containers with the remaining heterogeneous overloads | 完了 |
| [P1901R2](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p1901r2.html) | Enabling the Use of `weak_ptr` as Keys in Unordered Associative Containers | 完了 |
| [P1885R12](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p1885r12.pdf) | Naming Text Encodings to Demystify Them | 完了 |
| [P0792R14](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p0792r14.html) | `function_ref`: a type-erased callable reference | 完了 |
| [P2874R2](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2874r2.pdf) | Mandating Annex D | |
| [P2757R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2757r3.html) | Type checking format args | 完了 |
| [P2637R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2637r3.html) | Member `visit` | 完了 |
| [P2641R4](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2641r4.html) | Checking if a union alternative is active | 完了 |
| [P1759R6](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p1759r6.html) | Native handles and file streams | 完了 |
| [P2697R1](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2697r1.pdf) | Interfacing `bitset` with `string_view` | 完了 |
| [P1383R2](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p1383r2.pdf) | More `constexpr` for `<cmath>` and `<complex>` | 完了 |
| [P2734R0](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2734r0.pdf) | Adding the new 2022 SI prefixes | 完了 |
| [P2548R6](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2548r6.pdf) | `copyable_function` | 完了 |
| [P2714R1](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2714r1.html) | Bind front and back to NTTP callables | 完了 |
| [P2630R4](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2630r4.html) | `submdspan` | 完了 |

以下N4972

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P0543R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p0543r3.html) | Saturation arithmetic | 完了 |
| [P2407R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2407r5.html) | Freestanding Library: Partial Classes | 完了。フリースタンディング包括対応の一環。optional/variant/string_view/arrayの参照に追記（partial classes） |
| [P2546R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2546r5.html) | Debugging Support | 完了 |
| [P2905R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2905r2.html) | Runtime format strings (as defect report) | 完了 |
| [P2918R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2918r2.html) | Runtime format strings II | 完了 |
| [P2909R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2909r4.html) | Fix formatting of code units as integers (Dude, where's my char?) (as defect report) | 完了 |
| [P0952R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p0952r2.html) | A new specification for std::generate_canonical | 完了 |
| [P2447R6](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2447r6.html) | `std::span` over an initializer list | 完了 |
| [P2821R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2821r5.html) | `span.at()` | 完了 |
| [P2868R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2868r3.pdf) | Remove Deprecated `std::allocator` Typedef From C++26 | 完了 |
| [P2870R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2870r3.pdf) | Remove `basic_string::reserve()` From C++26 | 完了 |
| [P2871R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2871r3.pdf) | Remove Deprecated Unicode Conversion Facets from C++26 | 完了 |
| [P2819R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2819r2.pdf) | Add tuple protocol to complex | 完了 |
| [P2937R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2937r0.html) | Freestanding: Remove `strtok` | 完了。フリースタンディング包括対応の一環。cstring.mdの参照に追記（strtokはフリースタンディングで提供されない） |
| [P2833R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2833r2.html) | Freestanding Library: inout expected `span` | 完了。フリースタンディング包括対応の一環。expected/span/mdspanの参照に追記 |
| [P2836R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2836r1.html) | `std::basic_const_iterator` should follow its underlying type's convertibility (defect report) | 完了 |
| [P2264R7](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2264r7.html) | Make `assert()` macro user friendly for C and C++ | 完了 |
| [P1673R13](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p1673r13.html) | A free function linear algebra interface based on the BLAS | 完了 |

以下N4982

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P3180R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3180r0.html) | C++ Standard Library Ready Issues to be moved in Tokyo, Mar. 2024 | LWG3767: `codecvt<charN_t, char8_t, mbstate_t>`のlocale追加に関する記述はcpprefjpで扱っておらず対応不要<br>LWG3919: `enumerate_view::end`の制約に`forward_range<V>`を追加<br>LWG3950: `basic_string_view`の比較演算子にC++26宣言(第2引数`type_identity_t`)を追加<br>LWG3975: `basic_format_context`/`basic_format_parse_context`の特殊化がill-formedである旨を追記<br>LWG3984: `ranges::to`の再帰分岐を`ref_view`で包むよう修正<br>LWG4011: `span`の`operator[]`/`front`/`back`に例外「投げない」を追記<br>LWG4012: `common_view`の`begin`/`end`非const版に`simple-view`チェックを追加<br>LWG4013: `lazy_split_view::outer-iterator::value_type`のデフォルトコンストラクタ削除。該当メンバをcpprefjpで記載しておらず対応不要<br>LWG4016: `ranges::to`の`container-insertable`定義を実際の挿入処理に合わせて修正<br>LWG4023: `basic_streambuf::setg`/`setp`に事前条件を追加<br>LWG4025: `expected<void, E>`のムーブ代入をdelete定義からテンプレートパラメータ制約に変更<br>LWG4030: 飽和演算関数の算術が無限精度の数学的演算である旨の明確化（`saturating_add`/`sub`/`mul`/`div`に参照追記）<br>LWG4031: `bad_expected_access<void>`のprotected特殊メンバへのnoexcept追加。該当粒度のページがなく対応不要<br>LWG4035: `single_view::empty`の明示的追加について参照を追記<br>LWG4036: `<stdalign.h>`に`__alignof_is_defined`マクロを追加。この変更はD.11 [depr.c.macros]（非推奨附属書）に対するもので、`<stdalign.h>`はC++では`alignas`/`alignof`がキーワードのため効果を持たず、内容は非推奨マクロのみ。非推奨のため対応不要<br>LWG4037: `ctype_base`のメンバ定数を`static constexpr`化（バージョン別に記載）<br>LWG4038: `text_encoding::aliases_view`のイテレータがconstexprイテレータである旨を追記<br>LWG4043: US-ASCIIのエイリアス文字列"ASCII"は実装定義で列挙しておらず対応不要<br>LWG4045: `tuple`の`tuple-like`からの構築でダングリング参照時に削除定義される条件を追加<br>LWG4053: `repeat_view`推論補助のデフォルト引数（参照追記）<br>LWG4054: `views::repeat(E)`の効果を`repeat_view<decay_t<decltype((E))>>(E)`に修正 |
| [P2875R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2875r4.pdf) | Undeprecate `polymorphic_allocator::destroy` for C++26 | 完了 |
| [P2867R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2867r2.html) | Remove Deprecated `strstream`s From C++26 | 完了 |
| [P2869R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2869r4.pdf) | Remove Deprecated `shared_ptr` Atomic Access APIs from C++26 | 完了 |
| [P2872R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2872r3.pdf) | Remove `wstring_convert` From C++26 | 完了 |
| [P3107R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3107r5.html) | Permit an efficient implementation of `std::print` | 完了 |
| [P3142R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3142r0.pdf) | Printing Blank Lines with `println` | 完了 |
| [P2845R8](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2845r8.html) | Formatting of `std::filesystem::path` | 完了 |
| [P0493R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p0493r5.pdf) | Atomic minimum/maximum | 完了 |
| [P2542R8](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2542r8.html) | `views::concat` | 完了 |
| [P2591R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2591r5.html) | Concatenation of strings and string views | 完了 |
| [P2248R8](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2248r8.html) | Enabling list-initialization for algorithms | 完了 |
| [P2810R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2810r4.html) | `is_debugger_present` `is_replaceable` | 完了 |
| [P1068R11](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p1068r11.pdf) | Vector API for random number generation | 完了 |
| [P2944R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2944r3.html) | Comparisons for `reference_wrapper` | 完了 |
| [P2642R6](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2642r6.pdf) | Padded `mdspan` layouts | 完了 |
| [P3029R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3029r1.html) | Better `mdspan`'s CTAD | 完了 |

以下N4987

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P3341R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3341r0.html) | C++ Standard Library Ready Issues to be moved in St. Louis, Jun. 2024 | 完了（Tentatively Ready 13件をissue単位で対応）。<br>LWG3944対応（`<format>`で`char`のシーケンス（`char*`, `const char*`, `char[N]`, `basic_string<char>`, `basic_string_view<char>`）を`wchar_t`としてフォーマットする特殊化が、暗黙のマルチバイト／ワイド文字変換を避けるため明示的に無効化された。formatter.mdの概要と参照に追記）。<br>LWG4060対応（`submdspan`の`offset`計算で、スライスが次元の境界に達する場合に`required_span_size()`を用いて境界外ポインタ生成を防ぐ明確化。各`submdspan_mapping`に既に反映済みで、submdspan.mdの効果の説明変数名を`sub_map_result`にリネームし参照追記）。<br>LWG4061対応（`basic_format_context`のコピーコンストラクタ・コピー代入演算子が`= delete`で明示的に削除され、コピー・ムーブ・デフォルト構築ができないことを明確化。備考と参照に追記）。<br>LWG4071対応（`reference_wrapper`の`operator<=>`の戻り値型を`synth-three-way-result<T>`から`auto`に変更し、`synth-three-way`が適格であることを制約に追加してSFINAEフレンドリ化。op_compare_3way.mdの宣言・制約を修正）。<br>LWG4074は対応済み（`join_with_view`の説明専用コンセプト`compatible-joinable-ranges`を削除し制約を展開。cpprefjpは既に`concatable<range_reference_t<V>, Pattern>`に展開されドラフトと一致、参照も記載済み）。<br>LWG4076対応（`concat_view`をフリースタンディング対応化。備考にフリースタンディング記述を追加し参照追記）。<br>LWG4079は対応不要（`concat_view::iterator`の変換コンストラクタにPreconditionsを追加。cpprefjpはこの説明専用イテレータの独立ページを持たず変換コンストラクタを記述していない）。<br>LWG4082対応（単一の`input_range`を渡した場合の`views::concat`を`views::all`ではなくその要素自身を返すよう変更し、`output_range`に対しても適格化。concat_view.mdの効果を修正）。<br>LWG4083対応（`views::as_rvalue(E)`が`views::all(E)`と等しくなる条件に`T`が`input_range`のモデルであることを追加し、input_rangeでない範囲を拒否。as_rvalue_view.mdの効果を修正）。<br>LWG4096対応（`views::iota(E)`の効果を`iota_view<decay_t<decltype((E))>>(E)`とテンプレート引数を明示する形にし、`views::iota(views::iota(0))`のような入れ子を拒否。iota_view.mdの効果を修正）。<br>LWG4098対応（`views::adjacent<0>`と`views::adjacent_transform<0>`の`N` = 0 の条件に`decltype((E))`が`forward_range`のモデルであることを追加し、forward_rangeでない範囲を拒否。両ビューの効果を修正）。<br>LWG4105対応（`ranges::ends_with`の範囲版の戻り値で`N1 - N2`を`N1 - static_cast<decltype(N1)>(N2)`に修正し、差分型が異なる場合にも正しく計算されるようにした）。<br>LWG4106対応（`basic_format_args`のデフォルトコンストラクタを削除。op_constructor.mdの(1)にC++26削除を反映し参照追記） |
| [P2997R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2997r1.html) | Removing the common reference requirement from the indirectly invocable concepts | 完了 |
| [P2389R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2389r2.html) | `dextents` Index Type Parameter | 完了 |
| [P3168R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3168r2.html) | Give `std::optional` Range Support | 完了 |
| [P3217R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3217r0.html) | Adjoints to "Enabling list-initialization for algorithms": `find_last` | 完了 |
| [P2985R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2985r0.html) | A type trait for detecting virtual base classes | 完了 |
| [P0843R14](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p0843r14.html) | `inplace_vector` | 完了 |
| [P3235R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3235r3.html) | `std::print` more types faster with less memory | 完了 |
| [P2968R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2968r2.html) | Make `std::ignore` a first-class object | 完了 |
| [P2075R6](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2075r6.pdf) | Philox as an extension of the C++ RNG engines | 完了 |
| [P2422R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2422r1.html) | Remove `nodiscard` annotations from the standard library specification | 完了 |
| [P2300R10](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2300r10.html) | `std::execution` | 完了 |

以下N5002

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P3504R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3504r0.html) | C++ Standard Library Ready Issues to be moved in Wrocław, Nov. 2024 | 完了（Tentatively Ready 34件をissue単位で対応）。<br>LWG3216は対応不要（`allocate_shared`のRemarksの説明専用ポインタ名`pv`→`u`等の文言整理。cpprefjpは既に`value_type`が`remove_cv_t<U>`になるリバウンドコピーという本質を効果に記述済み）。<br>LWG3436は対応済み（`construct_at`の配列サポート。効果に`is_array_v<T>`分岐があり、参照にもissue記載済み）。<br>LWG3886は対応不要（`optional`/`expected`のモナド操作で使う説明専用名`val`の定義を一般規定に追加。cpprefjpは`value()`で記述し`val`の定義粒度を扱わない）。<br>LWG3899対応（`generator::yield_value(elements_of<R, Alloc>)`のネストした`generator`の型を`generator<yielded, void, Alloc>`に変更し、左辺値`generator`のco_yield時の非効率を解消。yield_value.mdの効果を修正）。<br>LWG3900対応（`generator::operator new`のallocator_arg_t版オーバーロード(2)(3)から`requires`節による制約を削除し、代わりに`same_as<Allocator, void> || convertible_to<const Alloc&, Allocator>`を適格要件として要求。op_new.mdの適格要件に項目を追加し参照を新設）。<br>LWG3918対応（`uninitialized_move`/`_n`の効果を`deref-move`を用いる形に変更し、prvalueを返すイテレータに対してコピー省略を保証。両ページの効果に説明を追加）。<br>LWG4014対応（`subtract_with_carry_engine`のseed生成に用いる線形合同法エンジンの呼び出し回数を`⌈32/w⌉`から`⌈w/32⌉`に修正。LWG 3809が導入した既存コードの生成列を変える誤りの修正）。<br>LWG4024対応（`make_shared_for_overwrite`/`allocate_shared_for_overwrite`で初期化した非配列オブジェクトの破棄が`pv->~U()`で行われることを明確化。両ページに破棄記述を追加）。<br>LWG4027対応（説明専用関数`possibly-const-range`の条件を`constant_range<const R> && !constant_range<R>`から`input_range<const R>`に変更し`const R&`を優先）。<br>LWG4044対応（`vprint_unicode`の効果を整理。ネイティブUnicode API経由でのみUnicode表示可能な端末に限定、フラッシュと書き出しを統合、診断推奨の記述を削除）。<br>LWG4064対応（`std::launder`の備考に、`std::memcpy`の結果を使う際は`launder`不要である旨を追加）。<br>LWG4072対応（`optional`と値の比較演算子7ページ（`==`/`!=`/`<`/`>`/`<=`/`>=`/`<=>`）の制約に、相手の型が`optional`の特殊化でないことを追加）。<br>LWG4084対応（`num_put`の`do_put`の浮動小数点変換で、`floatfield == fixed`かつ`uppercase`設定時に`%F`を使う修正。num_put.mdに浮動小数点数の書式変換テーブルを新設し参照を追記）。<br>LWG4085対応（`ranges::generate_random`の(3)(4)の制約に`is_arithmetic_v<invoke_result_t<D&, G&>>`を追加）。<br>LWG4088対応（`ostream`版`println`の(1)の効果を、`os`にimbueされたロケール（`os.getloc()`）を用いて書式化するよう修正）。<br>LWG4112対応（説明専用コンセプト`has-arrow`の`requires`式の引数を`const I`とし、`operator->()`がCV修飾された状態で呼び出せることを要求）。<br>LWG4113対応（`has_unique_object_representations`の適格要件を`remove_all_extents_t<T>`が完全型または`cv void`とするよう整理し、要素数不明の不完全型配列を許可しないことを明確化）。<br>LWG4119対応（LWG 3899と同じくネストした`generator`の型を`void`版とする修正。yield_value.mdの参照に併記）。<br>LWG4124対応（`zoned_time`のformatterの基底を`formatter<local-time-format-t<common_type_t<Duration, seconds>>>`に変更し秒より粗い解像度に対応、`local-time-format-t`のformatterのRemarksにchrono-specs省略時は`%F %T %Z`と等価である旨を追加）。<br>LWG4126は対応不要（`<version>`の一部の機能テストマクロに`// freestanding`マークを付ける整理。cpprefjpはマクロ個別のfreestanding属性を記載していない）。<br>LWG4134対応（`philox_engine`のワード置換関数`f(j)`のテーブルを訂正。`n=4`の順列を`2, 1, 0, 3`に修正し、対応しない`n=8`・`n=16`の行を削除）。<br>LWG4135対応（`list`の非メンバ`erase`の効果ラムダの引数に`const`、戻り値型`-> bool`を追加）。<br>LWG4140対応（`bitset::reference`の実際には使用されない`private`なデフォルトコンストラクタを削除）。<br>LWG4141は対応不要（アロケータ要件の「additional storage」禁止規定を`allocate_at_least`にも及ぼす一般要件の文言修正。cpprefjpはこの粒度を記述していない）。<br>LWG4142対応（`format_parse_context::check_dynamic_spec`の適格要件に`sizeof...(Ts) >= 1`を追加）。<br>LWG4144対応（`T*`が有効な型とならない`unique_ptr<T&, D>`等の特殊化の実体化が不適格である旨を適格要件に記載）。<br>LWG4147は対応不要（`[sequence.reqmts]`の`emplace`一般要件に`inplace_vector`のMoveInsertable/MoveAssignable要件を追加。cpprefjpは一般要件のこの粒度を記述していない）。<br>LWG4148対応（`unique_ptr::operator*`が`T`が配列型または`add_lvalue_reference_t<T>`が有効な型でない場合に不適格となる条件を制約に追加）。<br>LWG4153対応（`philox_engine`の生成範囲の記述を閉区間`[0, 2^w - 1]`から半開区間`[0, 2^w)`に整理。`max()`が返す値は`2^w - 1`のまま）。<br>LWG4154対応（`packaged_task`のcallableコンストラクタ(2)(3)の適格要件を`is_invocable_r_v<R, F&, ArgTypes...>`から`is_invocable_r_v<R, decay_t<F>&, ArgTypes...>`に修正。op_constructor.mdに適格要件セクションを新設）。<br>LWG4157は対応不要（`take_while_view::sentinel`のcross-const比較用`operator==`の復元。cpprefjpはこの説明専用`sentinel`の`operator==`ページを持たない）。<br>LWG4164対応（`forward_list`の`insert_after`各オーバーロードの計算量の保証を明文化。cpprefjpは既に計算量を記述済みで参照を追記）。<br>LWG4169対応（`atomic()`デフォルトコンストラクタの`is_default_constructible_v<T>`要件を適格要件からテンプレートパラメータ制約に変更しSFINAEフレンドリ化。op_constructor.mdにテンプレートパラメータ制約セクションを新設）。<br>LWG4170は対応済み（`contiguous_iterator`が`to_address`を要求する`requires`式の対象を`const I&`とする整理。cpprefjpはもともとこの形と一致、参照を追記） |
| [P3136R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3136r1.html) | Retiring niebloids | |
| [P3138R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3138r5.html) | `views::cache_latest` | 完了 |
| [P3379R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3379r0.html) | Constrain `std::expected` equality operators | 完了 |
| [P2862R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2862r1.html) | `text_encoding::name()` should never return null values | 完了 |
| [P2897R7](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2897r7.html) | `aligned_accessor`: An `mdspan` accessor expressing pointer over-alignment | 完了 |
| [P3355R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3355r1.html) | Fix `submdspan` for C++26 | 完了 |
| [P3222R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3222r0.html) | Fix C++26 by adding transposed special cases for P2642 layouts | 完了 |
| [P3050R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3050r2.html) | Fix C++26 by optimizing `linalg::conjugated` for noncomplex value types | 完了 |
| [P3396R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3396r1.html) | `std::execution` wording fixes | 完了 |
| [P2835R7](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2835r7.html) | Expose `std::atomic_ref`'s object address | 完了 |
| [P3323R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3323r1.html) | cv-qualified types in `atomic` and `atomic_ref` | 完了 |
| [P3508R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3508r0.html) | Wording for "`constexpr` for specialized memory algorithms") | 完了 |
| [P3369R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3369r0.html) | `constexpr` for `uninitialized_default_construct` | 完了 |
| [P3370R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3370r1.html) | Add new library headers from C23 | 完了 |
| [P3309R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3309r3.html) | `constexpr atomic` and `atomic_ref` | 完了 |
| [P1928R15](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p1928r15.pdf) | `std::simd` — merge data-parallel types from the Parallelism TS 2 | 完了 |
| [P3325R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3325r5.html) | A Utility for Creating Execution Environments | 完了 |

以下N5009

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P3615R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3615r0.html) | C++ Standard Library Ready Issues to be moved in Hagenberg, Feb. 2025 | 完了（Tentatively Ready 9件をissue単位で対応）。<br>LWG3578対応（連想コンテナのmergeで、転送された要素を参照する反復子が引き続き有効となるのは`*this`と`source`の反復子が同じ型の場合であることを明確化。ordered版のmap/multimap/set/multisetの備考に追記。unordered版は[associative.reqmts.general]対象外）。<br>LWG3956は参照追記のみ（chrono::parseが`from_stream`をADLで解決するカスタマイゼーションポイントとして扱う一般規定[contents]の修正。parse.mdは既にADL呼び出しの旨を備考に記載済みのため経緯を参照に追記）。<br>LWG4172対応（unique_lockのムーブ代入がmove-and-swapイディオムで規定され自己ムーブ代入が安全になり`noexcept`化。宣言に(2)C++26版を追加、効果に補足）。<br>LWG4175は対応不要（説明専用sender/operation-state型のget_envから`as_const`を削除する[exec.snd.expos]の修正。cpprefjpのbasic-sender/basic-receiverのget_env実装は既に`as_const`を使わない形でドラフトmainと一致）。<br>LWG4179対応（[alg.search]の探索対象イテレータiの範囲を半開区間から閉区間`[first1, last1 - (last2 - first2)]`に修正。search/ranges_searchの戻り値を修正）。<br>LWG4186対応（regex_traits::transform_primaryのEffectsでcollateファセット型判定をtypeid比較から言い換える修正。transform_primary.mdに効果セクションを新設し、従来の戻り値記述にあったtypeidの関数誤検出（`(getloc())`欠落）を、ロケールのcollateファセットの型が`collate_byname<char_type>`かを判定する正しい表現に修正。参照も新設）。<br>LWG4189対応（cache_latest_viewをフリースタンディング対応化。備考にフリースタンディング記述を追加）。<br>LWG4191対応（複素数の追加オーバーロードで、`pow(complex<T1>, T2)`のT2が整数型のときdoubleとして扱い戻り値を`complex<common_type_t<T1, T3>>`とする修正。pow.mdの(5)にC++26として追記。`pow(complex<float>, int)`は`complex<double>`を返す）。<br>LWG4196対応（inplace_mergeの計算量で、余分なメモリ使用時の比較回数を「ちょうどN-1回」から「最大でN-1回」に修正。inplace_merge/ranges_inplace_mergeの計算量を修正） |
| [P3137R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3137r3.html) | `views::to_input` | 完了 |
| [P0472R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p0472r3.pdf) | Put `std::monostate` in `<utility>` | 完了 |
| [P3349R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3349r1.html) | Converting contiguous iterators to pointers | 完了 |
| [P3372R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3372r3.html) | `constexpr` containers and adaptors | 完了 |
| [P3378R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3378r2.html) | `constexpr` exception types | 完了 |
| [P3441R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3441r2.html) | Rename `simd_split` to `simd_chunk` | 完了 |
| [P3287R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3287r3.pdf) | Exploration of namespaces for `std::simd` | 完了 |
| [P2976R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2976r1.html) | Freestanding Library: algorithm, numeric, and random | 完了。フリースタンディング包括対応の一環として、algorithm/numeric/random/memory/execution の各ヘッダページにフリースタンディングセクションを記載し、経緯としてP2976R1を参照に追記 |
| [P3430R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3430r3.pdf) | SIMD issues: explicit, unsequenced, identity-element position, and members of disabled SIMD | 完了 |
| [P2663R7](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2663r7.html) | Interleaved complex values support in `std::simd` | 完了 |
| [P2933R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2933r4.html) | Extend `<bit>` header function with overloads for `std::simd` | 完了 |
| [P2846R6](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2846r6.pdf) | `reserve_hint`: Eagerly reserving memory for not-quite-sized lazy ranges | 完了 |
| [P3471R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3471r4.html) | Standard Library Hardening | 完了 |
| [P0447R28](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p0447r28.html) | Introduction of `std::hive` to the standard library | 完了 |
| [P3019R14](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3019r14.pdf) | `indirect` and `polymorphic`: Vocabulary Types for Composite Class Design | 完了 |

以下N5015

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P3742R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3742r0.html) | C++ Standard Library Issues to be moved in Sofia, Jun. 2025 | 完了（Tentatively Ready 24件をissue単位で対応）。<br>LWG4188対応（ostream::sentryデストラクタで、pubsync()が例外送出して終了した場合もbadbitを設定し例外を伝播しない旨を効果に反映）。<br>LWG4198は対応不要（schedule_fromのget-state説明専用実装の修正。cpprefjpは概念レベル記述でこの詳細を扱わない）。<br>LWG4200は対応済み（operation_stateコンセプトの簡略化。cpprefjpは既にis_object_v除去・start(o)単純要件の最終形と一致、参照も記載済み）。<br>LWG4201は対応済み（with-await-transform::await_transformの末尾戻り値型化。既に最終形と一致、参照も記載済み）。<br>LWG4202は対応済み（enable_sender変数テンプレート導入。既にsender.mdで反映、参照も記載済み）。<br>LWG4203は対応不要（FWD-ENV-T説明専用型追加。cpprefjpは概念記述でget-state詳細を扱わない）。<br>LWG4204は対応不要（exec.let get-state説明専用実装。ドラフトmainはlet-state形を維持しておりcpprefjpと一致、PRのstate-type形は後続変更で置換された）。<br>LWG4205は対応不要（let-cpo.transform_env説明専用実装。cpprefjp未記述）。<br>LWG4208は対応済み（connect(sndr,rcvr)でrcvrが1回だけ評価される旨。既に効果に記述・参照済み）。<br>LWG4209は対応不要（default_domain::transform_envのページが存在しない）。<br>LWG4217対応（LayoutMapping名前付き要件のstride(r)に、rank()が0のときは妥当である必要がない旨を追記）。<br>LWG4222対応（`expected(U&&)`コンストラクタ(6)の制約に`remove_cvref_t<U>`が`unexpect_t`でないことを追加）。<br>LWG4224対応（philox_engineをpartially freestanding化。ストリーム挿入子/抽出子を除いてフリースタンディング対応と正確化。あわせて他の乱数エンジンlinear_congruential/mersenne_twister/subtract_with_carryとエンジンアダプタdiscard_block/independent_bits/shuffle_orderの備考も同様に統一）。<br>LWG4227は対応済み（when_all get-stateラムダのnoexcept(noexcept(e))。既に反映・参照済み）。<br>LWG4231対応（`chunk<N>`の`N`が`simd-size-type`。本文は既に正しく、経緯を参照に追記）。<br>LWG4232対応（resizeのABIタグ選択でNを使用。本文は既に正しく、経緯を参照に追記）。<br>LWG4233対応（hive非メンバeraseのU=Tデフォルト引数と効果ラムダの->bool。本文は既に正しく、経緯を参照に追記）。<br>LWG4234は対応不要（iterator.rangeのbegin/end等が使えるヘッダ一覧に`<hive>`追加。cpprefjpはこのヘッダ一覧自体を記述していない）。<br>LWG4235対応（cache_latest_viewにreserve_hintメンバを新規追加。to_input_viewはcpprefjpにページ自体が無く対象外）。<br>LWG4236は対応不要（chunk_viewの説明専用型outer-iterator::value_typeへのreserve_hint追加。cpprefjpはこの説明専用value_typeを独立記述していない）。<br>LWG4239対応（flat_map::try_emplace(5)(6)の効果を範囲版ranges::upper_boundからイテレータ版upper_boundに変更）。<br>LWG4242は対応不要（ranges::distanceのforwarding-reference版オーバーロードのeffects修正。cpprefjpはこのオーバーロード自体を記述していない）。<br>LWG4245対応（counted_iteratorとdefault_sentinel_tが相互作用するoperator-(2)(3)・operator==(2)および派生演算子にnoexceptを追加）。<br>LWG4247対応（`<stdbit.h>`をフリースタンディング対応化。フリースタンディングセクションを追加） |
| [P2988R12](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2988r12.pdf) | `std::optional<‍T&‍>` | 完了 |
| [P3348R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3348r4.pdf) | C++26 should refer to C23 not C17 | 完了 |
| [P3037R6](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3037r6.pdf) | `constexpr std::shared_ptr` and friends | 完了 |
| [P3284R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3284r4.html) | `write_env` and `unstoppable` Sender Adaptor | 完了 |
| [P3179R9](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3179r9.html) | Parallel Range Algorithms | 完了 |
| [P3709R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3709r2.html) | Reconsider parallel `ranges::rotate_copy` and `ranges::reverse_copy` | 完了 |
| [P3641R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3641r0.html) | Rename `std::observable` to `std::observable_checkpoint`, and add a feature-test macro | 完了 |
| [P3044R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3044r2.pdf) | sub-`string_view` from `string` | 完了 |
| [P2876R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2876r3.html) | Proposal to extend `std::simd` with more constructors and accessors | 完了 |
| [P3480R6](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3480r6.pdf) | `std::simd` is a range | 完了 |
| [P2664R11](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2664r11.html) | Extend `std::simd` with permutation API | 完了 |
| [P3691R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3691r1.pdf) | Reconsider naming of the namespace for “`std::simd`” | 完了 |
| [P3383R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3383r3.html) | `mdspan.at()` | 完了 |
| [P2927R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2927r3.html) | Inspecting `exception_ptr` | 完了 |
| [P3748R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3748r0.html) | Inspecting `exception_ptr` should be `constexpr` | 完了 |
| [P2830R10](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2830r10.html) | Standardized Constexpr Type Ordering | 完了 |
| [P3570R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3570r2.html) | optional variants in sender/receiver | 完了 |
| [P3481R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3481r5.html) | `std::execution::bulk()` issues | 完了 |
| [P3433R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3433r1.pdf) | Allocator Support for Operation States | 完了 |
| [P3149R11](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3149r11.html) | `async_scope` - Creating scopes for non-sequential concurrency | 完了 |
| [P3682R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3682r0.pdf) | Remove `std::execution::split` | 完了 |
| [P2079R10](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2079r10.html) | Parallel scheduler | 完了 |
| [P3557R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3557r3.html) | High-Quality Sender Diagnostics with Constexpr Exceptions | 完了 |
| [P3560R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3560r2.html) | Error Handling in Reflection | 完了 |
| [P3503R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3503r3.html) | Make type-erased allocator use in `promise` and `packaged_task` consistent | 完了 |
| [P3008R6](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3008r6.html) | Atomic floating-point min/max | 完了 |
| [P3111R8](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3111r8.html) | Atomic Reduction Operations | 完了 |
| [P3060R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3060r3.html) | Add `std::views::indices(n)` | 完了 |
| [P2319R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2319r5.html) | Prevent path presentation problems | 完了 |
| [P3223R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3223r2.html) | Making `std::istream::ignore` less surprising | 完了 |
| [P2781R9](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2781r9.html) | `std::constant_wrapper` | 完了 |
| [P3697R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3697r1.html) | Minor additions to C++26 standard library hardening | 完了 |
| [P3552R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3552r3.html) | Add a Coroutine Task Type | 完了 |
| [P1317R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p1317r2.pdf) | Remove return type deduction in `std::apply` | 完了 |

以下N5033

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P3905R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3905r0.html) | C++ Standard Library Ready Issues to be moved in Kona, Nov. 2025 | 完了（issue単位で対応。Ready 4件＋Tentatively Ready 57件）。<br>LWG4292は対応不要（unordered containerのlocal iteratorがconstexprイテレータ要件を満たす旨のクラス概要ステートメント追加。cpprefjpはP3372のconstexpr化自体はメンバ関数レベルで適用済みだが、「constexprイテレータ要件を満たす」というprose文はどのコンテナでも記載していない）。<br>LWG4312は対応不要（uses-allocator構築の説明式でallocator_arg→allocator_arg_t{}へ変えるconst・値カテゴリ一致の記述精度修正。cpprefjpはユーザーが渡すallocator_arg変数で説明しており細部を反映しても記述方法は不変）。<br>LWG4317は対応不要（Cpp17Destructible名前付き要件の事後条件表の文言修正。cpprefjpはnamed_reqディレクトリを持たずこの事後条件を記載していない）。<br>LWG4328は対応不要（[exec.sched]から完了待ちに関するNoteを削除。cpprefjpは該当Noteを元々記載していない）。<br>LWG4342は対応不要（task_scheduler::ts-sender::connect()に&&追加。ts-senderは説明専用型でcpprefjpは効果を記述しており宣言が無い）。<br>LWG4407は対応不要（basic_vec(U&&)のexplicit条件constexpr-wrapper-like分岐のremove_const_t→remove_cvref_t。cpprefjpのexplicitになる条件は簡略化散文でこの分岐の詳細を記載せず）。<br>LWG4422は対応不要（access_contextの「非集成体型」→「クラス」への言い換え。cpprefjpは既に「クラス」と記述）。<br>LWG4426は対応不要（reflect_constant_stringのMandatesのパックVの文言精密化。cpprefjpの適格要件は簡略化散文で該当詳細を記載せず） |
| [P3906R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3906r0.html) | C++ Standard Library Immediate Issues to be moved in Kona, Nov. 2025 | 完了（issue単位で対応）。<br>LWG4015は対応不要（optional<T>のモナド操作の説明専用内部表現をT* valからunion _val_へ変更しconst版を修正するもの。cpprefjpはoptional<T>の(1)-(4)をvalue()で記述しており（挙動同値・constも正しく扱う）、optional<T&>の(5)の*valもドラフトと一致。この説明専用表現の粒度をcpprefjpは扱っていない）。<br>LWG4230は対応不要（simd<complex>のreal/imagセッターと2引数コンストラクタの過剰制約の解消。最終決議は一旦template<simd-floating-point V>化した案を廃案にしconst real-type&のまま維持し、変換はbasic_vecの暗黙変換コンストラクタ経由で許容する形。cpprefjpのreal/imag/op_constructorは既にこの最終形と一致。現行ドラフトも同形）。<br>LWG4260は対応不要（[customization.point.object]の一般要件に「CPO型の全コンストラクタは非例外送出であること」を追加するもの。cpprefjpはCPO型の一般要件をこの粒度で記載していない）。<br>LWG4302はvector_sum_of_squaresとsum_of_squares_resultをC++26から完全削除する対応（未リリースのためページごと削除、linalg.mdの一覧からも除去、linalg.md参照にIssue記載）。<br>LWG4308はoptionalクラスページ(optional.md)に備考として記載（optional<T&>のiterator/メンバ型iteratorは、Tが未知境界配列でないオブジェクト型のときのみ提供される旨。参照にもIssue記載）。<br>LWG4316は対応不要（meta::can_substitute/substituteの仕様記述のsplice構文（Z<[:Args:]...>）がP3687後に不正化した問題をTARG-SPLICEマクロで修正する仕様内部の訂正。cpprefjpは概念的に記述しており該当構文を扱っていない）。<br>LWG4383は参照追記のみ（constant_wrapperの擬似変更演算子のSFINAEフレンドリ化。決議はコピーラムダ形(N5014)を削除し直接形constant_wrapper<(++T::value)>を追加するもので、非constexpr変更操作をハードエラーでなくSFINAEで除外する。valueがconst参照のため常に不適格で使用不可となる点はcpprefjpの既存備考と一致し、ドラフト(C++29 WD)にもマージ済み。擬似変更演算子12ページの参照にIssue追記）。<br>LWG4388対応（<cstdarg>の`va_start`を可変引数マクロ`va_start(V, ...)`とし、第2引数以降の破棄・不均衡カッコ等の不適格化（診断不要）を明確化するC23整合。従来cpprefjpに`<cstdarg>`ページが無かったため、ヘッダページと`va_list`/`va_start`/`va_arg`/`va_end`/`va_copy`/`__STDC_VERSION_STDARG_H__`の各ページを新設し、`va_start`の宣言に(1)C++03/(1)C++26を併記・備考と参照に反映）。<br>LWG4428対応（has_inaccessible_nonstatic_data_members/has_inaccessible_bases/annotations_of_with_typeのThrows節文言修正。cpprefjpの該当3ページに例外セクションが欠けていたため、最新ドラフトのThrows節を反映して例外セクションを新設し、参照にIssue追記）。<br>LWG4440対応（先行宣言ヘッダ`<iosfwd>`が、`__cpp_lib_char8_t`・`__cpp_lib_spanstream`・`__cpp_lib_syncbuf`の各機能テストマクロの定義ヘッダに追加された。cpp20/cpp23のfeature_test_macrosページの定義ヘッダ列と参照に反映済み。あわせて未作成だった`<iosfwd>`のリファレンスページを新設し、各所の`.nolink`参照を解決）。<br>LWG4443対応（meta::define_aggregateの識別子比較の文言整理。cpprefjpのdefine_aggregate.mdが簡素だったため、最新ドラフトに基づき効果・戻り値・定数式に評価される条件（メンバ名の一意性/`_`の識別子比較含む）を完全記述し、参照にIssue追記）。<br>LWG4462は対応不要（[algorithms.requirements]の一般要件節でs - iのセマンティクスをranges::distance(i, s)の型/値/値カテゴリと同じと明確化する文言修正。cpprefjpは一般要件節を記載していない）。<br>LWG4463は対応不要（[algorithms.parallel.user]一般要件節でsubsumes→model（regular_invocable）への文言修正。cpprefjpは一般要件節を記載していない）。<br>LWG4464は対応不要（[alg.merge]の記法E(e1,e1)→Eの文言修正。cpprefjpは該当記法を使っていない） |
| [P3016R6](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3016r6.html) | Resolve inconsistencies in `begin`/`end` for `valarray` and braced initializer lists | 完了 |
| [P3567R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3567r2.html) | `flat_meow` fixes | 完了 |
| [P3663R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3663r3.html) | Future-proof `submdspan_mapping` | 完了 |
| [P3914R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3914r0.html) | Assorted NB comment resolutions for Kona 2025 | 完了 |
| [P3836R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3836r2.html) | Make `optional<T&>` trivially copyable | 完了 |
| [P3860R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3860r1.html) | Proposed Resolution for NB Comment GB13-309 `atomic_ref<T>` convertibility | 完了 |
| [P3388R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3388r3.pdf) | When Do You Know `connect` Doesn't Throw? | 完了 |
| [P3774R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3774r1.html) | Rename `std::nontype`, and make it broadly useful | 完了 |
| [P3819R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3819r0.pdf) | Remove `evaluation_exception()` from contract-violation handling | 完了 |
| [P3612R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3612r1.html) | Harmonize proxy-reference operations | 完了 |
| [P3778R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3778r0.html) | Fix for `type_order` template definition | 完了 |
| [P1789R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p1789r3.pdf) | Library Support for Expansion Statements | 完了 |
| [P3922R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3922r1.pdf) | Missing deduction guide from `simd::mask` to `simd::vec` | 完了 |
| [P3815R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3815r1.html) | Add `scope_association` concept to P3149 | 完了 |
| [P3878R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3878r1.html) | Standard library hardening should not use the 'observe' semantic | 完了 |
| [P3887R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3887r1.pdf) | Make `when_all` a Ronseal Algorithm | 完了 |
| [P3923R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3923r0.html) | Additional NB comment resolutions for Kona 2025 | 完了 |
| [P3371R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3371r5.html) | Fix C++26 BLAS rank updates consistency | 完了 |
| [P3391R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3391r2.html) | `constexpr std::format` | 完了 |
| [P3913R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3913r1.pdf) | Optimize for `std::optional` in range adaptors | 完了 |

以下N5047

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P4145R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4145r0.html) | C++ Standard Library Ready Issues to be moved in Croydon, Mar. 2026 | 完了（issue単位で対応）。<br>LWG2414は対応しない（一般ライブラリ要件[reentrancy]へのワーディング追加で、cpprefjpは一般要件節を記載していないため）。<br>LWG4469は対応しない（[namespace.std]の一般要件で、リフレクションで見た標準ライブラリ関数のパラメータ名を未規定とするもの。cpprefjpは一般要件節を記載していないため）。<br>LWG4496は対応不要（[meta.reflection]で"precedes"を"reachable"に修正する文言明確化。cpprefjpはこの技術的区別を記述しておらず、has_default_argumentは既に「到達可能」と正しく記載済み）。 |
| [P4146R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4146r0.html) | C++ Standard Library Immediate Issues to be moved in Croydon, Mar. 2026 | 完了（issue単位で対応）。<br>LWG4552は対応しない（spurious failure時に`expected`へ書き戻す値のパディングビットに関するRemarksの明確化で、cpprefjpは該当する内部仕様を記載していないため） |
| [P3690R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3690r1.pdf) | Consistency fix: Make `simd` reductions SIMD-generic | 完了 |
| [P3844R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3844r4.pdf) | Reword [simd.math] for consteval conversions | 完了 |
| [P3932R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3932r0.pdf) | Fix LWG4470: Fix integer-from in [simd] | 完了 |
| [P4012R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4012r1.pdf) | Value-preserving consteval broadcast to `simd::vec` | 完了 |
| [P3886R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3886r0.pdf) | Wording for AT1-057 | 完了 |
| [P3936R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3936r1.pdf) | Safer `atomic_ref::address` (FR-030-310) | 完了 |
| [P4140R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4140r0.html) | Proposed resolution for US70-126: allow incomplete types in `type_order` | 完了 |
| [P3373R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3373r4.pdf) | Of Operation States and Their Lifetimes | 完了 |
| [P3986R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3986r1.pdf) | A Wording Strategy for Inlinable Receivers | 完了 |
| [P3059R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3059r2.html) | Making user-defined constructors of view iterators/sentinels private | 完了 |
| [P3725R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3725r3.pdf) | Filter View Extensions for Safer Use, Rev 3 | 完了 |
| [P3828R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3828r1.pdf) | Rename the `to_input` view to `as_input` | 完了 |
| [P3795R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3795r2.html) | Miscellaneous Reflection Cleanup | 完了 |
| [P3948R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3948r1.pdf) | `constant_wrapper` is the only tool needed for passing constant expressions via function arguments | 完了 |
| [P3978R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3978r3.pdf) | `constant_wrapper` should unwrap on call and subscript | 完了 |
| [P3961R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3961r1.html) | Less double indirection in `function_ref` | 完了 |
| [P3981R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3981r2.html) | Better return types in `std::inplace_vector` and `std::exception_ptr_cast` | 完了 |
| [P4022R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4022r0.html) | Remove `try_append_range` from `inplace_vector` for now | 完了 |
| [P4037R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4037r1.html) | Supporting `signed char` and `unsigned char` in random number generation | 完了 |
| [P3450R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3450r1.html) | Extend `std::is_within_lifetime` | 完了 |
| [P3982R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3982r2.html) | Split `strided_slice` into `extent_slice` and `range_slice` for C++26 | 完了 |
| [P4144R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4144r1.html) | Remove `span`'s `initializer_list` constructor for C++26 | 完了 |
| [P3804R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3804r2.html) | Iterating on `parallel_scheduler` | 完了 |
| [P3787R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3787r2.html) | Adjoints to "Enabling list-initialization for algorithms": `uninitialized_fill` | 完了 |
| [P3842R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3842r2.pdf) | A conservative fix for `constexpr uncaught_exceptions()` and `current_exception()` | 完了 |
| [P3826R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3826r5.html) | Fix Sender Algorithm Customization | 完了 |
| [P3980R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3980r1.html) | Task's Allocator Use | 完了 |
| [P4156R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4156r0.html) | Rename `meta::has_ellipsis_parameter` to `meta::is_vararg_function` | 完了 |
| [P3953R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3953r3.html) | Rename `std::runtime_format` | 完了 |
| [P4052R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4052r0.html) | Renaming saturation arithmetic functions | 完了 |
| [P3941R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3941r4.html) | Scheduler Affinity | 完了 |
| [P3856R8](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3856r8.pdf) | New reflection metafunction - `is_structural_type` | 完了 |
| [P3927R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3927r2.html) | `task_scheduler` support for parallel `bulk` execution | 完了 |
| [P4151R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4151r1.pdf) | Rename `affine_on` | 完了 |
| [P4159R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4159r0.html) | Make `sender_in` and `receiver_of` exposition-only | 完了 |
| [P4154R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4154r0.html) | Renaming various execution things | 完了 |

以下N5071

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P4453R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4453r1.html) | Memory allocation with senders/receivers; a response to IE-133 | 対応しない（規範的な文言変更を含まないNBコメントへの応答文書で、現行仕様の設計意図を説明するもの） |
| [P3861R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3861r1.pdf) | Pragmatic approach to standard structural types | |


## Core Issueへの対応

## Library Issueへの対応
