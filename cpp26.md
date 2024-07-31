# C++26の対応状況
## 参照文書

## Editor's Report
- [N4959 Editors' Report -- Programming Languages -- C++ (2023年08月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/n4959.html)
- [N4965 Editors’ Report — Programming Languages — C++ (2023年10月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/n4965.html)
- [N4972 Editors’ Report: Programming Languages — C++ (2023年12月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/n4972.html)
- [N4987 Editors’ Report: Programming Languages — C++ (2024年07月)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/n4987.html)


## 言語機能の提案文書への対応

以下N4959

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P2922R0](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2922r0.html) | Core Language Working Group "ready" Issues for the June, 2023 meeting | |
| [P2621R2](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2621r2.pdf) | UB? In my Lexer? | |
| [P1854R4](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p1854r4.pdf) | Making non-encodable string literals ill-formed | |
| [P2361R6](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2361r6.pdf) | Unevaluated strings | |
| [P2558R2](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2558r2.html) | Add @, $, and \` to the basic character set | |
| [P2738R1](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2738r1.pdf) | `constexpr` cast from `void*`: towards `constexpr` type-erasure | |
| [P2915R0](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2915r0.pdf) | Proposed resolution for CWG1223 | |
| [P2552R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2552r3.pdf) | On the ignorability of standard attributes | |
| [P2752R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2752r3.html) | Static storage for braced initializers | |
| [P2741R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2741r3.pdf) | User-generated `static_assert` messages | |
| [P2169R4](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2169r4.pdf) | A nice placeholder with no name | |

以下N4972

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P3046R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p3046r0.html) | Core Language Working Group "ready" Issues for the November, 2023 meeting (as defect report) | |
| [P2308R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2308r1.html) | Template parameter initialization (as defect report) | |
| [P2662R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2662r3.pdf) | Pack Indexing | |
| [P2864R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2864r2.pdf) | Remove Deprecated Arithmetic Conversion on Enumerations From C++26 | |

以下N4987

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|--------|----|
| [P3345R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3345r0.html) | Core Language Working Group "ready" Issues for the June, 2024 meeting | |
| [P2747R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2747r2.html) | constexpr placement new | |
| [P3144R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3144r2.pdf) | Deleting a Pointer to an Incomplete Type Should be Ill-formed | |
| [P2963R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2963r3.pdf) | Ordering of constraints involving fold expressions | |
| [P0963R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p0963r3.html) | Structured binding declaration as a condition | |


## ライブラリ機能の提案文書への対応

以下N4959

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P2910R0](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2910r0.html) | C++ Standard Library Issues to be moved in Varna, Jun. 2023 | |
| [P2497R0](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2497r0.html) | Testing for success or failure of `<charconv>` functions | |
| [P2592R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2592r3.html) | Hashing support for `std::chrono` value classes | |
| [P2587R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2587r3.html) | `to_string` or not `to_string` | |
| [P2562R1](http://open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2562r1.pdf) | `constexpr` Stable Sorting | |
| [P2545R4](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2545r4.pdf) | Read-Copy Update (RCU) | |
| [P2530R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2530r3.pdf) | Hazard Pointers for C++26 | |
| [P2538R1](http://open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2538r1.html) | ADL-proof `std::projected` | |
| [P2495R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2495r3.pdf) | Interfacing `stringstreams` with `string_view` | |
| [P2510R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2510r3.pdf) | Formatting pointers | |
| [P2198R7](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2198r7.html) | Freestanding Feature-Test Macros and Implementation-Defined Extensions | |
| [P2338R4](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2338r4.html) | Freestanding Library: Character primitives and the C library | |
| [P2013R5](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2013r5.html) | Freestanding Language: Optional `::operator new` | |
| [P0493R4](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p0493r4.pdf) | Atomic maximum/minimum | (まだapplyされていなかったので保留) |
| [P2363R5](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2363r5.html) | Extending associative containers with the remaining heterogeneous overloads | |
| [P1901R2](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p1901r2.html) | Enabling the Use of `weak_ptr` as Keys in Unordered Associative Containers | |
| [P1885R12](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p1885r12.pdf) | Naming Text Encodings to Demystify Them | |
| [P0792R14](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p0792r14.html) | `function_ref`: a type-erased callable reference | 完了 |
| [P2874R2](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2874r2.pdf) | Mandating Annex D | |
| [P2757R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2757r3.html) | Type checking format args | |
| [P2637R3](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2637r3.html) | Member `visit` | |
| [P2641R4](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2641r4.html) | Checking if a union alternative is active | |
| [P1759R6](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p1759r6.html) | Native handles and file streams | |
| [P2697R1](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2697r1.pdf) | Interfacing `bitset` with `string_view` | |
| [P1383R2](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p1383r2.pdf) | More `constexpr` for `<cmath>` and `<complex>` | 完了 |
| [P2734R0](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2734r0.pdf) | Adding the new 2022 SI prefixes | 完了 |
| [P2548R6](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2548r6.pdf) | `copyable_function` | 完了 |
| [P2714R1](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2714r1.html) | Bind front and back to NTTP callables | |
| [P2630R4](http://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2630r4.html) | `submdspan` | 完了 |

以下N4972

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P0543R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p0543r3.html) | Saturation arithmetic | |
| [P2407R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2407r5.html) | Freestanding Library: Partial Classes | |
| [P2546R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2546r5.html) | Debugging Support | |
| [P2905R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2905r2.html) | Runtime format strings (as defect report) | |
| [P2918R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2918r2.html) | Runtime format strings II | |
| [P2909R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2909r4.html) | Fix formatting of code units as integers (Dude, where's my char?) (as defect report) | |
| [P0952R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p0952r2.html) | A new specification for std::generate_canonical | |
| [P2447R6](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2447r6.html) | `std::span` over an initializer list | 完了 |
| [P2821R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2821r5.html) | `span.at()` | 完了 |
| [P2868R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2868r3.pdf) | Remove Deprecated `std::allocator` Typedef From C++26 | |
| [P2870R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2870r3.pdf) | Remove `basic_string::reserve()` From C++26 | 完了 |
| [P2871R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2871r3.pdf) | Remove Deprecated Unicode Conversion Facets from C++26 | 完了 |
| [P2819R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2819r2.pdf) | Add tuple protocol to complex | |
| [P2937R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2937r0.html) | Freestanding: Remove `strtok` | |
| [P2833R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2833r2.html) | Freestanding Library: inout expected `span` | |
| [P2836R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2836r1.html) | `std::basic_const_iterator` should follow its underlying type's convertibility (defect report) | |
| [P2264R7](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2264r7.html) | Make `assert()` macro user friendly for C and C++ | |
| [P1673R13](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p1673r13.html) | A free function linear algebra interface based on the BLAS | |

以下N4987

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|---------|-----------------------------------------|
| [P3341R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3341r0.html) | C++ Standard Library Ready Issues to be moved in St. Louis, Jun. 2024 | |
| [P2997R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2997r1.html) | Removing the common reference requirement from the indirectly invocable concepts | |
| [P2389R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2389r2.html) | `dextents` Index Type Parameter | |
| [P3168R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3168r2.html) | Give `std::optional` Range Support | |
| [P3217R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3217r0.html) | Adjoints to "Enabling list-initialization for algorithms": `find_last` | |
| [P2985R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2985r0.html) | A type trait for detecting virtual base classes | |
| [P0843R14](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p0843r14.html) | `inplace_vector` | |
| [P3235R3](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3235r3.html) | `std::print` more types faster with less memory | |
| [P2968R2](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2968r2.html) | Make `std::ignore` a first-class object | |

## Core Issueへの対応

## Library Issueへの対応