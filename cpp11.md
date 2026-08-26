# C++11の対応状況

本Webサイトが提供する、言語機能およびライブラリリファレンスの、C++11への対応状況です。

C++11の変更履歴であるEditor's Reportごとに、適用された提案文書・Core Issue・Library Issueを列挙しています。

- 提案文書は、各Editor's Reportの本文に現れるWG21文書番号から、Working DraftとEditor's Report自身を除いたものです。
- IssueはCWG/LWGのIssue一覧でStatusが`C++11`のものを対象とし、各Editor's Reportの本文に番号が現れるものを割り当てています。どのEditor's Reportにも現れなかったものは末尾にまとめています。
- 対応状況欄の「完了」は、その文書番号／Issue番号が本Webサイトのリファレンス内で参照されていることを機械的に判定した初期値です。実際に内容が反映されているかは、各項目を確認する際にあわせて検証してください。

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
| [N2008](#n2008) | 9 | 2 | 1 |
| [N2133](#n2133) | 6 | 1 | 0 |
| [N2283](#n2283) | 20 | 2 | 1 |
| [N2314](#n2314) | 0 | 0 | 0 |
| [N2370](#n2370) | 20 | 0 | 0 |
| [N2462](#n2462) | 16 | 0 | 0 |
| [N2522](#n2522) | 0 | 0 | 0 |
| [N2589](#n2589) | 15 | 1 | 1 |
| [N2607](#n2607) | 0 | 0 | 0 |
| [N2692](#n2692) | 18 | 2 | 0 |
| [N2724](#n2724) | 1 | 0 | 0 |
| [N2799](#n2799) | 36 | 3 | 3 |
| [N2858](#n2858) | 13 | 2 | 12 |
| [N2915](#n2915) | 0 | 7 | 0 |
| [N2961](#n2961) | 8 | 15 | 47 |
| [N3001](#n3001) | 12 | 5 | 29 |
| [N3036](#n3036) | 2 | 0 | 0 |
| [N3091](#n3091) | 29 | 48 | 118 |
| [N3127](#n3127) | 7 | 25 | 4 |
| [N3226](#n3226) | 35 | 53 | 44 |
| [N3243](#n3243) | 3 | 0 | 0 |
| [N3292](#n3292) | 22 | 21 | 36 |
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

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [2008](https://cplusplus.github.io/LWG/issue2008) | Conflicting Error Conditions for `packaged_task::operator()` |  |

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

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [2007](https://cplusplus.github.io/LWG/issue2007) | Incorrect specification of return value for `map<>::at()` |  |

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
| [676](https://cplusplus.github.io/CWG/issues/676.html) | `static_assert`-declarations and general requirements for declarations |  |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [676](https://cplusplus.github.io/LWG/issue676) | Moving the unordered containers |  |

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
| [659](https://cplusplus.github.io/LWG/issue659) | istreambuf_iterator should have an `operator->()` |  |
| [671](https://cplusplus.github.io/LWG/issue671) | precision of hexfloat |  |
| [688](https://cplusplus.github.io/LWG/issue688) | `reference_wrapper`, cref unsafe, allow binding to rvalues |  |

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
| [758](https://cplusplus.github.io/CWG/issues/758.html) | Missing cases of declarations that are not definitions |  |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [149](https://cplusplus.github.io/LWG/issue149) | Insert should return iterator to first element inserted |  |
| [556](https://cplusplus.github.io/LWG/issue556) | Is Compare a BinaryPredicate? |  |
| [564](https://cplusplus.github.io/LWG/issue564) | `stringbuf` seekpos underspecified |  |
| [752](https://cplusplus.github.io/LWG/issue752) | Allocator complexity requirement |  |
| [753](https://cplusplus.github.io/LWG/issue753) | Move constructor in draft |  |
| [758](https://cplusplus.github.io/LWG/issue758) | `shared_ptr` and `nullptr` |  |
| [821](https://cplusplus.github.io/LWG/issue821) | Minor cleanup : `unique_ptr` |  |
| [857](https://cplusplus.github.io/LWG/issue857) | `condition_variable::time_wait` return bool error prone |  |
| [866](https://cplusplus.github.io/LWG/issue866) | Qualification of placement new-expressions |  |
| [894](https://cplusplus.github.io/LWG/issue894) | longjmp and destructors |  |
| [2001](https://cplusplus.github.io/LWG/issue2001) | Class template `basic_regex` uses non existent `string_type` |  |
| [2004](https://cplusplus.github.io/LWG/issue2004) | `duration::operator*` has template parameters in funny order |  |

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
| [898](https://cplusplus.github.io/CWG/issues/898.html) | Declarations in `constexpr` functions |  |
| [938](https://cplusplus.github.io/CWG/issues/938.html) | Initializer lists and array new |  |
| [948](https://cplusplus.github.io/CWG/issues/948.html) | `constexpr` in conditions |  |
| [981](https://cplusplus.github.io/CWG/issues/981.html) | Constexpr constructor templates and literal types |  |
| [993](https://cplusplus.github.io/CWG/issues/993.html) | Freedom to perform instantiation at the end of the translation unit |  |
| [994](https://cplusplus.github.io/CWG/issues/994.html) | braced-init-list as a default argument |  |
| [997](https://cplusplus.github.io/CWG/issues/997.html) | Argument-dependent lookup and dependent function template parameter types |  |
| [1006](https://cplusplus.github.io/CWG/issues/1006.html) | `std::nullptr_t` as a non-type template parameter |  |
| [1037](https://cplusplus.github.io/CWG/issues/1037.html) | Requirements for operands of delete-expressions and deallocation functions |  |
| [1044](https://cplusplus.github.io/CWG/issues/1044.html) | Point of declaration for an alias-declaration |  |
| [1065](https://cplusplus.github.io/CWG/issues/1065.html) | [[hiding]] with [[override]] |  |
| [1066](https://cplusplus.github.io/CWG/issues/1066.html) | When is a copy/move assignment operator implicitly defined? |  |
| [1070](https://cplusplus.github.io/CWG/issues/1070.html) | Missing initializer clauses in aggregate initialization |  |
| [1073](https://cplusplus.github.io/CWG/issues/1073.html) | Merging dynamic-exception-specifications and `noexcept`-specifications |  |
| [1103](https://cplusplus.github.io/CWG/issues/1103.html) | Reversion of phase 1 and 2 transformations in raw string literals |  |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [711](https://cplusplus.github.io/LWG/issue711) | Contradiction in empty `shared_ptr` |  |
| [716](https://cplusplus.github.io/LWG/issue716) | Production in [re.grammar] not actually modified |  |
| [765](https://cplusplus.github.io/LWG/issue765) | More on iterator validity |  |
| [810](https://cplusplus.github.io/LWG/issue810) | Missing traits dependencies in operational semantics of extended manipulators |  |
| [853](https://cplusplus.github.io/LWG/issue853) | `to_string` needs updating with zero and one | 完了 |
| [869](https://cplusplus.github.io/LWG/issue869) | Bucket (local) iterators and iterating past end |  |
| [878](https://cplusplus.github.io/LWG/issue878) | `forward_list` preconditions |  |
| [888](https://cplusplus.github.io/LWG/issue888) | `this_thread::yield` too strong |  |
| [890](https://cplusplus.github.io/LWG/issue890) | Improving `<system_error>` initialization |  |
| [898](https://cplusplus.github.io/LWG/issue898) | Small contradiction in n2723 to forward to committee |  |
| [899](https://cplusplus.github.io/LWG/issue899) | Adjusting `shared_ptr` for `nullptr_t` |  |
| [904](https://cplusplus.github.io/LWG/issue904) | `result_of` argument types |  |
| [907](https://cplusplus.github.io/LWG/issue907) | Bitset's immutable element retrieval is inconsistently defined |  |
| [909](https://cplusplus.github.io/LWG/issue909) | `regex_token_iterator` should use `initializer_list` |  |
| [922](https://cplusplus.github.io/LWG/issue922) | §[func.bind.place] Number of placeholders |  |
| [925](https://cplusplus.github.io/LWG/issue925) | `shared_ptr`'s explicit conversion from `unique_ptr` |  |
| [931](https://cplusplus.github.io/LWG/issue931) | type trait `extent<T, I>` |  |
| [938](https://cplusplus.github.io/LWG/issue938) | `default_delete<T[]>`::`operator()` should only accept T* |  |
| [943](https://cplusplus.github.io/LWG/issue943) | `ssize_t` undefined |  |
| [948](https://cplusplus.github.io/LWG/issue948) | `ratio` arithmetic tweak |  |
| [949](https://cplusplus.github.io/LWG/issue949) | `owner_less` |  |
| [965](https://cplusplus.github.io/LWG/issue965) | Various threading bugs #15 |  |
| [975](https://cplusplus.github.io/LWG/issue975) | `is_convertible` cannot be instantiated for non-convertible types | 完了 |
| [981](https://cplusplus.github.io/LWG/issue981) | Unordered container requirements should add `initializer_list` support |  |
| [982](https://cplusplus.github.io/LWG/issue982) | Wrong complexity for `initializer_list` assignment in Table 85 |  |
| [984](https://cplusplus.github.io/LWG/issue984) | Does `<cinttypes>` have macro guards? |  |
| [986](https://cplusplus.github.io/LWG/issue986) | Generic `try_lock` contradiction |  |
| [990](https://cplusplus.github.io/LWG/issue990) | `monotonic_clock::is_monotonic` must be true |  |
| [991](https://cplusplus.github.io/LWG/issue991) | Provide allocator for `wstring_convert` |  |
| [993](https://cplusplus.github.io/LWG/issue993) | _Exit needs better specification |  |
| [994](https://cplusplus.github.io/LWG/issue994) | `quick_exit` should terminate well-defined |  |
| [997](https://cplusplus.github.io/LWG/issue997) | "Effects: Equivalent to" is underspecified |  |
| [998](https://cplusplus.github.io/LWG/issue998) | Smart pointer referencing its owner |  |
| [1006](https://cplusplus.github.io/LWG/issue1006) | operator delete in garbage collected implementation |  |
| [1014](https://cplusplus.github.io/LWG/issue1014) | `basic_regex` should be created/assigned from initializer lists |  |
| [1021](https://cplusplus.github.io/LWG/issue1021) | Allow `nullptr_t` assignments to `unique_ptr` |  |
| [1037](https://cplusplus.github.io/LWG/issue1037) | Unclear status of `match_results` as library container |  |
| [1038](https://cplusplus.github.io/LWG/issue1038) | Sequence requirement table needs to reference several new containers |  |
| [1039](https://cplusplus.github.io/LWG/issue1039) | Sequence container `back` function should also support `const_iterator` |  |
| [1040](https://cplusplus.github.io/LWG/issue1040) | Clarify possible sameness of associative container's iterator and `const_iterator` |  |
| [1044](https://cplusplus.github.io/LWG/issue1044) | Empty tag types should be `constexpr` literals |  |
| [1045](https://cplusplus.github.io/LWG/issue1045) | Remove unnecessary preconditions from `unique_lock` constructor |  |
| [1065](https://cplusplus.github.io/LWG/issue1065) | Allow inline namespaces within namespace std for implementations |  |
| [1066](https://cplusplus.github.io/LWG/issue1066) | Use [[noreturn]] attribute in the library |  |
| [1070](https://cplusplus.github.io/LWG/issue1070) | Ambiguous move overloads in function |  |
| [1073](https://cplusplus.github.io/LWG/issue1073) | Declaration of `allocator_arg` should be `constexpr` |  |
| [1103](https://cplusplus.github.io/LWG/issue1103) | `system_error` constructor postcondition overly strict |  |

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
| [696](https://cplusplus.github.io/CWG/issues/696.html) | Use of block-scope constants in local classes |  |
| [838](https://cplusplus.github.io/CWG/issues/838.html) | Use of this in a brace-or-equal-initializer |  |
| [1004](https://cplusplus.github.io/CWG/issues/1004.html) | Injected-class-names as arguments for template template parameters |  |
| [1012](https://cplusplus.github.io/CWG/issues/1012.html) | Undeprecating static |  |
| [1178](https://cplusplus.github.io/CWG/issues/1178.html) | Deduction failure matching placement new |  |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [419](https://cplusplus.github.io/LWG/issue419) | `istream` extractors not setting failbit if eofbit is already set |  |
| [430](https://cplusplus.github.io/LWG/issue430) | `valarray` subset operations |  |
| [498](https://cplusplus.github.io/LWG/issue498) | Requirements for `partition()` and `stable_partition()` too strong |  |
| [565](https://cplusplus.github.io/LWG/issue565) | xsputn inefficient |  |
| [630](https://cplusplus.github.io/LWG/issue630) | arrays of `valarray` | 完了 |
| [696](https://cplusplus.github.io/LWG/issue696) | `istream::operator>>`(int&) broken |  |
| [704](https://cplusplus.github.io/LWG/issue704) | MoveAssignable requirement for container value type overly strict |  |
| [723](https://cplusplus.github.io/LWG/issue723) | `basic_regex` should be moveable |  |
| [788](https://cplusplus.github.io/LWG/issue788) | Ambiguity in [istream.iterator] |  |
| [835](https://cplusplus.github.io/LWG/issue835) | Tying two streams together (correction to DR 581) | 完了 |
| [838](https://cplusplus.github.io/LWG/issue838) | Can an end-of-stream iterator become a non-end-of-stream one? |  |
| [847](https://cplusplus.github.io/LWG/issue847) | `string` exception safety guarantees |  |
| [854](https://cplusplus.github.io/LWG/issue854) | `default_delete` converting constructor underspecified |  |
| [859](https://cplusplus.github.io/LWG/issue859) | Monotonic Clock is Conditionally Supported? |  |
| [861](https://cplusplus.github.io/LWG/issue861) | Incomplete specification of EqualityComparable for `std::forward_list` | 完了 |
| [865](https://cplusplus.github.io/LWG/issue865) | More algorithms that throw away information | 完了 |
| [876](https://cplusplus.github.io/LWG/issue876) | `basic_string` access operations should give stronger guarantees |  |
| [881](https://cplusplus.github.io/LWG/issue881) | `shared_ptr` conversion issue |  |
| [883](https://cplusplus.github.io/LWG/issue883) | `swap` circular definition |  |
| [886](https://cplusplus.github.io/LWG/issue886) | `tuple` construction |  |
| [896](https://cplusplus.github.io/LWG/issue896) | Library thread safety issue |  |
| [920](https://cplusplus.github.io/LWG/issue920) | Ref-qualification support in the library |  |
| [921](https://cplusplus.github.io/LWG/issue921) | Rational Arithmetic should use template aliases |  |
| [929](https://cplusplus.github.io/LWG/issue929) | Thread constructor |  |
| [934](https://cplusplus.github.io/LWG/issue934) | `duration` is missing `operator%` |  |
| [1004](https://cplusplus.github.io/LWG/issue1004) | Clarify "throws an exception" |  |
| [1012](https://cplusplus.github.io/LWG/issue1012) | `reverse_iterator` default ctor should value initialize |  |
| [1019](https://cplusplus.github.io/LWG/issue1019) | Make `integral_constant` objects useable in integral-constant-expressions |  |
| [1178](https://cplusplus.github.io/LWG/issue1178) | Header dependencies |  |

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
| [860](https://cplusplus.github.io/CWG/issues/860.html) | Explicit qualification of `constexpr` member functions |  |
| [1011](https://cplusplus.github.io/CWG/issues/1011.html) | Standard conversions that cannot be inverted |  |
| [1030](https://cplusplus.github.io/CWG/issues/1030.html) | Evaluation order in initializer-lists used in aggregate initialization | 完了 |
| [1033](https://cplusplus.github.io/CWG/issues/1033.html) | Restrictions on alignment attributes |  |
| [1034](https://cplusplus.github.io/CWG/issues/1034.html) | Attributes for return statements in lambdas |  |
| [1071](https://cplusplus.github.io/CWG/issues/1071.html) | Literal class types and trivial default constructors |  |
| [1079](https://cplusplus.github.io/CWG/issues/1079.html) | Overload resolution involving aggregate initialization |  |
| [1094](https://cplusplus.github.io/CWG/issues/1094.html) | Converting floating-point values to scoped enumeration types |  |
| [1095](https://cplusplus.github.io/CWG/issues/1095.html) | List-initialization of references |  |
| [1098](https://cplusplus.github.io/CWG/issues/1098.html) | Pointer conversions in constant expressions |  |
| [1100](https://cplusplus.github.io/CWG/issues/1100.html) | `constexpr` conversion functions and non-type template arguments |  |
| [1104](https://cplusplus.github.io/CWG/issues/1104.html) | Global-scope template arguments vs the <: digraph |  |
| [1113](https://cplusplus.github.io/CWG/issues/1113.html) | Linkage of namespace member of unnamed namespace | 完了 |
| [1114](https://cplusplus.github.io/CWG/issues/1114.html) | Incorrect use of placement new in example |  |
| [1123](https://cplusplus.github.io/CWG/issues/1123.html) | Destructors should be `noexcept` by default |  |
| [1126](https://cplusplus.github.io/CWG/issues/1126.html) | `constexpr` functions in const initializers |  |
| [1130](https://cplusplus.github.io/CWG/issues/1130.html) | Function parameter type adjustments and `decltype` |  |
| [1131](https://cplusplus.github.io/CWG/issues/1131.html) | Template aliases in elaborated-type-specifiers |  |
| [1133](https://cplusplus.github.io/CWG/issues/1133.html) | Keywords vs attributes for control of hiding and overriding | 完了 |
| [1134](https://cplusplus.github.io/CWG/issues/1134.html) | When is an explicitly-defaulted function defined? |  |
| [1135](https://cplusplus.github.io/CWG/issues/1135.html) | Explicitly-defaulted non-public special member functions |  |
| [1136](https://cplusplus.github.io/CWG/issues/1136.html) | Explicitly-defaulted explicit constructors |  |
| [1137](https://cplusplus.github.io/CWG/issues/1137.html) | Explicitly-defaulted virtual special member functions |  |
| [1138](https://cplusplus.github.io/CWG/issues/1138.html) | Rvalue-ness check for rvalue reference binding is wrong |  |
| [1144](https://cplusplus.github.io/CWG/issues/1144.html) | Remove access declarations |  |
| [1152](https://cplusplus.github.io/CWG/issues/1152.html) | Rules for determining existence of implicit conversion sequence |  |
| [1158](https://cplusplus.github.io/CWG/issues/1158.html) | Recursive instantiation via alias template |  |
| [1159](https://cplusplus.github.io/CWG/issues/1159.html) | Class and enumeration definitions in template aliases |  |
| [1170](https://cplusplus.github.io/CWG/issues/1170.html) | Access checking during template argument deduction |  |
| [1177](https://cplusplus.github.io/CWG/issues/1177.html) | Intra-thread dependency-ordered-before |  |
| [1180](https://cplusplus.github.io/CWG/issues/1180.html) | Over-aligned class types |  |
| [1182](https://cplusplus.github.io/CWG/issues/1182.html) | Incorrect description of pack expansion syntax |  |
| [1189](https://cplusplus.github.io/CWG/issues/1189.html) | Address of distinct base class subobjects |  |
| [1192](https://cplusplus.github.io/CWG/issues/1192.html) | Inadvertent change to ODR and templates |  |
| [1193](https://cplusplus.github.io/CWG/issues/1193.html) | Use of address-constant pointers in constant expressions |  |
| [1194](https://cplusplus.github.io/CWG/issues/1194.html) | Constexpr references |  |
| [1195](https://cplusplus.github.io/CWG/issues/1195.html) | References to non-literal types in `constexpr` functions |  |
| [1197](https://cplusplus.github.io/CWG/issues/1197.html) | Constexpr arrays |  |
| [1199](https://cplusplus.github.io/CWG/issues/1199.html) | Deleted `constexpr` functions |  |
| [1204](https://cplusplus.github.io/CWG/issues/1204.html) | Specifiers in a for-range-declaration |  |
| [1208](https://cplusplus.github.io/CWG/issues/1208.html) | Explicit `noexcept` in defaulted definition |  |
| [1216](https://cplusplus.github.io/CWG/issues/1216.html) | Exceptions “allowed” by a `noexcept`-specification |  |
| [1218](https://cplusplus.github.io/CWG/issues/1218.html) | What is the “currently-handled exception” in a multi-threaded program? |  |
| [1220](https://cplusplus.github.io/CWG/issues/1220.html) | Looking up conversion-type-ids |  |
| [1231](https://cplusplus.github.io/CWG/issues/1231.html) | Variadic templates requiring an empty pack expansion |  |
| [1237](https://cplusplus.github.io/CWG/issues/1237.html) | Deprecated implicit copy assignment in example |  |
| [1241](https://cplusplus.github.io/CWG/issues/1241.html) | Which members does a destructor destroy? |  |
| [1245](https://cplusplus.github.io/CWG/issues/1245.html) | Matching declarations involving `decltype` |  |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [296](https://cplusplus.github.io/LWG/issue296) | Missing descriptions and requirements of `pair` operators |  |
| [427](https://cplusplus.github.io/LWG/issue427) | Stage 2 and rationale of DR 221 |  |
| [471](https://cplusplus.github.io/LWG/issue471) | result of `what()` implementation-defined |  |
| [473](https://cplusplus.github.io/LWG/issue473) | underspecified ctype calls |  |
| [539](https://cplusplus.github.io/LWG/issue539) | `partial_sum` and `adjacent_difference` should mention requirements |  |
| [724](https://cplusplus.github.io/LWG/issue724) | DefaultConstructible is not defined |  |
| [727](https://cplusplus.github.io/LWG/issue727) | `regex_replace()` doesn't accept `basic_strings` with custom traits and allocators |  |
| [774](https://cplusplus.github.io/LWG/issue774) | Member `swap` undefined for most containers |  |
| [780](https://cplusplus.github.io/LWG/issue780) | `std::merge()` specification incorrect/insufficient |  |
| [811](https://cplusplus.github.io/LWG/issue811) | `pair` of pointers no longer works with literal `0` |  |
| [817](https://cplusplus.github.io/LWG/issue817) | `bind` needs to be moved |  |
| [819](https://cplusplus.github.io/LWG/issue819) | `rethrow_if_nested` |  |
| [836](https://cplusplus.github.io/LWG/issue836) | Effects of `money_base::space` and `money_base::none` on `money_get` |  |
| [860](https://cplusplus.github.io/LWG/issue860) | Floating-Point State |  |
| [870](https://cplusplus.github.io/LWG/issue870) | Do unordered containers not support function pointers for predicate/hasher? |  |
| [871](https://cplusplus.github.io/LWG/issue871) | Iota's requirements on T are too strong |  |
| [872](https://cplusplus.github.io/LWG/issue872) | `move_iterator::operator[]` has wrong return type |  |
| [885](https://cplusplus.github.io/LWG/issue885) | `pair` assignment |  |
| [891](https://cplusplus.github.io/LWG/issue891) | `std::thread`, `std::call_once` issue |  |
| [893](https://cplusplus.github.io/LWG/issue893) | `std::mutex` issue |  |
| [900](https://cplusplus.github.io/LWG/issue900) | Stream move-assignment |  |
| [911](https://cplusplus.github.io/LWG/issue911) | I/O streams and move/swap semantic |  |
| [939](https://cplusplus.github.io/LWG/issue939) | Problem with `std::identity` and reference-to-temporaries |  |
| [951](https://cplusplus.github.io/LWG/issue951) | Various threading bugs #1 |  |
| [954](https://cplusplus.github.io/LWG/issue954) | Various threading bugs #4 |  |
| [956](https://cplusplus.github.io/LWG/issue956) | Various threading bugs #6 |  |
| [957](https://cplusplus.github.io/LWG/issue957) | Various threading bugs #7 |  |
| [960](https://cplusplus.github.io/LWG/issue960) | Various threading bugs #10 |  |
| [962](https://cplusplus.github.io/LWG/issue962) | Various threading bugs #12 |  |
| [963](https://cplusplus.github.io/LWG/issue963) | Various threading bugs #13 |  |
| [967](https://cplusplus.github.io/LWG/issue967) | Various threading bugs #17 |  |
| [968](https://cplusplus.github.io/LWG/issue968) | Various threading bugs #18 |  |
| [970](https://cplusplus.github.io/LWG/issue970) | addressof overload unneeded |  |
| [974](https://cplusplus.github.io/LWG/issue974) | `duration<double>` should not implicitly convert to `duration<int>` |  |
| [978](https://cplusplus.github.io/LWG/issue978) | Hashing smart pointers |  |
| [987](https://cplusplus.github.io/LWG/issue987) | `reference_wrapper` and function types |  |
| [999](https://cplusplus.github.io/LWG/issue999) | Taking the address of a function |  |
| [1011](https://cplusplus.github.io/LWG/issue1011) | next/prev wrong iterator type |  |
| [1030](https://cplusplus.github.io/LWG/issue1030) | Missing requirements for smart-pointer safety API | 完了 |
| [1033](https://cplusplus.github.io/LWG/issue1033) | `thread::join()` effects? |  |
| [1034](https://cplusplus.github.io/LWG/issue1034) | Clarify generality of Container Requirement tables |  |
| [1071](https://cplusplus.github.io/LWG/issue1071) | `is_bind_expression` should derive from `integral_constant<bool>` |  |
| [1079](https://cplusplus.github.io/LWG/issue1079) | UK-265: RandomAccessIterator's `operator-` has nonsensical effects clause |  |
| [1089](https://cplusplus.github.io/LWG/issue1089) | Unify "Throws: Nothing." specifications |  |
| [1094](https://cplusplus.github.io/LWG/issue1094) | Replace "unspecified-bool-type" by "explicit operator `bool()` const" in I/O library |  |
| [1095](https://cplusplus.github.io/LWG/issue1095) | Shared objects and the library wording unclear |  |
| [1097](https://cplusplus.github.io/LWG/issue1097) | #define `__STDCPP_THREADS` |  |
| [1098](https://cplusplus.github.io/LWG/issue1098) | definition of `get_pointer_safety()` |  |
| [1104](https://cplusplus.github.io/LWG/issue1104) | `basic_ios::move` should accept lvalues |  |
| [1108](https://cplusplus.github.io/LWG/issue1108) | thread.req.exception overly constrains implementations |  |
| [1110](https://cplusplus.github.io/LWG/issue1110) | Is `for_each` overconstrained? |  |
| [1113](https://cplusplus.github.io/LWG/issue1113) | `bitset::to_string` could be simplified | 完了 |
| [1114](https://cplusplus.github.io/LWG/issue1114) | Type traits underspecified |  |
| [1123](https://cplusplus.github.io/LWG/issue1123) | No requirement that standard streams be flushed |  |
| [1126](https://cplusplus.github.io/LWG/issue1126) | `istreambuff_iterator::equal` needs a const & parameter |  |
| [1130](https://cplusplus.github.io/LWG/issue1130) | `copy_exception` name misleading |  |
| [1131](https://cplusplus.github.io/LWG/issue1131) | C++0x does not need `alignment_of` |  |
| [1133](https://cplusplus.github.io/LWG/issue1133) | Does N2844 break current specification of `list::splice`? | 完了 |
| [1134](https://cplusplus.github.io/LWG/issue1134) | Redundant specification of `<stdint.h>`, `<fenv.h>`, `<tgmath.h>`, and maybe `<complex.h>` |  |
| [1136](https://cplusplus.github.io/LWG/issue1136) | Incomplete specification of `nested_exception::rethrow_nested()` |  |
| [1137](https://cplusplus.github.io/LWG/issue1137) | Return type of conj and proj |  |
| [1138](https://cplusplus.github.io/LWG/issue1138) | Unusual return value for `operator+` |  |
| [1144](https://cplusplus.github.io/LWG/issue1144) | "thread safe" is undefined |  |
| [1152](https://cplusplus.github.io/LWG/issue1152) | Expressions parsed differently than intended |  |
| [1157](https://cplusplus.github.io/LWG/issue1157) | Local types can now instantiate templates |  |
| [1158](https://cplusplus.github.io/LWG/issue1158) | Encouragement to use monotonic clock |  |
| [1159](https://cplusplus.github.io/LWG/issue1159) | Unclear spec for `resource_deadlock_would_occur` |  |
| [1170](https://cplusplus.github.io/LWG/issue1170) | String char-like types no longer PODs |  |
| [1177](https://cplusplus.github.io/LWG/issue1177) | Improve "diagnostic required" wording |  |
| [1180](https://cplusplus.github.io/LWG/issue1180) | Missing `string_type` member typedef in class `sub_match` |  |
| [1182](https://cplusplus.github.io/LWG/issue1182) | Unfortunate `hash` dependencies |  |
| [1189](https://cplusplus.github.io/LWG/issue1189) | Awkward interface for changing the number of buckets in an unordered associative container |  |
| [1192](https://cplusplus.github.io/LWG/issue1192) | `basic_string` missing definitions for cbegin / cend / crbegin / crend |  |
| [1193](https://cplusplus.github.io/LWG/issue1193) | `default_delete` cannot be instantiated with incomplete types |  |
| [1194](https://cplusplus.github.io/LWG/issue1194) | Unintended `queue` constructor |  |
| [1195](https://cplusplus.github.io/LWG/issue1195) | "Diagnostic required" wording is insufficient to prevent UB |  |
| [1197](https://cplusplus.github.io/LWG/issue1197) | Can unordered containers have `bucket_count()` == 0? |  |
| [1199](https://cplusplus.github.io/LWG/issue1199) | Missing extended copy constructor in container adaptors |  |
| [1204](https://cplusplus.github.io/LWG/issue1204) | Global permission to move |  |
| [1205](https://cplusplus.github.io/LWG/issue1205) | Some algorithms could more clearly document their handling of empty ranges |  |
| [1208](https://cplusplus.github.io/LWG/issue1208) | `valarray` `initializer_list` constructor has incorrect effects |  |
| [1209](https://cplusplus.github.io/LWG/issue1209) | `match_results` should be moveable |  |
| [1216](https://cplusplus.github.io/LWG/issue1216) | LWG 1066 Incomplete? |  |
| [1218](https://cplusplus.github.io/LWG/issue1218) | `mutex` destructor synchronization |  |
| [1220](https://cplusplus.github.io/LWG/issue1220) | What does `condition_variable` wait on? |  |
| [1221](https://cplusplus.github.io/LWG/issue1221) | `condition_variable` wording |  |
| [1222](https://cplusplus.github.io/LWG/issue1222) | `condition_variable` incorrect effects for exception safety |  |
| [1227](https://cplusplus.github.io/LWG/issue1227) | `<bitset>` synopsis overspecified |  |
| [1231](https://cplusplus.github.io/LWG/issue1231) | `weak_ptr` comparisons incompletely resolved |  |
| [1237](https://cplusplus.github.io/LWG/issue1237) | Constrained `error_code`/`error_condition` members |  |
| [1241](https://cplusplus.github.io/LWG/issue1241) | `unique_copy` needs to require EquivalenceRelation |  |
| [1245](https://cplusplus.github.io/LWG/issue1245) | `std::hash<string>` & co |  |
| [1247](https://cplusplus.github.io/LWG/issue1247) | `auto_ptr` is overspecified |  |
| [1250](https://cplusplus.github.io/LWG/issue1250) | `<bitset>` still overspecified |  |
| [1254](https://cplusplus.github.io/LWG/issue1254) | Misleading sentence in `vector<bool>`::flip |  |
| [1255](https://cplusplus.github.io/LWG/issue1255) | `declval` should be added to the library | 完了 |
| [1256](https://cplusplus.github.io/LWG/issue1256) | `weak_ptr` comparison functions should be removed |  |
| [1257](https://cplusplus.github.io/LWG/issue1257) | Header <ios> still contains a `concept_map` |  |
| [1261](https://cplusplus.github.io/LWG/issue1261) | Insufficent overloads for `to_string` / `to_wstring` |  |
| [1262](https://cplusplus.github.io/LWG/issue1262) | `std::less<std::shared_ptr<T>>` is underspecified |  |
| [1264](https://cplusplus.github.io/LWG/issue1264) | `quick_exit` support for freestanding implementations |  |
| [1267](https://cplusplus.github.io/LWG/issue1267) | Incorrect wording for `condition_variable_any::wait_for` |  |
| [1270](https://cplusplus.github.io/LWG/issue1270) | `result_of` should be moved to `<type_traits>` | 完了 |
| [1271](https://cplusplus.github.io/LWG/issue1271) | CR undefined in `duration` operators |  |
| [1276](https://cplusplus.github.io/LWG/issue1276) | forwardlist missing allocator constructors |  |
| [1277](https://cplusplus.github.io/LWG/issue1277) | `std::thread::id` should be trivially copyable |  |
| [1280](https://cplusplus.github.io/LWG/issue1280) | Initialization of stream iterators |  |
| [1284](https://cplusplus.github.io/LWG/issue1284) | `vector<bool>` `initializer_list` constructor missing an allocator argument |  |
| [1285](https://cplusplus.github.io/LWG/issue1285) | `allocator_traits` call to new |  |
| [1286](https://cplusplus.github.io/LWG/issue1286) | `allocator_traits::select_on_container_copy_construction` type-o |  |
| [1287](https://cplusplus.github.io/LWG/issue1287) | `std::function` requires CopyConstructible target object |  |
| [1288](https://cplusplus.github.io/LWG/issue1288) | `std::function` assignment from rvalues |  |
| [1298](https://cplusplus.github.io/LWG/issue1298) | Missing specialization of `ctype_byname<char>` |  |
| [1299](https://cplusplus.github.io/LWG/issue1299) | Confusing typo in specification for `get_time` |  |
| [1303](https://cplusplus.github.io/LWG/issue1303) | `shared_ptr`, `unique_ptr`, and rvalue references v2 |  |
| [1306](https://cplusplus.github.io/LWG/issue1306) | pointer and `const_pointer` for `<array>` |  |
| [1309](https://cplusplus.github.io/LWG/issue1309) | Missing expressions for Move/CopyConstructible |  |
| [1312](https://cplusplus.github.io/LWG/issue1312) | `vector::data` no longer returns a raw pointer |  |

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
| [1187](https://cplusplus.github.io/CWG/issues/1187.html) | Problems in initialization example |  |
| [1206](https://cplusplus.github.io/CWG/issues/1206.html) | Defining opaque enumeration members of class templates |  |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [1187](https://cplusplus.github.io/LWG/issue1187) | `std::decay` |  |
| [1206](https://cplusplus.github.io/LWG/issue1206) | Incorrect requires for `move_backward` and `copy_backward` |  |
| [1278](https://cplusplus.github.io/LWG/issue1278) | Inconsistent return values for `forward_list::insert_after` |  |
| [2019](https://cplusplus.github.io/LWG/issue2019) | isblank not supported by `std::locale` |  |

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
| [1171](https://cplusplus.github.io/CWG/issues/1171.html) | Partial stack unwinding with `noexcept` violation |  |
| [1173](https://cplusplus.github.io/CWG/issues/1173.html) | Unclear specification of effects of signal handling |  |
| [1181](https://cplusplus.github.io/CWG/issues/1181.html) | What is a “built-in type?” |  |
| [1183](https://cplusplus.github.io/CWG/issues/1183.html) | Expansion of parameter packs in declarators |  |
| [1191](https://cplusplus.github.io/CWG/issues/1191.html) | Deleted subobject destructors and implicitly-defined constructors |  |
| [1198](https://cplusplus.github.io/CWG/issues/1198.html) | Literal types and copy constructors |  |
| [1207](https://cplusplus.github.io/CWG/issues/1207.html) | Type of class member in trailing-return-type |  |
| [1234](https://cplusplus.github.io/CWG/issues/1234.html) | abstract-declarator does not permit ... after ptr-operator |  |
| [1240](https://cplusplus.github.io/CWG/issues/1240.html) | `constexpr` defaulted constructors |  |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [868](https://cplusplus.github.io/LWG/issue868) | Default construction and value-initialization |  |
| [1118](https://cplusplus.github.io/LWG/issue1118) | `tuple` query APIs do not support cv-qualification |  |
| [1171](https://cplusplus.github.io/LWG/issue1171) | `duration` types should be literal |  |
| [1181](https://cplusplus.github.io/LWG/issue1181) | Invalid `sub_match` comparison operators |  |
| [1183](https://cplusplus.github.io/LWG/issue1183) | `basic_ios::set_rdbuf` may break class invariants |  |
| [1191](https://cplusplus.github.io/LWG/issue1191) | `tuple` `get` API should respect rvalues |  |
| [1198](https://cplusplus.github.io/LWG/issue1198) | Container adaptor `swap`: member or non-member? |  |
| [1207](https://cplusplus.github.io/LWG/issue1207) | Underspecified `std::list` operations? |  |
| [1234](https://cplusplus.github.io/LWG/issue1234) | "Do the right thing" and NULL |  |
| [1240](https://cplusplus.github.io/LWG/issue1240) | Deleted comparison functions of `std::function` not needed |  |
| [1249](https://cplusplus.github.io/LWG/issue1249) | `basic_ios` default ctor |  |
| [1292](https://cplusplus.github.io/LWG/issue1292) | `std::function` should support all callable types |  |
| [1294](https://cplusplus.github.io/LWG/issue1294) | Difference between callable wrapper and forwarding call wrapper unclear |  |
| [1295](https://cplusplus.github.io/LWG/issue1295) | Contradictory call wrapper requirements |  |
| [1316](https://cplusplus.github.io/LWG/issue1316) | `scoped_allocator_adaptor` `operator==` has no definition |  |
| [1319](https://cplusplus.github.io/LWG/issue1319) | Containers should require an iterator that is at least a Forward Iterator |  |
| [1323](https://cplusplus.github.io/LWG/issue1323) | `basic_string::replace` should use `const_iterator` |  |
| [1325](https://cplusplus.github.io/LWG/issue1325) | `bitset` |  |
| [1333](https://cplusplus.github.io/LWG/issue1333) | Missing forwarding during `std::function` invocation |  |
| [1334](https://cplusplus.github.io/LWG/issue1334) | Insert iterators are broken for some proxy containers compared to C++03 |  |
| [1335](https://cplusplus.github.io/LWG/issue1335) | Insufficient requirements for `tuple::operator<`() |  |
| [1337](https://cplusplus.github.io/LWG/issue1337) | Swapped arguments in `regex_traits::isctype` |  |
| [1338](https://cplusplus.github.io/LWG/issue1338) | LWG 1205 incorrectly applied |  |
| [1339](https://cplusplus.github.io/LWG/issue1339) | `uninitialized_fill_n` should return the end of its range |  |
| [1340](https://cplusplus.github.io/LWG/issue1340) | Why does `forward_list::resize` take the object to be copied by value? |  |
| [1354](https://cplusplus.github.io/LWG/issue1354) | The definition of deadlock excludes cases involving a single thread |  |
| [1362](https://cplusplus.github.io/LWG/issue1362) | Description of binding to rvalue-references should use the new 'xvalue' vocabulary |  |
| [1368](https://cplusplus.github.io/LWG/issue1368) | Thread safety of `std::uncaught_exception()` |  |
| [1370](https://cplusplus.github.io/LWG/issue1370) | `throw_with_nested` should not use perfect forwarding |  |
| [1404](https://cplusplus.github.io/LWG/issue1404) | `pointer_traits` should have a `size_type` member |  |
| [1414](https://cplusplus.github.io/LWG/issue1414) | Fixing remaining dead links to `POS_T` and `OFF_T` |  |
| [1432](https://cplusplus.github.io/LWG/issue1432) | `random_shuffle` signatures are inconsistent |  |
| [1435](https://cplusplus.github.io/LWG/issue1435) | Unclear returns specifications for C99 complex number functions |  |
| [1436](https://cplusplus.github.io/LWG/issue1436) | Random number engine constructor concerns |  |
| [1437](https://cplusplus.github.io/LWG/issue1437) | Mersenne twister meaningless for word sizes less than two |  |
| [1439](https://cplusplus.github.io/LWG/issue1439) | Return from `densities()` functions? |  |
| [1440](https://cplusplus.github.io/LWG/issue1440) | Incorrect specification for `piecewise_linear_distribution` |  |
| [1449](https://cplusplus.github.io/LWG/issue1449) | Incomplete specification of header <cinttypes> |  |
| [1516](https://cplusplus.github.io/LWG/issue1516) | No specification for which header contains `auto_ptr` |  |
| [1517](https://cplusplus.github.io/LWG/issue1517) | `default_delete`'s default constructor should be trivial |  |
| [1518](https://cplusplus.github.io/LWG/issue1518) | Waiting for deferred functions |  |
| [1519](https://cplusplus.github.io/LWG/issue1519) | `bucketsize()` const only for unordered set |  |
| [1520](https://cplusplus.github.io/LWG/issue1520) | INVOKE on member data pointer with too many arguments |  |
| [1522](https://cplusplus.github.io/LWG/issue1522) | conj specification is now nonsense |  |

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
| [1215](https://cplusplus.github.io/CWG/issues/1215.html) | Definition of POD struct |  |

### Library Issue

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|---|---|---|
| [1215](https://cplusplus.github.io/LWG/issue1215) | `list::merge` with unequal allocators |  |
| [1252](https://cplusplus.github.io/LWG/issue1252) | `wbuffer_convert::state_type` inconsistency |  |
| [1253](https://cplusplus.github.io/LWG/issue1253) | invalidation of iterators and `emplace` vs. `insert` inconsistence in assoc. containers |  |
| [1279](https://cplusplus.github.io/LWG/issue1279) | forbid [u\|bi]`nary_function` specialization |  |
| [1310](https://cplusplus.github.io/LWG/issue1310) | `forward_list` `splice_after` from lvalues |  |
| [1332](https://cplusplus.github.io/LWG/issue1332) | Let Hash objects throw! |  |
| [1349](https://cplusplus.github.io/LWG/issue1349) | `swap` should not throw |  |
| [1385](https://cplusplus.github.io/LWG/issue1385) | `tuple_cat` should be a single variadic signature |  |
| [1401](https://cplusplus.github.io/LWG/issue1401) | Provide support for `unique_ptr<T>` == `nullptr` |  |
| [1408](https://cplusplus.github.io/LWG/issue1408) | Allow recycling of pointers after `undeclare_no_pointers` |  |
| [1418](https://cplusplus.github.io/LWG/issue1418) | Effects of `resize(size())` on a `deque` |  |
| [1420](https://cplusplus.github.io/LWG/issue1420) | Effects of `resize(size())` on a `list` |  |
| [1438](https://cplusplus.github.io/LWG/issue1438) | No definition for `base()` |  |
| [1448](https://cplusplus.github.io/LWG/issue1448) | Concerns about `basic_stringbuf::str`(`basic_string`) postconditions |  |
| [1474](https://cplusplus.github.io/LWG/issue1474) | weak compare-and-exchange confusion |  |
| [1478](https://cplusplus.github.io/LWG/issue1478) | Clarify race conditions in atomics initialization |  |
| [1479](https://cplusplus.github.io/LWG/issue1479) | Fence functions should be extern "C" | 完了 |
| [1480](https://cplusplus.github.io/LWG/issue1480) | Atomic fences don't have synchronizes with relation |  |
| [1487](https://cplusplus.github.io/LWG/issue1487) | Clock related operations exception specifications conflict |  |
| [1494](https://cplusplus.github.io/LWG/issue1494) | Term "are serialized" not defined |  |
| [1497](https://cplusplus.github.io/LWG/issue1497) | `lock()` postcondition can not be generally achieved |  |
| [1514](https://cplusplus.github.io/LWG/issue1514) | `packaged_task` constructors need review |  |
| [1524](https://cplusplus.github.io/LWG/issue1524) | Allocation functions are missing happens-before requirements and guarantees |  |
| [1525](https://cplusplus.github.io/LWG/issue1525) | Effects of `resize(size())` on a `vector` |  |
| [2000](https://cplusplus.github.io/LWG/issue2000) | Missing definition of `packaged_task` specialization of `uses_allocator` |  |
| [2014](https://cplusplus.github.io/LWG/issue2014) | More restrictions on macro names |  |
| [2017](https://cplusplus.github.io/LWG/issue2017) | `std::reference_wrapper` makes incorrect usage of `std::result_of` |  |
| [2020](https://cplusplus.github.io/LWG/issue2020) | Time utility arithmetic `constexpr` functions have invalid effects |  |
| [2022](https://cplusplus.github.io/LWG/issue2022) | `reference_wrapper<T>`::`result_type` is underspecified |  |
| [2027](https://cplusplus.github.io/LWG/issue2027) | Initialization of the stored task of a `packaged_task` |  |
| [2029](https://cplusplus.github.io/LWG/issue2029) | Missing '`noexcept`' on `basic_regex` move-assignment operator |  |
| [2030](https://cplusplus.github.io/LWG/issue2030) | `packaged_task::result_type` should be removed |  |
| [2031](https://cplusplus.github.io/LWG/issue2031) | `std::future<>`::`share()` only applies to rvalues |  |
| [2032](https://cplusplus.github.io/LWG/issue2032) | Incorrect synchronization clause of async function | 完了 |
| [2041](https://cplusplus.github.io/LWG/issue2041) | Stage 2 accumulate incompatibilty |  |
| [2042](https://cplusplus.github.io/LWG/issue2042) | Comparing `forward_list::before_begin()` to `forward_list::end()` |  |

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
| [814](https://cplusplus.github.io/LWG/issue814) | `vector<bool>::swap(reference, reference)` not defined |  |
| [1360](https://cplusplus.github.io/LWG/issue1360) | Add `<atomic>` to free-standing implementations |  |
| [1363](https://cplusplus.github.io/LWG/issue1363) | offsetof should be marked `noexcept` |  |
| [1367](https://cplusplus.github.io/LWG/issue1367) | Deprecate library support for checking dynamic exception specifications |  |
| [1372](https://cplusplus.github.io/LWG/issue1372) | Adopt recommended practice for standard error categories |  |
| [1381](https://cplusplus.github.io/LWG/issue1381) | Replace `pair`'s range support by proper range facility |  |
| [1384](https://cplusplus.github.io/LWG/issue1384) | Function `pack_arguments` is poorly named |  |
| [1386](https://cplusplus.github.io/LWG/issue1386) | `pack_arguments` overly complex |  |
| [1387](https://cplusplus.github.io/LWG/issue1387) | Range support by `tuple` should be removed |  |
| [1388](https://cplusplus.github.io/LWG/issue1388) | LWG 1281 incorrectly accepted |  |
| [1399](https://cplusplus.github.io/LWG/issue1399) | function does not need an explicit default constructor |  |
| [1400](https://cplusplus.github.io/LWG/issue1400) | FCD function does not need an explicit default constructor |  |
| [1402](https://cplusplus.github.io/LWG/issue1402) | `nullptr` constructors for smart pointers should be `constexpr` |  |
| [1403](https://cplusplus.github.io/LWG/issue1403) | Inconsistent definitions for `allocator_arg` |  |
| [1416](https://cplusplus.github.io/LWG/issue1416) | `forward_list::erase_after` should not be allowed to throw |  |
| [1417](https://cplusplus.github.io/LWG/issue1417) | `front`/`back` on a zero-sized array should be undefined |  |
| [1423](https://cplusplus.github.io/LWG/issue1423) | `map` constructor accepting an allocator as single parameter should be explicit |  |
| [1424](https://cplusplus.github.io/LWG/issue1424) | multimap constructor accepting an allocator as a single parameter should be explicit |  |
| [1425](https://cplusplus.github.io/LWG/issue1425) | `set` constructor accepting an allocator as a single parameter should be explicit |  |
| [1426](https://cplusplus.github.io/LWG/issue1426) | multi`set` constructor accepting an allocator as a single parameter should be explicit |  |
| [1427](https://cplusplus.github.io/LWG/issue1427) | `unordered_map` constructor accepting an allocator as a single parameter should be explicit |  |
| [1428](https://cplusplus.github.io/LWG/issue1428) | `unordered_multimap` constructor accepting an allocator as a single parameter should be explicit |  |
| [1429](https://cplusplus.github.io/LWG/issue1429) | `unordered_set` constructor accepting an allocator as a single parameter should be explicit |  |
| [1430](https://cplusplus.github.io/LWG/issue1430) | `unordered_multiset` constructor accepting an allocator as a single parameter should be explicit |  |
| [1431](https://cplusplus.github.io/LWG/issue1431) | `is_permutation` must be more restrictive |  |
| [1441](https://cplusplus.github.io/LWG/issue1441) | Floating-point test functions are incorrectly specified |  |

