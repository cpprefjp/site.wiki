# C++23の対応状況
## 参照文書
- [N4852 Prague 2020 LEWG Summary](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4852.pdf)

## Editor's Report
- [N4879 Editors’ Report: Programming Languages — C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4879.html)
- [N4886 Editors' Report -- Programming Languages -- C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/n4886.html)
- [N4893 Editors' Report -- Programming Languages -- C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/n4893.html)
- [N4902 Editors’ Report – Programming Languages – C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/n4902.html)

## 言語機能の提案文書への対応
| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P2238R0](https://wg21.link/p2238r0) | Core Language Working Group "tentatively ready" Issues for the November, 2020 virtual meeting | |
| [P0330R8](https://wg21.link/p0330r8) | Literal Suffix for (signed) `size_t`. | 完了 |
| [P2096R2](https://wg21.link/p2096r2) | Generalized wording for partial specializations. | |
| [P2029R4](https://wg21.link/p2029r4) | Numeric and universal character escapes in character and string literals. | |
| [P1787R6](https://wg21.link/p1787r6) | Declarations and where to find them. | |
| [P1102R2](https://wg21.link/p1102r2) | Down with `()`! | |
| [P1938R3](https://wg21.link/p1938r3) | if consteval | |
| [P1401R5](https://wg21.link/p1401r5) | Narrowing contextual conversions to `bool` | |
| [P2223R2](https://wg21.link/p2223r2) | Trimming whitespaces before line splicing | |
| [P1847R4](https://wg21.link/p1847r4) | Make declaration order layout mandated | |
| [P2201R1](https://wg21.link/p2201r1) | Mixed string literal concatenation | |
| [P2242R3](https://wg21.link/p2242r3) | Non-literal variables (and labels and gotos) in constexpr functions) | |
| [P0847R7](https://wg21.link/p0847r7) | Deducing `this` | |
| [P2316R2](https://wg21.link/p2316r2) | Consistent character literal encoding | |
| [P2334R1](https://wg21.link/p2334r1) | Add support for preprocessing directives `elifdef` and `elifndef` | |
| [P2246R1](https://wg21.link/p2246r1) | Character encoding of diagnostic text | |
| [P2360R0](https://wg21.link/p2360r0) | Extend init-statement to allow alias-declaration | |
| [P2128R6](https://wg21.link/p2128r6) | Multidimensional subscript operator) | |
| [P2314R4](https://wg21.link/p2314r4) | Character sets and encodings | |

## ライブラリ機能の提案文書への対応

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P1679R3](https://wg21.link/p1679r3) | string contains function. | 完了 |
| [P0881R7](https://wg21.link/p0881r7) | A proposal to add stacktrace library. | faithandbrave |
| [P2227R0](https://wg21.link/p2227r0) | Update normative reference to POSIX. | 完了 |
| [P1048R1](https://wg21.link/p1048r1) | A proposal for a type trait to detect scoped enumerations. | 完了 |
| [P0943R6](https://wg21.link/p0943r6) | Support C atomics in C++ | 完了 |
| [P2259R1](https://wg21.link/p2259r1) | Repairing input range adaptors and `counted_iterator` | |
| [P2212R2](https://wg21.link/p2212r2) | Relax Requirements for `time_point::clock` | |
| [P2162R2](https://wg21.link/p2162r2) | Inheriting from `std::variant` | |
| [P2160R1](https://wg21.link/p2160r1) | Locks lock lockables | |
| [P2017R1](https://wg21.link/p2017r1) | Conditionally borrowed ranges | |
| [P1682R2](https://wg21.link/p1682r2) | `std::to_underlying` for enumerations | 完了 |
| [P2186R2](https://wg21.link/p2186r2) | Removing Garbage Collection Support | |
| [P2385R0](https://wg21.link/p2385r0) | C++ Standard Library Issues to be moved in Virtual Plenary, June 2021 | |
| [P1132R8](https://wg21.link/p1132r8) | `out_ptr` - a scalable output pointer abstraction | |
| [P1328R1](https://wg21.link/p1328r1) | Making `std::type_info::operator==` `constexpr` | 完了 |
| [P0448R4](https://wg21.link/p0448r4) | A `strstream` replacement using `span` as buffer | |
| [P1425R4](https://wg21.link/p1425r4) | Iterators pair constructors for `stack` and `queue` | 完了 |
| [P1518R2](https://wg21.link/p1518r2) | Stop overconstraining allocators in container deduction guides | |
| [P0401R6](https://wg21.link/p0401r6) | Providing size feedback in the Allocator interface | |
| [P1659R3](https://wg21.link/p1659r3) | `starts_with` and `ends_with` | |
| [P1951R1](https://wg21.link/p1951r1) | Default Arguments for `pair`'s Forwarding Constructor | 完了 |
| [P1989R2](https://wg21.link/p1989r2) | Range constructor for `std::string_view` 2: Constrain Harder | 完了 |
| [P2136R3](https://wg21.link/p2136r3) | `invoke_r` | |
| [P2166R1](https://wg21.link/p2166r1) | A Proposal to Prohibit `std::basic_string` and `std::basic_string_view` construction from `nullptr` | 完了 |

まだ入っていなかった：

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P1901R1](https://wg21.link/p1901r1) | Enabling the Use of `weak_ptr` as Keys in Unordered Associative Containers | |
| [P1413R2](https://wg21.link/P1413R2) | Deprecate `std::aligned_storage` and `std::aligned_union` | 完了 |
| [P1450R2](https://wg21.link/p1450r2) | Enriching type modification traits | |

## Core Issueへの対応

| issue | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|----------------------------------------------|
| [P2386R0](https://wg21.link/p2386r0) | Core Language Working Group "ready" Issues for the June, 2021 meeting | |
| [P1949R7](https://wg21.link/p1949r7) | C++ Identifier Syntax using Unicode Standard Annex 31 | |
| [P2156R1](https://wg21.link/p2156r1) | Allow Duplicate Attributes | |
| [P2462R0](https://wg21.link/p2462r0) | Core Language Working Group "ready" Issues for the October, 2021 meeting | |
| [P2036R3](https://wg21.link/p2036r3) | Change scope of lambda trailing-return-type | |

## Library Issueへの対応