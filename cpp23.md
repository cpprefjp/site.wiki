# C++23の対応状況
## 参照文書
- [N4852 Prague 2020 LEWG Summary](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4852.pdf)

## Editor's Report
- [N4879 Editors’ Report: Programming Languages — C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4879.html)
- [N4886 Editors' Report -- Programming Languages -- C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/n4886.html)
- [N4893 Editors' Report -- Programming Languages -- C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/n4893.html)
- [N4902 Editors’ Report – Programming Languages – C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/n4902.html)
- [N4911 Editors’ Report – Programming Languages – C++](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/n4911.html)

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
| [P2173R1](https://wg21.link/p2173r1) | Attributes on Lambda-Expressions | | <!-- 以下N4911 -->
| [P2493R0](https://wg21.link/p2493r0) | Missing feature test macros for C++20 core papers | | <!-- 以上N4911 -->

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
| [P0288R9](https://wg21.link/p0288r9) | `move_only_function` | |
| [P0798R8](https://wg21.link/p0798r8) | Monadic operations for `std::optional` | |
| [P0849R8](https://wg21.link/p0849r8) | `move_only_function` | |
| [P0288R9](https://wg21.link/p0288r9) | `auto(x)`: decay-copy in the language | |
| [P1072R10](https://wg21.link/p1072r10) | `basic_string::resize_and_overwrite` | |
| [P1147R1](https://wg21.link/p1147r1) | Printing volatile Pointers | |
| [P1272R4](https://wg21.link/p1272r4) | Byteswapping for fun&&nuf | 完了 |
| [P1675R2](https://wg21.link/p1675r2) | Printing volatile Pointers | |
| [P1147R1](https://wg21.link/p1147r1) | `rethrow_exception` must be allowed to copy | |
| [P2077R3](https://wg21.link/p2077r3) | Heterogeneous erasure overloads for associative containers | |
| [P2251R1](https://wg21.link/p2251r1) | Require `span` & `basic_string_view` to be Trivially Copyable | |
| [P2301R1](https://wg21.link/p2301r1) | Add a pmr alias for `std::stacktrace` | |
| [P2321R2](https://wg21.link/p2321r2) | `zip` | |
| [P2340R1](https://wg21.link/p2340r1) | Clarifying the status of the "C headers" | |
| [P2393R1](https://wg21.link/p2393r1) | Cleaning up integer-class types | |
| [P2401R0](https://wg21.link/p2401r0) | Add a conditional noexcept specification to std::exchange | |
| [P2531R0](https://wg21.link/p2531r0) | C++ Standard Library Issues to be moved in Virtual Plenary, Feb. 2022 | | <!-- 以下N4911 -->
| [P0323R12](https://wg21.link/p0323r12) | `std::expected` | |
| [P0533R9](https://wg21.link/p0533r9) | constexpr for `<cmath>` and `<cstdlib>` | |
| [P0627R6](https://wg21.link/p0627r6) | Function to mark unreachable code | |
| [P1206R7](https://wg21.link/p1206r7) | ranges::to: A function to convert any range to a container | |
| [P1413R3](https://wg21.link/p1413r3) | Deprecate `std::aligned_storage` and `std::aligned_union` | |
| [P2255R2](https://wg21.link/p2255r2)  | A type trait to detect reference binding to temporary | |
| [P2273R3](https://wg21.link/p2273r3) | Making `std::unique_ptr` constexpr | |
| [P2387R3](https://wg21.link/p2387r3) | Pipe support for user-defined range adaptors | |
| [P2440R1](https://wg21.link/p2440r1) | `ranges::iota`, `ranges::shift_left` and `ranges::shift_right` | |
| [P2441R2](https://wg21.link/p2441r2) | `views::join_with` | |
| [P2442R1](https://wg21.link/p2442r1) | Windowing range adaptors: `views::chunk` and `views::slide` | |
| [P2443R1](https://wg21.link/p2443r1) | `views::chunk_by` | | <!-- 以上N4911 -->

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
| [P2533R0](https://wg21.link/p2533r0) | Core Language Working Group "ready" Issues for the February, 2022 meeting | | <!-- N4911 -->

## Library Issueへの対応

| issue | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|----------------------------------------------|
| [P2450R0](https://wg21.link/p2450r0) | C++ Standard Library Issues to be moved in Virtual Plenary, Oct. 2021 | |
| [P2372R3](https://wg21.link/p2372r3) | Fixing locale handling in chrono formatters | |
| [P2415R2](https://wg21.link/p2415r2) | What is a view? | |
| [P2418R2](https://wg21.link/p2418r2) | Add support for `std::generator`-like types to `std::format` | |
| [P2432R1](https://wg21.link/p2432r1) | fix `istream_view` | |
