# C++11の対応状況

本Webサイトが提供する、言語機能およびライブラリリファレンスの、C++11への対応状況です。

C++11の変更履歴であるEditor's Reportごとに、適用された提案文書・Core Issue・Library Issueを列挙しています。

- 提案文書は、各Editor's Reportの本文に現れるWG21文書番号から、Working DraftとEditor's Report自身を除いたものです。
- IssueはCWG/LWGのIssue一覧でStatusが`C++11`のものを対象とし、各Editor's Reportの本文に番号が現れるものを割り当てています。どのEditor's Reportにも現れなかったものは末尾にまとめています。
- 対応状況欄に説明のない「完了」は、その文書番号／Issue番号が本Webサイトのリファレンス内で参照されていることを機械的に判定した初期値です。実際に内容が反映されているかは未検証のため、各項目を確認する際にあわせて検証してください。

## Editor's Report

- [N1805 2005年04月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1805.html)
- [N1906 2005年10月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1906.html)
- [N2008 2006年04月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2008.html)
- [N2133 2006年11月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2133.html)
- [N2283 2007年05月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html)（Oxford会議）
- [N2314 2007年06月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2314.html)
- [N2370 2007年08月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2370.html)
- [N2462 2007年10月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2462.html)
- [N2522 2008年02月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2522.html)（post-Kona以降）
- [N2589 2008年03月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2589.html)
- [N2607 2008年05月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2607.html)（post-Redmond以降）
- [N2692 2008年06月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2692.html)
- [N2724 2008年08月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2724.html)（post-Sophia以降）
- [N2799 2008年10月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2799.html)
- [N2858 2009年03月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2858.html)
- [N2915 2009年06月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2915.html)（post-Summit以降）
- [N2961 2009年09月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2961.html)
- [N3001 2009年11月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n3001.html)（pre-Santa Cruz以降）
- [N3036 2010年02月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3036.html)（post-Santa Cruz以降）
- [N3091 2010年03月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3091.html)
- [N3127 2010年08月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3127.html)
- [N3226 2010年11月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3226.html)（pre-Batavia以降）
- [N3243 2011年02月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3243.html)（post-Batavia以降）
- [N3292 2011年04月](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3292.html)（pre-Madrid以降）

## 集計

| Editor's Report | 提案文書 | Core Issue | Library Issue |
|---|---|---|---|
| [N1805](#n1805) | 1 | 0 | 0 |
| [N1906](#n1906) | 0 | 0 | 0 |
| [N2008](#n2008) | 9 | 2 | 0 |
| [N2133](#n2133) | 6 | 1 | 0 |
| [N2283](#n2283) | 20 | 2 | 0 |
| [N2314](#n2314) | 0 | 0 | 0 |
| [N2370](#n2370) | 20 | 0 | 0 |
| [N2462](#n2462) | 16 | 0 | 0 |
| [N2522](#n2522) | 0 | 0 | 0 |
| [N2589](#n2589) | 15 | 1 | 1 |
| [N2607](#n2607) | 0 | 0 | 0 |
| [N2692](#n2692) | 18 | 2 | 0 |
| [N2724](#n2724) | 1 | 0 | 0 |
| [N2799](#n2799) | 36 | 3 | 3 |
| [N2858](#n2858) | 13 | 2 | 10 |
| [N2915](#n2915) | 0 | 7 | 0 |
| [N2961](#n2961) | 8 | 15 | 47 |
| [N3001](#n3001) | 12 | 5 | 29 |
| [N3036](#n3036) | 2 | 0 | 0 |
| [N3091](#n3091) | 29 | 48 | 118 |
| [N3127](#n3127) | 7 | 25 | 5 |
| [N3226](#n3226) | 35 | 53 | 44 |
| [N3243](#n3243) | 3 | 0 | 0 |
| [N3292](#n3292) | 22 | 21 | 39 |
| その他 | - | 56 | 26 |
| **合計** | **273** | **243** | **322** |

## <a id="n1805"></a>N1805 2005年04月

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1805.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N1720](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2004/n1720.html) | Proposal to Add Static Assertions to the Core Language (Revision 3) | 完了 |

## <a id="n1906"></a>N1906 2005年10月

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1906.html)

編集上の変更のみで、提案文書・Issueの適用はありません。

## <a id="n2008"></a>N2008 2006年04月

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2008.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N1757](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1757.html) | Right Angle Brackets (Revision 1) | 完了 |
| [N1822](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1822.pdf) | A Proposal to add a max significant decimal digits value to the C++ Standard Library Numeric limits | 完了 |
| [N1913](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1913.pdf) | A Proposal to Improve `const_iterator` Use (version 3) |  |
| [N1981](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1981.html) | Uniform Use of `std::string` Revision 1 |  |
| [N1984](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1984.pdf) | Deducing the type of variable from its initializer expression (revision 4) | 完了 |
| [N1986](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1986.pdf) | Delegating Constructors (revision 3) | 完了 |
| [N1987](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1987.htm) | Adding "extern template" (version 2) | 完了 |
| [N1990](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1990.htm) | Proposed Text for minmax (N1840) | 完了 |
| [N1991](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1991.htm) | Proposed Text for defaultfloat (N1842) | 完了 |

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [475](https://cplusplus.github.io/CWG/issues/475.html) | When is `std::uncaught_exception()` true? (take 2) | 完了 |
| [508](https://cplusplus.github.io/CWG/issues/508.html) | Non-constructed value-initialized objects |  |

## <a id="n2133"></a>N2133 2006年11月

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2133.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N1896](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1896.htm) | Proposed resolution of core issue 301 (revision 1) |  |
| [N1988](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n1988.pdf) | Adding extended integer types to C++ (Revision 1) |  |
| [N2072](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2072.html) | Iostream manipulators for convenient extraction and insertion of monetary values |  |
| [N2111](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2111.pdf) | Random Number Generation in C++0X: A Comprehensive Proposal, version 4 | 完了 |
| [N2114](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2114.html) | long long Goes to the Library, Revision 1 | 完了 |
| [N2118](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2118.html) | A Proposal to Add an Rvalue Reference to the C++ Language: Proposed Wording: Revision 3 | 完了 |

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [531](https://cplusplus.github.io/CWG/issues/531.html) | Defining members of explicit specializations |  |

## <a id="n2283"></a>N2283 2007年05月 Oxford会議

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2283.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N1856](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1856.html) | Rvalue Reference Recommendations for Chapter 20 |  |
| [N1857](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1857.html) | Rvalue Reference Recommendations for Chapter 21 |  |
| [N1858](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1858.html) | Rvalue Reference Recommendations for Chapter 23 |  |
| [N1859](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1859.html) | Rvalue Reference Recommendations for Chapter 24 |  |
| [N1860](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1860.html) | Rvalue Reference Recommendations for Chapter 25 |  |
| [N1861](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1861.html) | Rvalue Reference Recommendations for Chapter 26 |  |
| [N1862](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1862.html) | Rvalue Reference Recommendations for Chapter 27 |  |
| [N2192](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2192.pdf) | Variadic Templates for the C++0x Standard Library (Revision 1) |  |
| [N2238](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2238.html) | Minimal Unicode support for the standard library (revision 3) |  |
| [N2239](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2239.html) | A finer-grained alternative to sequence points (revised) |  |
| [N2240](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2240.html) | Two missing traits: `enable_if` and `conditional` | 完了 |
| [N2241](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2241.html) | Diagnostics Enhancements for C++0x (Rev. 1) | 完了 |
| [N2242](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2242.pdf) | Proposed Wording for Variadic Templates (Revision 2) | 完了 |
| [N2244](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2244.html) | Wording for `decay`, `make_pair` and `make_tuple` | 完了 |
| [N2246](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2246.html) | 2 of the least crazy ideas for the standard library in C++0x | 完了 |
| [N2249](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2249.html) | New Character Types in C++ | 完了 |
| [N2253](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2253.html) | Extending `sizeof` to apply to non-static data members without an object (revision 1) | 完了 |
| [N2255](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2255.html) | Minor Modifications to the type traits Wording Revision 2 |  |
| [N2258](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2258.pdf) | Templates Aliases | 完了 |
| [N2259](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2259.html) | Specify header dependency for |  |

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [575](https://cplusplus.github.io/CWG/issues/575.html) | Criteria for deduction failure |  |
| [619](https://cplusplus.github.io/CWG/issues/619.html) | Completeness of array types | 完了 |

## <a id="n2314"></a>N2314 2007年06月

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2314.html)

編集上の変更のみで、提案文書・Issueの適用はありません。

## <a id="n2370"></a>N2370 2007年08月

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2370.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N2007](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2007.html) | Proposed Library Additions for Code Conversion | 完了 |
| [N2179](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2179.html) | Language Support for Transporting Exceptions between Threads | 完了 |
| [N2194](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2194.pdf) | `decltype` for the C++0x Standard Library |  |
| [N2235](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2235.pdf) | Generalized Constant Expressions—Revision 5 | 完了 |
| [N2292](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2292.html) | Standard Library Applications for Deleted Functions |  |
| [N2299](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2299.html) | Concatenating tuples |  |
| [N2308](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2308.html) | Adding allocator support to `std::function` for C++0x | 完了 |
| [N2321](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2321.html) | Enhancing the `time_get` facet for POSIX compatibility, Revision 2 |  |
| [N2340](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2340.htm) | C99 Compatibility : `__func__` and predeclared identifiers (revision 2) |  |
| [N2341](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2341.pdf) | Adding Alignment Support to the C++ Programming Language / Wording | 完了 |
| [N2342](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2342.htm) | POD's Revisited; Resolving Core Issue 568 (Revision 5) | 完了 |
| [N2343](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2343.pdf) | Decltype (revision 7): proposed wording | 完了 |
| [N2345](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2345.pdf) | Placement Insert for Containers (Revision 2) | 完了 |
| [N2346](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2346.htm) | Defaulted and Deleted Functions | 完了 |
| [N2347](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2347.pdf) | Strongly Typed Enums (revision 3) | 完了 |
| [N2348](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2348.pdf) | Wording for `std::numeric_limits::lowest()` | 完了 |
| [N2349](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2349.pdf) | Constant Expressions in the Standard Library —Revision 2 |  |
| [N2350](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2350.pdf) | Container `insert`/`erase` and iterator constness (Revision 1) | 完了 |
| [N2351](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2351.htm) | Improving `shared_ptr` for C++0x, Revision 2 | 完了 |
| [N2353](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2353.html) | A Specification for `vector` |  |

## <a id="n2462"></a>N2462 2007年10月

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2462.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N2071](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2071.html) | Iostream manipulators for convenient extraction and insertion of struct tm objects |  |
| [N2170](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2170.html) | Universal Character Names in Literals | 完了 |
| [N2401](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2401.htm) | Code Conversion Facets for the Standard C++ Library | 完了 |
| [N2408](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2408.html) | Simple Numeric Access Revision 2 | 完了 |
| [N2409](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2409.pdf) | Proposed Resolutions for the Outstanding Issues in Chapter 28: Regular expressions library |  |
| [N2422](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2422.htm) | Diagnostics Issues (Rev. 2) | 完了 |
| [N2423](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2423.pdf) | Recommendations for Resolving Issues re [rand], Version 2 | 完了 |
| [N2427](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2427.html) | C++ Atomic Types and Operations | 完了 |
| [N2429](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2429.htm) | Concurrency memory model (final revision) |  |
| [N2431](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2431.pdf) | A name for the null pointer: `nullptr` (revision 4) | 完了 |
| [N2434](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2434.htm) | Standard Library Applications for Explicit Conversion Operators |  |
| [N2436](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2436.pdf) | Small Allocator Fix-ups |  |
| [N2437](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2437.pdf) | Explicit Conversion Operator Draft Working Paper (revision 3) | 完了 |
| [N2439](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2439.htm) | Extending move semantics to `*this` (revised wording) | 完了 |
| [N2440](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2440.htm) | Abandoning a Process | 完了 |
| [N2442](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2442.htm) | Raw and Unicode String Literals; Unified Proposal (Rev. 2) | 完了 |

## <a id="n2522"></a>N2522 2008年02月 post-Kona以降

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2522.html)

編集上の変更のみで、提案文書・Issueの適用はありません。

## <a id="n2589"></a>N2589 2008年03月

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2589.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N2478](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2478.pdf) | A Proposal to Add typedef `default_random_engine` to C++0X | 完了 |
| [N2525](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2525.pdf) | Allocator-specific Swap and Move Behavior |  |
| [N2535](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2535.htm) | Namespace Association ("inline namespace") | 完了 |
| [N2540](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2540.htm) | Inheriting Constructors (revision 5) | 完了 |
| [N2541](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2541.htm) | New Function Declarator Syntax Wording | 完了 |
| [N2543](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2543.htm) | STL singly linked lists (revision 3) | 完了 |
| [N2544](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2544.pdf) | Unrestricted Unions (Revision 2) | 完了 |
| [N2546](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2546.htm) | Removal of `auto` as a storage-class specifier | 完了 |
| [N2547](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2547.htm) | Allow atomics use in signal handlers | 完了 |
| [N2549](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2549.htm) | Excision of Clause 31 |  |
| [N2550](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2550.pdf) | Lambda Expressions and Closures: Wording for Monomorphic Lambdas (Revision 4) | 完了 |
| [N2551](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2551.pdf) | A variadic `std::min(T, ...)` for the C++ Standard Library (Revision 2) | 完了 |
| [N2554](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2554.pdf) | The Scoped Allocator Model (Rev 2) | 完了 |
| [N2555](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2555.pdf) | Extending Variadic Template Template Parameters (Revision 1) | 完了 |
| [N2559](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2559.htm) | Nesting Exception Objects (Revision 1) | 完了 |

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [676](https://cplusplus.github.io/CWG/issues/676.html) | `static_assert`-declarations and general requirements for declarations | 完了<br/>非順序連想コンテナのムーブ対応と`insert(P&&)`追加を、コンストラクタ4ページと`insert`2ページに参照追加 |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [676](https://cplusplus.github.io/LWG/issue676) | Moving the unordered containers | 完了<br/>非順序連想コンテナのムーブ対応と`insert(P&&)`追加を、コンストラクタ4ページと`insert`2ページに参照追加 |

## <a id="n2607"></a>N2607 2008年05月 post-Redmond以降

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2607.html)

編集上の変更のみで、提案文書・Issueの適用はありません。

## <a id="n2692"></a>N2692 2008年06月

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2692.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N2435](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2435.htm) | Explicit bool for Smart Pointers | 完了 |
| [N2514](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2514.html) | Implicit Conversion Operators for Atomics | 完了 |
| [N2634](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2634.html) | Solving the SFINAE problem for expressions | 完了 |
| [N2656](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2656.htm) | Core issue 654 wording |  |
| [N2657](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2657.htm) | Local and Unnamed Types as Template Arguments | 完了 |
| [N2658](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2658.pdf) | Constness of Lambda Functions (Revision 1) | 完了 |
| [N2660](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2660.htm) | Dynamic Initialization and Destruction with Concurrency | 完了 |
| [N2661](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2661.htm) | A Foundation to Sleep On | 完了 |
| [N2664](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2664.htm) | C++ Data-Dependency Ordering: Atomics and Memory Model | 完了 |
| [N2666](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2666.pdf) | More STL algorithms (revision 2) | 完了 |
| [N2667](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2667.htm) | Reserved namespaces for POSIX |  |
| [N2669](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2669.htm) | Thread-Safety in the Standard Library (Rev 2) | 完了 |
| [N2670](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2670.htm) | Minimal Support for Garbage Collection and Reachability-Based Leak Detection (revised) | 完了 |
| [N2672](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2672.htm) | Initializer List proposed wording | 完了 |
| [N2674](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2674.htm) | `shared_ptr` atomic access, revision 1 | 完了 |
| [N2678](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2678.htm) | Error Handling Specification for Chapter 30 (Threads) |  |
| [N2679](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2679.pdf) | Initializer Lists for Standard Containers (Revision 1) | 完了 |
| [N2680](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2680.pdf) | Proposed Wording for Placement Insert (Revision 1) | 完了 |

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [778](https://cplusplus.github.io/CWG/issues/778.html) | Template parameter packs in non-type template parameters | 完了 |
| [798](https://cplusplus.github.io/CWG/issues/798.html) | Overloaded subscript operator described in clause 5 |  |

## <a id="n2724"></a>N2724 2008年08月 post-Sophia以降

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2724.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N2659](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2659.htm) | Thread-Local Storage | 完了 |

## <a id="n2799"></a>N2799 2008年10月

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2799.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N2424](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2424.pdf) | Recommendations for Resolving the 2007-09-21 Issues re [rand] | 完了 |
| [N2530](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2530.html) | Making It Easier to Use `std::type_info` as an Index in an Associative Container | 完了 |
| [N2620](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2620.html) | Concepts for the C++0x Standard Library: Diagnostics library |  |
| [N2637](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2637.pdf) | Revisiting `std::shared_ptr` comparison | 完了 |
| [N2668](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2668.htm) | Concurrency Modifications to Basic String | 完了 |
| [N2671](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2671.html) | An Asynchronous Future Value: Proposed Wording |  |
| [N2709](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2709.html) | Packaging Tasks for Asynchronous Execution |  |
| [N2736](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2736.pdf) | Concepts for the C++0x Standard Library: Numerics (Revision 3) |  |
| [N2752](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2752.htm) | Proposed Text for Bidirectional Fences |  |
| [N2755](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2755.htm) | Concepts for the C++0x Standard Library: Chapter 17 -Introduction (Revision 2) |  |
| [N2756](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2756.htm) | Non-static data member initializers | 完了 |
| [N2757](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2757.htm) | Expedited core issues handling (revision 2) | 完了 |
| [N2758](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2758.pdf) | Iterator Concepts for the C++0x Standard Library (Revision 5) |  |
| [N2759](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2759.pdf) | Concepts for the C++0x Standard Library: Algorithms (Revision 5) |  |
| [N2760](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2760.htm) | Input/Output Library Thread Safety |  |
| [N2761](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2761.pdf) | Towards support for attributes in C++ (Revision 6) | 完了 |
| [N2762](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2762.htm) | Not so Trivial Issues with Trivial |  |
| [N2764](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2764.pdf) | Forward declaration of enumerations (rev. 3) |  |
| [N2765](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2765.pdf) | User-defined Literals (aka. Extensible Literals (revision 5)) | 完了 |
| [N2768](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2768.pdf) | Allocator Concepts, part 1 (revision 2) |  |
| [N2769](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2769.htm) | Detailed Reporting for Input/Output Library Errors (Revision 2) | 完了 |
| [N2770](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2770.pdf) | Concepts for the C++0x Standard Library: Utilities (Revision 5) |  |
| [N2771](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2771.htm) | LWG Issues |  |
| [N2772](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2772.pdf) | Variadic functions: Variadic templates or initializer lists? -- Revision 1 | 完了 |
| [N2773](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2773.pdf) | Proposed Wording for Concepts (Revision 9) |  |
| [N2774](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2774.pdf) | Foundational Concepts for the C++0x Standard Library (Revision 5) |  |
| [N2775](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2775.htm) | Small library thread-safety revisions |  |
| [N2776](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2776.pdf) | Concepts for the C++0x Standard Library: Containers (Revision 4) |  |
| [N2777](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2777.pdf) | Concepts for the C++0x Standard Library: Iterators (Revision 4) |  |
| [N2778](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2778.htm) | Wording for range-based for-loop (revision 4) |  |
| [N2779](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2779.htm) | Concepts for Clause 18: Part 2 |  |
| [N2780](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2780.pdf) | Named Requirements for C++0X Concepts, version 2 |  |
| [N2782](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2782.htm) | C++ Data-Dependency Ordering: Function Annotation |  |
| [N2783](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2783.htm) | Collected Issues with Atomics |  |
| [N2784](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2784.html) | Minutes of WG21 Meeting, September 15-20, 2008 |  |
| [N2786](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2786.pdf) | Simplifying unique copy (Revision 1) |  |

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [691](https://cplusplus.github.io/CWG/issues/691.html) | Template parameter packs in class template partial specializations |  |
| [692](https://cplusplus.github.io/CWG/issues/692.html) | Partial ordering of variadic class template partial specializations |  |
| [709](https://cplusplus.github.io/CWG/issues/709.html) | Enumeration names as nested-name-specifiers in deduction failure |  |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [659](https://cplusplus.github.io/LWG/issue659) | istreambuf_iterator should have an `operator->()` | 完了<br/>`istreambuf_iterator::operator->`に、入力イテレータ要件のため追加されC++17で削除された経緯を参照追加 |
| [671](https://cplusplus.github.io/LWG/issue671) | precision of hexfloat | 完了<br/>`num_put::do_put`に、16進浮動小数点では精度を指定しない旨を参照追加 |
| [688](https://cplusplus.github.io/LWG/issue688) | `reference_wrapper`, cref unsafe, allow binding to rvalues | 完了<br/>`ref`/`cref`の`const`右辺値版が`delete`定義された旨を参照追加 |

## <a id="n2858"></a>N2858 2009年03月

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2858.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N2049](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2049.pdf) | Conceptualizing the Range-Based for Loop |  |
| [N2672](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2672.htm) | Initializer List proposed wording | 完了 |
| [N2756](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2756.htm) | Non-static data member initializers | 完了 |
| [N2800](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2800.pdf) | CD |  |
| [N2802](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2802.html) | A plea to reconsider detach-on-destruction for thread objects |  |
| [N2816](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2816.html) | C++ Standard Core Language Active Issues, Revision 61 |  |
| [N2821](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2821.html) | C++ Standard Library Active Issues List (Revision R62) |  |
| [N2836](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2836.pdf) | Wording Tweaks for Concept-enabled Random Number Generation in C++0X |  |
| [N2837](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2837.pdf) | C++0X, CD 1, National Body Comments |  |
| [N2840](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2840.pdf) | Defects and Proposed Resolutions for Allocator Concepts (Rev 2) |  |
| [N2841](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2841.html) | Consolidated Quasi-Editorial Changes for National Body Comments Concerning the Core Language |  |
| [N2844](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2844.html) | Fixing a Safety Problem with Rvalue References: Proposed Wording (Revision 1) | 完了 |
| [N2845](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2845.html) | Remove `std::reference_closure` |  |

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [248](https://cplusplus.github.io/CWG/issues/248.html) | Identifier characters |  |
| [758](https://cplusplus.github.io/CWG/issues/758.html) | Missing cases of declarations that are not definitions | 完了<br/>`shared_ptr`のコンストラクタに、`nullptr`と削除子を渡すオーバーロードが追加された旨を参照追加 |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [149](https://cplusplus.github.io/LWG/issue149) | Insert should return iterator to first element inserted | 完了<br/>`vector`/`deque`/`list`の`insert`に、複数要素版の戻り値が`iterator`になった旨を参照追加 |
| [556](https://cplusplus.github.io/LWG/issue556) | Is Compare a BinaryPredicate? | 完了<br/>`<algorithm>`の`Predicate`/`BinaryPredicate`の戻り値要件を「`bool`へ文脈依存の変換」に統一 |
| [564](https://cplusplus.github.io/LWG/issue564) | `stringbuf` seekpos underspecified | 対応しない<br/>`basic_stringbuf`の仮想関数のページが存在しない |
| [752](https://cplusplus.github.io/LWG/issue752) | Allocator complexity requirement | 完了<br/>`allocator`に、償却定数時間の要件が削除された旨を参照追加 |
| [753](https://cplusplus.github.io/LWG/issue753) | Move constructor in draft | 対応しない<br/>「ムーブコンストラクタ」「ムーブ代入演算子」の用語定義の追加で、用語集のページがない |
| [758](https://cplusplus.github.io/LWG/issue758) | `shared_ptr` and `nullptr` | 完了<br/>`shared_ptr`のコンストラクタに、`nullptr`と削除子を渡すオーバーロードが追加された旨を参照追加 |
| [821](https://cplusplus.github.io/LWG/issue821) | Minor cleanup : `unique_ptr` | 完了<br/>`unique_ptr::reset`に、配列版の`nullptr_t`版と`delete`定義されたテンプレート版の意図を参照追加 |
| [857](https://cplusplus.github.io/LWG/issue857) | `condition_variable::time_wait` return bool error prone | 完了<br/>`condition_variable`/`condition_variable_any`の`wait_until`/`wait_for`4ページに、戻り値が`cv_status`になった旨を参照追加 |
| [866](https://cplusplus.github.io/LWG/issue866) | Qualification of placement new-expressions | 完了<br/>`uninitialized_copy`など5ページに、配置`new`が`::new`と修飾された旨を参照追加 |
| [894](https://cplusplus.github.io/LWG/issue894) | longjmp and destructors | 完了<br/>`longjmp`に、未定義動作の条件が非トリビアルなデストラクタに限定された旨を参照追加 |

## <a id="n2915"></a>N2915 2009年06月 post-Summit以降

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2915.html)

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [837](https://cplusplus.github.io/CWG/issues/837.html) | Constexpr functions and return braced-init-list |  |
| [945](https://cplusplus.github.io/CWG/issues/945.html) | Use of this in a late-specified return type |  |
| [972](https://cplusplus.github.io/CWG/issues/972.html) | Allowing multiple attribute-specifiers |  |
| [1060](https://cplusplus.github.io/CWG/issues/1060.html) | Scoped enumerators in integral constant expressions |  |
| [1061](https://cplusplus.github.io/CWG/issues/1061.html) | Negative array bounds in a new-expression |  |
| [1101](https://cplusplus.github.io/CWG/issues/1101.html) | Non-integral initialized static data members |  |
| [1109](https://cplusplus.github.io/CWG/issues/1109.html) | When is “use” a reference to the ODR meaning? |  |

## <a id="n2961"></a>N2961 2009年09月

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2961.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N2864](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2864.html) | Thread Unsafe Standard Functions |  |
| [N2923](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2923.pdf) | Specifying the complexity of `size()`(Revision 1) |  |
| [N2924](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2924.pdf) | Implicitly-Deleted Special Member Functions |  |
| [N2926](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2926.pdf) | C++0x Stream Positioning - Revision 1 |  |
| [N2927](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2927.pdf) | New wording for C++0x Lambdas (rev. 2) | 完了 |
| [N2928](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2928.htm) | Explicit Virtual Overrides | 完了 |
| [N2930](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2930.html) | Range-Based For Loop Wording (Without Concepts) | 完了 |
| [N2932](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2932.pdf) | Fixing freestanding: iteration 2.2 |  |

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [898](https://cplusplus.github.io/CWG/issues/898.html) | Declarations in `constexpr` functions | 完了<br/>`forward_list::merge`に、計算量が`distance`ベースの記述へ改められた旨を参照追加 |
| [938](https://cplusplus.github.io/CWG/issues/938.html) | Initializer lists and array new | 完了<br/>`default_delete`に、配列版へ`delete`定義されたテンプレート版が追加された旨を参照追加 |
| [948](https://cplusplus.github.io/CWG/issues/948.html) | `constexpr` in conditions | 完了<br/>`ratio_add`など4ページに、オーバーフロー回避と診断の規定を参照追加 |
| [981](https://cplusplus.github.io/CWG/issues/981.html) | Constexpr constructor templates and literal types | 完了<br/>非順序連想コンテナのコンストラクタ/代入4ページに、`initializer_list`対応の追加を参照追加 |
| [993](https://cplusplus.github.io/CWG/issues/993.html) | Freedom to perform instantiation at the end of the translation unit | 完了<br/>`_Exit`に、デストラクタも`atexit`登録関数も実行しない旨が明記された経緯を参照追加 |
| [994](https://cplusplus.github.io/CWG/issues/994.html) | braced-init-list as a default argument | 完了<br/>`new_handler`に、要求動作が「呼び出し元へ戻らず終了」へ改められた旨を参照追加 |
| [997](https://cplusplus.github.io/CWG/issues/997.html) | Argument-dependent lookup and dependent function template parameter types | 対応しない<br/>「Effects: Equivalent to」の記述規約の明確化で、規格の記述方法に関する変更のためサイトに影響がない |
| [1006](https://cplusplus.github.io/CWG/issues/1006.html) | `std::nullptr_t` as a non-type template parameter | 完了<br/>`operator delete`/`operator delete[]`に、安全に派生したポインタを要求する事前条件を追加 |
| [1037](https://cplusplus.github.io/CWG/issues/1037.html) | Requirements for operands of delete-expressions and deallocation functions | 対応しない<br/>シーケンスコンテナ要件表から`match_results`への言及を削除する修正で、サイトに記載がない |
| [1044](https://cplusplus.github.io/CWG/issues/1044.html) | Point of declaration for an alias-declaration | 完了<br/>`defer_lock`/`try_to_lock`/`adopt_lock`に、タグ型が`constexpr`になった旨を参照追加 |
| [1065](https://cplusplus.github.io/CWG/issues/1065.html) | [[hiding]] with [[override]] | 対応しない<br/>処理系が`std`内にインライン名前空間を使ってよいという規定で、利用者から見た挙動は変わらない |
| [1066](https://cplusplus.github.io/CWG/issues/1066.html) | When is a copy/move assignment operator implicitly defined? | 完了<br/>`abort`/`exit`/`quick_exit`/`terminate`/`unexpected`に`[[noreturn]]`付加の経緯を参照追加。`unexpected`の宣言も修正 |
| [1070](https://cplusplus.github.io/CWG/issues/1070.html) | Missing initializer clauses in aggregate initialization | 対応しない<br/>コンセプト時代の`function`コンストラクタの重複宣言削除で、コンセプト自体がC++11から削除された |
| [1073](https://cplusplus.github.io/CWG/issues/1073.html) | Merging dynamic-exception-specifications and `noexcept`-specifications | 完了<br/>`allocator_arg`が`constexpr`になった旨を参照追加 |
| [1103](https://cplusplus.github.io/CWG/issues/1103.html) | Reversion of phase 1 and 2 transformations in raw string literals | 完了<br/>`system_error`に、コンストラクタの事後条件が部分文字列を含む要求へ緩和された旨を参照追加 |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [711](https://cplusplus.github.io/LWG/issue711) | Contradiction in empty `shared_ptr` | 完了<br/>`shared_ptr::get()`に、空でも非ヌルを返しうる旨を追記 |
| [716](https://cplusplus.github.io/LWG/issue716) | Production in [re.grammar] not actually modified | 対応しない<br/>`[re.grammar]`の未使用の文法生成規則`CharacterClass`の削除で、サイトに記載がない |
| [765](https://cplusplus.github.io/LWG/issue765) | More on iterator validity | 完了<br/>各コンテナの`swap`に、`end()`が返すイテレータは無効化されうる旨の注記を追加 |
| [810](https://cplusplus.github.io/LWG/issue810) | Missing traits dependencies in operational semantics of extended manipulators | 対応しない<br/>`[ext.manip]`の操作的意味を示す説明用コード内の`traits`不足の修正で、規格の記述上の誤りのためサイトに影響がない |
| [853](https://cplusplus.github.io/LWG/issue853) | `to_string` needs updating with zero and one | 完了 |
| [869](https://cplusplus.github.io/LWG/issue869) | Bucket (local) iterators and iterating past end | 完了<br/>非順序連想コンテナの`begin`/`end`4ページに、ローカルイテレータの範囲規定が整理された旨を参照追加 |
| [878](https://cplusplus.github.io/LWG/issue878) | `forward_list` preconditions | 完了<br/>`forward_list::insert_after`に、`position`の事前条件が改められた旨を参照追加 |
| [888](https://cplusplus.github.io/LWG/issue888) | `this_thread::yield` too strong | 完了<br/>`this_thread::yield`に、効果の記述が処理系への再スケジュール機会の提供へ改められた旨を参照追加 |
| [890](https://cplusplus.github.io/LWG/issue890) | Improving `<system_error>` initialization | 完了<br/>`system_category`に、記述が関数呼び出し形へ改められた旨を参照追加 |
| [898](https://cplusplus.github.io/LWG/issue898) | Small contradiction in n2723 to forward to committee | 完了<br/>`forward_list::merge`に、計算量が`distance`ベースの記述へ改められた旨を参照追加 |
| [899](https://cplusplus.github.io/LWG/issue899) | Adjusting `shared_ptr` for `nullptr_t` | 完了<br/>`shared_ptr`のデストラクタに、削除子の呼び出し条件が「オブジェクトを所有」へ改められた旨を参照追加 |
| [904](https://cplusplus.github.io/LWG/issue904) | `result_of` argument types | 完了<br/>`result_of`に、左辺値として扱われる条件が左辺値参照型に限定された旨を参照追加 |
| [907](https://cplusplus.github.io/LWG/issue907) | Bitset's immutable element retrieval is inconsistently defined | 完了<br/>`bitset::test`に、戻り値の自己参照的な規定が直接の記述へ改められた旨を参照追加 |
| [909](https://cplusplus.github.io/LWG/issue909) | `regex_token_iterator` should use `initializer_list` | 完了<br/>`regex_token_iterator`のコンストラクタに、`initializer_list<int>`版が追加された旨を参照追加 |
| [922](https://cplusplus.github.io/LWG/issue922) | §[func.bind.place] Number of placeholders | 完了<br/>`placeholders`に、プレースホルダー数の推奨値10が処理系の制限へ追加された旨を参照追加 |
| [925](https://cplusplus.github.io/LWG/issue925) | `shared_ptr`'s explicit conversion from `unique_ptr` | 完了<br/>`shared_ptr`のコンストラクタに、`unique_ptr`/`auto_ptr`版の`explicit`が外された旨を参照追加 |
| [931](https://cplusplus.github.io/LWG/issue931) | type trait `extent<T, I>` | 完了<br/>`extent`の効果に、次元数と等しい`I`・要素数不明の配列・0始まりの添字を追記 |
| [938](https://cplusplus.github.io/LWG/issue938) | `default_delete<T[]>`::`operator()` should only accept T* | 完了<br/>`default_delete`に、配列版へ`delete`定義されたテンプレート版が追加された旨を参照追加 |
| [943](https://cplusplus.github.io/LWG/issue943) | `ssize_t` undefined | 完了<br/>`<atomic>`に、`atomic_ssize_t`が削除された旨を参照追加 |
| [948](https://cplusplus.github.io/LWG/issue948) | `ratio` arithmetic tweak | 完了<br/>`ratio_add`など4ページに、オーバーフロー回避と診断の規定を参照追加 |
| [949](https://cplusplus.github.io/LWG/issue949) | `owner_less` | 完了<br/>`owner_less`に、戻り値が`owner_before`へ修正された旨を参照追加 |
| [965](https://cplusplus.github.io/LWG/issue965) | Various threading bugs #15 | 完了<br/>`condition_variable`のコンストラクタに、`device_or_resource_busy`が削除された旨を参照追加 |
| [975](https://cplusplus.github.io/LWG/issue975) | `is_convertible` cannot be instantiated for non-convertible types | 完了 |
| [981](https://cplusplus.github.io/LWG/issue981) | Unordered container requirements should add `initializer_list` support | 完了<br/>非順序連想コンテナのコンストラクタ/代入4ページに、`initializer_list`対応の追加を参照追加 |
| [982](https://cplusplus.github.io/LWG/issue982) | Wrong complexity for `initializer_list` assignment in Table 85 | 完了<br/>`map`/`set`の代入演算子に、`initializer_list`代入の計算量が修正された旨を参照追加 |
| [984](https://cplusplus.github.io/LWG/issue984) | Does `<cinttypes>` have macro guards? | 完了<br/>`<cinttypes>`に、マクロが無条件提供される旨の注記を参照追加 |
| [986](https://cplusplus.github.io/LWG/issue986) | Generic `try_lock` contradiction | 完了<br/>`try_lock`に、失敗後は以降の`try_lock()`を呼ばない旨を参照追加 |
| [990](https://cplusplus.github.io/LWG/issue990) | `monotonic_clock::is_monotonic` must be true | 完了<br/>`steady_clock`に、`system_clock`の別名となれる条件と改称の経緯を参照追加 |
| [991](https://cplusplus.github.io/LWG/issue991) | Provide allocator for `wstring_convert` | 完了<br/>`wstring_convert`に、アロケータのテンプレートパラメータが追加された旨を参照追加 |
| [993](https://cplusplus.github.io/LWG/issue993) | _Exit needs better specification | 完了<br/>`_Exit`に、デストラクタも`atexit`登録関数も実行しない旨が明記された経緯を参照追加 |
| [994](https://cplusplus.github.io/LWG/issue994) | `quick_exit` should terminate well-defined | 完了<br/>`new_handler`に、要求動作が「呼び出し元へ戻らず終了」へ改められた旨を参照追加 |
| [997](https://cplusplus.github.io/LWG/issue997) | "Effects: Equivalent to" is underspecified | 対応しない<br/>「Effects: Equivalent to」の記述規約の明確化で、規格の記述方法に関する変更のためサイトに影響がない |
| [998](https://cplusplus.github.io/LWG/issue998) | Smart pointer referencing its owner | 完了<br/>`unique_ptr::reset`に、代入してから削除子を呼ぶ順序が規定された旨を参照追加 |
| [1006](https://cplusplus.github.io/LWG/issue1006) | operator delete in garbage collected implementation | 完了<br/>`operator delete`/`operator delete[]`に、安全に派生したポインタを要求する事前条件を追加 |
| [1014](https://cplusplus.github.io/LWG/issue1014) | `basic_regex` should be created/assigned from initializer lists | 完了<br/>`basic_regex::operator=`に、`initializer_list`版が追加された旨を参照追加 |
| [1021](https://cplusplus.github.io/LWG/issue1021) | Allow `nullptr_t` assignments to `unique_ptr` | 完了<br/>`unique_ptr::operator=`に、引数型が`nullptr_t`へ改められた旨を参照追加 |
| [1037](https://cplusplus.github.io/LWG/issue1037) | Unclear status of `match_results` as library container | 対応しない<br/>シーケンスコンテナ要件表から`match_results`への言及を削除する修正で、サイトに記載がない |
| [1038](https://cplusplus.github.io/LWG/issue1038) | Sequence requirement table needs to reference several new containers | 対応しない<br/>シーケンスコンテナ要件表への`array`/`forward_list`の記載漏れ修正で、各ページには元から記載がある |
| [1039](https://cplusplus.github.io/LWG/issue1039) | Sequence container `back` function should also support `const_iterator` | 完了<br/>`back()`4ページに、要件表の説明が`auto`を使うものへ改められた旨を参照追加 |
| [1040](https://cplusplus.github.io/LWG/issue1040) | Clarify possible sameness of associative container's iterator and `const_iterator` | 完了<br/>`set`/`multiset`に、`iterator`と`const_iterator`が同型でもよい旨を参照追加 |
| [1044](https://cplusplus.github.io/LWG/issue1044) | Empty tag types should be `constexpr` literals | 完了<br/>`defer_lock`/`try_to_lock`/`adopt_lock`に、タグ型が`constexpr`になった旨を参照追加 |
| [1045](https://cplusplus.github.io/LWG/issue1045) | Remove unnecessary preconditions from `unique_lock` constructor | 完了<br/>`unique_lock`コンストラクタに、`defer_lock_t`版の事前条件が削除された旨を参照追加 |
| [1065](https://cplusplus.github.io/LWG/issue1065) | Allow inline namespaces within namespace std for implementations | 対応しない<br/>処理系が`std`内にインライン名前空間を使ってよいという規定で、利用者から見た挙動は変わらない |
| [1066](https://cplusplus.github.io/LWG/issue1066) | Use [[noreturn]] attribute in the library | 完了<br/>`abort`/`exit`/`quick_exit`/`terminate`/`unexpected`に`[[noreturn]]`付加の経緯を参照追加。`unexpected`の宣言も修正 |
| [1070](https://cplusplus.github.io/LWG/issue1070) | Ambiguous move overloads in function | 対応しない<br/>コンセプト時代の`function`コンストラクタの重複宣言削除で、コンセプト自体がC++11から削除された |
| [1073](https://cplusplus.github.io/LWG/issue1073) | Declaration of `allocator_arg` should be `constexpr` | 完了<br/>`allocator_arg`が`constexpr`になった旨を参照追加 |
| [1103](https://cplusplus.github.io/LWG/issue1103) | `system_error` constructor postcondition overly strict | 完了<br/>`system_error`に、コンストラクタの事後条件が部分文字列を含む要求へ緩和された旨を参照追加 |

## <a id="n3001"></a>N3001 2009年11月 pre-Santa Cruz以降

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n3001.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N2927](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2927.pdf) | New wording for C++0x Lambdas (rev. 2) | 完了 |
| [N2948](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2948.html) | C++ Standard Library Active Issues List (Revision R67) |  |
| [N2951](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2951.html) | `forward` |  |
| [N2962](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2962.html) | C++ Standard Core Language Active Issues, Revision 66 |  |
| [N2982](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2982.pdf) | Allocators post Removal of C++ Concepts (Rev 1) | 完了 |
| [N2984](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2984.htm) | Additional Type Traits for C++0x (Revision 1) | 完了 |
| [N2988](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2988.pdf) | LWG Issue 897 and other small changes to `forward_list` |  |
| [N2992](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2992.htm) | More Collected Issues with Atomics | 完了 |
| [N2994](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2994.htm) | `constexpr` in the library: take 2 |  |
| [N2996](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2996.htm) | A Simple Asynchronous Call |  |
| [N2997](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2997.htm) | Issues on Futures (Rev. 1) |  |
| [N2998](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2998.htm) | Reaching Scope of Lambda Expressions |  |

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [696](https://cplusplus.github.io/CWG/issues/696.html) | Use of block-scope constants in local classes | 完了<br/>`num_get::do_get`と`basic_istream::operator>>`に、抽出失敗時・範囲外時の値の扱いが整理された旨を追記・参照追加 |
| [838](https://cplusplus.github.io/CWG/issues/838.html) | Use of this in a brace-or-equal-initializer | 完了<br/>`istream_iterator::operator++`に、終端イテレータに対する呼び出しの事前条件を追加 |
| [1004](https://cplusplus.github.io/CWG/issues/1004.html) | Injected-class-names as arguments for template template parameters | 対応しない<br/>「throws an exception」を「exits via an exception」へ改める規格の記述の明確化で、サイトに影響がない |
| [1012](https://cplusplus.github.io/CWG/issues/1012.html) | Undeprecating static | 完了<br/>`reverse_iterator`/`move_iterator`のコンストラクタに、値初期化と定義された動作の条件を追記 |
| [1178](https://cplusplus.github.io/CWG/issues/1178.html) | Deduction failure matching placement new | 対応しない<br/>ヘッダが概要に示した宣言・定義を提供する義務の明文化で、利用者から見た挙動は変わらない |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [419](https://cplusplus.github.io/LWG/issue419) | `istream` extractors not setting failbit if eofbit is already set | 完了<br/>`istream::sentry`が`good()==false`のとき`failbit`を設定する旨を参照追加 |
| [430](https://cplusplus.github.io/LWG/issue430) | `valarray` subset operations | 完了<br/>`valarray::operator[]`に範囲外・重複インデックス・プロキシの寿命の注意を追記 |
| [498](https://cplusplus.github.io/LWG/issue498) | Requirements for `partition()` and `stable_partition()` too strong | 完了<br/>`partition`のイテレータ要件が`ForwardIterator`へ緩和された旨を参照追加 |
| [565](https://cplusplus.github.io/LWG/issue565) | xsputn inefficient | 完了<br/>`basic_streambuf::xsputn`に、`overflow()`を呼ぶかは未規定である旨の備考を新設 |
| [630](https://cplusplus.github.io/LWG/issue630) | arrays of `valarray` | 完了<br/>`valarray`のコピー代入で要素数を`resize`で合わせる規定をC++98/C++11に分割 |
| [696](https://cplusplus.github.io/LWG/issue696) | `istream::operator>>`(int&) broken | 完了<br/>`num_get::do_get`と`basic_istream::operator>>`に、抽出失敗時・範囲外時の値の扱いが整理された旨を追記・参照追加 |
| [704](https://cplusplus.github.io/LWG/issue704) | MoveAssignable requirement for container value type overly strict | 対応しない<br/>コンテナ要件表における`r`の定義と`value_type`の`Destructible`要件の整理で、要件表の記述に関する変更のためサイトに影響がない |
| [723](https://cplusplus.github.io/LWG/issue723) | `basic_regex` should be moveable | 完了<br/>`basic_regex`のコンストラクタ/`operator=`/`assign`に、ムーブ版追加の経緯を参照追加 |
| [788](https://cplusplus.github.io/LWG/issue788) | Ambiguity in [istream.iterator] | 完了<br/>`istream_iterator`に、終端イテレータと等値になる条件が`fail()`基準になった旨を追記 |
| [835](https://cplusplus.github.io/LWG/issue835) | Tying two streams together (correction to DR 581) | 完了 |
| [838](https://cplusplus.github.io/LWG/issue838) | Can an end-of-stream iterator become a non-end-of-stream one? | 完了<br/>`istream_iterator::operator++`に、終端イテレータに対する呼び出しの事前条件を追加 |
| [847](https://cplusplus.github.io/LWG/issue847) | `string` exception safety guarantees | 完了<br/>`basic_string`に「例外安全性」セクションを新設 |
| [854](https://cplusplus.github.io/LWG/issue854) | `default_delete` converting constructor underspecified | 完了<br/>`default_delete`の変換コンストラクタに、オーバーロード解決参加条件を追記 |
| [859](https://cplusplus.github.io/LWG/issue859) | Monotonic Clock is Conditionally Supported? | 完了<br/>`condition_variable::wait_for`に、効果が直接規定へ改められた経緯を参照追加 |
| [861](https://cplusplus.github.io/LWG/issue861) | Incomplete specification of EqualityComparable for `std::forward_list` | 完了 |
| [865](https://cplusplus.github.io/LWG/issue865) | More algorithms that throw away information | 完了 |
| [876](https://cplusplus.github.io/LWG/issue876) | `basic_string` access operations should give stronger guarantees | 完了<br/>`operator[]`/`c_str`/`data`/`size`/`capacity`に、例外・計算量の保証を追記・参照追加 |
| [881](https://cplusplus.github.io/LWG/issue881) | `shared_ptr` conversion issue | 完了<br/>`shared_ptr`コンストラクタに、(11)の変換可能性が制約になった旨を参照追加 |
| [883](https://cplusplus.github.io/LWG/issue883) | `swap` circular definition | 対応しない<br/>コンテナ要件表の`a.swap(b)`の事後条件の言い回しの修正で、意味は変わらない |
| [886](https://cplusplus.github.io/LWG/issue886) | `tuple` construction | 完了<br/>`tuple`コンストラクタの(1)を、デフォルト初期化から値初期化へ修正 |
| [896](https://cplusplus.github.io/LWG/issue896) | Library thread safety issue | 完了<br/>`shared_ptr`に、データ競合判定の対象がスマートポインタ自体である旨を参照追加 |
| [920](https://cplusplus.github.io/LWG/issue920) | Ref-qualification support in the library | 対応しない<br/>C++11では`mem_fn`が単一のオーバーロード`mem_fn(R T::*)`に整理され、参照修飾されたメンバ関数ポインタもこれで受け取れるため、宣言に変更はない |
| [921](https://cplusplus.github.io/LWG/issue921) | Rational Arithmetic should use template aliases | 完了<br/>`ratio_add`等4種と`ratio`に、エイリアステンプレート化と`type`追加の経緯を参照追加 |
| [929](https://cplusplus.github.io/LWG/issue929) | Thread constructor | 完了<br/>`thread`コンストラクタに、可変引数版への統合と`explicit`付加の経緯を参照追加 |
| [934](https://cplusplus.github.io/LWG/issue934) | `duration` is missing `operator%` | 完了<br/>`duration`の`operator%`/`operator%=`に、追加の経緯を参照追加 |
| [1004](https://cplusplus.github.io/LWG/issue1004) | Clarify "throws an exception" | 対応しない<br/>「throws an exception」を「exits via an exception」へ改める規格の記述の明確化で、サイトに影響がない |
| [1012](https://cplusplus.github.io/LWG/issue1012) | `reverse_iterator` default ctor should value initialize | 完了<br/>`reverse_iterator`/`move_iterator`のコンストラクタに、値初期化と定義された動作の条件を追記 |
| [1019](https://cplusplus.github.io/LWG/issue1019) | Make `integral_constant` objects useable in integral-constant-expressions | 完了<br/>`integral_constant`に、`value`の`constexpr`化と変換演算子追加の経緯を参照追加 |
| [1178](https://cplusplus.github.io/LWG/issue1178) | Header dependencies | 対応しない<br/>ヘッダが概要に示した宣言・定義を提供する義務の明文化で、利用者から見た挙動は変わらない |

## <a id="n3036"></a>N3036 2010年02月 post-Santa Cruz以降

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3036.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N2219](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2219.pdf) | Constant Expressions in the Standard Library |  |
| [N2982](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2982.pdf) | Allocators post Removal of C++ Concepts (Rev 1) | 完了 |

## <a id="n3091"></a>N3091 2010年03月

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3091.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N2993](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2993.html) | Expanding the meaning of variable |  |
| [N3018](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3018.html) | C++ Standard Library Active Issues List (Revision R69) |  |
| [N3026](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3026.html) | C++ Standard Core Language Active Issues, Revision 68 |  |
| [N3048](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3048.html) | Defining Swappable Requirements |  |
| [N3049](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3049.pdf) | Core issues 743 and 950: Additional `decltype`(...) uses (revision 1) | 完了 |
| [N3050](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3050.html) | Allowing Move Constructors to Throw (Rev. 1) | 完了 |
| [N3051](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3051.html) | Deprecating Exception Specifications |  |
| [N3052](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3052.html) | Converting Lambdas to Function Pointers | 完了 |
| [N3053](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3053.html) | Defining Move Special Member Functions |  |
| [N3054](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3054.html) | C++ Standard Library Active Issues List (Revision D70) |  |
| [N3055](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3055.pdf) | A Taxonomy of Expression Value Categories |  |
| [N3056](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3056.pdf) | Conceptless Random Number Generation in C++0X, version 2 |  |
| [N3057](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3057.html) | Explicit Initializers for Atomics |  |
| [N3058](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3058.html) | Futures and Async Cleanup (Rev.) |  |
| [N3059](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3059.pdf) | Proposal to Simplify `pair` (rev 5.2) | 完了 |
| [N3063](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3063.pdf) | Core issue 968: Disambiguating [[ (revision 1) |  |
| [N3064](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3064.pdf) | Core issue 374: Explicit specialization outside a template's parent (revision 1) |  |
| [N3065](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3065.html) | Removing Export | 完了 |
| [N3066](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3066.html) | Iterators in C++0x |  |
| [N3067](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3067.pdf) | Core issue 951: Various Attribute Issues (revision 1) |  |
| [N3068](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3068.pdf) | Equality Comparison for Unordered Containers (Rev 2) |  |
| [N3069](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3069.html) | Various threads issues in the library (LWG 1151) |  |
| [N3070](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3070.html) | Handling Detached Threads and `thread_local` Variables | 完了 |
| [N3072](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3072.pdf) | Harmonizing Effects and Returns Elements in Clause 21 |  |
| [N3073](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3073.html) | Specifying Pointer-Like Requirements (Revision 1) |  |
| [N3077](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3077.html) | Alternative approach to Raw String issues | 完了 |
| [N3078](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3078.html) | Constexpr functions with reference parameters |  |
| [N3079](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3079.html) | Redrafting: issues 667, 861, 990, 818 |  |
| [N3092](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3092.pdf) | Programming Languages - C++ |  |

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [860](https://cplusplus.github.io/CWG/issues/860.html) | Explicit qualification of `constexpr` member functions | 完了<br/>`<cfenv>`に、浮動小数点環境がスレッドごとに保持される旨を参照追加 |
| [1011](https://cplusplus.github.io/CWG/issues/1011.html) | Standard conversions that cannot be inverted | 完了<br/>`next`に、`ForwardIterator`へ改められた旨を参照追加 |
| [1030](https://cplusplus.github.io/CWG/issues/1030.html) | Evaluation order in initializer-lists used in aggregate initialization | 完了 |
| [1033](https://cplusplus.github.io/CWG/issues/1033.html) | Restrictions on alignment attributes | 完了<br/>`thread::join`に、効果と事後条件が整理された旨を参照追加 |
| [1034](https://cplusplus.github.io/CWG/issues/1034.html) | Attributes for return statements in lambdas | 対応しない<br/>シーケンスコンテナの分類における`array`の位置づけの整理で、`array`が限定的な操作のみ提供することは元から各ページに記載がある |
| [1071](https://cplusplus.github.io/CWG/issues/1071.html) | Literal class types and trivial default constructors | 完了<br/>`is_bind_expression`/`is_placeholder`に、`integral_constant`から派生する形になった旨を参照追加 |
| [1079](https://cplusplus.github.io/CWG/issues/1079.html) | Overload resolution involving aggregate initialization | 対応しない<br/>ランダムアクセスイテレータ要件表の`b - a`の操作的意味の記述整理で、サイトに要件表の記載がない |
| [1094](https://cplusplus.github.io/CWG/issues/1094.html) | Converting floating-point values to scoped enumeration types | 完了<br/>`basic_ios::operator bool`に、`explicit operator bool`へ置き換えられた旨を参照追加 |
| [1095](https://cplusplus.github.io/CWG/issues/1095.html) | List-initialization of references | 対応しない<br/>標準ライブラリ型をスレッド間で共有する際の注意を促す注記の追加で、規定自体は変わらない |
| [1098](https://cplusplus.github.io/CWG/issues/1098.html) | Pointer conversions in constant expressions | 完了<br/>`get_pointer_safety`の戻り値をポインタ安全性に基づく規定へ修正し、例外を追加 |
| [1100](https://cplusplus.github.io/CWG/issues/1100.html) | `constexpr` conversion functions and non-type template arguments |  |
| [1104](https://cplusplus.github.io/CWG/issues/1104.html) | Global-scope template arguments vs the <: digraph | 完了<br/>`basic_ios::move`に、左辺値版追加の経緯を参照追加 |
| [1113](https://cplusplus.github.io/CWG/issues/1113.html) | Linkage of namespace member of unnamed namespace | 完了 |
| [1114](https://cplusplus.github.io/CWG/issues/1114.html) | Incorrect use of placement new in example | 対応しない<br/>型特性が派生する`integral_constant`を`BaseCharacteristic`と呼ぶ用語の導入で、サイトに影響がない |
| [1123](https://cplusplus.github.io/CWG/issues/1123.html) | Destructors should be `noexcept` by default | 完了<br/>`ios_base::Init`に、`<iostream>`インクルード時の振る舞いが規定された旨を参照追加 |
| [1126](https://cplusplus.github.io/CWG/issues/1126.html) | `constexpr` functions in const initializers | 完了<br/>`istreambuf_iterator::equal`に、引数が`const`参照になった旨を参照追加 |
| [1130](https://cplusplus.github.io/CWG/issues/1130.html) | Function parameter type adjustments and `decltype` | 完了<br/>`make_exception_ptr`に、`copy_exception`からの改名の経緯を参照追加 |
| [1131](https://cplusplus.github.io/CWG/issues/1131.html) | Template aliases in elaborated-type-specifiers | 完了<br/>`alignment_of`に、要件が`alignof(T)`が有効な式であることへ整理された旨を参照追加 |
| [1133](https://cplusplus.github.io/CWG/issues/1133.html) | Keywords vs attributes for control of hiding and overriding | 完了 |
| [1134](https://cplusplus.github.io/CWG/issues/1134.html) | When is an explicitly-defaulted function defined? | 対応しない<br/>`<stdint.h>`/`<fenv.h>`/`<tgmath.h>`/`<complex.h>`の重複した規定の削除で、内容は変わらない |
| [1135](https://cplusplus.github.io/CWG/issues/1135.html) | Explicitly-defaulted non-public special member functions |  |
| [1136](https://cplusplus.github.io/CWG/issues/1136.html) | Explicitly-defaulted explicit constructors | 完了<br/>`nested_exception::rethrow_nested`に、`nested_ptr()`がヌルの場合の規定の経緯を参照追加 |
| [1137](https://cplusplus.github.io/CWG/issues/1137.html) | Explicitly-defaulted virtual special member functions | 対応しない<br/>複素数の追加オーバーロードの戻り値型の明文化で、サイトに追加オーバーロードの記載がない |
| [1138](https://cplusplus.github.io/CWG/issues/1138.html) | Rvalue-ness check for rvalue reference binding is wrong | 完了<br/>`basic_string`の`operator+`に、戻り値型から`&&`が除かれた旨を参照追加 |
| [1144](https://cplusplus.github.io/CWG/issues/1144.html) | Remove access declarations | 完了<br/>`at_quick_exit`に、登録関数の実行順序が整理された旨を参照追加 |
| [1152](https://cplusplus.github.io/CWG/issues/1152.html) | Rules for determining existence of implicit conversion sequence | 完了<br/>`num_put::do_put`に、浮動小数点数の変換指定の条件式が修正された旨を参照追加 |
| [1158](https://cplusplus.github.io/CWG/issues/1158.html) | Recursive instantiation via alias template | 対応しない<br/>`_for`系関数がモノトニッククロックを使うべきという推奨に対する注記の追加で、規定自体は変わらない |
| [1159](https://cplusplus.github.io/CWG/issues/1159.html) | Class and enumeration definitions in template aliases | 完了<br/>`unique_lock::lock`に、送出される例外が個別に規定された旨を参照追加 |
| [1170](https://cplusplus.github.io/CWG/issues/1170.html) | Access checking during template argument deduction | 完了<br/>`basic_string`に、文字likeな型が配列でないPOD型へ改められた旨を参照追加 |
| [1177](https://cplusplus.github.io/CWG/issues/1177.html) | Intra-thread dependency-ordered-before | 完了<br/>`duration`コンストラクタに、要件が制約へ改められた旨を参照追加 |
| [1180](https://cplusplus.github.io/CWG/issues/1180.html) | Over-aligned class types | 完了<br/>`sub_match`に、メンバ型`string_type`追加の経緯を参照追加 |
| [1182](https://cplusplus.github.io/CWG/issues/1182.html) | Incorrect description of pack expansion syntax | 対応しない<br/>`hash`の特殊化宣言を`<functional>`の概要から各機能の節へ移す整理で、内容は変わらない |
| [1189](https://cplusplus.github.io/CWG/issues/1189.html) | Address of distinct base class subobjects | 完了<br/>非順序連想コンテナ4種の`reserve`に、追加の経緯を参照追加 |
| [1192](https://cplusplus.github.io/CWG/issues/1192.html) | Inadvertent change to ODR and templates | 完了<br/>`basic_string`の`cbegin`/`cend`/`crbegin`/`crend`に、追加の経緯を参照追加 |
| [1193](https://cplusplus.github.io/CWG/issues/1193.html) | Use of address-constant pointers in constant expressions | 完了<br/>`default_delete`に、`T`が不完全型でもよい旨を参照追加 |
| [1194](https://cplusplus.github.io/CWG/issues/1194.html) | Constexpr references | 完了<br/>`queue`/`stack`/`priority_queue`のコンストラクタに、デフォルト引数の分割の経緯を参照追加 |
| [1195](https://cplusplus.github.io/CWG/issues/1195.html) | References to non-literal types in `constexpr` functions | 完了<br/>`ratio`の要件を適格要件へ変更し、経緯を参照追加 |
| [1197](https://cplusplus.github.io/CWG/issues/1197.html) | Constexpr arrays | 完了<br/>非順序連想コンテナ4種の`bucket`に、`bucket_count() > 0`の事前条件追加の経緯を参照追加 |
| [1199](https://cplusplus.github.io/CWG/issues/1199.html) | Deleted `constexpr` functions | 完了<br/>`queue`/`stack`/`priority_queue`のコンストラクタに、アロケータ指定版追加の経緯を参照追加 |
| [1204](https://cplusplus.github.io/CWG/issues/1204.html) | Specifiers in a for-range-declaration | 対応しない<br/>ライブラリ関数の引数に関する包括規定への項目追加で、個別ページには元から事前条件の記載がある |
| [1208](https://cplusplus.github.io/CWG/issues/1208.html) | Explicit `noexcept` in defaulted definition | 完了<br/>`valarray`コンストラクタに、初期化子リスト版の効果の修正を参照追加 |
| [1216](https://cplusplus.github.io/CWG/issues/1216.html) | Exceptions “allowed” by a `noexcept`-specification | 完了<br/>`nested_exception::rethrow_nested`に、`[[noreturn]]`付加の経緯を参照追加 |
| [1218](https://cplusplus.github.io/CWG/issues/1218.html) | What is the “currently-handled exception” in a multi-threaded program? | 完了<br/>`mutex::unlock`に、アンロック直後の破棄に関する備考を追加 |
| [1220](https://cplusplus.github.io/CWG/issues/1220.html) | Looking up conversion-type-ids | 完了<br/>`condition_variable`に、待機できるのが`unique_lock<mutex>`である旨を参照追加 |
| [1231](https://cplusplus.github.io/CWG/issues/1231.html) | Variadic templates requiring an empty pack expansion | 完了<br/>`weak_ptr`に、`operator<`削除の経緯を参照追加 |
| [1237](https://cplusplus.github.io/CWG/issues/1237.html) | Deprecated implicit copy assignment in example | 完了<br/>`error_code`/`error_condition`のコンストラクタに、制約が規定へ改められた旨を参照追加 |
| [1241](https://cplusplus.github.io/CWG/issues/1241.html) | Which members does a destructor destroy? | 完了<br/>`unique_copy`に、比較関数が同値関係である要件追加の経緯を参照追加 |
| [1245](https://cplusplus.github.io/CWG/issues/1245.html) | Matching declarations involving `decltype` | 対応しない<br/>名前付き要件`Hash`の新設で、サイトに名前付き要件のページがない |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [296](https://cplusplus.github.io/LWG/issue296) | Missing descriptions and requirements of `pair` operators | 完了<br/>`pair`の`!=`/`>`/`>=`/`<=`の戻り値規定が明記された旨を4ページに追加 |
| [427](https://cplusplus.github.io/LWG/issue427) | Stage 2 and rationale of DR 221 | 対応しない<br/>テンプレート仮引数名`C`/`charT`が表す文字型の集合の明文化で、規格の記述に関する変更のためサイトに影響がない |
| [471](https://cplusplus.github.io/LWG/issue471) | result of `what()` implementation-defined | 完了<br/>`exception::what()`に戻り値セクションを新設し、コピー後も同じ文字列を返す事後条件を追記 |
| [473](https://cplusplus.github.io/LWG/issue473) | underspecified ctype calls | 完了<br/>`<locale>`に、ファセットの仮想関数が他の仮想関数を呼ぶかは未規定である旨の備考を新設 |
| [539](https://cplusplus.github.io/LWG/issue539) | `partial_sum` and `adjacent_difference` should mention requirements | 完了<br/>`partial_sum`/`adjacent_difference`の計算量を`max((last-first)-1, 0)`にバージョン分割 |
| [724](https://cplusplus.github.io/LWG/issue724) | DefaultConstructible is not defined | 対応しない<br/>`DefaultConstructible`要件表の追加で、サイトには名前付き要件のページがない |
| [727](https://cplusplus.github.io/LWG/issue727) | `regex_replace()` doesn't accept `basic_strings` with custom traits and allocators | 完了<br/>`regex_replace`に、カスタム`traits`/アロケータ対応の経緯を参照追加 |
| [774](https://cplusplus.github.io/LWG/issue774) | Member `swap` undefined for most containers | 対応しない<br/>コンテナ要件表におけるメンバ`swap`の記載整理で、各コンテナのページには元から記載がある |
| [780](https://cplusplus.github.io/LWG/issue780) | `std::merge()` specification incorrect/insufficient | 完了<br/>`merge`に、効果と事前条件が明確化された旨を参照追加 |
| [811](https://cplusplus.github.io/LWG/issue811) | `pair` of pointers no longer works with literal `0` | 完了<br/>`pair`コンストラクタ(5)に、暗黙変換可能性による制約の経緯を参照追加 |
| [817](https://cplusplus.github.io/LWG/issue817) | `bind` needs to be moved | 完了<br/>`bind`に、引数が右辺値参照になり呼び出しラッパーがムーブ構築可能で足りるようになった旨を参照追加 |
| [819](https://cplusplus.github.io/LWG/issue819) | `rethrow_if_nested` | 完了<br/>`rethrow_if_nested`に、`dynamic_cast`経由の効果へ改められた旨を参照追加 |
| [836](https://cplusplus.github.io/LWG/issue836) | Effects of `money_base::space` and `money_base::none` on `money_get` | 完了<br/>`money_get::do_get`に、`space`/`none`の空白消費規則が明確化された旨を参照追加 |
| [860](https://cplusplus.github.io/LWG/issue860) | Floating-Point State | 完了<br/>`<cfenv>`に、浮動小数点環境がスレッドごとに保持される旨を参照追加 |
| [870](https://cplusplus.github.io/LWG/issue870) | Do unordered containers not support function pointers for predicate/hasher? | 対応しない<br/>「関数オブジェクト型」の用語定義の明確化で、関数ポインタが使えることは元から各ページに記載がある |
| [871](https://cplusplus.github.io/LWG/issue871) | Iota's requirements on T are too strong | 完了<br/>`iota`の要件から`CopyConstructible`/`Assignable`を削除 |
| [872](https://cplusplus.github.io/LWG/issue872) | `move_iterator::operator[]` has wrong return type | 完了<br/>`move_iterator::operator[]`に、戻り値型が未規定の型になった旨を参照追加 |
| [885](https://cplusplus.github.io/LWG/issue885) | `pair` assignment | 完了<br/>`pair::operator=`の(3)をC++11へ修正し、追加の経緯を参照追加 |
| [891](https://cplusplus.github.io/LWG/issue891) | `std::thread`, `std::call_once` issue | 完了<br/>`call_once`の`func`を右辺値参照へ修正し、経緯を参照追加 |
| [893](https://cplusplus.github.io/LWG/issue893) | `std::mutex` issue | 完了<br/>`mutex::lock`に、再帰ロック時の扱いに関する備考を追加 |
| [900](https://cplusplus.github.io/LWG/issue900) | Stream move-assignment | 完了<br/>`basic_stringbuf`等4クラスの`operator=`に、`swap`ベースの効果から改められた旨を参照追加 |
| [911](https://cplusplus.github.io/LWG/issue911) | I/O streams and move/swap semantic | 完了<br/>`basic_istream`/`basic_ostream`/`basic_iostream`に、ムーブ・`swap`が`protected`になった旨を参照追加 |
| [939](https://cplusplus.github.io/LWG/issue939) | Problem with `std::identity` and reference-to-temporaries | 対応しない<br/>C++11ドラフトにのみ存在した`std::identity`の削除で、サイトに記載がない |
| [951](https://cplusplus.github.io/LWG/issue951) | Various threading bugs #1 | 完了<br/>`treat_as_floating_point`に、浮動小数点数型を模倣する型への特殊化について追記 |
| [954](https://cplusplus.github.io/LWG/issue954) | Various threading bugs #4 | 対応しない<br/>クロック要件表におけるエポックの定義の明文化で、サイトに要件表の記載がない |
| [956](https://cplusplus.github.io/LWG/issue956) | Various threading bugs #6 | 対応しない<br/>クロック要件表の"native"という語の整理で、規格の記述に関する変更のためサイトに影響がない |
| [957](https://cplusplus.github.io/LWG/issue957) | Various threading bugs #7 | 完了<br/>`to_time_t`/`from_time_t`に、丸めか切り捨てかは処理系定義である旨を追記 |
| [960](https://cplusplus.github.io/LWG/issue960) | Various threading bugs #10 | 完了<br/>`mutex`に、メンバ関数が報告するエラー条件の規定が改められた旨を参照追加 |
| [962](https://cplusplus.github.io/LWG/issue962) | Various threading bugs #12 | 対応しない<br/>スレッド関係の関数が`system_error`を送出する条件の文言整理で、各ページには元から例外の記載がある |
| [963](https://cplusplus.github.io/LWG/issue963) | Various threading bugs #13 | 完了<br/>`thread::detach`に、エラー条件が`joinable()`基準へ整理された旨を参照追加 |
| [967](https://cplusplus.github.io/LWG/issue967) | Various threading bugs #17 | 完了<br/>`mutex`に、エラー条件から`not_enough_memory`が削除された旨を参照追加 |
| [968](https://cplusplus.github.io/LWG/issue968) | Various threading bugs #18 | 対応しない<br/>`system_error`送出条件に対する例の追加で、規格の記述に関する変更のためサイトに影響がない |
| [970](https://cplusplus.github.io/LWG/issue970) | addressof overload unneeded | 完了<br/>`addressof`に、右辺値参照版が削除された旨を参照追加 |
| [974](https://cplusplus.github.io/LWG/issue974) | `duration<double>` should not implicitly convert to `duration<int>` | 完了<br/>`duration`コンストラクタに、変換元が浮動小数点数型でない要件が追加された旨を参照追加 |
| [978](https://cplusplus.github.io/LWG/issue978) | Hashing smart pointers | 完了<br/>`unique_ptr`/`shared_ptr`に、`hash`特殊化追加の経緯を参照追加 |
| [987](https://cplusplus.github.io/LWG/issue987) | `reference_wrapper` and function types | 完了<br/>`reference_wrapper`に、関数への参照も保持できる旨を参照追加 |
| [999](https://cplusplus.github.io/LWG/issue999) | Taking the address of a function | 完了<br/>`addressof`の戻り値を、関数のアドレスも取得できる記述へ修正 |
| [1011](https://cplusplus.github.io/LWG/issue1011) | next/prev wrong iterator type | 完了<br/>`next`に、`ForwardIterator`へ改められた旨を参照追加 |
| [1030](https://cplusplus.github.io/LWG/issue1030) | Missing requirements for smart-pointer safety API | 完了 |
| [1033](https://cplusplus.github.io/LWG/issue1033) | `thread::join()` effects? | 完了<br/>`thread::join`に、効果と事後条件が整理された旨を参照追加 |
| [1034](https://cplusplus.github.io/LWG/issue1034) | Clarify generality of Container Requirement tables | 対応しない<br/>シーケンスコンテナの分類における`array`の位置づけの整理で、`array`が限定的な操作のみ提供することは元から各ページに記載がある |
| [1071](https://cplusplus.github.io/LWG/issue1071) | `is_bind_expression` should derive from `integral_constant<bool>` | 完了<br/>`is_bind_expression`/`is_placeholder`に、`integral_constant`から派生する形になった旨を参照追加 |
| [1079](https://cplusplus.github.io/LWG/issue1079) | UK-265: RandomAccessIterator's `operator-` has nonsensical effects clause | 対応しない<br/>ランダムアクセスイテレータ要件表の`b - a`の操作的意味の記述整理で、サイトに要件表の記載がない |
| [1089](https://cplusplus.github.io/LWG/issue1089) | Unify "Throws: Nothing." specifications | 完了<br/>`hardware_concurrency`と`notify_one`/`notify_all`4ページに、例外を送出しない旨を参照追加 |
| [1094](https://cplusplus.github.io/LWG/issue1094) | Replace "unspecified-bool-type" by "explicit operator `bool()` const" in I/O library | 完了<br/>`basic_ios::operator bool`に、`explicit operator bool`へ置き換えられた旨を参照追加 |
| [1095](https://cplusplus.github.io/LWG/issue1095) | Shared objects and the library wording unclear | 対応しない<br/>標準ライブラリ型をスレッド間で共有する際の注意を促す注記の追加で、規定自体は変わらない |
| [1097](https://cplusplus.github.io/LWG/issue1097) | #define `__STDCPP_THREADS` | 完了<br/>`<thread>`に、フリースタンディング対応と`__STDCPP_THREADS__`の経緯を参照追加 |
| [1098](https://cplusplus.github.io/LWG/issue1098) | definition of `get_pointer_safety()` | 完了<br/>`get_pointer_safety`の戻り値をポインタ安全性に基づく規定へ修正し、例外を追加 |
| [1104](https://cplusplus.github.io/LWG/issue1104) | `basic_ios::move` should accept lvalues | 完了<br/>`basic_ios::move`に、左辺値版追加の経緯を参照追加 |
| [1108](https://cplusplus.github.io/LWG/issue1108) | thread.req.exception overly constrains implementations | 対応しない<br/>`system_error`の`code()`が返す値と`error_condition`の比較に関する文言整理で、各ページには元からエラー条件の記載がある |
| [1110](https://cplusplus.github.io/LWG/issue1110) | Is `for_each` overconstrained? | 完了<br/>`for_each`に、`Function`の要件緩和と戻り値の経緯を参照追加 |
| [1113](https://cplusplus.github.io/LWG/issue1113) | `bitset::to_string` could be simplified | 完了 |
| [1114](https://cplusplus.github.io/LWG/issue1114) | Type traits underspecified | 対応しない<br/>型特性が派生する`integral_constant`を`BaseCharacteristic`と呼ぶ用語の導入で、サイトに影響がない |
| [1123](https://cplusplus.github.io/LWG/issue1123) | No requirement that standard streams be flushed | 完了<br/>`ios_base::Init`に、`<iostream>`インクルード時の振る舞いが規定された旨を参照追加 |
| [1126](https://cplusplus.github.io/LWG/issue1126) | `istreambuff_iterator::equal` needs a const & parameter | 完了<br/>`istreambuf_iterator::equal`に、引数が`const`参照になった旨を参照追加 |
| [1130](https://cplusplus.github.io/LWG/issue1130) | `copy_exception` name misleading | 完了<br/>`make_exception_ptr`に、`copy_exception`からの改名の経緯を参照追加 |
| [1131](https://cplusplus.github.io/LWG/issue1131) | C++0x does not need `alignment_of` | 完了<br/>`alignment_of`に、要件が`alignof(T)`が有効な式であることへ整理された旨を参照追加 |
| [1133](https://cplusplus.github.io/LWG/issue1133) | Does N2844 break current specification of `list::splice`? | 完了 |
| [1134](https://cplusplus.github.io/LWG/issue1134) | Redundant specification of `<stdint.h>`, `<fenv.h>`, `<tgmath.h>`, and maybe `<complex.h>` | 対応しない<br/>`<stdint.h>`/`<fenv.h>`/`<tgmath.h>`/`<complex.h>`の重複した規定の削除で、内容は変わらない |
| [1136](https://cplusplus.github.io/LWG/issue1136) | Incomplete specification of `nested_exception::rethrow_nested()` | 完了<br/>`nested_exception::rethrow_nested`に、`nested_ptr()`がヌルの場合の規定の経緯を参照追加 |
| [1137](https://cplusplus.github.io/LWG/issue1137) | Return type of conj and proj | 対応しない<br/>複素数の追加オーバーロードの戻り値型の明文化で、サイトに追加オーバーロードの記載がない |
| [1138](https://cplusplus.github.io/LWG/issue1138) | Unusual return value for `operator+` | 完了<br/>`basic_string`の`operator+`に、戻り値型から`&&`が除かれた旨を参照追加 |
| [1144](https://cplusplus.github.io/LWG/issue1144) | "thread safe" is undefined | 完了<br/>`at_quick_exit`に、登録関数の実行順序が整理された旨を参照追加 |
| [1152](https://cplusplus.github.io/LWG/issue1152) | Expressions parsed differently than intended | 完了<br/>`num_put::do_put`に、浮動小数点数の変換指定の条件式が修正された旨を参照追加 |
| [1157](https://cplusplus.github.io/LWG/issue1157) | Local types can now instantiate templates | 対応しない<br/>`std`名前空間への特殊化追加の条件から「外部リンケージを持つ」が削除された規定で、ローカル型による特殊化はサイトに記載がない |
| [1158](https://cplusplus.github.io/LWG/issue1158) | Encouragement to use monotonic clock | 対応しない<br/>`_for`系関数がモノトニッククロックを使うべきという推奨に対する注記の追加で、規定自体は変わらない |
| [1159](https://cplusplus.github.io/LWG/issue1159) | Unclear spec for `resource_deadlock_would_occur` | 完了<br/>`unique_lock::lock`に、送出される例外が個別に規定された旨を参照追加 |
| [1170](https://cplusplus.github.io/LWG/issue1170) | String char-like types no longer PODs | 完了<br/>`basic_string`に、文字likeな型が配列でないPOD型へ改められた旨を参照追加 |
| [1177](https://cplusplus.github.io/LWG/issue1177) | Improve "diagnostic required" wording | 完了<br/>`duration`コンストラクタに、要件が制約へ改められた旨を参照追加 |
| [1180](https://cplusplus.github.io/LWG/issue1180) | Missing `string_type` member typedef in class `sub_match` | 完了<br/>`sub_match`に、メンバ型`string_type`追加の経緯を参照追加 |
| [1182](https://cplusplus.github.io/LWG/issue1182) | Unfortunate `hash` dependencies | 対応しない<br/>`hash`の特殊化宣言を`<functional>`の概要から各機能の節へ移す整理で、内容は変わらない |
| [1189](https://cplusplus.github.io/LWG/issue1189) | Awkward interface for changing the number of buckets in an unordered associative container | 完了<br/>非順序連想コンテナ4種の`reserve`に、追加の経緯を参照追加 |
| [1192](https://cplusplus.github.io/LWG/issue1192) | `basic_string` missing definitions for cbegin / cend / crbegin / crend | 完了<br/>`basic_string`の`cbegin`/`cend`/`crbegin`/`crend`に、追加の経緯を参照追加 |
| [1193](https://cplusplus.github.io/LWG/issue1193) | `default_delete` cannot be instantiated with incomplete types | 完了<br/>`default_delete`に、`T`が不完全型でもよい旨を参照追加 |
| [1194](https://cplusplus.github.io/LWG/issue1194) | Unintended `queue` constructor | 完了<br/>`queue`/`stack`/`priority_queue`のコンストラクタに、デフォルト引数の分割の経緯を参照追加 |
| [1195](https://cplusplus.github.io/LWG/issue1195) | "Diagnostic required" wording is insufficient to prevent UB | 完了<br/>`ratio`の要件を適格要件へ変更し、経緯を参照追加 |
| [1197](https://cplusplus.github.io/LWG/issue1197) | Can unordered containers have `bucket_count()` == 0? | 完了<br/>非順序連想コンテナ4種の`bucket`に、`bucket_count() > 0`の事前条件追加の経緯を参照追加 |
| [1199](https://cplusplus.github.io/LWG/issue1199) | Missing extended copy constructor in container adaptors | 完了<br/>`queue`/`stack`/`priority_queue`のコンストラクタに、アロケータ指定版追加の経緯を参照追加 |
| [1204](https://cplusplus.github.io/LWG/issue1204) | Global permission to move | 対応しない<br/>ライブラリ関数の引数に関する包括規定への項目追加で、個別ページには元から事前条件の記載がある |
| [1205](https://cplusplus.github.io/LWG/issue1205) | Some algorithms could more clearly document their handling of empty ranges | 完了<br/>`all_of`等7ページに、空範囲の戻り値が明記された旨を参照追加 |
| [1208](https://cplusplus.github.io/LWG/issue1208) | `valarray` `initializer_list` constructor has incorrect effects | 完了<br/>`valarray`コンストラクタに、初期化子リスト版の効果の修正を参照追加 |
| [1209](https://cplusplus.github.io/LWG/issue1209) | `match_results` should be moveable | 完了<br/>`match_results`のコンストラクタ/`operator=`に、ムーブ版追加の経緯を参照追加 |
| [1216](https://cplusplus.github.io/LWG/issue1216) | LWG 1066 Incomplete? | 完了<br/>`nested_exception::rethrow_nested`に、`[[noreturn]]`付加の経緯を参照追加 |
| [1218](https://cplusplus.github.io/LWG/issue1218) | `mutex` destructor synchronization | 完了<br/>`mutex::unlock`に、アンロック直後の破棄に関する備考を追加 |
| [1220](https://cplusplus.github.io/LWG/issue1220) | What does `condition_variable` wait on? | 完了<br/>`condition_variable`に、待機できるのが`unique_lock<mutex>`である旨を参照追加 |
| [1221](https://cplusplus.github.io/LWG/issue1221) | `condition_variable` wording | 完了<br/>`condition_variable`デストラクタに、破棄後に待機するスレッドが現れないようにする旨を追記 |
| [1222](https://cplusplus.github.io/LWG/issue1222) | `condition_variable` incorrect effects for exception safety | 完了<br/>`condition_variable`/`condition_variable_any`の`wait`/`wait_until`に、例外送出時の`lock()`呼び出しの修正を参照追加 |
| [1227](https://cplusplus.github.io/LWG/issue1227) | `<bitset>` synopsis overspecified | 対応しない<br/>`<bitset>`が`<stdexcept>`をインクルードするという概要の記述の削除で、利用者から見た挙動は変わらない |
| [1231](https://cplusplus.github.io/LWG/issue1231) | `weak_ptr` comparisons incompletely resolved | 完了<br/>`weak_ptr`に、`operator<`削除の経緯を参照追加 |
| [1237](https://cplusplus.github.io/LWG/issue1237) | Constrained `error_code`/`error_condition` members | 完了<br/>`error_code`/`error_condition`のコンストラクタに、制約が規定へ改められた旨を参照追加 |
| [1241](https://cplusplus.github.io/LWG/issue1241) | `unique_copy` needs to require EquivalenceRelation | 完了<br/>`unique_copy`に、比較関数が同値関係である要件追加の経緯を参照追加 |
| [1245](https://cplusplus.github.io/LWG/issue1245) | `std::hash<string>` & co | 対応しない<br/>名前付き要件`Hash`の新設で、サイトに名前付き要件のページがない |
| [1247](https://cplusplus.github.io/LWG/issue1247) | `auto_ptr` is overspecified | 対応しない<br/>`auto_ptr_ref`が説明専用であることの明記で、サイトに`auto_ptr`のページがない |
| [1250](https://cplusplus.github.io/LWG/issue1250) | `<bitset>` still overspecified | 対応しない<br/>`<bitset>`が`<cstddef>`をインクルードするという概要の記述の削除で、利用者から見た挙動は変わらない |
| [1254](https://cplusplus.github.io/LWG/issue1254) | Misleading sentence in `vector<bool>`::flip | 対応しない<br/>`vector<bool>::flip`の未使用ビットへの影響が未規定という文の削除で、サイトに記載がない |
| [1255](https://cplusplus.github.io/LWG/issue1255) | `declval` should be added to the library | 完了 |
| [1256](https://cplusplus.github.io/LWG/issue1256) | `weak_ptr` comparison functions should be removed | 完了<br/>`weak_ptr`に、`delete`定義されていた比較演算子の宣言が削除された旨を参照追加 |
| [1257](https://cplusplus.github.io/LWG/issue1257) | Header <ios> still contains a `concept_map` | 完了<br/>`io_errc`に、コンセプトマップが`is_error_code_enum`の特殊化へ置き換えられた旨を参照追加 |
| [1261](https://cplusplus.github.io/LWG/issue1261) | Insufficent overloads for `to_string` / `to_wstring` | 完了<br/>`to_string`/`to_wstring`に、オーバーロード追加の経緯を参照追加 |
| [1262](https://cplusplus.github.io/LWG/issue1262) | `std::less<std::shared_ptr<T>>` is underspecified | 完了<br/>`shared_ptr`の`operator<`に、`less`による比較へ改められた旨を参照追加 |
| [1264](https://cplusplus.github.io/LWG/issue1264) | `quick_exit` support for freestanding implementations | 完了<br/>`quick_exit`/`at_quick_exit`に、フリースタンディング対応の経緯を参照追加 |
| [1267](https://cplusplus.github.io/LWG/issue1267) | Incorrect wording for `condition_variable_any::wait_for` | 完了<br/>`condition_variable_any::wait_for`に、事前条件が削除された旨を参照追加 |
| [1270](https://cplusplus.github.io/LWG/issue1270) | `result_of` should be moved to `<type_traits>` | 完了 |
| [1271](https://cplusplus.github.io/LWG/issue1271) | CR undefined in `duration` operators | 完了<br/>`duration`の`operator/`/`operator%`に、`CR`の表記修正を参照追加 |
| [1276](https://cplusplus.github.io/LWG/issue1276) | forwardlist missing allocator constructors | 完了<br/>`forward_list`コンストラクタに、アロケータ指定版追加の経緯を参照追加 |
| [1277](https://cplusplus.github.io/LWG/issue1277) | `std::thread::id` should be trivially copyable | 完了<br/>`thread::id`に、トリビアルコピー可能である旨を参照追加 |
| [1280](https://cplusplus.github.io/LWG/issue1280) | Initialization of stream iterators | 対応しない<br/>ストリームイテレータの説明専用メンバの初期化の記述修正で、各ページには元からポインタを保持する旨の記載がある |
| [1284](https://cplusplus.github.io/LWG/issue1284) | `vector<bool>` `initializer_list` constructor missing an allocator argument | 完了<br/>`vector`コンストラクタに、`vector<bool>`の初期化子リスト版へのアロケータ引数追加を参照追加 |
| [1285](https://cplusplus.github.io/LWG/issue1285) | `allocator_traits` call to new | 完了<br/>`allocator::construct`/`allocator_traits::construct`に、`::new`へ改められた旨を参照追加 |
| [1286](https://cplusplus.github.io/LWG/issue1286) | `allocator_traits::select_on_container_copy_construction` type-o | 完了<br/>`select_on_container_copy_construction`に、引数の誤記修正を参照追加 |
| [1287](https://cplusplus.github.io/LWG/issue1287) | `std::function` requires CopyConstructible target object | 完了<br/>`function`コンストラクタに、`F`のコピー構築可能要件の明記を参照追加 |
| [1288](https://cplusplus.github.io/LWG/issue1288) | `std::function` assignment from rvalues | 完了<br/>`function`の`operator=`/`assign`に、右辺値参照で受け取るようになった旨を参照追加 |
| [1298](https://cplusplus.github.io/LWG/issue1298) | Missing specialization of `ctype_byname<char>` | 完了<br/>`ctype_byname`に、`char`の明示的特殊化宣言が削除された旨を参照追加 |
| [1299](https://cplusplus.github.io/LWG/issue1299) | Confusing typo in specification for `get_time` | 対応しない<br/>`get_time`の操作的意味を示す説明用コード内の変数名の誤記修正で、規格の記述上の誤りのためサイトに影響がない |
| [1303](https://cplusplus.github.io/LWG/issue1303) | `shared_ptr`, `unique_ptr`, and rvalue references v2 | 完了<br/>`unique_ptr`コンストラクタに、不要な`delete`宣言が削除された旨を参照追加 |
| [1306](https://cplusplus.github.io/LWG/issue1306) | pointer and `const_pointer` for `<array>` | 完了<br/>`array`に、`pointer`/`const_pointer`追加の経緯を参照追加 |
| [1309](https://cplusplus.github.io/LWG/issue1309) | Missing expressions for Move/CopyConstructible | 対応しない<br/>名前付き要件表における記号`T`/`a`/`b`/`u`の説明の整理で、サイトに要件表の記載がない |
| [1312](https://cplusplus.github.io/LWG/issue1312) | `vector::data` no longer returns a raw pointer | 完了<br/>`vector::data`に、戻り値型が`T*`へ改められた旨を参照追加 |

## <a id="n3127"></a>N3127 2010年08月

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3127.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N2772](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2008/n2772.pdf) | Variadic functions: Variadic templates or initializer lists? -- Revision 1 | 完了 |
| [N3047](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3047.html) | Fixing `is_constructible` and `is_explicitly_convertible` |  |
| [N3056](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3056.pdf) | Conceptless Random Number Generation in C++0X, version 2 |  |
| [N3087](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3087.html) | C++ Standard Library Active Issues List (Revision R70) |  |
| [N3092](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3092.pdf) | Programming Languages - C++ |  |
| [N3102](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3102.pdf) | ISO/IEC FCD 14882, C++0X, National Body Comments |  |
| [N3111](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3111.htm) | C++ Standard Core Language Active Issues, Revision 70 |  |

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [96](https://cplusplus.github.io/CWG/issues/96.html) | Syntactic disambiguation using the template keyword |  |
| [373](https://cplusplus.github.io/CWG/issues/373.html) | Lookup on namespace qualified name in using-directive |  |
| [431](https://cplusplus.github.io/CWG/issues/431.html) | Defect in wording in 14.2 |  |
| [448](https://cplusplus.github.io/CWG/issues/448.html) | Set of template functions in call with dependent explicit argument |  |
| [458](https://cplusplus.github.io/CWG/issues/458.html) | Hiding of member template parameters by other members |  |
| [502](https://cplusplus.github.io/CWG/issues/502.html) | Dependency of nested enumerations and enumerators |  |
| [532](https://cplusplus.github.io/CWG/issues/532.html) | Member/nonmember operator template partial ordering |  |
| [546](https://cplusplus.github.io/CWG/issues/546.html) | Explicit instantiation of class template members |  |
| [605](https://cplusplus.github.io/CWG/issues/605.html) | Linkage of explicit specializations |  |
| [615](https://cplusplus.github.io/CWG/issues/615.html) | Incorrect description of variables that can be initialized |  |
| [621](https://cplusplus.github.io/CWG/issues/621.html) | Template argument deduction from function return types |  |
| [655](https://cplusplus.github.io/CWG/issues/655.html) | Initialization not specified for forwarding constructors |  |
| [674](https://cplusplus.github.io/CWG/issues/674.html) | “matching specialization” for a friend declaration |  |
| [678](https://cplusplus.github.io/CWG/issues/678.html) | Language linkage of member function parameter types and the ODR |  |
| [700](https://cplusplus.github.io/CWG/issues/700.html) | Constexpr member functions of class templates |  |
| [738](https://cplusplus.github.io/CWG/issues/738.html) | `constexpr` not permitted by the syntax of constructor declarations |  |
| [741](https://cplusplus.github.io/CWG/issues/741.html) | “plain” long long bit-fields |  |
| [773](https://cplusplus.github.io/CWG/issues/773.html) | Parentheses in address non-type template arguments |  |
| [864](https://cplusplus.github.io/CWG/issues/864.html) | braced-init-list in the range-based for statement |  |
| [873](https://cplusplus.github.io/CWG/issues/873.html) | Deducing rvalue references in declarative contexts |  |
| [892](https://cplusplus.github.io/CWG/issues/892.html) | Missing requirements for `constexpr` constructors |  |
| [924](https://cplusplus.github.io/CWG/issues/924.html) | alias-declaration as a class member |  |
| [941](https://cplusplus.github.io/CWG/issues/941.html) | Explicit specialization of deleted function template |  |
| [1187](https://cplusplus.github.io/CWG/issues/1187.html) | Problems in initialization example | 完了<br/>`decay`に、値渡しの引数型を模倣する変換である旨の備考を追加 |
| [1206](https://cplusplus.github.io/CWG/issues/1206.html) | Defining opaque enumeration members of class templates | 完了<br/>`move_backward`/`copy_backward`に、`result`の禁止範囲が`(first, last]`に修正された旨を参照追加 |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [1187](https://cplusplus.github.io/LWG/issue1187) | `std::decay` | 完了<br/>`decay`に、値渡しの引数型を模倣する変換である旨の備考を追加 |
| [1206](https://cplusplus.github.io/LWG/issue1206) | Incorrect requires for `move_backward` and `copy_backward` | 完了<br/>`move_backward`/`copy_backward`に、`result`の禁止範囲が`(first, last]`に修正された旨を参照追加 |
| [1278](https://cplusplus.github.io/LWG/issue1278) | Inconsistent return values for `forward_list::insert_after` | 完了<br/>`forward_list::insert_after`の複数要素版の戻り値が最後に挿入された要素になった旨を参照追加 |
| [2008](https://cplusplus.github.io/LWG/issue2008) | Conflicting Error Conditions for `packaged_task::operator()` | 完了<br/>`packaged_task::operator()`の`promise_already_satisfied`の条件が改められた旨を参照追加 |
| [2019](https://cplusplus.github.io/LWG/issue2019) | isblank not supported by `std::locale` | 完了<br/>`std::isblank`のページを新規作成し、`<locale>`の一覧表へ追加 |

## <a id="n3226"></a>N3226 2010年11月 pre-Batavia以降

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3226.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N3106](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3106.pdf) | Proposed Resolution for US 122: Revision of N2772 and Issue 915 to adopt it into the Standard |  |
| [N3110](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3110.html) | Problems with bitmask types in the library |  |
| [N3123](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3123.html) | Bringing `result_of` near to INVOKE |  |
| [N3142](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3142.html) | Adjustments to constructor and assignment traits |  |
| [N3143](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3143.html) | Proposed wording for US 90 |  |
| [N3146](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3146.html) | Recommendations for extended identifier characters for C and C++ |  |
| [N3148](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3148.html) | `throw()` becomes `noexcept` (Version 2) |  |
| [N3150](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3150.html) | Removing non-empty dynamic exception specifications from the library |  |
| [N3155](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3155.html) | More on `noexcept` for the language support library |  |
| [N3156](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3156.html) | More on `noexcept` for the diagnostics library |  |
| [N3158](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3158.html) | Missing preconditions for default-constructed `match_result` objects |  |
| [N3168](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3168.htm) | Problems with Iostreams Member Functions (Amended from US 137) |  |
| [N3173](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3173.pdf) | Terminology for constructing container elements (US115) |  |
| [N3180](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3180.htm) | More on `noexcept` for the Strings Library |  |
| [N3188](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3188.htm) | Revision to N3113: Async Launch Policies (CH 36) |  |
| [N3190](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3190.htm) | C and C++ Alignment Compatibility |  |
| [N3191](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3191.htm) | C++ Timeout Specification |  |
| [N3192](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3192.htm) | Managing C++ Associated Asynchronous State |  |
| [N3193](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3193.htm) | Adjusting C++ Atomics for C Compatibility |  |
| [N3194](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3194.htm) | Clarifying C++ Futures |  |
| [N3195](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3195.htm) | From Throws: Nothing to `noexcept` (version 2) |  |
| [N3196](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3196.htm) | Omnibus Memory Model and Atomics Paper |  |
| [N3197](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3197.htm) | Lockable requirements for C++0x |  |
| [N3198](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3198.htm) | Deprecating `unary_function` and `binary_function` (Revision 1) |  |
| [N3199](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3199.htm) | More on `noexcept` for the General Utilities Library (version 2) |  |
| [N3203](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3203.htm) | Tightening the conditions for generating implicit moves |  |
| [N3204](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3204.htm) | Deducing "`noexcept`" for destructors | 完了 |
| [N3205](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3205.htm) | Delete operators default to `noexcept` | 完了 |
| [N3206](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3206.htm) | Override control: Eliminating Attributes | 完了 |
| [N3209](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3209.htm) | Progress guarantees for C++0x (US 3 and US 186)(revised) |  |
| [N3210](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3210.pdf) | New wording for arithmetic on ratios |  |
| [N3214](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3214.htm) | US 19: Ambiguous use of "use" (version 2) |  |
| [N3215](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3215.htm) | Fixing LWG 1322, Explicit CopyConstructible requirements are insufficient |  |
| [N3217](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3217.htm) | Wording for brace-initializers as default arguments |  |
| [N3218](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3218.htm) | Core Issue 1125: Unclear definition of "potential constant expression" (DE 8, GB 26) |  |

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [341](https://cplusplus.github.io/CWG/issues/341.html) | extern "C" namespace member function versus global variable |  |
| [694](https://cplusplus.github.io/CWG/issues/694.html) | Zero- and value-initialization of union objects |  |
| [964](https://cplusplus.github.io/CWG/issues/964.html) | Incorrect description of when the lvalue-to-rvalue conversion applies |  |
| [1009](https://cplusplus.github.io/CWG/issues/1009.html) | Missing cases in the declarator-id of a function template declaration |  |
| [1016](https://cplusplus.github.io/CWG/issues/1016.html) | Overloadable declarations, function templates, and references |  |
| [1020](https://cplusplus.github.io/CWG/issues/1020.html) | Implicitly-defined copy constructors and explicit base class constructors |  |
| [1025](https://cplusplus.github.io/CWG/issues/1025.html) | Use of a reference as a non-type template argument |  |
| [1029](https://cplusplus.github.io/CWG/issues/1029.html) | Type of a destructor call |  |
| [1036](https://cplusplus.github.io/CWG/issues/1036.html) | Alignment attribute in an exception-declaration |  |
| [1047](https://cplusplus.github.io/CWG/issues/1047.html) | When is `typeid` value-dependent? |  |
| [1051](https://cplusplus.github.io/CWG/issues/1051.html) | Reference members and generated copy constructors |  |
| [1062](https://cplusplus.github.io/CWG/issues/1062.html) | Syntax of attribute-specifiers in lambdas |  |
| [1064](https://cplusplus.github.io/CWG/issues/1064.html) | Defaulted move constructor for a union |  |
| [1069](https://cplusplus.github.io/CWG/issues/1069.html) | Incorrect function type with trailing-return-type |  |
| [1072](https://cplusplus.github.io/CWG/issues/1072.html) | Scoped enumerator with the same name as its containing class |  |
| [1075](https://cplusplus.github.io/CWG/issues/1075.html) | Grammar does not allow template alias in type-name |  |
| [1083](https://cplusplus.github.io/CWG/issues/1083.html) | Passing an object to ellipsis with non-trivial move constructor |  |
| [1086](https://cplusplus.github.io/CWG/issues/1086.html) | `const_cast` to rvalue reference to function type |  |
| [1087](https://cplusplus.github.io/CWG/issues/1087.html) | Additional applications of issue 899 |  |
| [1102](https://cplusplus.github.io/CWG/issues/1102.html) | Better example of undefined behavior |  |
| [1106](https://cplusplus.github.io/CWG/issues/1106.html) | Need more detail in `nullptr` keyword description |  |
| [1107](https://cplusplus.github.io/CWG/issues/1107.html) | Overload resolution for user-defined integer literals |  |
| [1112](https://cplusplus.github.io/CWG/issues/1112.html) | `constexpr` variables should have internal linkage like const |  |
| [1117](https://cplusplus.github.io/CWG/issues/1117.html) | Incorrect note about xvalue member access expressions |  |
| [1119](https://cplusplus.github.io/CWG/issues/1119.html) | Missing case in description of member access ambiguity |  |
| [1121](https://cplusplus.github.io/CWG/issues/1121.html) | Unnecessary ambiguity error in formation of pointer to member |  |
| [1122](https://cplusplus.github.io/CWG/issues/1122.html) | Circular definition of `std::size_t` | 完了 |
| [1125](https://cplusplus.github.io/CWG/issues/1125.html) | Unclear definition of “potential constant expression” |  |
| [1128](https://cplusplus.github.io/CWG/issues/1128.html) | attribute-specifiers in decl-specifier-seqs |  |
| [1129](https://cplusplus.github.io/CWG/issues/1129.html) | Default nothrow for `constexpr` functions |  |
| [1139](https://cplusplus.github.io/CWG/issues/1139.html) | Rvalue reference binding to scalar xvalues |  |
| [1142](https://cplusplus.github.io/CWG/issues/1142.html) | friend declaration of member function of containing class |  |
| [1146](https://cplusplus.github.io/CWG/issues/1146.html) | exception-specifications of defaulted functions |  |
| [1148](https://cplusplus.github.io/CWG/issues/1148.html) | Copy elision and move construction of function parameters |  |
| [1153](https://cplusplus.github.io/CWG/issues/1153.html) | Type matching in address of overloaded function |  |
| [1154](https://cplusplus.github.io/CWG/issues/1154.html) | Address of `thread_local` variable as non-type template argument |  |
| [1155](https://cplusplus.github.io/CWG/issues/1155.html) | Internal-linkage non-type template arguments |  |
| [1156](https://cplusplus.github.io/CWG/issues/1156.html) | Partial ordering in a non-call context |  |
| [1160](https://cplusplus.github.io/CWG/issues/1160.html) | Definitions of template members and the current instantiation |  |
| [1161](https://cplusplus.github.io/CWG/issues/1161.html) | Dependent nested-name-specifier in a pointer-to-member declarator |  |
| [1164](https://cplusplus.github.io/CWG/issues/1164.html) | Partial ordering of f(T&) and f(T&&) |  |
| [1165](https://cplusplus.github.io/CWG/issues/1165.html) | Exceptions when destroying array elements |  |
| [1168](https://cplusplus.github.io/CWG/issues/1168.html) | Additional reasons to call `std::terminate` |  |
| [1169](https://cplusplus.github.io/CWG/issues/1169.html) | Missing feature macro for strict pointer safety | 完了 |
| [1171](https://cplusplus.github.io/CWG/issues/1171.html) | Partial stack unwinding with `noexcept` violation | 完了<br/>`duration`に、`constexpr`付加によりリテラル型となった旨を参照追加 |
| [1173](https://cplusplus.github.io/CWG/issues/1173.html) | Unclear specification of effects of signal handling |  |
| [1181](https://cplusplus.github.io/CWG/issues/1181.html) | What is a “built-in type?” | 完了<br/>`sub_match`の比較演算子6ページに、`compare()`を用いる形へ改められた旨を参照追加 |
| [1183](https://cplusplus.github.io/CWG/issues/1183.html) | Expansion of parameter packs in declarators | 完了<br/>`basic_ios::set_rdbuf`に、`sb`が非ヌルである要件追加の経緯を参照追加 |
| [1191](https://cplusplus.github.io/CWG/issues/1191.html) | Deleted subobject destructors and implicitly-defined constructors | 完了<br/>`tuple`の`get`に、右辺値版追加の経緯を参照追加 |
| [1198](https://cplusplus.github.io/CWG/issues/1198.html) | Literal types and copy constructors | 完了<br/>`queue`/`stack`/`priority_queue`の`swap`に、非修飾`swap`呼び出しへ改められた旨を参照追加 |
| [1207](https://cplusplus.github.io/CWG/issues/1207.html) | Type of class member in trailing-return-type | 完了<br/>`forward_list::remove`に、無効化されるイテレータの範囲が明記された旨を参照追加 |
| [1234](https://cplusplus.github.io/CWG/issues/1234.html) | abstract-declarator does not permit ... after ptr-operator | 完了<br/>シーケンスコンテナ5種のコンストラクタに、イテレータ範囲版の制約化の経緯を参照追加 |
| [1240](https://cplusplus.github.io/CWG/issues/1240.html) | `constexpr` defaulted constructors | 完了<br/>`function`に、`delete`定義されていた比較演算子の宣言が削除された旨を参照追加 |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [868](https://cplusplus.github.io/LWG/issue868) | Default construction and value-initialization | 完了<br/>`vector`/`deque`/`list`/`forward_list`の`resize`に、値初期化へ改められた旨を参照追加 |
| [1118](https://cplusplus.github.io/LWG/issue1118) | `tuple` query APIs do not support cv-qualification | 完了<br/>`tuple_size`/`tuple_element`に、cv修飾版の部分特殊化追加の経緯を参照追加 |
| [1171](https://cplusplus.github.io/LWG/issue1171) | `duration` types should be literal | 完了<br/>`duration`に、`constexpr`付加によりリテラル型となった旨を参照追加 |
| [1181](https://cplusplus.github.io/LWG/issue1181) | Invalid `sub_match` comparison operators | 完了<br/>`sub_match`の比較演算子6ページに、`compare()`を用いる形へ改められた旨を参照追加 |
| [1183](https://cplusplus.github.io/LWG/issue1183) | `basic_ios::set_rdbuf` may break class invariants | 完了<br/>`basic_ios::set_rdbuf`に、`sb`が非ヌルである要件追加の経緯を参照追加 |
| [1191](https://cplusplus.github.io/LWG/issue1191) | `tuple` `get` API should respect rvalues | 完了<br/>`tuple`の`get`に、右辺値版追加の経緯を参照追加 |
| [1198](https://cplusplus.github.io/LWG/issue1198) | Container adaptor `swap`: member or non-member? | 完了<br/>`queue`/`stack`/`priority_queue`の`swap`に、非修飾`swap`呼び出しへ改められた旨を参照追加 |
| [1207](https://cplusplus.github.io/LWG/issue1207) | Underspecified `std::list` operations? | 完了<br/>`forward_list::remove`に、無効化されるイテレータの範囲が明記された旨を参照追加 |
| [1234](https://cplusplus.github.io/LWG/issue1234) | "Do the right thing" and NULL | 完了<br/>シーケンスコンテナ5種のコンストラクタに、イテレータ範囲版の制約化の経緯を参照追加 |
| [1240](https://cplusplus.github.io/LWG/issue1240) | Deleted comparison functions of `std::function` not needed | 完了<br/>`function`に、`delete`定義されていた比較演算子の宣言が削除された旨を参照追加 |
| [1249](https://cplusplus.github.io/LWG/issue1249) | `basic_ios` default ctor | 完了<br/>`ios_base`コンストラクタに、`init()`による初期化期限の明確化を参照追加 |
| [1292](https://cplusplus.github.io/LWG/issue1292) | `std::function` should support all callable types | 完了<br/>`function`コンストラクタに、事後条件の整理と`std::move(f)`による初期化を参照追加 |
| [1294](https://cplusplus.github.io/LWG/issue1294) | Difference between callable wrapper and forwarding call wrapper unclear | 対応しない<br/>転送呼び出しラッパーの定義の明確化で、`bind`のページには元から完全転送の記載がある |
| [1295](https://cplusplus.github.io/LWG/issue1295) | Contradictory call wrapper requirements | 対応しない<br/>弱い結果型の定義における関数型・関数参照の扱いの整理で、サイトに記載がない |
| [1316](https://cplusplus.github.io/LWG/issue1316) | `scoped_allocator_adaptor` `operator==` has no definition | 完了<br/>`scoped_allocator_adaptor`の`operator==`に、定義追加の経緯を参照追加 |
| [1319](https://cplusplus.github.io/LWG/issue1319) | Containers should require an iterator that is at least a Forward Iterator | 対応しない<br/>コンテナ要件表における`iterator`のカテゴリを前方向イテレータ以上とする整理で、サイトに要件表の記載がない |
| [1323](https://cplusplus.github.io/LWG/issue1323) | `basic_string::replace` should use `const_iterator` | 完了<br/>`basic_string::replace`に、`const_iterator`へ改められた旨を参照追加 |
| [1325](https://cplusplus.github.io/LWG/issue1325) | `bitset` | 完了<br/>`bitset`コンストラクタに、文字型テンプレート化の経緯を参照追加 |
| [1333](https://cplusplus.github.io/LWG/issue1333) | Missing forwarding during `std::function` invocation | 完了<br/>`function::operator()`に、引数の完全転送が規定された旨を参照追加 |
| [1334](https://cplusplus.github.io/LWG/issue1334) | Insert iterators are broken for some proxy containers compared to C++03 | 完了<br/>挿入イテレータ3種の`operator=`に、引数型の変更の経緯を参照追加 |
| [1335](https://cplusplus.github.io/LWG/issue1335) | Insufficient requirements for `tuple::operator<`() | 完了<br/>`tuple::operator<`に、要件追加の経緯を参照追加 |
| [1337](https://cplusplus.github.io/LWG/issue1337) | Swapped arguments in `regex_traits::isctype` | 完了<br/>`regex_traits::isctype`に、`ctype::is()`の引数順の修正を参照追加 |
| [1338](https://cplusplus.github.io/LWG/issue1338) | LWG 1205 incorrectly applied | 完了<br/>`search`に、探索範囲の記述の修正を参照追加 |
| [1339](https://cplusplus.github.io/LWG/issue1339) | `uninitialized_fill_n` should return the end of its range | 完了<br/>`uninitialized_fill_n`に、戻り値が範囲の終端を返すようになった旨を参照追加 |
| [1340](https://cplusplus.github.io/LWG/issue1340) | Why does `forward_list::resize` take the object to be copied by value? | 完了<br/>`forward_list::resize`に、引数型が`const value_type&`へ改められた旨を参照追加 |
| [1354](https://cplusplus.github.io/LWG/issue1354) | The definition of deadlock excludes cases involving a single thread | 対応しない<br/>デッドロックの定義を1つ以上のスレッドに拡張した用語定義の変更で、サイトに用語集がない |
| [1362](https://cplusplus.github.io/LWG/issue1362) | Description of binding to rvalue-references should use the new 'xvalue' vocabulary | 対応しない<br/>右辺値参照への束縛の説明に"xvalue"の用語を使う文言修正で、サイトに影響がない |
| [1368](https://cplusplus.github.io/LWG/issue1368) | Thread safety of `std::uncaught_exception()` | 完了<br/>`uncaught_exception`に、判定対象が現在のスレッドである旨を参照追加 |
| [1370](https://cplusplus.github.io/LWG/issue1370) | `throw_with_nested` should not use perfect forwarding | 完了<br/>`throw_with_nested`に、`remove_reference`による型判定への変更を参照追加 |
| [1404](https://cplusplus.github.io/LWG/issue1404) | `pointer_traits` should have a `size_type` member | 完了<br/>`allocator_traits`に、`size_type`/`difference_type`の既定値の導出方法の変更を参照追加 |
| [1414](https://cplusplus.github.io/LWG/issue1414) | Fixing remaining dead links to `POS_T` and `OFF_T` | 完了<br/>`char_traits`に、`u16streampos`/`u32streampos`の要件の参照先修正を参照追加 |
| [1432](https://cplusplus.github.io/LWG/issue1432) | `random_shuffle` signatures are inconsistent | 完了<br/>`shuffle`に、乱数生成器が右辺値参照になった旨を参照追加 |
| [1435](https://cplusplus.github.io/LWG/issue1435) | Unclear returns specifications for C99 complex number functions | 対応しない<br/>複素数関数の規定を「効果」から「戻り値」+「備考」へ整理する記述形式の変更で、各ページには元から戻り値の記載がある |
| [1436](https://cplusplus.github.io/LWG/issue1436) | Random number engine constructor concerns | 完了<br/>乱数エンジン3種のコンストラクタに、シードシーケンス版の制約の経緯を参照追加 |
| [1437](https://cplusplus.github.io/LWG/issue1437) | Mersenne twister meaningless for word sizes less than two | 完了<br/>`mersenne_twister_engine`に、関係式`2u < w`追加の経緯を参照追加 |
| [1439](https://cplusplus.github.io/LWG/issue1439) | Return from `densities()` functions? | 完了<br/>`piecewise_constant_distribution`/`piecewise_linear_distribution`の`densities`に、戻り値型の変更を参照追加 |
| [1440](https://cplusplus.github.io/LWG/issue1440) | Incorrect specification for `piecewise_linear_distribution` | 完了<br/>`piecewise_linear_distribution`に、重みの計算式の修正を参照追加 |
| [1449](https://cplusplus.github.io/LWG/issue1449) | Incomplete specification of header <cinttypes> | 完了<br/>`<cinttypes>`に、内容が`<inttypes.h>`との差分として規定された旨を参照追加 |
| [1516](https://cplusplus.github.io/LWG/issue1516) | No specification for which header contains `auto_ptr` | 対応しない<br/>`<memory>`の概要への`auto_ptr`の記載追加で、サイトに`auto_ptr`のページがない |
| [1517](https://cplusplus.github.io/LWG/issue1517) | `default_delete`'s default constructor should be trivial | 完了<br/>`default_delete`に、デフォルトコンストラクタがトリビアルになった旨を参照追加 |
| [1518](https://cplusplus.github.io/LWG/issue1518) | Waiting for deferred functions | 完了<br/>`future`/`shared_future`の`wait_for`/`wait_until`に、遅延関数の扱いを参照追加 |
| [1519](https://cplusplus.github.io/LWG/issue1519) | `bucketsize()` const only for unordered set | 完了<br/>非順序連想コンテナ4種の`bucket_size`に、`const`修飾の追加を参照追加 |
| [1520](https://cplusplus.github.io/LWG/issue1520) | INVOKE on member data pointer with too many arguments | 完了<br/>`INVOKE`に、メンバ変数へのポインタの規則に引数数の条件が追加された旨を参照追加 |
| [1522](https://cplusplus.github.io/LWG/issue1522) | conj specification is now nonsense | 対応しない<br/>LWG 1137で追加された複素数の追加オーバーロードの戻り値型の規定の削除で、サイトに追加オーバーロードの記載がない |

## <a id="n3243"></a>N3243 2011年02月 post-Batavia以降

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3243.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N3056](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3056.pdf) | Conceptless Random Number Generation in C++0X, version 2 |  |
| [N3092](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3092.pdf) | Programming Languages - C++ |  |
| [N3189](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3189.htm) | Observers for the three handler functions |  |

## <a id="n3292"></a>N3292 2011年04月 pre-Madrid以降

[Editor's Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3292.html)

### 提案文書

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [N3251](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3251.html) | `noexcept` for the Atomics Library |  |
| [N3259](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3259.htm) | Core Issue 355: Global-scope :: in elaborated-type-specifier |  |
| [N3260](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3260.htm) | Consolidated corrections for a cluster of `constexpr` concerns |  |
| [N3262](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3262.htm) | Additional Core Language Issue Resolutions for Madrid |  |
| [N3263](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3263.htm) | More on `noexcept` for the Containers Library (revision) |  |
| [N3264](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3264.htm) | CH-18 and US-85: Clarifying the state of moved-from objects (Revision 1) |  |
| [N3266](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3266.pdf) | Revision 2 of: Proposed Resolution for CH 15: Double check copy and move semantics of classes due to new rules for default move constructors and assignment operators |  |
| [N3267](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3267.htm) | A review of `noexcept` in the threads library (revised) |  |
| [N3268](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3268.htm) | `static_assert` and list-initialization in `constexpr` functions |  |
| [N3270](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3270.htm) | Variadic Templates: Wording for Core Issues 778, 1182, and 1183 |  |
| [N3271](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3271.htm) | Wording for Range-Based For Loop (Option #5) |  |
| [N3272](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3272.htm) | Follow-up on override control | 完了 |
| [N3276](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3276.pdf) | US22/DE9 Revisited: Decltype and Call Expressions | 完了 |
| [N3277](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3277.htm) | Core issues 1194/1195/1199: References and `constexpr` |  |
| [N3278](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3278.htm) | Recent Concurrency Issue Resolutions |  |
| [N3279](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3279.pdf) | Conservative use of `noexcept` in the Library |  |
| [N3280](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3280.htm) | C++ Freestanding and Conditionally Supported |  |
| [N3281](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3281.pdf) | 692. Partial ordering of variadic class template partial specializations |  |
| [N3282](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3282.pdf) | Resolution for core issues 1207 and 1017 |  |
| [N3283](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3283.htm) | Dependent Bases and the Current Instantiation: Wording for Core Issue 1043 |  |
| [N3288](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3288.htm) | Appendix C: ISO C++ 2003 Compatibility, Revision 7 |  |
| [N3290](http://www.open-std.org/jtc1/sc22/wg21/prot/14882fdis/n3290.pdf) | Programming Languages -- C++ |  |

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [355](https://cplusplus.github.io/CWG/issues/355.html) | Global-scope :: in nested-name-specifier | 完了 |
| [407](https://cplusplus.github.io/CWG/issues/407.html) | Named class with associated typedef: two names or one? |  |
| [572](https://cplusplus.github.io/CWG/issues/572.html) | Standard conversions for non-built-in types |  |
| [573](https://cplusplus.github.io/CWG/issues/573.html) | Conversions between function pointers and void* |  |
| [1022](https://cplusplus.github.io/CWG/issues/1022.html) | Can an enumeration variable have values outside the values of the enumeration? |  |
| [1043](https://cplusplus.github.io/CWG/issues/1043.html) | Qualified name lookup in the current instantiation |  |
| [1054](https://cplusplus.github.io/CWG/issues/1054.html) | Lvalue-to-rvalue conversions in expression statements |  |
| [1068](https://cplusplus.github.io/CWG/issues/1068.html) | Template aliases with default arguments and template parameter packs |  |
| [1080](https://cplusplus.github.io/CWG/issues/1080.html) | Confusing relationship between templates and copy constructors |  |
| [1081](https://cplusplus.github.io/CWG/issues/1081.html) | Defaulted destructor and unusable operator delete |  |
| [1091](https://cplusplus.github.io/CWG/issues/1091.html) | Inconsistent use of the term “object expression” |  |
| [1096](https://cplusplus.github.io/CWG/issues/1096.html) | Missing requirement for template definitions |  |
| [1099](https://cplusplus.github.io/CWG/issues/1099.html) | Infinite recursion in `constexpr` functions |  |
| [1111](https://cplusplus.github.io/CWG/issues/1111.html) | Remove dual-scope lookup of member template names |  |
| [1120](https://cplusplus.github.io/CWG/issues/1120.html) | `reinterpret_cast` and void* |  |
| [1140](https://cplusplus.github.io/CWG/issues/1140.html) | Incorrect redefinition of POD class |  |
| [1145](https://cplusplus.github.io/CWG/issues/1145.html) | Defaulting and triviality |  |
| [1149](https://cplusplus.github.io/CWG/issues/1149.html) | Trivial non-public copy operators in subobjects |  |
| [1167](https://cplusplus.github.io/CWG/issues/1167.html) | function-try-blocks for destructors |  |
| [1201](https://cplusplus.github.io/CWG/issues/1201.html) | Are deleted and defaulted functions definitions? |  |
| [1215](https://cplusplus.github.io/CWG/issues/1215.html) | Definition of POD struct | 完了<br/>`list::merge`に、自己マージ時の扱いとアロケータ要件を参照追加 |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [1215](https://cplusplus.github.io/LWG/issue1215) | `list::merge` with unequal allocators | 完了<br/>`list::merge`に、自己マージ時の扱いとアロケータ要件を参照追加 |
| [1252](https://cplusplus.github.io/LWG/issue1252) | `wbuffer_convert::state_type` inconsistency | 完了<br/>`wbuffer_convert`に、`state_type`の定義修正を参照追加 |
| [1253](https://cplusplus.github.io/LWG/issue1253) | invalidation of iterators and `emplace` vs. `insert` inconsistence in assoc. containers | 完了<br/>連想コンテナ4種の`emplace`に、例外安全性と無効化の保証が及ぶ旨を参照追加 |
| [1279](https://cplusplus.github.io/LWG/issue1279) | forbid [u\|bi]`nary_function` specialization | 対応しない<br/>`unary_function`/`binary_function`の特殊化を禁止する規定で、サイトにこれらのページがない |
| [1310](https://cplusplus.github.io/LWG/issue1310) | `forward_list` `splice_after` from lvalues | 完了<br/>`forward_list::splice_after`に、左辺値版追加の経緯を参照追加 |
| [1332](https://cplusplus.github.io/LWG/issue1332) | Let Hash objects throw! | 完了<br/>`hash`に、例外を送出してはならない要件が削除された旨を参照追加 |
| [1349](https://cplusplus.github.io/LWG/issue1349) | `swap` should not throw | 完了<br/>`swap`/`pair::swap`/`tuple::swap`に、条件付き`noexcept`への変更を参照追加 |
| [1385](https://cplusplus.github.io/LWG/issue1385) | `tuple_cat` should be a single variadic signature | 完了<br/>`tuple_cat`に、可変引数テンプレートへの統合を参照追加 |
| [1401](https://cplusplus.github.io/LWG/issue1401) | Provide support for `unique_ptr<T>` == `nullptr` | 完了<br/>`unique_ptr`の比較演算子6ページに、`nullptr`版追加の経緯を参照追加 |
| [1408](https://cplusplus.github.io/LWG/issue1408) | Allow recycling of pointers after `undeclare_no_pointers` | 完了<br/>`declare_no_pointers`に、要件が「現在登録されていないこと」へ改められた旨を参照追加 |
| [1418](https://cplusplus.github.io/LWG/issue1418) | Effects of `resize(size())` on a `deque` | 完了<br/>`deque::resize`に、`sz == size()`の場合の効果の明確化を参照追加 |
| [1420](https://cplusplus.github.io/LWG/issue1420) | Effects of `resize(size())` on a `list` | 完了<br/>`list::resize`に、`sz == size()`の場合の効果の明確化を参照追加 |
| [1438](https://cplusplus.github.io/LWG/issue1438) | No definition for `base()` | 完了<br/>乱数エンジンアダプタ3種の`base`に、要件が規定された旨を参照追加 |
| [1448](https://cplusplus.github.io/LWG/issue1448) | Concerns about `basic_stringbuf::str`(`basic_string`) postconditions | 完了<br/>`basic_stringbuf::str`に、出力位置の判定が`ios_base::ate`へ修正された旨を参照追加 |
| [1474](https://cplusplus.github.io/LWG/issue1474) | weak compare-and-exchange confusion | 完了<br/>`compare_exchange_weak`/`compare_exchange_strong`に、見かけ上の失敗の扱いの明確化を参照追加 |
| [1478](https://cplusplus.github.io/LWG/issue1478) | Clarify race conditions in atomics initialization | 完了<br/>`atomic`コンストラクタに、初期化がアトミック操作でない旨を参照追加 |
| [1479](https://cplusplus.github.io/LWG/issue1479) | Fence functions should be extern "C" | 完了 |
| [1480](https://cplusplus.github.io/LWG/issue1480) | Atomic fences don't have synchronizes with relation | 完了<br/>`atomic_signal_fence`に、確立するのが順序付けの制約である旨を参照追加 |
| [1487](https://cplusplus.github.io/LWG/issue1487) | Clock related operations exception specifications conflict | 対応しない<br/>クロック要件におけるラップアラウンドに関する注記と例外指定の整理で、サイトに要件表の記載がない |
| [1494](https://cplusplus.github.io/LWG/issue1494) | Term "are serialized" not defined | 完了<br/>`call_once`に、効果の記述が整理された旨を参照追加 |
| [1497](https://cplusplus.github.io/LWG/issue1497) | `lock()` postcondition can not be generally achieved | 完了<br/>`condition_variable::wait`に、要件と事後条件の整理を参照追加 |
| [1514](https://cplusplus.github.io/LWG/issue1514) | `packaged_task` constructors need review | 完了<br/>`packaged_task`コンストラクタに、右辺値参照化と関数ポインタ版削除を参照追加 |
| [1524](https://cplusplus.github.io/LWG/issue1524) | Allocation functions are missing happens-before requirements and guarantees | 完了<br/>`operator new`/`operator delete`に、記憶域再利用時の順序関係の規定を参照追加 |
| [1525](https://cplusplus.github.io/LWG/issue1525) | Effects of `resize(size())` on a `vector` | 完了<br/>`vector::resize`に、`sz == size()`の場合の効果の明確化を参照追加 |
| [2000](https://cplusplus.github.io/LWG/issue2000) | Missing definition of `packaged_task` specialization of `uses_allocator` | 完了<br/>`packaged_task`に、`uses_allocator`の特殊化の定義を参照追加 |
| [2001](https://cplusplus.github.io/LWG/issue2001) | Class template `basic_regex` uses non existent `string_type` | 完了<br/>`basic_regex`に、`traits_type`/`string_type`追加の経緯を参照追加 |
| [2004](https://cplusplus.github.io/LWG/issue2004) | `duration::operator*` has template parameters in funny order | 完了<br/>`duration`の`operator*`に、テンプレートパラメータ順の修正を参照追加 |
| [2007](https://cplusplus.github.io/LWG/issue2007) | Incorrect specification of return value for `map<>::at()` | 完了<br/>`map::at`に、戻り値の記述の修正を参照追加 |
| [2014](https://cplusplus.github.io/LWG/issue2014) | More restrictions on macro names | 対応しない<br/>マクロ名として使えない名前に特別な意味を持つ識別子と属性トークンを追加する規定で、サイトに記載がない |
| [2017](https://cplusplus.github.io/LWG/issue2017) | `std::reference_wrapper` makes incorrect usage of `std::result_of` | 完了<br/>`reference_wrapper::operator()`に、`result_of`の使い方の修正を参照追加 |
| [2020](https://cplusplus.github.io/LWG/issue2020) | Time utility arithmetic `constexpr` functions have invalid effects | 対応しない<br/>`duration`の算術関数の戻り値の記述形式の整理で、各ページには元から戻り値の記載がある |
| [2022](https://cplusplus.github.io/LWG/issue2022) | `reference_wrapper<T>`::`result_type` is underspecified | 完了<br/>`reference_wrapper`に、`T`が関数型の場合の`result_type`の規定を参照追加 |
| [2027](https://cplusplus.github.io/LWG/issue2027) | Initialization of the stored task of a `packaged_task` | 完了<br/>`packaged_task`コンストラクタに、`std::forward`による初期化を参照追加 |
| [2029](https://cplusplus.github.io/LWG/issue2029) | Missing '`noexcept`' on `basic_regex` move-assignment operator | 完了<br/>`basic_regex`と`operator=`に、ムーブ代入の`noexcept`付加を参照追加 |
| [2030](https://cplusplus.github.io/LWG/issue2030) | `packaged_task::result_type` should be removed | 完了<br/>`packaged_task`に、`result_type`削除の経緯を参照追加 |
| [2031](https://cplusplus.github.io/LWG/issue2031) | `std::future<>`::`share()` only applies to rvalues | 完了<br/>`future::share`に、右辺値参照修飾の削除を参照追加 |
| [2032](https://cplusplus.github.io/LWG/issue2032) | Incorrect synchronization clause of async function | 完了 |
| [2041](https://cplusplus.github.io/LWG/issue2041) | Stage 2 accumulate incompatibilty | 完了<br/>`num_get::do_get`に、Stage 2の文字検査の明記を参照追加 |
| [2042](https://cplusplus.github.io/LWG/issue2042) | Comparing `forward_list::before_begin()` to `forward_list::end()` | 完了<br/>`forward_list::before_begin`に、`end()`と等値にならない規定を参照追加 |

## <a id="other"></a>Editor's Reportに番号が現れなかったIssue

Statusが`C++11`でありながら、各Editor's Reportの本文からは番号を特定できなかったものです。まとめて適用された提案文書に含まれるなどの理由が考えられます。

### Core Issue

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [547](https://cplusplus.github.io/CWG/issues/547.html) | Partial specialization on member function types |  |
| [580](https://cplusplus.github.io/CWG/issues/580.html) | Access in template-parameters of member and friend definitions |  |
| [590](https://cplusplus.github.io/CWG/issues/590.html) | Nested classes and the “current instantiation” |  |
| [602](https://cplusplus.github.io/CWG/issues/602.html) | When is the injected-class-name of a class template a template? |  |
| [784](https://cplusplus.github.io/CWG/issues/784.html) | List of incompatibilities with the previous Standard |  |
| [971](https://cplusplus.github.io/CWG/issues/971.html) | Incorrect treatment of exception-declarations |  |
| [985](https://cplusplus.github.io/CWG/issues/985.html) | Alternative tokens and user-defined literals |  |
| [996](https://cplusplus.github.io/CWG/issues/996.html) | Ambiguous partial specializations of member class templates |  |
| [1015](https://cplusplus.github.io/CWG/issues/1015.html) | Template arguments and argument-dependent lookup |  |
| [1017](https://cplusplus.github.io/CWG/issues/1017.html) | Member access transformation in unevaluated operands |  |
| [1018](https://cplusplus.github.io/CWG/issues/1018.html) | Ambiguity between simple-declaration and attribute-declaration |  |
| [1031](https://cplusplus.github.io/CWG/issues/1031.html) | Optional elements in attributes |  |
| [1032](https://cplusplus.github.io/CWG/issues/1032.html) | Empty pack expansions |  |
| [1035](https://cplusplus.github.io/CWG/issues/1035.html) | Omitted and required decl-specifiers |  |
| [1042](https://cplusplus.github.io/CWG/issues/1042.html) | Attributes in alias-declarations |  |
| [1055](https://cplusplus.github.io/CWG/issues/1055.html) | Permissible uses of void |  |
| [1056](https://cplusplus.github.io/CWG/issues/1056.html) | Template aliases, member definitions, and the current instantiation |  |
| [1057](https://cplusplus.github.io/CWG/issues/1057.html) | `decltype` and the current instantiation |  |
| [1063](https://cplusplus.github.io/CWG/issues/1063.html) | [[hiding]] with non-attribute declarations |  |
| [1074](https://cplusplus.github.io/CWG/issues/1074.html) | Value-dependent `noexcept`-expressions |  |
| [1082](https://cplusplus.github.io/CWG/issues/1082.html) | Implicit copy function if subobject has none? |  |
| [1088](https://cplusplus.github.io/CWG/issues/1088.html) | Dependent non-type template arguments |  |
| [1090](https://cplusplus.github.io/CWG/issues/1090.html) | Alignment of subobjects |  |
| [1105](https://cplusplus.github.io/CWG/issues/1105.html) | Issues relating to TR 10176:2003 |  |
| [1115](https://cplusplus.github.io/CWG/issues/1115.html) | C-compatible alignment specification |  |
| [1127](https://cplusplus.github.io/CWG/issues/1127.html) | Overload resolution in `constexpr` functions |  |
| [1147](https://cplusplus.github.io/CWG/issues/1147.html) | Destructors should be default nothrow |  |
| [1151](https://cplusplus.github.io/CWG/issues/1151.html) | Overload resolution with initializer-list and non-list constructors |  |
| [1166](https://cplusplus.github.io/CWG/issues/1166.html) | exception-declarations that do not declare objects |  |
| [1174](https://cplusplus.github.io/CWG/issues/1174.html) | When is a pure virtual function “used?” |  |
| [1175](https://cplusplus.github.io/CWG/issues/1175.html) | Disambiguating user-defined literals |  |
| [1176](https://cplusplus.github.io/CWG/issues/1176.html) | Definition of release sequence |  |
| [1184](https://cplusplus.github.io/CWG/issues/1184.html) | Argument conversions to nondeduced parameter types |  |
| [1185](https://cplusplus.github.io/CWG/issues/1185.html) | Misleading description of language linkage and member function types |  |
| [1186](https://cplusplus.github.io/CWG/issues/1186.html) | Non-dependent `constexpr` violations in function templates |  |
| [1188](https://cplusplus.github.io/CWG/issues/1188.html) | Type punning in constant expressions |  |
| [1190](https://cplusplus.github.io/CWG/issues/1190.html) | Operations on non-safely-derived pointers |  |
| [1196](https://cplusplus.github.io/CWG/issues/1196.html) | Definition required for explicit instantiation after explicit specialization? |  |
| [1202](https://cplusplus.github.io/CWG/issues/1202.html) | Calling virtual functions during destruction |  |
| [1210](https://cplusplus.github.io/CWG/issues/1210.html) | Injection of elaborated-type-specifier in enumeration scope |  |
| [1212](https://cplusplus.github.io/CWG/issues/1212.html) | Non-function-call xvalues and `decltype` |  |
| [1214](https://cplusplus.github.io/CWG/issues/1214.html) | Kinds of initializers |  |
| [1219](https://cplusplus.github.io/CWG/issues/1219.html) | Non-static data member initializers in constant expressions |  |
| [1224](https://cplusplus.github.io/CWG/issues/1224.html) | `constexpr` defaulted copy constructors |  |
| [1225](https://cplusplus.github.io/CWG/issues/1225.html) | `constexpr` constructors and virtual bases |  |
| [1229](https://cplusplus.github.io/CWG/issues/1229.html) | Overload resolution with empty braced-init-list argument |  |
| [1232](https://cplusplus.github.io/CWG/issues/1232.html) | Creation of array temporaries using a braced-init-list |  |
| [1233](https://cplusplus.github.io/CWG/issues/1233.html) | Pack expansions and dependent calls |  |
| [1235](https://cplusplus.github.io/CWG/issues/1235.html) | “Unused” ellipsis and default arguments in partial ordering |  |
| [1236](https://cplusplus.github.io/CWG/issues/1236.html) | Inconsistently-interrelated examples |  |
| [1238](https://cplusplus.github.io/CWG/issues/1238.html) | Overloading ambiguity binding reference to function |  |
| [1239](https://cplusplus.github.io/CWG/issues/1239.html) | Hexadecimal floating-point literals vs user-defined literals |  |
| [1242](https://cplusplus.github.io/CWG/issues/1242.html) | Initializing variant class members |  |
| [1243](https://cplusplus.github.io/CWG/issues/1243.html) | Misleading footnote regarding multiple-declarator declarations |  |
| [1244](https://cplusplus.github.io/CWG/issues/1244.html) | Equivalence of alias templates and class templates |  |
| [1246](https://cplusplus.github.io/CWG/issues/1246.html) | Non-deduced non-final parameter packs |  |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [814](https://cplusplus.github.io/LWG/issue814) | `vector<bool>::swap(reference, reference)` not defined | 完了<br/>`vector`に、`vector<bool>::reference`同士の`swap`の効果が規定された旨を参照追加 |
| [1360](https://cplusplus.github.io/LWG/issue1360) | Add `<atomic>` to free-standing implementations | 完了<br/>`<atomic>`に、フリースタンディング対応の経緯を参照追加 |
| [1363](https://cplusplus.github.io/LWG/issue1363) | offsetof should be marked `noexcept` | 完了<br/>`offsetof`に、`noexcept`である旨を参照追加 |
| [1367](https://cplusplus.github.io/LWG/issue1367) | Deprecate library support for checking dynamic exception specifications | 対応しない<br/>動的例外指定の検査に関するライブラリ機能の非推奨化で、`unexpected`等の各ページには元から非推奨の記載がある |
| [1372](https://cplusplus.github.io/LWG/issue1372) | Adopt recommended practice for standard error categories | 完了<br/>`generic_category`/`system_category`に、同一オブジェクトを返す規定を参照追加 |
| [1381](https://cplusplus.github.io/LWG/issue1381) | Replace `pair`'s range support by proper range facility | 対応しない<br/>C++11ドラフトにのみ存在した`pair`の範囲サポートの削除で、サイトに記載がない |
| [1384](https://cplusplus.github.io/LWG/issue1384) | Function `pack_arguments` is poorly named | 完了<br/>`forward_as_tuple`に、`pack_arguments`からの改名の経緯を参照追加 |
| [1386](https://cplusplus.github.io/LWG/issue1386) | `pack_arguments` overly complex | 完了<br/>`forward_as_tuple`に、戻り値型の簡略化を参照追加 |
| [1387](https://cplusplus.github.io/LWG/issue1387) | Range support by `tuple` should be removed | 対応しない<br/>C++11ドラフトにのみ存在した`tuple`の範囲サポートの削除で、サイトに記載がない |
| [1388](https://cplusplus.github.io/LWG/issue1388) | LWG 1281 incorrectly accepted | 完了<br/>`ratio`に、ネストされた型`type`の定義を参照追加 |
| [1399](https://cplusplus.github.io/LWG/issue1399) | function does not need an explicit default constructor | 完了<br/>`function`コンストラクタに、`explicit`が取り除かれた旨を参照追加 |
| [1400](https://cplusplus.github.io/LWG/issue1400) | FCD function does not need an explicit default constructor | 完了<br/>LWG 1399と同内容のため、`function`コンストラクタへの参照追加で対応済み |
| [1402](https://cplusplus.github.io/LWG/issue1402) | `nullptr` constructors for smart pointers should be `constexpr` | 完了<br/>`unique_ptr`/`shared_ptr`のコンストラクタに、`nullptr`版の`constexpr`化を参照追加 |
| [1403](https://cplusplus.github.io/LWG/issue1403) | Inconsistent definitions for `allocator_arg` | 完了<br/>`allocator_arg_t`に、`allocator_arg`の`constexpr`化の経緯を参照追加 |
| [1416](https://cplusplus.github.io/LWG/issue1416) | `forward_list::erase_after` should not be allowed to throw | 完了<br/>`forward_list::erase_after`に、例外を送出しない旨を参照追加 |
| [1417](https://cplusplus.github.io/LWG/issue1417) | `front`/`back` on a zero-sized array should be undefined | 完了<br/>`array`の`front`/`back`に、長さ0の配列での動作が未定義動作へ改められた旨を参照追加 |
| [1423](https://cplusplus.github.io/LWG/issue1423) | `map` constructor accepting an allocator as single parameter should be explicit | 完了<br/>`map`コンストラクタに、アロケータのみを受け取る版の`explicit`化を参照追加 |
| [1424](https://cplusplus.github.io/LWG/issue1424) | multimap constructor accepting an allocator as a single parameter should be explicit | 完了<br/>`multimap`コンストラクタに、アロケータのみを受け取る版の`explicit`化を参照追加 |
| [1425](https://cplusplus.github.io/LWG/issue1425) | `set` constructor accepting an allocator as a single parameter should be explicit | 完了<br/>`set`コンストラクタに、アロケータのみを受け取る版の`explicit`化を参照追加 |
| [1426](https://cplusplus.github.io/LWG/issue1426) | multi`set` constructor accepting an allocator as a single parameter should be explicit | 完了<br/>`multiset`コンストラクタに、アロケータのみを受け取る版の`explicit`化を参照追加 |
| [1427](https://cplusplus.github.io/LWG/issue1427) | `unordered_map` constructor accepting an allocator as a single parameter should be explicit | 完了<br/>`unordered_map`コンストラクタに、アロケータのみを受け取る版の`explicit`化を参照追加 |
| [1428](https://cplusplus.github.io/LWG/issue1428) | `unordered_multimap` constructor accepting an allocator as a single parameter should be explicit | 完了<br/>`unordered_multimap`コンストラクタに、アロケータのみを受け取る版の`explicit`化を参照追加 |
| [1429](https://cplusplus.github.io/LWG/issue1429) | `unordered_set` constructor accepting an allocator as a single parameter should be explicit | 完了<br/>`unordered_set`コンストラクタに、アロケータのみを受け取る版の`explicit`化を参照追加 |
| [1430](https://cplusplus.github.io/LWG/issue1430) | `unordered_multiset` constructor accepting an allocator as a single parameter should be explicit | 完了<br/>`unordered_multiset`コンストラクタに、アロケータのみを受け取る版の`explicit`化を参照追加 |
| [1431](https://cplusplus.github.io/LWG/issue1431) | `is_permutation` must be more restrictive | 完了<br/>`is_permutation`に、値型と比較関数に関する要件追加を参照追加 |
| [1441](https://cplusplus.github.io/LWG/issue1441) | Floating-point test functions are incorrectly specified | 完了<br/>浮動小数点数の比較関数6ページに、オーバーロードとして規定された旨を参照追加 |

