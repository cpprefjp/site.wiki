#C++17 (C++1z) の採択状況

##参照記事
Working DraftとEditors Reportがリリースされないので、以下のリソースを参照とする：

- [C++17の新機能予定, 2014年11月](http://faithandbrave.hateblo.jp/entry/2014/11/25/145617)
- [C++17 progress update! (Oct 2015)](https://gist.github.com/StephanTLavavej/996c41f7d3732c968ede)
    - MicrosoftのStephan T. Lavavejによる投稿
- [What we added to the C++17 working draft](https://www.reddit.com/r/cpp/comments/48zp05/what_we_added_to_the_c17_working_draft/)
    - [Happy with C++17](http://jfbastien.github.io/papers/2016-02.html)
    - [Trip report: C++ meeting at Jacksonville - Jornadas using std::cpp](http://usingstdcpp.org/2016/03/05/trip-report-c-meeting-at-jacksonville/)
    - [Trip report: Winter ISO C++ standards meeting - Sutter's Mill](http://herbsutter.com/2016/03/11/trip-report-winter-iso-c-standards-meeting/)
- [C++ Defect Report Support in Clang](http://clang.llvm.org/cxx_dr_status.html)
- [libc++ C++1z Status](http://libcxx.llvm.org/cxx1z_status.html)
- [cplusplus/draftリポジトリのコミットログ](https://github.com/cplusplus/draft)
- [N4583 Editor's Report -- Working Draft, Standard for Programming Language C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/n4583.html)
- [N4593 Editor's Report -- Working Draft, Standard for Programming Language C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/n4593.html)
- [What the ISO C++ committee added to the C++17 working draft at the Oulu 2016 meeting](https://www.reddit.com/r/cpp/comments/4pmlpz/what_the_iso_c_committee_added_to_the_c17_working/?compact=true)


##言語機能で採択されたもの
[コンパイラの実装状況](http://cpprefjp.github.io/implementation-status.html#cpp1z)ページにまとめた


##ライブラリで採択されたもの

- [N3911](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n3911.pdf) `void_t`
- [N4089](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4089.pdf) Safe conversions in `unique_ptr<T[]>`, revision 2
- [N4169](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4169) INVOKEコンセプトに従った関数呼び出しをする`invoke()`関数
- [N4190](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4190.htm) 非推奨になっていた`auto_ptr`, `random_shuffle`, 古い`<functional>`の機能を削除
- [N4258](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4258.pdf) 標準ライブラリの`noexcept`指定を整理
- [N4259](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4259.pdf) `std::uncaught_exceptions()`
- [N4277](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4277.html) TriviallyCopyable `reference_wrapper`
- [N4279](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4279) unique-key mapのインタフェース改善
- [N4280](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4280) コンテナの要素情報にアクセスする非メンバ関数版
- [N4284](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4284) 連続イテレータ
- [N4285](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4285) 例外仕様と送出式の仕様を整理
- [N4387](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4387) `pair`と`tuple`を改善
- [N4389](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4389) `bool_constant`
- [N4508](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4508.html) `shared_mutex`
- [N4366](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4366) `unique_ptr`のテンプレート代入演算子にSFINAEルールが不足していたので追加
- [N4510](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4510) 標準コンテナに不完全型の最小サポートを追加
- [P0004R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0004r1.html) 非推奨だったiostreamsのエイリアスを削除
- [P0006R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0006r0.html) 値を返す型特性クラスの`constexpr`変数テンプレート版
- [P0092R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0092r1.html) `<chrono>`の`duration`と`time_point`に対する丸め演算関数 `floor()`, `ceil()`, `round()`。および`duration`に対する絶対値関数 `abs()`
- [P0007R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0007r1.html) オブジェクトを`const`にする`as_const()`関数
- [P0156R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0156r0.html) `lock_guard`の可変引数版。複数のミューテックスオブジェクトをロックする
- [P0074R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0074r0.html) `owner_less`関数オブジェクトを`shared_ptr<void>`に対応し、関数呼び出し演算子をテンプレートにしたバージョンを追加
- [P0013R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0013r1.html) コンパイル時条件の論理演算を行う型特性 `conjuction`, `disjunction`, `negation`を追加
- [P0024R2](http://isocpp.org/files/papers/P0024R2.html) Parallelism TS
- [P0226R1](http://isocpp.org/files/papers/P0226R1.pdf) 数学の特殊関数
- [P0220R1](http://isocpp.org/files/papers/p0220r1.html) Library Fundamentals TS 1のほとんど
    - `any`
    - `optional`
    - `string_view`
    - メモリプール
    - 検索アルゴリズム
    - サンプリングアルゴリズム
    - タプルを展開して関数呼び出しする`apply`関数
    - (採択されていないのは、`shared_ptr`の配列版, [N4583 Editor's Report -- Working Draft, Standard for Programming Language C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/n4583.html)を参照)
- [P0218R1](http://isocpp.org/files/papers/P0218r1.html) Filesystem TS
- [P0033R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0033r1.html) `shared_from_this`の指す先が書き換わらないことを規定
- [P0005R4](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0005r4.html) `not_fn`
- [P0152R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0152r1.html) `constexpr atomic<T>::is_always_lock_free`
- [P0185R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0185r1.html) swap可能かを判定する型特性クラス
- [P0253R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0253r1.pdf) 検索アルゴリズムインタフェースの設計ミスを修正
- [P0025R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0025r0.html) 値を範囲内に収める`clamp()`関数
- [P0154R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0154r1.html) `constexpr std::hardware_{constructive,destructive}_interference_size`
- [P0030R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0030r1.pdf) `std::hypot()`関数に3引数版のオーバーロードを追加
- [P0031R0](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0031r0.html) `reverse_iterator`, `move_iterator`, `array`の変更操作とランダムアクセスに`constexpr`を追加
- [P0272R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0272r1.html) `basic_string`の非`const`版`data()`メンバ関数
- [P0077R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0077r2.html) `is_callable`と`is_nothrow_callable`
- [P0063R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0063r2.html) Cの参照をC99からC11に変更
- [P0088R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0088r2.html) `variant`
- [P0040R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0040r2.html) 未初期化メモリのアルゴリズムと、デストラクタ呼び出しの関数
- [P0083R2](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0083r2.pdf) 連想コンテナのsplice
- [P0180R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0180r1.html) `std[0-9]+`名前空間を将来のために予約


##採択されたCore Issue

- [1274][cwg1274]. Common nonterminal for expression and braced-init-list
- [1391][cwg1391]. Conversions to parameter types with non-deduced template arguments
- [1722][cwg1722]. Should lambda to function pointer conversion function be `noexcept`?
- [1847][cwg1847]. Clarifying compatibility during partial ordering
- [1863][cwg1863]. Requirements on thrown object type to support `std::current_exception()`
- [1949][cwg1949]. "sequenced after" instead of "sequenced before"
- [1975][cwg1975]. Permissible declarations for exception-specifications
- [1981][cwg1981]. Implicit contextual conversions and `explicit`
- [1990][cwg1990]. Ambiguity due to optional decl-specifier-seq
- [2000][cwg2000]. header-name outside `#include` directive
- [2004][cwg2004]. Unions with mutable members in constant expressions
- [2006][cwg2006]. Cv-qualified `void` types
- [2015][cwg2015]. odr-use of deleted virtual functions
- [2016][cwg2016]. Confusing wording in description of conversion function
- [2019][cwg2019]. Member references omitted from description of storage duration
- [2024][cwg2024]. Dependent types and unexpanded parameter packs
- [2026][cwg2026]. Zero-initialization and `constexpr`
- [2027][cwg2027]. Unclear requirements for multiple alignas specifiers
- [2031][cwg2031]. Missing incompatibility for `&&`
- [2052][cwg2052]. Template argument deduction vs overloaded operators
- [2075][cwg2075]. Passing short initializer lists to array reference parameters
- [2101][cwg2101]. Incorrect description of type- and value-dependence
- [2120][cwg2120]. Array as first non-static data member in standard-layout class
- [1734][cwg1734]. Nontrivial deleted copy functions
- [1895][cwg1895]. Deleted conversions in conditional operator operands
- [1930][cwg1930]. init-declarator-list vs member-declarator-list
- [1932][cwg1932]. Bit-field results of conditional operators (no changes, resolved by 1895)
- [1955][cwg1955]. `#elif` with invalid controlling expression
- [2001][cwg2001]. non-directive is underspecified
- [2008][cwg2008]. Default template-arguments underspecified
- [2017][cwg2017]. Flowing off end is not equivalent to no-expression return (with normative correction, see below)
- [2082][cwg2082]. Referring to parameters in unevaluated operands of default arguments
- [2084][cwg2084]. NSDMIs and deleted union default constructors
- [2093][cwg2093]. Qualification conversion for pointer-to-member handler matching
- [2099][cwg2099]. Inferring the bound of an array static data member
- [2124][cwg2124]. Signature of constructor template
- [2130][cwg2130]. Over-aligned types in new-expressions
- [2157][cwg2157]. Further disambiguation of enumeration elaborated-type-specifier
- [212][cwg212]. Implicit instantiation is not described clearly enough
- [238][cwg238]. Precision and accuracy constraints on floating point
- [242][cwg242]. Interpretation of old-style casts
- [1284][cwg1284]. Should the lifetime of an array be independent of that of its elements?
- [1315][cwg1315]. Restrictions on non-type template arguments in partial specializations
- [1496][cwg1496]. Triviality with deleted and missing default constructors
- [1638][cwg1638]. Declaring an explicit specialization of a scoped enumeration
- [1872][cwg1872]. Instantiations of constexpr templates that cannot appear in constant expressions
- [1992][cwg1992]. `new (std::nothrow) int[N]` can throw
- [2012][cwg2012]. Lifetime of references
- [2032][cwg2032]. Default template-arguments of variable templates
- [2033][cwg2033]. Redundant restriction on partial specialization argument
- [2038][cwg2038]. Document C++14 incompatibility of new braced deduction rule
- [2039][cwg2039]. Constant conversions to `bool`
- [2040][cwg2040]. trailing-return-type no longer ambiguous
- [2041][cwg2041]. Namespace for explicit class template specialization
- [2044][cwg2044]. `decltype(auto)` and `void`
- [2047][cwg2047]. Coordinating “throws anything” specifications
- [2061][cwg2061]. Inline namespace after simplifications
- [2063][cwg2063]. Type/nontype hiding in class scope
- [2064][cwg2064]. Conflicting specifications for dependent decltype-specifiers
- [2066][cwg2066]. Does type-dependent imply value-dependent? (no changes, resolved by 2109)
- [2068][cwg2068]. When can/must a defaulted virtual destructor be defined?
- [2069][cwg2069]. Do destructors have names?
- [2071][cwg2071]. `typedef` with no declarator
- [2079][cwg2079]. `[[` appearing in a balanced-token-seq
- [2085][cwg2085]. Invalid example of adding special member function via default argument
- [2095][cwg2095]. Capturing rvalue references to functions by copy
- [2096][cwg2096]. Constraints on literal unions
- [2098][cwg2098]. Is `uncaught_exceptions()` per-thread?
- [2104][cwg2104]. Internal-linkage constexpr references and ODR requirements
- [2106][cwg2106]. Unclear restrictions on use of function-type template arguments
- [2107][cwg2107]. Lifetime of temporaries for default arguments in array copying
- [2109][cwg2109]. Value dependence underspecified
- [2113][cwg2113]. Incomplete specification of types for declarators
- [2122][cwg2122]. Glvalues of `void` type
- [2129][cwg2129]. Non-object prvalues and constant expressions
- [2140][cwg2140]. Lvalue-to-rvalue conversion of `std::nullptr_t`
- [2141][cwg2141]. Ambiguity in new-expression with elaborated-type-specifier
- [2146][cwg2146]. Scalar object vs memory location in definition of “unsequenced”
- [2147][cwg2147]. Initializer-list arguments and pack deduction
- [2153][cwg2153]. pure-specifier in friend declaration
- [2154][cwg2154]. Ambiguity of pure-specifier
- [2156][cwg2156]. Definition of enumeration declared by using-declaration
- [2163][cwg2163]. Labels in constexpr functions
- [2167][cwg2167]. Non-member references with lifetimes within the current evaluation
- [2175][cwg2175]. Ambiguity with attribute in conversion operator declaration
- [2176][cwg2176]. Destroying the returned object when a destructor throws
- [2180][cwg2180]. Virtual bases in destructors and defaulted assignment operators

[cwg212]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#212
[cwg238]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#238
[cwg242]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#242
[cwg1274]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1274
[cwg1284]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1284
[cwg1315]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1315
[cwg1391]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1391
[cwg1496]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1496
[cwg1638]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1638
[cwg1722]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1722
[cwg1734]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1734
[cwg1847]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1847
[cwg1863]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1863
[cwg1872]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1872
[cwg1895]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1895
[cwg1930]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1930
[cwg1932]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1932
[cwg1949]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1949
[cwg1955]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1955
[cwg1975]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1975
[cwg1981]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1981
[cwg1990]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1990
[cwg1992]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#1992
[cwg2000]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2000
[cwg2001]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2001
[cwg2004]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2004
[cwg2006]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2006
[cwg2008]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2008
[cwg2012]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2012
[cwg2015]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2015
[cwg2016]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2016
[cwg2017]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2017
[cwg2019]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2019
[cwg2024]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2024
[cwg2026]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2026
[cwg2027]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2027
[cwg2031]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2031
[cwg2032]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2032
[cwg2033]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2033
[cwg2038]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2038
[cwg2039]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2039
[cwg2040]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2040
[cwg2041]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2041
[cwg2044]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2044
[cwg2047]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2047
[cwg2052]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2052
[cwg2061]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2061
[cwg2063]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2063
[cwg2064]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2064
[cwg2066]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2066
[cwg2068]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2068
[cwg2069]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2069
[cwg2071]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2071
[cwg2075]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2075
[cwg2079]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2079
[cwg2082]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2082
[cwg2084]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2084
[cwg2085]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2085
[cwg2093]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2093
[cwg2095]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2095
[cwg2096]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2096
[cwg2098]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2098
[cwg2099]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2099
[cwg2101]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2101
[cwg2104]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2104
[cwg2106]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2106
[cwg2107]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2107
[cwg2109]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2109
[cwg2113]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2113
[cwg2120]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2120
[cwg2122]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2122
[cwg2124]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2124
[cwg2129]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2129
[cwg2130]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2130
[cwg2140]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2140
[cwg2141]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2141
[cwg2146]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2146
[cwg2147]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2147
[cwg2153]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2153
[cwg2154]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2154
[cwg2156]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2156
[cwg2157]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2157
[cwg2163]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2163
[cwg2167]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2167
[cwg2175]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2175
[cwg2176]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2176
[cwg2180]: http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#2180


##採択されたLibrary Issue

- [1169][lwg1169]. `num_get` not fully compatible with `strto*`
- [2072][lwg2072]. Unclear wording about capacity of temporary buffers
- [2101][lwg2101]. Some transformation types can produce impossible types
- [2111][lwg2111]. Which unexpected/terminate handler is called from the exception handling runtime?
- [2119][lwg2119]. Missing hash specializations for extended integer types
- [2127][lwg2127]. Move-construction with `raw_storage_iterator`
- [2133][lwg2133]. Attitude to overloaded comma for iterators
- [2156][lwg2156]. Unordered containers' `reserve(n)` reserves for n-1 elements
- [2218][lwg2218]. Unclear how containers use `allocator_traits::construct()`
- [2219][lwg2219]. INVOKE-ing a pointer to member with a `reference_wrapper` as the object expression
- [2224][lwg2224]. Ambiguous status of access to non-live objects
- [2234][lwg2234]. `assert()` should allow usage in constant expressions
- [2244][lwg2244]. Issue on `basic_istream::seekg`
- [2250][lwg2250]. Follow-up On Library Issue 2207
- [2259][lwg2259]. Issues in 17.6.5.5 rules for member functions
- [2273][lwg2273]. `regex_match` ambiguity
- [2336][lwg2336]. `is_trivially_constructible`/`is_trivially_assignable` traits are always `false`
- [2353][lwg2353]. `std::next` is over-constrained
- [2367][lwg2367]. `pair` and `tuple` are not correctly implemented for `is_constructible` with no args
- [2380][lwg2380]. May `<cstdlib>` provide long `::abs(long)` and `long long` `::abs(long long)`?
- [2384][lwg2384]. Allocator's deallocate function needs better specification
- [2385][lwg2385]. `function::assign` allocator argument doesn't make sense
- [2435][lwg2435]. `reference_wrapper::operator()`'s Remark should be deleted
- [2447][lwg2447]. Allocators and volatile-qualified value types
- [2462][lwg2462]. `std::ios_base::failure` is overspecified
- [2466][lwg2466]. `allocator_traits::max_size()` default behavior is incorrect
- [2469][lwg2469]. Wrong specification of Requires clause of `operator[]` for `map` and `unordered_map`
- [2473][lwg2473]. `basic_filebuf`'s relation to C FILE semantics
- [2476][lwg2476]. `scoped_allocator_adaptor` is not assignable
- [2477][lwg2477]. Inconsistency of wordings in `std::vector::erase()` and `std::deque::erase()`
- [2483][lwg2483]. `throw_with_nested()` should use `is_final`
- [2484][lwg2484]. `rethrow_if_nested()` is doubly unimplementable
- [2485][lwg2485]. `get()` should be overloaded for `const tuple&&`
- [2486][lwg2486]. `mem_fn()` should be required to use perfect forwarding
- [2487][lwg2487]. `bind()` should be const-overloaded, not cv-overloaded
- [2489][lwg2489]. `mem_fn()` should be `noexcept`
- [2492][lwg2492]. Clarify requirements for comp
- [2495][lwg2495]. There is no such thing as an Exception Safety element
- [2192][lwg2192]. Validity and return type of `std::abs(0u)` is unclear
- [2276][lwg2276]. Missing requirement on `std::promise::set_exception`
- [2296][lwg2296]. `std::addressof` should be `constexpr`
- [2450][lwg2450]. (`greater`|`less`|`greater_equal`|`less_equal`)`<void>` do not yield a total order for pointers
- [2520][lwg2520]. N4089 broke initializing `unique_ptr<T[]>` from a `nullptr`
- [2522][lwg2522]. [fund.ts.v2] Contradiction in `set_default_resource` specification
- [2523][lwg2523]. `std::promise` synopsis shows two `set_value_at_thread_exit()` for no apparent reason
- [2537][lwg2537]. Constructors for `priority_queue` taking allocators should call `make_heap`
- [2539][lwg.2539] [fund.ts.v2] `invocation_trait` definition definition doesn't work for surrogate call functions
- [2545][lwg2545]. Simplify wording for `bind` without explicitly specified return type
- [2557][lwg2557]. Logical operator traits are broken in the zero-argument case
- [2558][lwg2558]. [fund.ts.v2] Logical operator traits are broken in the zero-argument case
- [2559][lwg2559]. Error in LWG 2234's resolution
- [2560][lwg2560]. `is_constructible` underspecified when applied to a function type
- [2565][lwg2565]. `std::function`'s move constructor should guarantee nothrow for reference_wrappers and function pointers
- [2566][lwg2566]. Requirements on the first template parameter of container adaptors
- [2571][lwg2571]. §[map.modifiers]/2 imposes nonsensical requirement on `insert(InputIterator, InputIterator)`
- [2572][lwg2572]. The remarks for `shared_ptr::operator*` should apply to cv-qualified `void` as well
- [2574][lwg2574]. [fund.ts.v2] `std::experimental::function::operator=(F&&)` should be constrained
- [2575][lwg2575]. [fund.ts.v2] `experimental::function::assign` should be removed
- [2576][lwg2576]. `istream_iterator` and `ostream_iterator` should use `std::addressof`
- [2577][lwg2577]. {`shared`,`unique`}`_lock` should use `std::addressof`
- [2579][lwg2579]. Inconsistency wrt Allocators in `basic_string` assignment vs. `basic_string::assign`
- [2581][lwg2581]. Specialization of `<type_traits>` variable templates should be prohibited
- [2582][lwg2582]. §[res.on.functions]/2's prohibition against incomplete types shouldn't apply to type traits
- [2583][lwg2583]. There is no way to supply an allocator for `basic_string(str, pos)`
- [2585][lwg2585]. `forward_list::resize(size_type, const value_type&)` effects incorrect
- [2586][lwg2586]. Wrong value category used in `scoped_allocator_adaptor::construct()`
- [2590][lwg2590]. Aggregate initialization for `std::array`

[lwg1169]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#1169
[lwg2072]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2072
[lwg2101]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2101
[lwg2111]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2111
[lwg2119]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2119
[lwg2127]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2127
[lwg2133]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2133
[lwg2156]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2156
[lwg2192]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2192
[lwg2218]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2218
[lwg2219]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2219
[lwg2224]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2224
[lwg2234]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2234
[lwg2244]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2244
[lwg2250]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2250
[lwg2259]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2259
[lwg2273]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2273
[lwg2276]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2276
[lwg2296]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2296
[lwg2336]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2336
[lwg2353]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2353
[lwg2367]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2367
[lwg2380]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2380
[lwg2384]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2384
[lwg2385]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2385
[lwg2435]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2435
[lwg2447]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2447
[lwg2450]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2450
[lwg2462]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2462
[lwg2466]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2466
[lwg2469]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2469
[lwg2473]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2473
[lwg2476]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2476
[lwg2477]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2477
[lwg2483]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2483
[lwg2484]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2484
[lwg2485]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2485
[lwg2486]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2486
[lwg2487]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2487
[lwg2489]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2489
[lwg2492]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2492
[lwg2495]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2495
[lwg2520]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2520
[lwg2522]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2522
[lwg2523]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2523
[lwg2537]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2537
[lwg2539]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2539
[lwg2545]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2545
[lwg2557]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2557
[lwg2558]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2558
[lwg2559]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2559
[lwg2560]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2560
[lwg2565]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2565
[lwg2566]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2566
[lwg2571]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2571
[lwg2572]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2572
[lwg2574]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2574
[lwg2575]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2575
[lwg2576]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2576
[lwg2577]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2577
[lwg2579]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2579
[lwg2581]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2581
[lwg2582]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2582
[lwg2583]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2583
[lwg2585]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2585
[lwg2586]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2586
[lwg2590]: http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2590