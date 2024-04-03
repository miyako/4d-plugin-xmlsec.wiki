# xmldsig

* specify `xmldsig.c14n` in params to set `dsig:Signature/SignedInfo/CanonicalizationMethod`.

|value|description|
|-|-|
|1.0|xmlSecTransformInclC14NId|
|1.0.c|xmlSecTransformInclC14NWithCommentsId|
|1.1|xmlSecTransformInclC14N11Id|
|1.1.c|xmlSecTransformInclC14N11WithCommentsId|
|1.0.e|xmlSecTransformExclC14NId|
|1.0.e.c|xmlSecTransformExclC14NWithCommentsId|

default is `1.0.e`.

* specify `xmldsig.prefixList` to set `ds:Signature/ds:SignedInfo/CanonicalizationMethod/InclusiveNamespaces@PrefixList` in case of `1.0.e` or `1.0.e.c`.

* specify `xmldsig.refs[]` to add references. note that in previous version the property was singular.

* specify `xmldsig.refs[].prefixList` to set `ds:Transforms/ds:Transform/InclusiveNamespaces@PrefixList` in case of `1.0.e` or `1.0.e.c`.

* specify `xmldsig.ids[]` to register ids. each entry may have `prefix` `namespace` `name`.
