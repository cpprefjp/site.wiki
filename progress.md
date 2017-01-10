#C++11までの進捗状況

##言語サポートライブラリ(Language support library) 5/5

| ヘッダ | 担当 | 状況 |
|--------|------|------|
| `<limits>`           | faithandbrave, @pepshiso | 完了 |
| `<new>`              | @USAGI_WRP               | 完了 |
| `<typeinfo>`         | faithandbrave            | 完了 |
| `<exception>`        | @riskrisk, faithandbrave | 完了 |
| `<initializer_list>` | faithandbrave            | 完了 |


##診断ライブラリ(Diagnostics library) 2/2

| ヘッダ | 担当 | 状況 |
|--------|------|------|
| `<stdexcept>`    | @uchan_nos    | 完了 |
| `<system_error>` | faithandbrave | 完了 |


##一般的なユーティリティライブラリ(General utilities library) 10/10

| ヘッダ | 担当 | 状況 |
|--------|------|------|
| `<utility>`          | @SubaruG, faithandbrave   | 完了 |
| `<bitset>`           | faithandbrave             | 完了 |
| `<ratio>`            | faithandbrave             | 完了 |
| `<tuple>`            | faithandbrave             | 完了 |
| `<type_traits>`      | @bolero_MURAKAMI, @sscrisk, faithandbrave | 完了 |
| `<functional>`       | @kikairoya, faithandbrave | 完了 |
| `<memory>`           | @krustf, faithandbrave    | 完了 |
| `<scoped_allocator>` | faithandbrave             | 完了 |
| `<chrono>`           | faithandbrave             | 完了 |
| `<typeindex>`        | faithandbrave             | 完了 |


##文字列ライブラリ(Strings library) 1/1

| ヘッダ                             | 担当 | 状況 |
|------------------------------------|------------|--------------------------------------------------------|
| `<string>` | @uchan_nos<br/> faithandbrave, @kariya_mitsuru, @egtra | 完了 |


##ローカライズライブラリ(Localization library) 0/2

| ヘッダ                               | 担当 | 状況 |
|--------------------------------------|--------|--------------------------------------------------------------|
| `<locale>`  | @egtra | ? |
| `<codecvt>` | @egtra | 未着手 |


##コンテナライブラリ(Container library) 11/11

| ヘッダ                                           | 担当 | 状況 |
|--------------------------------------------------|------------|---------------------------------------------|
| `<array>`         | faithandbrave                | 完了 |
| `<deque>`         | @PG_kura                     | 完了 |
| `<forward_list>`  | faithandbrave                | 完了 |
| `<list>`          | @mikiemon_h, faithandbrave   | 完了 |
| `<queue>`         | @lunatic_star, faithandbrave | 完了 |
| `<stack>`         | @mikiemon_h, @nishiken       | 完了 |
| `<vector>`        | @coiledcoil, faithandbrave   | 完了 |
| `<map>`           | @oniprog                     | 完了 |
| `<set>`           | @PG_kura                     | 完了 |
| `<unordered_map>` | @kariya_mitsuru              | 完了 |
| `<unordered_set>` | @kariya_mitsuru              | 一応完了。ツッコミ希望 |


##イテレータライブラリ(Iterator library) 1/1

| ヘッダ                                 | 担当 | 状況 |
|----------------------------------------|------------|------------------------------------------------------|
| `<iterator>` | faithandbrave | 完了 |


##アルゴリズムライブラリ(Algorithm library) 1/1

| ヘッダ | 担当 | 状況 |
|--------|------|------|
| `<algorithm>` | @melponn, faithandbrave | 完了 |


##数値ライブラリ(Numerics library) 4/4

| ヘッダ | 担当 | 状況 |
|--------|------|------|
| `<complex>`  | @USAGI_WRP, faithandbrave, @kariya-mitsuru | 完了 |
| `<random>`   | @USAGI_WRP, faithandbrave | 完了 |
| `<valarray>` | @USAGI_WRP, faithandbrave | 完了 |
| `<numeric>`  | @USAGI_WRP, @sscrisk | 完了 |


##入出力ライブラリ(Input/output library) 3/9

| ヘッダ        | 担当 | 状況 |
|---------------|--------|-----------------------------------------------------------|
| `<iosfwd>`    | @egtra | 未着手 |
| `<iostream>`  | @egtra | 着手中 |
| `<ios>`       | @egtra, @kariya_mitsuru | 完了 |
| `<streambuf>` | @egtra | 着手中 |
| `<istream>`   | @egtra | 完了   |
| `<ostream>`   | @egtra | 完了   |
| `<iomanip>`   | @egtra | 未着手 |
| `<sstream>`   | @egtra | 未着手 |
| `<fstream>`   | @egtra | 未着手 |


##正規表現ライブラリ(Regular expressions library) 1/1

| ヘッダ                           | 担当 | 状況 |
|----------------------------------|------------|--------------------------------------------------------|
| `<regex>` | @uchan_nos, @sscrisk, @kariya_mitsuru | 完了 |


##アトミック操作ライブラリ(Atomic operations library) 1/1

| ヘッダ                             | 担当 | 状況 |
|------------------------------------|------------|---------------------------------------------|
| `<atomic>` | faithandbrave | 完了 |


##スレッドサポートライブラリ(Thread support library) 4/4

| ヘッダ | 担当 | 状況 |
|--------|------|------|
| `<thread>`             | @yohhoy                | 完了 |
| `<mutex>`              | @yohhoy, faithandbrave | 完了 |
| `<condition_variable>` | faithandbrave          | 完了 |
| `<future>`             | faithandbrave          | 完了 |


全体： 44/52



##C互換ライブラリ (C library facilities)

// ※便宜上C互換ライブラリの一覧を設けます。これらの優先順位は低めではありますが、可能ならば埋めたいと考えています。

| ヘッダ                               | 担当 | 状況 |
|--------------------------------------|-------------|--------------------------|
| `<cassert>`                          | faithandbrave | 完了 |
| `<ccomplex>`                         | | |
| `<cctype>`                           | | |
| `<cerrno>`                           | faithandbrave | 完了 |
| `<cfenv>`                            | faithandbrave | 浮動小数点環境以外はできた |
| `<cfloat>`                           | pepshiso, kariya_mitsuru | 完了 |
| `<cinttypes>`                        | | |
| `<ciso646>`                          | | |
| `<climits>`                          | @pepshiso | 完了 |
| `<clocale>`                          | | |
| `<cmath>`                            | @bolero_MURAKAMI, kariya_mitsuru, faithandbrave | 完了 |
| `<csetjmp>`                          | | |
| `<csignal>`                          | | |
| `<cstdalign>`                        | | |
| `<cstdarg>`                          | | |
| `<cstdbool>`                         | | |
| `<cstddef>`                          | | 完了 |
| `<cstdint>`                          | | 完了 |
| `<cstdio>`                           | | |
| [`<cstdlib>`](/cpprefjp/site/blob/master/reference/cstdlib.md) | faithandbrave | プロセス終了関係は完了。それ以外は今のところ作業する予定はない。 |
| `<cstring>`                          | | |
| `<ctgmath>`                          | | |
| `<ctime>`                            | | |
| `<cuchar>`                           | | |
| `<cwchar>`                           | | |
| `<cwctype>`                          | | |