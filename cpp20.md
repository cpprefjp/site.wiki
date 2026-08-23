# C++20の対応状況
## 参照記事
- [Trip report: Summer ISO C++ standards meeting (Toronto)](https://herbsutter.com/2017/07/15/trip-report-summer-iso-c-standards-meeting-toronto/)
- [2017 Toronto ISO C++ Committee Discussion Thread (Concepts in C++20; Coroutines, Ranges and Networking TSes published)](https://www.reddit.com/r/cpp/comments/6ngkgc/2017_toronto_iso_c_committee_discussion_thread/)
- [2017 Albuquerque ISO C++ Committee Reddit Trip Report](https://www.reddit.com/r/cpp/comments/7ca2sh/2017_albuquerque_iso_c_committee_reddit_trip/)
- [2018 Jacksonville ISO C++ Committee Reddit Trip Report - Reddit](https://www.reddit.com/r/cpp/comments/854mu9/2018_jacksonville_iso_c_committee_reddit_trip/)
- [Jacksonville’18 ISO C++ Report - Jornadas using std::cpp](https://usingstdcpp.org/2018/03/18/jacksonville18-iso-cpp-report/)
- [2018 Rapperswil ISO C++ Committee Trip Report (Contracts for C++20; Parallelism TS v2 published; Draft Reflection TS)](https://www.reddit.com/r/cpp/comments/8prqzm/2018_rapperswil_iso_c_committee_trip_report/)
- [Trip report: Winter ISO C++ standards meeting (Kona) - Sutter's Mill](https://herbsutter.com/2019/02/23/trip-report-winter-iso-c-standards-meeting-kona/)
- [2019-07 Cologne ISO C++ Committee Trip Report — 🚀 The C++20 Eagle has Landed 🚀 (C++20 Committee Draft shipped; Contracts Moved From C++20 to a Study Group; `std::format` in C++20; C++20 Synchronization Library)](https://www.reddit.com/r/cpp/comments/cfk9de/201907_cologne_iso_c_committee_trip_report_the/)
- [Trip report: Summer ISO C++ standards meeting (Cologne) - Sutter’s Mill](https://herbsutter.com/2019/07/20/trip-report-summer-iso-c-standards-meeting-cologne/)

## Editor's Report
- [N4688 2017年06月 Toronto会議](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/n4688.html)
- [N4714 2017年12月 Albuquerque会議](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/n4714.html)
- [N4740 2018年03月 Jacksonville会議](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/n4740.html)
- [N4764 2018年07月 Rapperswil会議](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/n4764.html)
- [N4792 2018年12月 San-Diego会議](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/n4792.html)
- [N4799 2019年01月 Pre-Kona会議](http://open-std.org/JTC1/SC22/WG21/docs/papers/2019/n4799.html)
- [N4811 2019年04月 Post-Kona会議](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/n4811.html)
    - [P1018R3 Evolution status after Kona 2019](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1018r3.html)
- [N4821 2019年06月 Pre-Cologne会議](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/n4821.html)
- [N4829 2019年08月 Post-Cologne会議](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/n4829.html)
- [N4836 2019年10月 Pre-Belfast会議](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/n4836.html)
- [N4843 2019年12月 Post-Belfast会議](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/n4843.html)
- [N4850 2020年01月 Pre-Prague会議](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4850.html)
- [N4859 2020年04月 Post-Prague会議](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4859.html)


## 言語機能の提案文書への対応

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|------------|
| [P0683R1][p0683] | ビットフィールドのメンバ変数初期化 | 完了 |
| [P0704R1][p0704] | `const`修飾されたメンバポインタの制限を修正 | 完了 |
| [P0409R2][p0409] | ラムダ式のキャプチャとして`[=, this]`を許可する | 完了 |
| [P0306R4][p0306] | 可変引数が空でない場合のトークン置換 | 完了 |
| [P0329R4][p0329] | 指示付き初期化 | 完了 |
| [P0428R2][p0428] | ジェネリックラムダのテンプレート構文 | 完了 |
| [P0734R0][p0734] | Wording Paper, C++ extensions for Concepts | 完了 |
| [P0614R1][p0614] | 初期化式をともなう範囲for文 | 完了 |
| [P0588R1][p0588] | 暗黙のラムダキャプチャを簡略化 | 完了 |
| [P0846R0][p0846] | 関数テンプレートに明示的に型指定した場合にADLで見つからない問題を修正 | 完了 |
| [P0641R2][p0641] | デフォルトのコピーコンストラクタと非`const`なコンストラクタが衝突する問題を修正 | 完了 |
| [P0859R0][p0859] | 評価されない文脈での定数式評価によって特殊メンバ関数がインスタンス化されることを規定 | 完了 |
| [P0515R3][p0515] | 一貫性ある比較 | 完了 |
| [P0857R0][p0857] | ラムダ式の制約 | 完了 |
| [P0692R1][p0692] | 特殊化のアクセスチェック | 完了 |
| [P0624R2][p0624] | 状態を持たないラムダ式を、デフォルト構築可能、代入可能とする | 完了 |
| [P0767R1][p0767] | PODを非推奨化 | 完了 |
| [P0315R4][p0315] | 評価されない文脈でのラムダ式 | 完了 |
| [P0840R2][p0840] | 空オブジェクトを言語サポート | 完了 |
| [P0962R1][p0962] | 範囲for文がカスタマイゼーションポイントを見つけるルールを緩和 | 完了 |
| [P0969R0][p0969] | friend指定された関数内から構造化束縛を使用して非公開メンバ変数にアクセスすることを許可 | 完了 |
| [P0961R1][p0961] | 構造化束縛がカスタマイゼーションポイントを見つけるルールを緩和 | 完了 |
| [P0634R3][p0634] | 型の文脈で`typename`の省略を許可 | 完了 |
| [P0780R2][p0780] | ラムダ式の初期化キャプチャでのパック展開を許可 | 完了 |
| [P0479R5][p0479] | 確率が高い分岐と低い分岐を伝える属性 `[[likely]]`, `[[unlikely]]` | 完了 |
| [P0905R1][p0905] | 宇宙船演算子に対称性をもたせる (n4740でwording changeあり) | 完了 |
| [P0806R2][p0806] | `[=]`による`this`の暗黙のキャプチャを非推奨化 | 完了 |
| [P1042R1][p1042] | `__VA_OPT__`の仕様を明確化 | |
| [P0929R2][p0929] | 抽象型のチェック | 完了 |
| [P0732R2][p0732] | 非型テンプレートパラメータとしてクラス型を許可する | 完了 |
| [P1025R1][p1025] | Unicode標準への参照を更新 | 完了 |
| [P0528R3][p0528] | アトミックなcompare and exchangeでpadding bitが正しく動作するようにする | |
| [P0722R3][p0722] | 可変長データを扱うクラスの効率的な`delete` | |
| [P1064R0][p1064] | 定数式からの仮想関数の呼び出しを許可 | 完了 |
| [P1008R1][p1008] | ユーザー宣言したコンストラクタを持つクラスの集成体初期化を禁止 | 完了 |
| [P1120R0][p1120] | `<=>`演算子と他の比較演算子との一貫性を改善 | 完了 |
| [P0542R5][p0542] | 契約に基づくプログラミング | 完了 |
| [P0941R2][p0941] | 機能テストマクロ | |
| [P0892R2][p0892] | コンストラクタを条件付きで`explicit`にする構文を追加 | 完了 |
| [P0668R5][p0668] | Revising the C++ memory model | |
| [P0982R1][p0982] | Weaken release sequences | |
| [P1084R2][p1084] | Today's return-type-requirements Are Insufficient | 完了 |
| [P1289R1][p1289] | Access control in contract conditions | |
| [P1002R1][p1002] | constexpr関数内でのtry-catchブロックを許可 | 完了 |
| [P1327R1][p1327] | 定数式での`dynamic_cast`、多態的な`typeid`を許可 | 完了 |
| [P1236R1][p1236] | 符号付き整数型が2の補数表現であることを規定 | 完了 |
| [P0482R6][p0486] | UTF-8エンコーディングされた文字の型として`char8_t`を追加 | 完了 |
| [P1353R0][p1353] | Missing feature test macros | |
| [P1073R3][p1073] | 即時関数 | 完了 |
| [P0595R2][p0595] | `std::is_constant_evaluated()` | 完了 |
| [P1141R2][p1141] | Yet another approach for constrained declarations | 途中かもしれないので要確認 |
| [P1094R2][p1094] | 入れ子名前空間定義でのインライン名前空間 | 完了 |
| [P1330R0][p1330] | 定数式内での共用体のアクティブメンバの変更を許可 | 完了 |
| [P1286R2][p1286] | Contra CWG DR1778 | |
| [P1091R3][p1091] | 構造化束縛を拡張して通常の変数宣言のように使用できるようにする | 完了 |
| [P1381R1][p1381] | 構造化束縛したビットフィールドの参照キャプチャ | 完了 |
| [P1041R4][p1041] | `char16_t`と`char32_t`の文字・文字列リテラルを、文字コードUTF-16/32に規定 | 完了 |
| [P1139R2][p1139] | ISO 10646 (Unicode) 関係の文言を編集レベルで修正 | 対応なし |
| [P1323R2][p1323] | 事後条件の契約は、戻り値の型を推論する関数宣言には付けられないことを規定 | |
| [P0960R3][p0960] | 丸カッコの値リストからの集成体初期化を許可 | 完了 |
| [P1009R2][p1009] | `new`式での配列要素数の推論 | 完了 |
| [P1103R3][p1103] | モジュール | 完了 |
| [P1185R2][p1185] | `<=> != ==` | 完了 |
| [P0912R5][p0912] | コルーチン | 完了 |
| [P1161R3][p1161] | Deprecate uses of the comma operator in subscripting expressions | 完了 |
| [P1331R2][p1131] | Permitting trivial default initialization in constexpr contexts | 完了 |
| [P0735R1][p0735] | Interaction of `memory_order_consume` with release sequences | |
| [P0848R3][p0848] | Conditionally trivial special member functions | |
| [P1186R3][p1186] | When do you actually use `<=>`? | 完了 |
| [P1301R4][p1301] | `[[nodiscard("should have a reason")]]` | 完了 |
| [P1099R5][p1099] | `using enum` | 完了 |
| [P1630R1][p1630] | Spaceship needs a tune-up | 完了 |
| [P1616R1][p1616] | Using unconstrained template template parameters with constrained templates | |
| [P1816R0][p1816] | Class template argument deduction for aggregates | 完了 |
| [P1668R1][p1668] | Enabling `constexpr` intrinsics by permitting unevaluated inline assembly in `constexpr` functions | 完了 |
| [P1766R1][p1766] | Mitigating minor modules maladies (DR) | 完了 |
| [P1811R0][p1811] | Relaxing redefinition restrictions for re-exportation robustness | 完了 |
| [P0388R4][p0388] | Permit conversions to arrays of unknown bound | 完了 |
| [P1823R0][p1823] | Remove contracts | 完了 |
| [P1143R2][p1143] | Adding the `constinit` keyword | 完了 |
| [P1452R2][p1452] | On the non-uniform semantics of return-type-requirements | 完了 |
| [P1152R4][p1152] | Deprecating `volatile` | 完了 |
| [P1771R1][p1711] | `[[nodiscard]]` for constructors (DR) | 完了 |
| [P1814R0][p1814] | Class template argument deduction for alias templates | 完了 |
| [P1825R0][p1825] | Merged wording for P0527R1 and P1155R3 (DR) (more implicit move) | |
| [P1703R1][p1703] | Recognizing header unit imports requires full preprocessing | 完了 |
| [P0784R7][p0784] | More `constexpr` containers | 完了 |
| [P1971R0][p1971] | Core Language Changes for NB Comments at the November, 2019 (Belfast) meeting | |
| [P1972R0][p1972] | US105 Check satisfaction of constraints for non-templates when forming pointer to function | |
| [P1975R0][p1975] | Fixing the wording of parenthesized aggregate-initialization | |
| [P1874R1][p1874] | Dynamic initialization order of non-local variables in modules | |
| [P1946R0][p1946] | Allow defaulting comparisons by value | 完了 |
| [P1907R1][p1907] | Inconsistencies with non-type template parameters | 完了 |
| [P1979R0][p1979] | Resolution to US086 | |
| [P1980R0][p1980] | Declaration matching for non-dependent requires-clauses | |
| [P2103R0][p2103] | Core Language Changes for NB Comments at the February, 2020 (Prague) meeting | |
| [P1779R3][p1779] | ABI isolation for member functions | |
| [P1857R3][p1857] | Modules Dependency Discovery | |
| [P0593R6][p0593] | Implicit creation of objects for low-level object manipulation | |
| [P1957R2][p1957] | Converting from `T*` to `bool` should be considered narrowing (re: US 212) | 言語側のみ完了 |
| [P2104R0][p2104] | Disallow changing concept values | |
| [P2107R0][p2107] | Core Issue 2436: US064 Copy semantics of coroutine parameters | |
| [P2092R0][p2092] | Disambiguating Nested-Requirements | |
| [P2108R0][p2108] | Core Language Working Group "ready" Issues for the February, 2020 (Prague) meeting | |
| [P2109R0][p2109] | Disallow `export import foo` outside of module interface | |
| [P2082R1][p2082] | Fixing CTAD for aggregates | |
| [P2113R0][p2113] | Proposed resolution for 2019 comment CA 112 | |
| [P2115R0][p2115] | US069: Merging of multiple definitions for unnamed unscoped enumerations | |
| [P1815R2][p1815] | Translation-unit-local entities | |
| [P2095R0][p2095] | Resolve lambda init-capture pack grammar ([CWG2378](http://wg21.link/cwg2378)からword changeあり) | 完了 |
| [P2002R1][p2002] | Defaulted comparison specification cleanups | |
| [P2085R0][p2085] | Consistent defaulted comparisons | |
| [P1908R1][p1908] | Reserving attribute namespaces for future use | 完了 |
| [P1937R2][p1937] | Fixing inconsistencies between `constexpr` and `consteval` functions | |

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
[p0840]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0840r2.html
[p0962]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0962r1.html
[p0969]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0969r0.pdf
[p0961]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0961r1.html
[p0634]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0634r3.html
[p0780]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0780r2.html
[p0479]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0479r5.html
[p0905]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0905r1.html
[p0806]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0806r2.html
[p1042]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1042r1.html
[p0929]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0929r2.html
[p0732]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0732r2.pdf
[p1025]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1025r1.html
[p0528]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0528r3.html
[p0722]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0722r1.html
[p1064]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1064r0.html
[p1008]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1008r1.pdf
[p1120]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1120r0.html
[p0542]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0542r5.html
[p0941]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0941r2.html
[p0892]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0892r2.html
[p0668]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0668r5.html
[p0982]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0982r1.html
[p1084]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1084r2.pdf
[p1289]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1289r1.pdf
[p1002]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1002r1.pdf
[p1327]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1327r1.html
[p1236]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1236r1.html
[p0486]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0482r6.html
[p1353]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1353r0.html
[p1073]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1073r3.html
[p0595]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0595r2.html
[p1141]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1141r2.html
[p1094]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1094r2.html
[p1330]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1330r0.pdf
[p1286]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1286r2.html
[p1091]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1091r3.html
[p1381]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1381r1.html
[p1041]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1041r4.html
[p1139]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1139r2.html
[p1323]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1323r2.html
[p0960]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0960r3.html
[p1009]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1009r2.pdf
[p1103]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1103r3.pdf
[p1185]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1185r2.html
[p0912]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0912r5.html
[p1161]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1161r3.html
[p1131]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1331r2.pdf
[p0735]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0735r1.html
[p0848]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0848r3.html
[p1186]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1186r3.html
[p1301]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1301r4.html
[p1099]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1099r5.html
[p1630]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1630r1.html
[p1616]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1616r1.html
[p1816]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1816r0.pdf
[p1668]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1668r1.html
[p1766]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1766r1.html
[p1811]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1811r0.html
[p0388]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0388r4.html
[p1823]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1823r0.pdf
[p1143]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1143r2.html
[p1452]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1452r2.html
[p1152]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1152r4.html
[p1711]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1771r1.pdf
[p1814]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1814r0.html
[p1825]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1825r0.html
[p1703]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1703r1.html
[p0784]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0784r7.html
[p1971]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1971r0.html
[p1972]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1972r0.html
[p1975]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1975r0.html
[p1874]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1874r1.html
[p1946]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1946r0.html
[p1907]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1907r1.html
[p1979]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1979r0.html
[p1980]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1980r0.html
[p2103]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2103r0.html
[p1779]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1779r3.html
[p1857]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1857r3.html
[p0593]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p0593r6.html
[p1957]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1957r2.html
[p2104]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2104r0.html
[p2107]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2107r0.html
[p2092]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2092r0.pdf
[p2108]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2108r0.html
[p2109]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2109r0.html
[p2082]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2082r1.pdf
[p2113]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2113r0.html
[p2115]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2115r0.html
[p1815]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1815r2.html
[p2095]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2095r0.html
[p2002]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2002r1.html
[p2085]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2085r0.html
[p1908]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1908r1.pdf
[p1937]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1937r2.html


## ライブラリ機能の提案文書への対応

| paper | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|------------|
| [P0463R1][p0463] | Endian, just endian | 完了 |
| [P0674R1][p0674] | Extending `make_shared` to support arrays | 完了 |
| [P0768R1][p0768] | 宇宙船演算子をライブラリサポート | 完了 |
| [P0550R2][p0550] | Transformation trait `remove_cvref` | 完了 |
| [P0777R1][p0777] | Treating unnecessary `decay` | 完了 |
| [P0600R1][p0600] | `[[nodiscard]]` in the Library | 完了 |
| [P0439R0][p0439] | Make `std::memory_order` a scoped enumeration | 完了 |
| [P0053R7][p0053] | Synchronized buffered `ostream` | 完了 |
| [P0653R2][p0653] | Utility to convert a pointer to a raw pointer | 完了 |
| [P0202R3][p0202] | Add `constexpr` modifiers to functions in `<algorithm>` and `<utility>` Headers | 完了 |
| [P0415R1][p0415] | `constexpr` for `std::complex` | 完了 |
| [P0718R2][p0718] | Atomic `shared_ptr` | 完了 |
| [P0020R6][p0020] | Floating point atomic | 完了 |
| [P0616R0][p0616] | De-pessimize legacy `<numeric>` algorithms with `std::move` | 完了 |
| [P0457R2][p0457] | String prefix and suffix checking | 完了 |
| [P0754R2][p0754] | `<version>` | 完了 |
| [P0809R0][p0809] | Comparing unordered containers | 完了 |
| [P0355R7][p0355] | Extending chrono to calendars and time zones (n4740でwording changeあり) | 完了 |
| [P0966R1][p0966] | `string::reserve` should not shrink | 完了 |
| [P0551R3][p0551] | Thou shalt not specialize std function templates! | 完了 (C++20の概要ページに記載) |
| [P0753R2][p0753] | Manipulators for C++ synchronized buffered ostream | 完了 |
| [P0122R7][p0122] | `<span>` (n4740でwording changeあり) | 完了 |
| [P0858R0][p0858] | Constexpr iterator requirements | |
| [P0476R2][p0476] | オブジェクト表現のビットキャスト | 完了 |
| [P0788R3][p0788] | Standard library specification in a concepts and contracts world | 完了 |
| [P0458R2][p0458] | Checking for existence of an element in associative containers | 完了 |
| [P0759R1][p0759] | `fpos` requirements | |
| [P1023R0][p1023] | `constexpr` comparison operators for `std::array` | 完了 |
| [P0769R2][p0769] | Add `shift` to `<algorithm>` | 完了 |
| [P0887R1][p0887] | The identity metafunction | 完了 |
| [P0879R0][p0879] | `constexpr` for `swap` and `swap`-related functions | 完了 |
| [P0758R1][p0758] | Implicit conversion traits and utility functions | 完了 |
| [P0556R3][p0556] | 2の乗数整数に対する操作 | 完了 |
| [P0019R8][p0019] | `atomic_ref` | 完了 |
| [P0935R0][p0935] | Eradicating unnecessarily explicit default constructors from the standard library | 完了 |
| [P0646R1][p0646] | Improving the return value of `erase`-like algorithms | 完了 |
| [P0619R4][p0619] | C++17で非推奨となった機能を、C++20に向けてレビューする | 完了 |
| [P0898R3][p0898] | Standard library concepts | 完了 |
| [P1123R0][p1123] | Editorial guidance for merging [P0019R8](http://wg21.link/p0019r8) and [P0528R3](http://wg21.link/p0528r3) | |
| [P0487R1][p0487] | Fixing `operator>>(basic_istream&, CharT*)` | 完了 |
| [P0602R4][p0602] | `variant` and `optional` should propagate copy/move triviality | 完了 |
| [P0655R1][p0655] | `visit<R>`: explicit return type for `visit` | 完了 |
| [P0972R0][p0972] | `<chrono>` `zero()`, `min()`, and `max()` should be `noexcept` | 完了 |
| [P1006R1][p1006] | `constexpr` in `std::pointer_traits` | 完了 |
| [P1032R1][p1032] | Miscellaneous `constexpr` bits | 完了 |
| [P1148R0][p1148] | Cleaning up clause 20 (strings) | |
| [P0318R1][p0318] | `unwrap_ref_decay` and `unwrap_reference` | 完了 |
| [P0357R3][p0357] | `reference_wrapper` for incomplete types | 完了 |
| [P0608R3][p0608] | A sane `variant` converting constructor | 完了 |
| [P0771R1][p0771] | `std::function` move constructor should be `noexcept` | 完了 |
| [P1007R3][p1007] | `std::assume_aligned` | 完了 |
| [P1020R1][p1020] | Smart pointer creation with default initialization | 完了 |
| [P1285R0][p1285] | Improving completeness requirements for type traits | |
| [P1248R1][p1248] | Remove `CommonReference` requirement from `StrictWeakOrdering` | 完了 |
| [P0591R4][p0591] | Utility functions to implement uses-allocator construction | 完了 |
| [P0899R1][p0899] | LWG 3016 is not a defect | |
| [P1085R2][p1085] | Should `span` be regular? | 完了 |
| [P1165R1][p1165] | Make stateful allocator propagation more consistent for `operator+(basic_string)` | 完了 |
| [P0896R4][p0896] | The One Ranges proposal | |
| [P0356R5][p0356] | Simplified partial function application | 完了 |
| [P0919R3][p0919] | Heterogeneous lookup for unordered containers | 完了 |
| [P1209R0][p1209] | Adopt consistent container erasure from Library Fundamentals 2 | 完了 |
| [P0339R6][p0339] | `polymorphic_allocator<>` as a vocabulary type | 完了 |
| [P0340R3][p0340] | Making `std::underlying_type` SFINAE-friendly | 完了 |
| [P0738R2][p0738] | I Stream, You Stream, We All Stream for `istream_iterator` | |
| [P1458R1][p1458] | 契約とコンセプトの導入にともなってライブラリ仕様の書き方を変更: clause 16 - language support library | |
| [P1459R1][p1459] | 契約とコンセプトの導入にともなってライブラリ仕様の書き方を変更: clause 18 - diagnostics library | |
| [P1462R1][p1462] | 契約とコンセプトの導入にともなってライブラリ仕様の書き方を変更: clause 20 - strings library | |
| [P1463R1][p1463] | 契約とコンセプトの導入にともなってライブラリ仕様の書き方を変更: clause 21 - containers library | |
| [P1464R1][p1464] | 契約とコンセプトの導入にともなってライブラリ仕様の書き方を変更: clause 22 - iterators library | |
| [P1164R1][p1164] | Make `create_directory()` intuitive | |
| [P0811R3][p0811] | 整数とポインタで正しく動作する補間 | 完了 |
| [P1001R2][p1001] | Target vectorization policies from Parallelism V2 TS | 完了 |
| [P1227R2][p1227] | Signed `ssize()` functions, unsigned `size()` functions | 完了 |
| [P1252R2][p1252] | Ranges design cleanup | |
| [P1024R3][p1024] | Usability enhancements for `std::span` | 完了 |
| [P0920R2][p0920] | Precalculated hash values in lookup | 完了 |
| [P1357R1][p1357] | Traits for [un]bounded arrays | 完了 |
| [P1355R2][p1355] | Exposing a narrow contract for `ceil2` | 完了 |
| [P0553R4][p0553] | Bit operations | 完了 |
| [P1424R1][p1424] | `constexpr` feature macro concerns | |
| [P0645R10][p0645] | Text formatting | 完了 |
| [P1361R2][p1361] | Integration of chrono with text formatting | 完了 |
| [P1652R1][p1652] | Printf corner cases in `std::format` | 完了 |
| [P0631R8][p0631] | Math constants | 完了 |
| [P1135R6][p1135] | The C++20 synchronization library | 完了 |
| [P1643R1][p1643] | Add wait/notify to `atomic_ref` | 完了 |
| [P1644R0][p1644] | Add wait/notify to `atomic<shared_ptr>` | 完了 |
| [P1466R3][p1466] | Miscellaneous minor fixes for chrono | 完了 |
| [P1754R1][p1754] | Rename concepts to `standard_case` for C++20, while we still can | 完了 |
| [P1614R2][p1614] | The mothership has landed | 完了 |
| [P0325R4][p0325] | `to_array` from LFTS with updates | 完了 |
| [P0408R7][p0408] | Efficient access to `basic_stringbuf`'s buffer | |
| [P1423R3][p1423] | `char8_t` backward compatibility remediation | 完了 |
| [P1502R1][p1502] | Standard library header units | |
| [P1612R1][p1612] | Relocate `endian`'s specification | 完了 |
| [P1661R1][p1661] | Remove dedicated precalculated hash lookup interface | 完了 |
| [P1650R0][p1650] | Output `std::chrono::days` with `d` suffix | 完了 |
| [P1651R0][p1651] | `bind_front` should not unwrap `reference_wrapper` | 完了 |
| [P1065R2][p1065] | Constexpr `invoke` | 完了 |
| [P1207R4][p1207] | Movability of single-pass iterators | 完了 |
| [P1035R7][p1035] | Input range adaptors | |
| [P1638R1][p1638] | `basic_istream_view::iterator` should not be copyable | |
| [P1522R1][p1522] | Iterator difference type and integer overflow | `<iterator>`の部分は完了 |
| [P1004R2][p1004] | Making `std::vector` constexpr | 完了 |
| [P0980R1][p0980] | Making `std::string` constexpr | 完了 |
| [P0660R10][p0660] | Stop token and joining thread | 完了 |
| [P1474R1][p1474] | Helpful pointers for `ContiguousIterator` | `<iterator>`の部分は完了 |
| [P1523R1][p1523] | Views and size types | |
| [P0466R5][p0466] | Layout-compatibility and pointer-interconvertibility traits | 完了 |
| [P1208R6][p1208] | `source_location` | 完了 |
| [P1855R0][p1855] | Make `<compare>` freestanding | 完了 |
| [P1690R1][p1690] | Refinement proposal for P0919 heterogeneous lookup for unordered containers | 完了 |
| [P1872R0][p1872] | `span` should have `size_type`, not `index_type` | 完了 |
| [P1965R0][p1965] | Hidden friends | 完了 |
| [P1716R3][p1716] | `ranges` comparison algorithms are over-constrained | |
| [P1869R1][p1869] | Rename `condition_variable_any` interruptible wait methods | 完了 |
| [P1961R0][p1961] | Harmonizing the definitions of total order for pointers | |
| [P1878R1][p1878] | Constraining `readable` types | |
| [P1871R1][p1871] | Concept traits should be named after concepts | 完了 |
| [P1456R1][p1456] | Move-only views | |
| [P1391R4][p1391] | Range constructor for `std::string_view` | 完了 |
| [P1394R4][p1394] | Range constructor for `std::span` | 完了 |
| [P1862R1][p1862] | Ranges adaptors for non-copyable iterators | |
| [P1870R1][p1870] | `forwarding-range<T>` is too subtle" | |
| [P1865R1][p1865] | Add `max()` to `latch` and `barrier` | 完了 |
| [P1960R0][p1960] | NB comment changes reviewed by SG1 | 完了 |
| [P1902R1][p1902] | Missing feature-test macros 2017-2019 | |
| [P0883R2][p0883] | Fixing atomic initialization | 完了 |
| [P1959R0][p1959] | Remove `std::weak_equality` and `std::strong_equality` | 完了 |
| [P1892R1][p1892] | Extended locale-specific presentation specifiers for `std::format` | |
| [P1645R1][p1645] | `constexpr` for `<numeric>` algorithms | 完了 |
| [P1718R2][p1718] | Mandating the standard library: Clause 25 - Algorithms library | |
| [P1719R2][p1719] | Mandating the standard library: Clause 26 - Numerics library | |
| [P1686R2][p1686] | Mandating the standard library: Clause 27 - Time library | |
| [P1720R2][p1720] | Mandating the standard library: Clause 28 - Localization library | |
| [P1721R2][p1721] | Mandating the standard library: Clause 29 - Input/Output library | |
| [P1722R2][p1722] | Mandating the standard library: Clause 30 - Regular Expression library | |
| [P1723R2][p1723] | Mandating the standard library: Clause 31 - Atomics library | |
| [P1622R3][p1622] | Mandating the standard library: Clause 32 - Thread support library | |
| [P2051R0][p2051] | C++ Standard Library Issues to be moved in Prague | `span`, `chrono`, `lexicographical_compare_three_way`は完了 |
| [P2117R0][p2117] | C++ Standard Library Issues Resolved Directly In Prague | `span`, `chrono`, `to_address`は完了 |
| [P1981R0][p1981] | Rename `leap` to `leap_second` | 完了 |
| [P1982R0][p1982] | Rename `link` to `time_zone_link` | 完了 |
| [P2101R0][p2101] | "Models" subsumes "satisfies" (Wording for US298 and US300) | 完了 |
| [R1115R3][p1115] | Improving the Return Value of Erase-Like Algorithms II: Free `erase`/`erase_if` | 完了 |
| [P2102R0][p2102] | Make "implicit expression variations" more explicit (Wording for US185) | |
| [P1994R1][p1994] | `elements_view` needs its own `sentinel` | |
| [P1868R2][p1868] | 🦄 width: clarifying units of width and precision in `std::format` | |
| [P1956R1][p1956] | On the names of low-level bit manipulation functions | 完了 |
| [P1976R2][p1976] | Fixed-size `span` construction from dynamic range | 完了 |
| [P1964R2][p1964] | Wording for boolean-testable | `<concepts>`部分のみ完了 |
| [P2091R0][p2091] | Issues with range access customization point objects | |
| [P0586R2][p0586] | Safe integral comparisons (NB DE 208からword changeあり) | 完了 |
| [P1831R1][p1831] | Deprecating `volatile`: library (NB CZ 004, NB CA 210, NB US 211からword changeあり) | 完了 |
| [P1973R1][p1973] | Rename `_default_init` functions (NB DE 002からword changeあり) | 完了 |
| [P1243R4][p1243] | Rangify new algorithms | |
| [P2106R0][p2106] | Alternative wording for GB315 and GB316 | |
| [P1739R4][p1739] | Avoid template bloat for `safe_ranges` in combination with "subrange-y" view adaptors | |
| [P2116R0][p2116] | Remove tuple-like protocol support from fixed-extent `span` | 完了 |
| [P1970R2][p1970] | Consistency for `size` functions: add `ranges::ssize` | |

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
[p0754]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0754r2.pdf
[p0809]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0809r0.pdf
[p0355]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0355r7.html
[p0966]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0966r1.html
[p0551]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0551r3.pdf
[p0753]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0753r2.pdf
[p0122]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0122r7.pdf
[p0858]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0858r0.html
[p0476]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0476r2.html
[p0788]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0788r3.pdf
[p0458]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0458r2.html
[p0759]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0759r1.html
[p1023]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1023r0.pdf
[p0769]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0769r2.pdf
[p0887]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0887r1.pdf
[p0879]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0879r0.html
[p0758]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0758r1.html
[p0556]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0556r3.html
[p0019]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0019r8.html
[p0935]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0935r0.html
[p0646]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0646r1.pdf
[p0619]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0619r4.html
[p0898]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0898r3.pdf
[p1123]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1123r0.html
[p0487]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0487r1.html
[p0602]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0602r4.html
[p0655]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0655r1.pdf
[p0972]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0972r0.pdf
[p1006]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1006r1.pdf
[p1032]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1032r1.html
[p1148]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1148r0.pdf
[p0318]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0318r1.pdf
[p0357]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0357r3.html
[p0608]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0608r3.html
[p0771]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0771r1.pdf
[p1007]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1007r3.pdf
[p1020]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1020r1.html
[p1285]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1285r0.pdf
[p1248]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1248r1.html
[p0591]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0591r4.pdf
[p0899]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0899r1.html
[p1085]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1085r2.md
[p1165]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1165r1.html
[p0896]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0896r4.pdf
[p0356]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0356r5.html
[p0919]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0919r3.html
[p1209]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1209r0.html
[p0339]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0339r6.pdf
[p0340]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0340r3.html
[p0738]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0738r2.html
[p1458]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1458r1.pdf
[p1459]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1459r1.pdf
[p1462]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1462r1.html
[p1463]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1463r1.pdf
[p1464]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1464r1.pdf
[p1164]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1164r1.pdf
[p0811]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0811r3.html
[p1001]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1001r2.html
[p1227]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1227r2.html
[p1252]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1252r2.pdf
[p1024]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1024r3.pdf
[p0920]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0920r2.html
[p1357]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1357r1.pdf
[p1355]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1355r2.html
[p0553]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0553r4.html
[p1424]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1424r1.html
[p0645]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0645r10.html
[p1361]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1361r2.pdf
[p1652]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1652r1.html
[p0631]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0631r8.pdf
[p1135]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1135r6.html
[p1643]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1643r1.html
[p1644]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1644r0.html
[p1466]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1466r3.html
[p1754]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1754r1.pdf
[p1614]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1614r2.html
[p0325]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0325r4.html
[p0408]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0408r7.pdf
[p1423]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1423r3.html
[p1502]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1502r1.html
[p1612]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1612r1.pdf
[p1661]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1661r1.html
[p1650]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1650r0.html
[p1651]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1651r0.html
[p1065]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1065r2.html
[p1207]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1207r4.pdf
[p1035]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1035r7.pdf
[p1638]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1638r1.pdf
[p1522]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1522r1.pdf
[p1004]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1004r2.pdf
[p0980]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0980r1.pdf
[p0660]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0660r10.pdf
[p1474]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1474r1.pdf
[p1523]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1523r1.pdf
[p0466]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0466r5.pdf
[p1208]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1208r6.pdf
[p1855]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1855r0.html
[p1690]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1690r1.html
[p1872]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1872r0.pdf
[p1965]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1965r0.pdf
[p1716]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1716r3.html
[p1869]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1869r1.html
[p1961]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1961r0.pdf
[p1878]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1878r1.pdf
[p1871]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1871r1.html
[p1456]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1456r1.pdf
[p1391]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1391r4.pdf
[p1394]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1394r4.pdf
[p1862]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1862r1.pdf
[p1870]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1870r1.html
[p1865]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1865r1.html
[p1960]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1960r0.html
[p1902]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1902r1.html
[p0883]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0883r2.pdf
[p1959]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1959r0.html
[p1892]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1892r1.pdf
[p1645]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1645r1.html
[p1718]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1718r2.pdf
[p1719]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1719r2.pdf
[p1686]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1686r2.pdf
[p1720]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1720r2.pdf
[p1721]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1721r2.pdf
[p1722]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1722r2.pdf
[p1723]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1723r2.pdf
[p1622]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1622r3.pdf
[p2051]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2051r0.html
[p2117]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2117r0.html
[p1981]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1981r0.html
[p1982]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1982r0.html
[p2101]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2101r0.html
[p1115]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1115r3.pdf
[p2102]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2102r0.html
[p1994]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1994r1.html
[p1868]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1868r2.html
[p1956]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1956r1.pdf
[p1976]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1976r2.html
[p1964]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1964r2.html
[p2091]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2091r0.pdf
[p0586]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p0586r2.html
[p1831]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1831r1.html
[p1973]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1973r1.pdf
[p1243]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1243r4.pdf
[p2106]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2106r0.html
[p1739]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1739r4.html
[p2116]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2116r0.html
[p1970]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1970r2.html


## Core Issueへの対応

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|------------|
| [1893][cwg1893] | Function-style cast with braced-init-lists and empty pack expansions | |
| [1910][cwg1910] | "Shall" requirement applied to runtime behavior | |
| [1983][cwg1983] | Inappropriate use of virt-specifier | |
| [2059][cwg2059] | Linkage and deduced return types | |
| [2081][cwg2081] | Deduced return type in redeclaration or specialization of function template | |
| [2088][cwg2088] | Late tiebreakers in partial ordering | |
| [2092][cwg2092] | Deduction failure and overload resolution | |
| [2164][cwg2164] | Name hiding and using-directives | |
| [2226][cwg2226] | Xvalues vs lvalues in conditional expressions | |
| [2227][cwg2227] | Destructor access and default member initializers | |
| [2229][cwg2229] | Volatile unnamed bit-fields | |
| [2234][cwg2234] | Missing rules for simple-template-id as class-name | |
| [2235][cwg2235] | Partial ordering and non-dependent types | |
| [2237][cwg2237] | Can a template-id name a constructor? | |
| [2255][cwg2255] | Instantiated static data member templates | |
| [2260][cwg2260] | Explicit specializations of deleted member functions | |
| [2299][cwg2299] | `constexpr` vararg functions | |
| [2254][cwg2254] | Standard-layout classes and bit-fields | |
| [2293][cwg2293] | Requirements for simple-template-id used as a class-name | |
| [2294][cwg2294] | Dependent auto static data members | |
| [2321][cwg2321] | Conditional operator and cv-qualified class prvalues | |
| [2322][cwg2322] | Substitution failure and lexical order | |
| [2339][cwg2339] | Underspecified template arguments in structured bindings | |
| [2233][cwg2233] | Function parameter packs following default arguments | |
| [2249][cwg2249] | identifiers and id-expressions | |
| [2285][cwg2285] | Issues with structured bindings | |
| [2351][cwg2351] | void{} | |
| [2356][cwg2356] | Base class copy and move constructors should not be inherited | |
| [2359][cwg2359] | Unintended copy initialization with designated initializers (not a DR) | |
| [1636][cwg1636] | Bits required for negative enumerator values superseded by CWG Motion 10 | |
| [1781][cwg1781] | Converting from `nullptr_t` to `bool` in overload resolution | |
| [2133][cwg2133] | Converting `std::nullptr_t` to `bool` resolved by resolution to CWG1781 | |
| [2373][cwg2373] | Incorrect handling of static member function templates in partial ordering | |
| [2256][cwg2256] | Lifetime of trivially-destructible objects | |
| [2267][cwg2267] | Copy-initialization of temporary in reference direct-initialization | |
| [2278][cwg2278] | Copy elision in constant expressions reconsidered | |
| [2303][cwg2303] | Partial ordering and recursive variadic inheritance | |
| [2309][cwg2309] | Restrictions on nested statements within `constexpr` functions | |
| [2310][cwg2310] | Type completeness and derived-to-base pointer conversions | |
| [2317][cwg2317] | Self-referential default member initializers | |
| [2318][cwg2318] | Nondeduced contexts in deduction from a braced-init-list | |
| [2330][cwg2330] | Missing references to variable templates | |
| [2331][cwg2331] | Redundancy in description of class scope not applied | |
| [2332][cwg2332] | template-name as simple-type-name vs injected-class-name | |
| [2336][cwg2336] | Destructor characteristics vs potentially-constructed subobjects | |
| [2352][cwg2352] | Similar types and reference binding | |
| [2358][cwg2358] | Explicit capture of value | |
| [2360][cwg2360] | `[[maybe_unused]]` and structured bindings | |
| [581][cwg581]   | Can a templated constructor be explicitly instantiated or specialized? | |
| [1937][cwg1937] | Incomplete specification of function pointer from lambda | |
| [1938][cwg1938] | Should hosted/freestanding be implementation-defined? | |
| [2020][cwg2020] | Inadequate description of odr-use of implicitly-invoked functions | |
| [2051][cwg2051] | Simplifying alias rules | |
| [2083][cwg2083] | Incorrect cases of odr-use | |
| [2103][cwg2103] | Lvalue-to-rvalue conversion is irrelevant in odr-use of a reference resolved by 2083 | |
| [2170][cwg2170] | Unclear definition of odr-use for arrays resolved by 2083 | |
| [2257][cwg2257] | Lifetime extension of references vs exceptions | |
| [2266][cwg2266] | Has dependent type vs is type-dependent | |
| [2289][cwg2289] | Uniqueness of structured binding names | |
| [2353][cwg2353] | Potential results of a member access expression for a static data member | |
| [2354][cwg2354] | Extended alignment and object representation | |
| [2365][cwg2365] | Confusing specification for `dynamic_cast` | |
| [2368][cwg2368] | Differences in relational and three-way constant comparisons | |
| [2372][cwg2372] | Incorrect matching rules for block-scope extern declarations | |
| [2379][cwg2379] | Missing prohibition against `constexpr` in friend declaration | |
| [2380][cwg2380] | capture-default makes too many references odr-usable | |
| [2381][cwg2381] | Composite pointer type of pointers to plain and noexcept member functions | |
| [2384][cwg2384] | Conversion function templates and qualification conversions | |
| [2385][cwg2385] | Lookup for conversion-function-ids | |
| [2386][cwg2386] | `tuple_size` requirements for structured binding | |
| [2387][cwg2387] | Linkage of const-qualified variable template | |
| [2394][cwg2394] | Const-default-constructible for members | |
| [682][cwg682] | Missing description of lookup of template aliases | |
| [2207][cwg2207] | Alignment of allocation function return value | |
| [2300][cwg2300] | Lambdas in multiple definitions | |
| [2366][cwg2366] | Can default initialization be constant initialization? | |
| [2376][cwg2376] | Class template argument deduction with array declarator | |
| [2390][cwg2390] | Is the argument of `__has_cpp_attribute` macro-expanded? | |
| [2400][cwg2400] | Constexpr virtual functions and temporary objects | |
| [2404][cwg2404] | `[[no_unique_address]]` and allocation order | |
| [2406][cwg2406] | `[[fallthrough]]` attribute and iteration statements | |
| [2418][cwg2418] | Missing cases in definition of "usable in constant expressions" | |
| [2280][cwg2280] | Matching a usual deallocation function with placement `new` | |
| [2382][cwg2382] | Array allocation overhead for non-allocating placement `new` | |
| [2416][cwg2416] | Explicit specializations vs `constexpr` and `consteval` | |
| [2441][cwg2441] | Inline function parameters | |
| [1621][cwg1621] | Member initializers in anonymous unions | |
| [2126][cwg2126] | Lifetime-extended temporaries in constant expressions | |
| [2282][cwg2282] | Consistency with mismatched aligned/non-over-aligned allocation/deallocation functions | |
| [2347][cwg2347] | Passing short scoped enumerations to ellipsis | |
| [2374][cwg2374] | Overly permissive specification of `enum` direct-list-initialization | |
| [2399][cwg2399] | Unclear referent of “expression” in assignment-expression | |
| [2419][cwg2419] | Loss of generality treating pointers to objects as one-element arrays | |
| [2422][cwg2422] | Incorrect grammar for deduction-guide | |
| [2424][cwg2424] | `constexpr` initialization requirements for variant members | |
| [2426][cwg2426] | Reference to destructor that cannot be invoked | |
| [2427][cwg2427] | Deprecation of volatile operands and unevaluated contexts | |
| [2429][cwg2429] | Initialization of `thread_local` variables referenced by lambdas | |
| [2430][cwg2430] | Completeness of return and parameter types of member functions | |
| [2431][cwg2431] | Full-expressions and temporaries bound to references | |
| [2432][cwg2432] | Return types for defaulted `<=>` | |
| [2433][cwg2433] | Variable templates in the ODR | |
| [2437][cwg2437] | Conversion of `std::strong_ordering` in a defaulted `operator<=>` | |
| [2439][cwg2439] | Undefined term in definition of "usable in constant expressions" resolved by CWG 2126 | |
| [2442][cwg2442] | Incorrect requirement for default arguments | |

C++20の規格書には入らずC++23扱いだが、実際にはC++20に含まれる変更：

| CWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|------------|
| [P1787R6](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1787r6.html) | Declarations and where to find them | 完了 |

[cwg1893]: https://wg21.cmeerw.net/cwg/issue1893
[cwg1910]: https://wg21.cmeerw.net/cwg/issue1910
[cwg1983]: https://wg21.cmeerw.net/cwg/issue1983
[cwg2059]: https://wg21.cmeerw.net/cwg/issue2059
[cwg2081]: https://wg21.cmeerw.net/cwg/issue2081
[cwg2088]: https://wg21.cmeerw.net/cwg/issue2088
[cwg2092]: https://wg21.cmeerw.net/cwg/issue2092
[cwg2164]: https://wg21.cmeerw.net/cwg/issue2164
[cwg2226]: https://wg21.cmeerw.net/cwg/issue2226
[cwg2227]: https://wg21.cmeerw.net/cwg/issue2227
[cwg2229]: https://wg21.cmeerw.net/cwg/issue2229
[cwg2234]: https://wg21.cmeerw.net/cwg/issue2234
[cwg2235]: https://wg21.cmeerw.net/cwg/issue2235
[cwg2237]: https://wg21.cmeerw.net/cwg/issue2237
[cwg2255]: https://wg21.cmeerw.net/cwg/issue2255
[cwg2260]: https://wg21.cmeerw.net/cwg/issue2260
[cwg2299]: https://wg21.cmeerw.net/cwg/issue2299
[cwg2254]: https://wg21.cmeerw.net/cwg/issue2254
[cwg2293]: https://wg21.cmeerw.net/cwg/issue2293
[cwg2294]: https://wg21.cmeerw.net/cwg/issue2294
[cwg2321]: https://wg21.cmeerw.net/cwg/issue2321
[cwg2322]: https://wg21.cmeerw.net/cwg/issue2322
[cwg2339]: https://wg21.cmeerw.net/cwg/issue2339
[cwg2233]: https://wg21.cmeerw.net/cwg/issue2233
[cwg2249]: https://wg21.cmeerw.net/cwg/issue2249
[cwg2285]: https://wg21.cmeerw.net/cwg/issue2285
[cwg2351]: https://wg21.cmeerw.net/cwg/issue2351
[cwg2356]: https://wg21.cmeerw.net/cwg/issue2356
[cwg2359]: https://wg21.cmeerw.net/cwg/issue2359
[cwg1636]: https://wg21.cmeerw.net/cwg/issue1636
[cwg1781]: https://wg21.cmeerw.net/cwg/issue1781
[cwg2133]: https://wg21.cmeerw.net/cwg/issue2133
[cwg2373]: https://wg21.cmeerw.net/cwg/issue2373
[cwg2256]: https://wg21.cmeerw.net/cwg/issue2256
[cwg2267]: https://wg21.cmeerw.net/cwg/issue2267
[cwg2278]: https://wg21.cmeerw.net/cwg/issue2278
[cwg2303]: https://wg21.cmeerw.net/cwg/issue2303
[cwg2309]: https://wg21.cmeerw.net/cwg/issue2309
[cwg2310]: https://wg21.cmeerw.net/cwg/issue2310
[cwg2317]: https://wg21.cmeerw.net/cwg/issue2317
[cwg2318]: https://wg21.cmeerw.net/cwg/issue2318
[cwg2330]: https://wg21.cmeerw.net/cwg/issue2330
[cwg2331]: https://wg21.cmeerw.net/cwg/issue2331
[cwg2332]: https://wg21.cmeerw.net/cwg/issue2332
[cwg2336]: https://wg21.cmeerw.net/cwg/issue2336
[cwg2352]: https://wg21.cmeerw.net/cwg/issue2352
[cwg2358]: https://wg21.cmeerw.net/cwg/issue2358
[cwg2360]: https://wg21.cmeerw.net/cwg/issue2360
[cwg581]: https://wg21.cmeerw.net/cwg/issue581
[cwg1937]: https://wg21.cmeerw.net/cwg/issue1937
[cwg1938]: https://wg21.cmeerw.net/cwg/issue1938
[cwg2020]: https://wg21.cmeerw.net/cwg/issue2020
[cwg2051]: https://wg21.cmeerw.net/cwg/issue2051
[cwg2083]: https://wg21.cmeerw.net/cwg/issue2083
[cwg2103]: https://wg21.cmeerw.net/cwg/issue2103
[cwg2170]: https://wg21.cmeerw.net/cwg/issue2170
[cwg2257]: https://wg21.cmeerw.net/cwg/issue2257
[cwg2266]: https://wg21.cmeerw.net/cwg/issue2266
[cwg2289]: https://wg21.cmeerw.net/cwg/issue2289
[cwg2353]: https://wg21.cmeerw.net/cwg/issue2353
[cwg2354]: https://wg21.cmeerw.net/cwg/issue2354
[cwg2365]: https://wg21.cmeerw.net/cwg/issue2365
[cwg2368]: https://wg21.cmeerw.net/cwg/issue2368
[cwg2372]: https://wg21.cmeerw.net/cwg/issue2372
[cwg2379]: https://wg21.cmeerw.net/cwg/issue2379
[cwg2380]: https://wg21.cmeerw.net/cwg/issue2380
[cwg2381]: https://wg21.cmeerw.net/cwg/issue2381
[cwg2384]: https://wg21.cmeerw.net/cwg/issue2384
[cwg2385]: https://wg21.cmeerw.net/cwg/issue2385
[cwg2386]: https://wg21.cmeerw.net/cwg/issue2386
[cwg2387]: https://wg21.cmeerw.net/cwg/issue2387
[cwg2394]: https://wg21.cmeerw.net/cwg/issue2394
[cwg682]: https://wg21.cmeerw.net/cwg/issue682
[cwg2207]: https://wg21.cmeerw.net/cwg/issue2207
[cwg2300]: https://wg21.cmeerw.net/cwg/issue2300
[cwg2366]: https://wg21.cmeerw.net/cwg/issue2366
[cwg2376]: https://wg21.cmeerw.net/cwg/issue2376
[cwg2390]: https://wg21.cmeerw.net/cwg/issue2390
[cwg2400]: https://wg21.cmeerw.net/cwg/issue2400
[cwg2404]: https://wg21.cmeerw.net/cwg/issue2404
[cwg2406]: https://wg21.cmeerw.net/cwg/issue2406
[cwg2418]: https://wg21.cmeerw.net/cwg/issue2418
[cwg2280]: https://wg21.cmeerw.net/cwg/issue2280
[cwg2382]: https://wg21.cmeerw.net/cwg/issue2382
[cwg2416]: https://wg21.cmeerw.net/cwg/issue2416
[cwg2441]: https://wg21.cmeerw.net/cwg/issue2441
[cwg1621]: https://wg21.cmeerw.net/cwg/issue1621
[cwg2126]: https://wg21.cmeerw.net/cwg/issue2126
[cwg2282]: https://wg21.cmeerw.net/cwg/issue2282
[cwg2347]: https://wg21.cmeerw.net/cwg/issue2347
[cwg2374]: https://wg21.cmeerw.net/cwg/issue2374
[cwg2399]: https://wg21.cmeerw.net/cwg/issue2399
[cwg2419]: https://wg21.cmeerw.net/cwg/issue2419
[cwg2422]: https://wg21.cmeerw.net/cwg/issue2422
[cwg2424]: https://wg21.cmeerw.net/cwg/issue2424
[cwg2426]: https://wg21.cmeerw.net/cwg/issue2426
[cwg2427]: https://wg21.cmeerw.net/cwg/issue2427
[cwg2429]: https://wg21.cmeerw.net/cwg/issue2429
[cwg2430]: https://wg21.cmeerw.net/cwg/issue2430
[cwg2431]: https://wg21.cmeerw.net/cwg/issue2431
[cwg2432]: https://wg21.cmeerw.net/cwg/issue2432
[cwg2433]: https://wg21.cmeerw.net/cwg/issue2433
[cwg2437]: https://wg21.cmeerw.net/cwg/issue2437
[cwg2439]: https://wg21.cmeerw.net/cwg/issue2439
[cwg2442]: https://wg21.cmeerw.net/cwg/issue2442


## Library Issueへの対応

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|------------|
| [2164][lwg2164] | What are the semantics of `vector.emplace(vector.begin(), vector.back())`? | 完了 |
| [2243][lwg2243] | `istream::putback` problem | 完了 |
| [2816][lwg2816] | `resize_file` has impossible postcondition | 完了 |
| [2843][lwg2843] | Unclear behavior of `std::pmr::memory_resource::do_allocate()` | 完了 |
| [2849][lwg2849] | Why does `!is_regular_file(from)` cause `copy_file` to report a "file already exists" error? | 完了 |
| [2851][lwg2851] | `std::filesystem` enum classes are now underspecified | 完了 |
| [2969][lwg2969] | `polymorphic_allocator::construct()` shouldn't pass `resource()` | 完了 |
| [2975][lwg2975] | Missing case for `pair` construction in scoped and polymorphic allocators | 完了 |
| [2989][lwg2989] | `path`'s stream insertion operator lets you insert everything under the sun | 完了 |
| [3000][lwg3000] | `monotonic_memory_resource::do_is_equal` uses `dynamic_cast` unnecessarily | 完了 |
| [3004][lwg3004] | [string.capacity] and [vector.capacity] should specify time complexity for `capacity()` | 完了 |
| [3005][lwg3005] | Destruction order of arrays by `make_shared`/`allocate_shared` only recommended? | 完了 |
| [3007][lwg3007] | `allocate_shared` should rebind allocator to cv-unqualified `value_type` for construction | 完了 |
| [3009][lwg3009] | Including `<string_view>` doesn't provide `std::size/empty/data` | 完了 |
| [3013][lwg3013] | (`recursive_`)`directory_iterator` construction and traversal should not be `noexcept` | 完了 |
| [3014][lwg3014] | More `noexcept` issues with filesystem operations | 完了 |
| [3015][lwg3015] | `copy_options::unspecified` underspecified | 完了 |
| [3017][lwg3017] | `list` `splice` functions should use `addressof` | 完了 |
| [3026][lwg3026] | `filesystem::weakly_canonical` still defined in terms of `canonical(p, base)` | 完了 |
| [3030][lwg3030] | Who shall meet the requirements of `try_lock`? | 完了 |
| [3034][lwg3034] | [P0767R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0767r1.html) breaks previously-standard-layout types | 完了 |
| [3035][lwg3035] | `std::allocator`'s constructors should be `constexpr` | 完了 |
| [3039][lwg3039] | Unnecessary `decay` in `thread` and `packaged_task` | 完了 |
| [3041][lwg3041] | Unnecessary `decay` in `reference_wrapper` | 完了 |
| [3042][lwg3042] | `is_literal_type_v` should be `inline` | 完了 |
| [3043][lwg3043] | Bogus postcondition for `filesystem_error` constructor | 完了 |
| [3045][lwg3045] | `atomic<`floating-point`>` doesn't have `value_type` or `difference_type` | 完了 |
| [3048][lwg3048] | `transform_reduce(exec, first1, last1, first2, init)` discards execution policy | 完了 |
| [3051][lwg3051] | Floating point classifications were inadvertently changed in [P0175](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0175r1.html) | 完了 |
| [2946][lwg2946] | [LWG 2758](https://wg21.cmeerw.net/lwg/issue2758)'s resolution missed further corrections | 完了 |
| [3075][lwg3075] | `basic_string` needs deduction guides from `basic_string_view` | 完了 |
| [2139][lwg2139] | What is a user-defined type? | 対応不要（規格の用語定義・editorial変更） |
| [2970][lwg2970] | Return type of `std::visit` misspecified | 完了 |
| [3058][lwg3058] | Parallel `adjacent_difference` shouldn't require creating temporaries | 完了 |
| [3062][lwg3062] | Unnecessary `decay_t` in `is_execution_policy_v` should be `remove_cvref_t` | 対応不要（is_execution_policyの内部詳細で本文非記載） |
| [3067][lwg3067] | `recursive_directory_iterator::pop` must invalidate | 完了 |
| [3074][lwg3074] | Non-member functions for `valarray` should only deduce from the `valarray` | 完了 |
| [3076][lwg3076] | `basic_string` CTAD ambiguity | 完了 |
| [3079][lwg3079] | LWG 2935 forgot to fix the `existing_p` overloads of `create_directory` | 完了 |
| [3080][lwg3080] | Floating point `from_chars` pattern specification breaks round-tripping | 完了 |
| [3083][lwg3083] | What should `ios::iword(-1)` do? | 完了 |
| [3094][lwg3094] | [time.duration.io] p4 makes surprising claims about encoding | 完了 |
| [3100][lwg3100] | Unnecessary and confusing "empty span" wording | 完了 |
| [3102][lwg3102] | Clarify span iterator and `const_iterator` behavior | 完了 |
| [3104][lwg3104] | Fixing `duration` division | 完了 |
| [2511][lwg2511] | Guaranteed copy elision for piecewise construction | 対応不要（ステータスがResolvedでC++20非採択。WPへの変更なし） |
| [2183][lwg2183] | Muddled allocator requirements for `match_results` constructors | 完了 |
| [2184][lwg2184] | Muddled allocator requirements for `match_results` assignments | 完了 |
| [2412][lwg2412] | `promise::set_value()` and `promise::get_future()` should not race | 完了 |
| [2682][lwg2682] | `filesystem::copy()` won't create a symlink to a directory | 完了 |
| [2936][lwg2936] | Path comparison is defined in terms of the generic format | 完了 |
| [2943][lwg2943] | Problematic specification of the wide version of `basic_filebuf::open` | 完了 |
| [2995][lwg2995] | `basic_stringbuf` default constructor forbids it from using SSO capacity | 完了 |
| [2996][lwg2996] | Missing rvalue overloads for `shared_ptr` operations | 完了 |
| [3008][lwg3008] | `make_shared` (sub)object destruction semantics are not specified | 完了 |
| [3025][lwg3025] | Map-like container deduction guides should use `pair<Key, T>`, not `pair<const Key, T>` | 完了 |
| [3031][lwg3031] | Algorithms and predicates with non-const reference arguments | 対応不要（アルゴリズム要件節の変更で、要件定義を解説する専用ページが存在しない） |
| [3037][lwg3037] | `polymorphic_allocator` and incomplete types | 完了 |
| [3038][lwg3038] | `polymorphic_allocator::allocate` should not allow integer overflow to create vulnerabilities | 完了 |
| [3054][lwg3054] | `uninitialized_copy` appears to not be able to meet its exception-safety guarantee | 完了 |
| [3065][lwg3065] | LWG 2989 missed that all path's other operators should be hidden friends as well | 完了 |
| [3096][lwg3096] | `path::lexically_relative` is confused by trailing slashes | 完了 |
| [3116][lwg3116] | OUTERMOST_ALLOC_TRAITS needs `remove_reference_t` | 完了 |
| [3122][lwg3122] | `__cpp_lib_chrono_udls` was accidentally dropped | 完了 |
| [3127][lwg3127] | `basic_osyncstream::rdbuf` needs a `const_cast` | 完了 |
| [3128][lwg3128] | `strstream::rdbuf` needs a const_cast | 対応不要（strstream/istrstream/ostrstreamの専用ページがcpprefjpに存在しない） |
| [3129][lwg3129] | `regex_token_iterator` constructor uses wrong pointer arithmetic | 完了 |
| [3130][lwg3130] | [input.output] needs many `addressof` | stringstream以外完了 |
| [3131][lwg3131] | `addressof` all the things | 完了 |
| [3132][lwg3132] | Library needs to ban macros named expects or ensures | 対応不要（予約マクロ名規定[macro.names]の解説ページが存在しない） |
| [3137][lwg3137] | Header for `__cpp_lib_to_chars` | 完了 |
| [3140][lwg3140] | COMMON_REF is unimplementable as specified
| [3145][lwg3145] | `file_clock` breaks ABI for C++17 implementations | 完了 |
| [3147][lwg3147] | Definitions of likely and unlikely are likely to cause problems | 対応不要（likely/unlikelyのマクロ名衝突規定の解説ページが存在しない） |
| [3148][lwg3148] | `<concepts>` should be freestanding | 完了 |
| [3153][lwg3153] | `Common` and `common_type` have too little in common | 完了 |
| [3154][lwg3154] | `Common` and `CommonReference` have a common defect | 完了 |
| [3160][lwg3160] | `atomic_ref() = delete;` should be deleted | 完了 |
| [3012][lwg3012] | `atomic` is unimplementable for non-`is_trivially_copy_constructible` `T` | 完了 |
| [3040][lwg3040] | `basic_string_view::starts_with` Effects are incorrect | 完了 |
| [3077][lwg3077] | (`push`&#x7C;`emplace`)`_back` should invalidate the end iterator | 完了 |
| [3087][lwg3087] | One final `&x` in [list.ops] | 完了 |
| [3101][lwg3101] | `span`'s Container constructors need another constraint | 完了 |
| [3112][lwg3112] | `system_error` and `filesystem_error` constructors taking a `string` may not be able to meet their postconditions | `system_error`以外は完了 |
| [3119][lwg3119] | Program-definedness of closure types | 対応不要（program-defined type定義用語の整備で、該当解説ページが存在しない） |
| [3133][lwg3133] | Modernizing numeric type requirements | 対応不要（[numeric.requirements]の文面整理で、該当規格節を文書化していない） |
| [3144][lwg3144] | `span` does not have a `const_pointer` typedef | 完了 |
| [3173][lwg3173] | Enable CTAD for ref-view | 完了 |
| [3179][lwg3179] | `subrange` should always model `Range` | 完了 |
| [3180][lwg3180] | Inconsistently named return type for `ranges::minmax_element` | 完了 |
| [3182][lwg3182] | Specification of `Same` could be clearer | 完了 |
| [3209][lwg3209] | Expression in `year::ok()` returns clause is ill-formed | 完了 |
| [3208][lwg3208] | `Boolean`'s expression requirements are ordered inconsistently | 完了 |
| [3206][lwg3206] | `year_month_day` conversion to `sys_days` uses not-existing member function | 完了 |
| [3202][lwg3202] | P0318R1 was supposed to be revised | 完了 |
| [3199][lwg3199] | `istream >> bitset<0>` fails | 完了 |
| [3198][lwg3198] | Bad constraint on `std::span::span()` | 完了 |
| [3196][lwg3196] | `std::optional<T>` is ill-formed if `T` is an array | 完了 |
| [3191][lwg3191] | `std::ranges::shuffle` synopsis does not match algorithm definition | 完了 |
| [3187][lwg3187] | P0591R4 reverted DR 2586 fixes to `scoped_allocator_adaptor::construct()` | 完了 |
| [3186][lwg3186] | Ranges `remove`, `partition`, and `partial_sort_copy` algorithms discard useful information | 完了 |
| [3185][lwg3185] | Uses-allocator construction functions missing `constexpr` and `noexcept` | 完了 |
| [3184][lwg3184] | Inconsistencies in `bind_front` wording | 対応なし |
| [3183][lwg3183] | Normative permission to specialize ranges variable templates | 完了（本文反映済み、参照追加） |
| [3169][lwg3169] | Ranges permutation generators discard useful information | 完了 |
| [3158][lwg3158] | `tuple(allocator_arg_t, const Alloc&)` should be conditionally `explicit` | 完了 |
| [3055][lwg3055] | `path::operator+=(single-character)` misspecified | 完了 |
| [2899][lwg2899] | `is_(nothrow_)move_constructible` and `tuple`, `optional` and `unique_ptr` | 完了 |
| [3070][lwg3070] | `path::lexically_relative` causes surprising results if a filename can also be a root-name | 完了 |
| [3103][lwg3103] | Errors in taking subview of `span` should be ill-formed where possible | 完了 |
| [3149][lwg3149] | `default_constructible` should require default initialization | 完了 |
| [3190][lwg3190] | `std::allocator::allocate` sometimes returns too little storage | 完了 |
| [3218][lwg3218] | Modifier for `%d` parse flag does not match POSIX and format specification | 完了 |
| [3221][lwg3221] | Result of `year_month` arithmetic with `months` is ambiguous | 完了 |
| [3222][lwg3222] | [P0574R1](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0574r1.html) introduced preconditions on non-existent parameters | 完了 |
| [3224][lwg3224] | `zoned_time` constructor from `TimeZonePtr` does not specify initialization of `tp_` | 完了 |
| [3225][lwg3225] | `zoned_time` converting constructor shall not be `noexcept` | 完了 |
| [3230][lwg3230] | Format specifier `%y`/`%Y` is missing locale alternative versions | 完了 |
| [3231][lwg3231] | `year_month_day_last::day` specification does not cover `!ok()` values | 完了 |
| [3232][lwg3232] | Inconsistency in `zoned_time` deduction guides | 完了 |
| [3235][lwg3235] | `parse` manipulator without abbreviation is not callable | 完了 |
| [3241][lwg3241] | chrono-spec grammar ambiguity in [time.format] | 対応なし |
| [3244][lwg3244] | Constraints for `Source` in [fs.path.req] insufficiently constrainty | 完了 |
| [3245][lwg3245] | Unnecessary restriction on `%p` parse specifier | 完了 |
| [3246][lwg3246] | What are the constraints on the template parameter of `basic_format_arg`? | 完了 |
| [3253][lwg3253] | `basic_syncbuf::basic_syncbuf()` should not be `explicit` | 完了 |
| [3256][lwg3256] | Feature testing macro for `constexpr` algorithms | 完了 |
| [3257][lwg3257] | Missing feature testing macro update from [P0858](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0858r0.html) | 完了 |
| [3259][lwg3259] | The definition of constexpr iterators should be adjusted | 対応不要（constexpr iteratorsの定義文整理で、該当解説ページが存在しない） |
| [3266][lwg3266] | `to_chars(bool)` should be deleted | 完了 |
| [3272][lwg3272] | `%I%p` should parse/format duration since midnight | 完了 |
| [3273][lwg3273] | Specify `weekday_indexed` to range of `[0, 7]` | 完了 |
| [3274][lwg3274] | Missing feature test macro for `<span>` | 完了 |
| [3276][lwg3276] | Class `split_view::outer_iterator::value_type` should inherit from `view_interface` | 対応不要（exposition-only内部型の継承という実装詳細で、記載対象外） |
| [3277][lwg3277] | Pre-increment on prvalues is not a requirement of `weakly_incrementable` | 完了 |

C++20の規格書には入らずC++23扱いだが、実際にはC++20に含まれる変更：

| LWG DR | タイトル | 対応状況(空 or 完了 or 対応しない or 担当名) |
|-------|----------|------------|
| [3483][lwg3483] | `transform_view::iterator`'s difference is overconstrained | 対応不要（実際はC++23採択。transform_view内部イテレータのoperator-を文書化していない） |
| [3482][lwg3482] | `drop_view`'s const begin should additionally require `sized_range` | 完了（実際はC++23採択。const begin()にsized_range制約を追加＋参照） |
| [3477][lwg3477] | Simplify constraints for semiregular-box | 完了（実際はC++23採択。本文反映済み、参照追加） |
| [3476][lwg3476] | `thread` and `jthread` constructors require that the parameters be move-constructible but never move construct the parameters | 完了（実際はC++23採択。ムーブ構築可能要件の削除を参照で記載） |
| [3474][lwg3474] | Nesting `join_views` is broken because of CTAD | 完了（実際はC++23採択。views::joinの効果を修正＋参照） |
| [3473][lwg3473] | Normative encouragement in non-normative note | 対応不要（実際はC++23採択。format最適化推奨のnote文言整理で本文反映対象なし） |
| [3472][lwg3472] | `counted_iterator` is missing preconditions | 完了 |
| [3467][lwg3467] | `bool` can't be an integer-like type | 完了 |
| [3466][lwg3466] | Specify the requirements for `promise`/`future`/`shared_future` consistently | 完了（実際はC++23採択。promise/future/shared_futureに参照追加） |
| [3465][lwg3465] | `compare_partial_order_fallback` requires `F < E` | 完了 |
| [3461][lwg3461] | `convertible_to`'s description mishandles cv-qualified `void` | 完了 |
| [3460][lwg3460] | Unimplementable `noop_coroutine_handle` guarantees | 完了（実際はC++23採択。本文・参照とも反映済み） |
| [3455][lwg3455] | Incorrect Postconditions on `unique_ptr` move assignment | 完了（実際はC++23採択。unique_ptr/op_assignに参照追加） |
| [3453][lwg3453] | Generic code cannot call `ranges::advance(i, s)` | 完了 |
| [3449][lwg3449] | `take_view` and `take_while_view`'s `sentinel<false>` not comparable with their `const iterator` | 対応不要（実際はC++23採択。説明専用sentinelのoperator==を文書化していない） |
| [3448][lwg3448] | `transform_view`'s `sentinel<false>` not comparable with `iterator<true>` | 対応不要（実際はC++23採択。説明専用sentinelのoperator==/operator-を文書化していない） |
| [3446][lwg3446] | `indirectly_readable_traits` ambiguity for types with both `value_type` and `element_type` | 完了 |
| [3437][lwg3437] | `__cpp_lib_polymorphic_allocator` is in the wrong header | 完了（実際はC++23採択。機能テストマクロのヘッダを<memory_resource>に修正＋参照） |
| [3434][lwg3434] | `ios_base` never reclaims memory for `iarray` and `parray` | 完了（実際はC++23採択。デストラクタのメモリ解放記述＋参照） |
| [3428][lwg3428] | `single_view`'s in place constructor should be explicit | 完了（実際はC++23採択。本文反映済み、参照追加） |
| [3427][lwg3427] | `operator<=>(const shared_ptr<T>&, nullptr_t)` definition ill-formed | 完了（実際はC++23採択。三方比較の戻り値をstatic_cast版に修正＋参照） |
| [3426][lwg3426] | `operator<=>(const unique_ptr<T, D>&, nullptr_t)` can't get no satisfaction | 完了（実際はC++23採択。本文・参照とも反映済み） |
| [3425][lwg3425] | `condition_variable_any` fails to constrain its `Lock` parameters | 対応不要（実際はC++23採択。condition_variable_anyのLock制約のeditorial明確化、本文非記載） |
| [3421][lwg3421] | Imperfect ADL emulation for boolean-testable | 対応不要（実際はC++23採択。boolean-testableのinline namespace内部文言、ページ記述範囲外） |
| [3420][lwg3420] | cpp17-iterator should check that the type looks like an iterator first | 完了（実際はC++23採択。cpp17-iteratorのcopyable位置を修正＋参照） |
| [3419][lwg3419] | [algorithms.requirements]/15 doesn't reserve as many rights as it intends to | 対応不要（実際はC++23採択。[algorithms.requirements]の編集的文言入替、該当ページなし） |
| [3406][lwg3406] | `elements_view::begin()` and `elements_view::end()` have incompatible constraints | 完了（実際はC++23採択。本文反映済み、begin/endに参照追加） |
| [3405][lwg3405] | `common_view`'s converting constructor is bad, too | 完了（実際はC++23採択。本文反映済み、参照追加） |
| [3404][lwg3404] | Finish removing `subrange`'s conversions from `pair`-like | 完了（実際はC++23採択。本文反映済み、参照追加） |
| [3403][lwg3403] | Domain of `ranges::ssize(E)` doesn't match `ranges::size(E)` | 完了（実際はC++23採択。ssizeの効果をranges::sizeベースに修正＋参照） |
| [3306][lwg3306] | `ranges::advance` violates its preconditions | 完了（実際はC++23採択。ranges::advanceの事前条件(2)を緩和＋参照） |
| [3171][lwg3171] | LWG2989 breaks `directory_entry` stream insertion | 完了（実際はC++23採択。directory_entryのoperator<<ページを新規作成＋参照） |
| [3036][lwg3036] | `polymorphic_allocator::destroy` is extraneous | 完了 |
| [3170][lwg3170] | `is_always_equal` added to `std::allocator` makes the standard library treat derived types as always equal | 完了（実際はC++23採択。is_always_equalの非推奨バージョンをC++23に修正、参照は記載済み） |
| [3120][lwg3120] | Unclear behavior of `monotonic_buffer_resource::release()` | 完了（実際はC++23採択。release()の効果を明確化＋参照） |
| [2820][lwg2820] | Clarify `<cstdint>` macros | 対応不要（実際はC++23採択。<cstdint>マクロのeditorial明確化、optionalityは記載済み） |
| [2743][lwg2743] | P0083R3 `node_handle` private members missing "exposition only" comment | 対応不要（実際はC++23採択。node_handleのexposition-onlyコメント追加。私的メンバは非記載） |
| [2731][lwg2731] | Existence of `lock_guard<MutexTypes...>::mutex_type` typedef unclear | 完了（実際はC++23採択。scoped_lockに参照追加） |
| [3464][lwg3464] | `istream::gcount()` can overflow | 完了（実際はC++23採択。gcountのオーバーフロー時挙動を追記＋参照） |
| [3450][lwg3450] | The const overloads of `take_while_view::begin`/`end` are underconstrained | 完了（実際はC++23採択。take_while_view begin/endに参照追加） |
| [3447][lwg3447] | Deduction guides for `take_view` and `drop_view` have different constraints | 完了（実際はC++23採択。take_view推論補助に参照追加） |
| [3432][lwg3432] | Missing requirement for `comparison_category` | 完了（実際はC++23採択。basic_string_view op_compare_3wayに参照追加） |
| [3435][lwg3435] | `three_way_comparable_with<reverse_iterator<int*>, reverse_iterator<const int*>>` | 完了 |
| [3249][lwg3249] | There are no 'pointers' in [atomics.lockfree] | 対応不要（実際はC++23採択。[atomics.lockfree]のeditorial文言明確化、挙動変更なし） |
| [3236][lwg3236] | Random access iterator requirements lack limiting relational operators domain to comparing those from the same range | 対応不要（実際はC++23採択。Cpp17RandomAccessIterator要件表で、独立ページなし） |
| [3211][lwg3211] | `std::tuple<>` should be trivially constructible | 完了（実際はC++23採択。tuple<>のトリビアル構築を追記＋参照） |
| [3195][lwg3195] | What is the stored pointer value of an empty `weak_ptr`? | 完了（実際はC++23採択。weak_ptr op_constructor/op_assignに参照追加） |
| [3143][lwg3143] | `monotonic_buffer_resource` growth policy is unclear | 完了（実際はC++23採択。monotonic_buffer_resourceに参照追加） |
| [3117][lwg3117] | Missing `packaged_task` deduction guides | 完了 |
| [2839][lwg2839] | Self-move-assignment of library types, again | 対応不要（実際はC++23採択。自己ムーブ代入の一般条項変更で、紐付くページなし） |
| [P2315R0](http://open-std.org/jtc1/sc22/wg21/docs/papers/2021/p2315r0.html) | C++ Standard Library Issues to be moved in Virtual Plenary, Feb. 2021 | |
| [P2231R1](https://wg21.link/p2231r1) | Missing `constexpr` in `std::optional` and `std::variant` | 完了 |
| [P2216R3](https://wg21.link/p2216r3) | `std::format` improvements | 完了 |
| [P2281R1](https://wg21.link/p2281r1) | Clarifying range adaptor objects | |
| [P2328R1](https://wg21.link/p2328r1) | `join_view` should join all views of ranges | 完了 |
| [P2325R3](https://wg21.link/p2325r3) | Views should not be required to be default constructible | 完了 |
| [P2210R2](https://wg21.link/p2210r2) | Superior String Splitting | 完了 |
| [P2367R0](https://wg21.link/p2367r0) | Remove misuses of list-initialization from Clause 24 | 完了 |


[lwg2164]: https://wg21.cmeerw.net/lwg/issue2164
[lwg2243]: https://wg21.cmeerw.net/lwg/issue2243
[lwg2816]: https://wg21.cmeerw.net/lwg/issue2816
[lwg2843]: https://wg21.cmeerw.net/lwg/issue2843
[lwg2849]: https://wg21.cmeerw.net/lwg/issue2849
[lwg2851]: https://wg21.cmeerw.net/lwg/issue2851
[lwg2969]: https://wg21.cmeerw.net/lwg/issue2969
[lwg2975]: https://wg21.cmeerw.net/lwg/issue2975
[lwg2989]: https://wg21.cmeerw.net/lwg/issue2989
[lwg3000]: https://wg21.cmeerw.net/lwg/issue3000
[lwg3004]: https://wg21.cmeerw.net/lwg/issue3004
[lwg3005]: https://wg21.cmeerw.net/lwg/issue3005
[lwg3007]: https://wg21.cmeerw.net/lwg/issue3007
[lwg3009]: https://wg21.cmeerw.net/lwg/issue3009
[lwg3013]: https://wg21.cmeerw.net/lwg/issue3013
[lwg3014]: https://wg21.cmeerw.net/lwg/issue3014
[lwg3015]: https://wg21.cmeerw.net/lwg/issue3015
[lwg3017]: https://wg21.cmeerw.net/lwg/issue3017
[lwg3026]: https://wg21.cmeerw.net/lwg/issue3026
[lwg3030]: https://wg21.cmeerw.net/lwg/issue3030
[lwg3034]: https://wg21.cmeerw.net/lwg/issue3034
[lwg3035]: https://wg21.cmeerw.net/lwg/issue3035
[lwg3039]: https://wg21.cmeerw.net/lwg/issue3039
[lwg3041]: https://wg21.cmeerw.net/lwg/issue3041
[lwg3042]: https://wg21.cmeerw.net/lwg/issue3042
[lwg3043]: https://wg21.cmeerw.net/lwg/issue3043
[lwg3045]: https://wg21.cmeerw.net/lwg/issue3045
[lwg3048]: https://wg21.cmeerw.net/lwg/issue3048
[lwg3051]: https://wg21.cmeerw.net/lwg/issue3051
[lwg2946]: https://wg21.cmeerw.net/lwg/issue2946
[lwg3075]: https://wg21.cmeerw.net/lwg/issue3075
[lwg2139]: https://wg21.cmeerw.net/lwg/issue2139
[lwg2970]: https://wg21.cmeerw.net/lwg/issue2970
[lwg3058]: https://wg21.cmeerw.net/lwg/issue3058
[lwg3062]: https://wg21.cmeerw.net/lwg/issue3062
[lwg3067]: https://wg21.cmeerw.net/lwg/issue3067
[lwg3074]: https://wg21.cmeerw.net/lwg/issue3074
[lwg3076]: https://wg21.cmeerw.net/lwg/issue3076
[lwg3079]: https://wg21.cmeerw.net/lwg/issue3079
[lwg3080]: https://wg21.cmeerw.net/lwg/issue3080
[lwg3083]: https://wg21.cmeerw.net/lwg/issue3083
[lwg3094]: https://wg21.cmeerw.net/lwg/issue3094
[lwg3100]: https://wg21.cmeerw.net/lwg/issue3100
[lwg3102]: https://wg21.cmeerw.net/lwg/issue3102
[lwg3104]: https://wg21.cmeerw.net/lwg/issue3104
[lwg2511]: https://wg21.cmeerw.net/lwg/issue2511
[lwg2183]: https://wg21.cmeerw.net/lwg/issue2183
[lwg2184]: https://wg21.cmeerw.net/lwg/issue2184
[lwg2412]: https://wg21.cmeerw.net/lwg/issue2412
[lwg2682]: https://wg21.cmeerw.net/lwg/issue2682
[lwg2936]: https://wg21.cmeerw.net/lwg/issue2936
[lwg2943]: https://wg21.cmeerw.net/lwg/issue2943
[lwg2995]: https://wg21.cmeerw.net/lwg/issue2995
[lwg2996]: https://wg21.cmeerw.net/lwg/issue2996
[lwg3008]: https://wg21.cmeerw.net/lwg/issue3008
[lwg3025]: https://wg21.cmeerw.net/lwg/issue3025
[lwg3031]: https://wg21.cmeerw.net/lwg/issue3031
[lwg3037]: https://wg21.cmeerw.net/lwg/issue3037
[lwg3038]: https://wg21.cmeerw.net/lwg/issue3038
[lwg3054]: https://wg21.cmeerw.net/lwg/issue3054
[lwg3065]: https://wg21.cmeerw.net/lwg/issue3065
[lwg3096]: https://wg21.cmeerw.net/lwg/issue3096
[lwg3116]: https://wg21.cmeerw.net/lwg/issue3116
[lwg3122]: https://wg21.cmeerw.net/lwg/issue3122
[lwg3127]: https://wg21.cmeerw.net/lwg/issue3127
[lwg3128]: https://wg21.cmeerw.net/lwg/issue3128
[lwg3129]: https://wg21.cmeerw.net/lwg/issue3129
[lwg3130]: https://wg21.cmeerw.net/lwg/issue3130
[lwg3131]: https://wg21.cmeerw.net/lwg/issue3131
[lwg3132]: https://wg21.cmeerw.net/lwg/issue3132
[lwg3137]: https://wg21.cmeerw.net/lwg/issue3137
[lwg3140]: https://wg21.cmeerw.net/lwg/issue3140
[lwg3145]: https://wg21.cmeerw.net/lwg/issue3145
[lwg3147]: https://wg21.cmeerw.net/lwg/issue3147
[lwg3148]: https://wg21.cmeerw.net/lwg/issue3148
[lwg3153]: https://wg21.cmeerw.net/lwg/issue3153
[lwg3154]: https://wg21.cmeerw.net/lwg/issue3154
[lwg3160]: https://wg21.cmeerw.net/lwg/issue3160
[lwg3012]: https://wg21.cmeerw.net/lwg/issue3012
[lwg3040]: https://wg21.cmeerw.net/lwg/issue3040
[lwg3077]: https://wg21.cmeerw.net/lwg/issue3077
[lwg3087]: https://wg21.cmeerw.net/lwg/issue3087
[lwg3101]: https://wg21.cmeerw.net/lwg/issue3101
[lwg3112]: https://wg21.cmeerw.net/lwg/issue3112
[lwg3119]: https://wg21.cmeerw.net/lwg/issue3119
[lwg3133]: https://wg21.cmeerw.net/lwg/issue3133
[lwg3144]: https://wg21.cmeerw.net/lwg/issue3144
[lwg3173]: https://wg21.cmeerw.net/lwg/issue3173
[lwg3179]: https://wg21.cmeerw.net/lwg/issue3179
[lwg3180]: https://wg21.cmeerw.net/lwg/issue3180
[lwg3182]: https://wg21.cmeerw.net/lwg/issue3182
[lwg3209]: https://wg21.cmeerw.net/lwg/issue3209
[lwg3208]: https://wg21.cmeerw.net/lwg/issue3208
[lwg3206]: https://wg21.cmeerw.net/lwg/issue3206
[lwg3202]: https://wg21.cmeerw.net/lwg/issue3202
[lwg3199]: https://wg21.cmeerw.net/lwg/issue3199
[lwg3198]: https://wg21.cmeerw.net/lwg/issue3198
[lwg3196]: https://wg21.cmeerw.net/lwg/issue3196
[lwg3191]: https://wg21.cmeerw.net/lwg/issue3191
[lwg3187]: https://wg21.cmeerw.net/lwg/issue3187
[lwg3186]: https://wg21.cmeerw.net/lwg/issue3186
[lwg3185]: https://wg21.cmeerw.net/lwg/issue3185
[lwg3184]: https://wg21.cmeerw.net/lwg/issue3184
[lwg3183]: https://wg21.cmeerw.net/lwg/issue3183
[lwg3169]: https://wg21.cmeerw.net/lwg/issue3169
[lwg3158]: https://wg21.cmeerw.net/lwg/issue3158
[lwg3055]: https://wg21.cmeerw.net/lwg/issue3055
[lwg2899]: https://wg21.cmeerw.net/lwg/issue2899
[lwg3070]: https://wg21.cmeerw.net/lwg/issue3070
[lwg3103]: https://wg21.cmeerw.net/lwg/issue3103
[lwg3149]: https://wg21.cmeerw.net/lwg/issue3149
[lwg3190]: https://wg21.cmeerw.net/lwg/issue3190
[lwg3218]: https://wg21.cmeerw.net/lwg/issue3218
[lwg3221]: https://wg21.cmeerw.net/lwg/issue3221
[lwg3222]: https://wg21.cmeerw.net/lwg/issue3222
[lwg3224]: https://wg21.cmeerw.net/lwg/issue3224
[lwg3225]: https://wg21.cmeerw.net/lwg/issue3225
[lwg3230]: https://wg21.cmeerw.net/lwg/issue3230
[lwg3231]: https://wg21.cmeerw.net/lwg/issue3231
[lwg3232]: https://wg21.cmeerw.net/lwg/issue3232
[lwg3235]: https://wg21.cmeerw.net/lwg/issue3235
[lwg3241]: https://wg21.cmeerw.net/lwg/issue3241
[lwg3244]: https://wg21.cmeerw.net/lwg/issue3244
[lwg3245]: https://wg21.cmeerw.net/lwg/issue3245
[lwg3246]: https://wg21.cmeerw.net/lwg/issue3246
[lwg3253]: https://wg21.cmeerw.net/lwg/issue3253
[lwg3256]: https://wg21.cmeerw.net/lwg/issue3256
[lwg3257]: https://wg21.cmeerw.net/lwg/issue3257
[lwg3259]: https://wg21.cmeerw.net/lwg/issue3259
[lwg3266]: https://wg21.cmeerw.net/lwg/issue3266
[lwg3272]: https://wg21.cmeerw.net/lwg/issue3272
[lwg3273]: https://wg21.cmeerw.net/lwg/issue3273
[lwg3274]: https://wg21.cmeerw.net/lwg/issue3274
[lwg3276]: https://wg21.cmeerw.net/lwg/issue3276
[lwg3277]: https://wg21.cmeerw.net/lwg/issue3277
[lwg3483]: https://wg21.cmeerw.net/lwg/issue3483
[lwg3482]: https://wg21.cmeerw.net/lwg/issue3482
[lwg3477]: https://wg21.cmeerw.net/lwg/issue3477
[lwg3476]: https://wg21.cmeerw.net/lwg/issue3476
[lwg3474]: https://wg21.cmeerw.net/lwg/issue3474
[lwg3473]: https://wg21.cmeerw.net/lwg/issue3473
[lwg3472]: https://wg21.cmeerw.net/lwg/issue3472
[lwg3467]: https://wg21.cmeerw.net/lwg/issue3467
[lwg3466]: https://wg21.cmeerw.net/lwg/issue3466
[lwg3465]: https://wg21.cmeerw.net/lwg/issue3465
[lwg3461]: https://wg21.cmeerw.net/lwg/issue3461
[lwg3460]: https://wg21.cmeerw.net/lwg/issue3460
[lwg3455]: https://wg21.cmeerw.net/lwg/issue3455
[lwg3453]: https://wg21.cmeerw.net/lwg/issue3453
[lwg3449]: https://wg21.cmeerw.net/lwg/issue3449
[lwg3448]: https://wg21.cmeerw.net/lwg/issue3448
[lwg3446]: https://wg21.cmeerw.net/lwg/issue3446
[lwg3437]: https://wg21.cmeerw.net/lwg/issue3437
[lwg3434]: https://wg21.cmeerw.net/lwg/issue3434
[lwg3428]: https://wg21.cmeerw.net/lwg/issue3428
[lwg3427]: https://wg21.cmeerw.net/lwg/issue3427
[lwg3426]: https://wg21.cmeerw.net/lwg/issue3426
[lwg3425]: https://wg21.cmeerw.net/lwg/issue3425
[lwg3421]: https://wg21.cmeerw.net/lwg/issue3421
[lwg3420]: https://wg21.cmeerw.net/lwg/issue3420
[lwg3419]: https://wg21.cmeerw.net/lwg/issue3419
[lwg3406]: https://wg21.cmeerw.net/lwg/issue3406
[lwg3405]: https://wg21.cmeerw.net/lwg/issue3405
[lwg3404]: https://wg21.cmeerw.net/lwg/issue3404
[lwg3403]: https://wg21.cmeerw.net/lwg/issue3403
[lwg3306]: https://wg21.cmeerw.net/lwg/issue3306
[lwg3171]: https://wg21.cmeerw.net/lwg/issue3171
[lwg3036]: https://wg21.cmeerw.net/lwg/issue3036
[lwg3170]: https://wg21.cmeerw.net/lwg/issue3170
[lwg3120]: https://wg21.cmeerw.net/lwg/issue3120
[lwg2820]: https://wg21.cmeerw.net/lwg/issue2820
[lwg2743]: https://wg21.cmeerw.net/lwg/issue2743
[lwg2731]: https://wg21.cmeerw.net/lwg/issue2731
[lwg3464]: https://wg21.cmeerw.net/lwg/issue3464
[lwg3450]: https://wg21.cmeerw.net/lwg/issue3450
[lwg3447]: https://wg21.cmeerw.net/lwg/issue3447
[lwg3432]: https://wg21.cmeerw.net/lwg/issue3432
[lwg3435]: https://wg21.cmeerw.net/lwg/issue3435
[lwg3249]: https://wg21.cmeerw.net/lwg/issue3249
[lwg3236]: https://wg21.cmeerw.net/lwg/issue3236
[lwg3211]: https://wg21.cmeerw.net/lwg/issue3211
[lwg3195]: https://wg21.cmeerw.net/lwg/issue3195
[lwg3143]: https://wg21.cmeerw.net/lwg/issue3143
[lwg3117]: https://wg21.cmeerw.net/lwg/issue3117
[lwg2839]: https://wg21.cmeerw.net/lwg/issue2839