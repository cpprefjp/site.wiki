#C++14の対応状況

以下のページを参考に、対応状況の表を作りました。

- [libc++ C++1Y Status](http://libcxx.llvm.org/cxx1y_status.html)


##大きな機能追加・変更

| 提案文書       | 説明                                 | 対応状況(空 or 完了 or 対応しない) |
|----------------|--------------------------------------|----------------------|
| [N3421][n3421] | 比較関数オブジェクトのジェネリック化 | |
| [N3462][n3462] | result_ofをSFINAEフレンドリーに      | |
| [N3469][n3469] | chronoのconstexpr対応                | |
| [N3470][n3470] | コンテナのconstexpr対応              | |
| [N3471][n3471] | ユーティリティのconstexpr対応        | |
| [N3302][n3302] | complexのconstexpr対応               | |
| 3545 | An Incremental Improvement to integral_constant      | |
| 3644 | Null Forward Iterators                               | |
| 3668 | std::exchange()                                      | |
| 3658 | Compile-time integer sequences                       | |
| 3670 | Addressing Tuples by Type                            | |
| 3671 | Making non-modifying sequence operations more robust | |
| 3656 | make_unique                                          | |
| 3654 | Quoted Strings                                       | |
| 3642 | User-defined literals                                | |
| 3655 | TransformationTraits Redux (excluding part 4)        | |
| 3657 | Adding heterogeneous comparison lookup to associative containers | |
| 3672 | A proposal to add a utility class to represent optional objects  | |
| 3669 | Fixing constexpr member functions without const                  | |
| 3662 | C++ Dynamic Arrays (dynarray)	Bristol	Removed from Draft Standard | |
| 3659 | Shared Locking in C++                                              | |
| 3779 | User-defined Literals for std::complex                             | |
| 3789 | Constexpr Library Additions: functional                            | |
| 3778 | Sized deallocation                                                 | |
| 3924 | Discouraging rand() in C++14                                       | |
| 3887 | Consistent Metafunction Aliases                                    | |
| 3891 | A proposal to rename shared_mutex to shared_timed_mutex            | |


[n3421]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3421.htm
[n3462]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3462.html
[n3469]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3469.html
[n3470]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3470.html
[n3471]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3471.html
[n3302]: http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3302.html


##小さな変更
