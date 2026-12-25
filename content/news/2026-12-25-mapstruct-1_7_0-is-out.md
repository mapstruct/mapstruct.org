---
title: "Native Optional support, JSpecify nullness and improved Kotlin support: MapStruct 1.7.0 is out"
author: Filip Hrisafov
date: "2026-12-25"
tags: [release, news]
---

I am very happy to announce the final release of MapStruct 1.7!

Besides many bug fixes, the 1.7 release brings some exciting new features:

* Native `Optional` support
* JSpecify nullness support, with nullability used consistently across the generated code
* Improved Kotlin support
* Configurable accessibility for the generated mapper class
* Modernized generated code (switch expressions for value mappings, diamond operator, multi-catch)
* Support for Java 21 Sequenced Collections and ignoring multiple target properties at once
* New built-in conversions

<!--more-->

For more details check out the individual release announcements for the
[Beta1](/news/2026-02-01-mapstruct-1_7_0_Beta1-is-out),
[Beta2](/news/2026-06-27-mapstruct-1_7_0_Beta2-is-out) and
[RC1](/news/2026-12-18-mapstruct-1_7_0_RC1-is-out).

### What's inside

This major release brings a few big new features for MapStruct:

* [Native `Optional` support](/news/2026-02-01-mapstruct-1_7_0_Beta1-is-out/#native-optional-support) - see also [Using Optional](/documentation/stable/reference/html/#mapping-with-optional) in the reference guide. Thanks to Ken Wang ([@ro0sterjam](https://github.com/ro0sterjam)) for the original work on the `Optional` support
* [Improved Kotlin support](/news/2026-02-01-mapstruct-1_7_0_Beta1-is-out/#improved-kotlin-support), including Kotlin data classes and sealed classes
* [JSpecify nullness annotation support](/news/2026-06-27-mapstruct-1_7_0_Beta2-is-out/#jspecify-nullness-annotation-support) and [consistent nullability across the generated code](/news/2026-12-18-mapstruct-1_7_0_RC1-is-out/#consistent-nullability-across-the-generated-code) - see also [JSpecify nullness annotations](/documentation/stable/reference/html/#jspecify-nullness-annotations) in the reference guide
* [Configurable accessibility for the generated mapper class](/documentation/stable/reference/html/#class-accessibility)

In total 120 issues have been fixed between the 1.6.0 and 1.7.0 release.

### What's new since 1.7.0.RC1

#### Faster compilation for generic mapping methods

Since 1.5, compilation could become extremely slow for mappers with generic mapping methods and types with deep (diamond) type hierarchies.
MapStruct visited a shared supertype once for every path through the hierarchy, so the work grew exponentially with the depth of the hierarchy.
Each pair of types is now resolved only once. For example, a mapper that took 86 seconds to compile now compiles in about 2 seconds.

#### Enhancements

* Map keys that contain dots can be used in `Mapping#source` by escaping the dot, e.g. `source = "customer\\.name"` reads `map.get( "customer.name" )`.
* A single iterable or stream source parameter can be mapped to a property of a bean, e.g. `Wrapper map(Collection<String> items)` where `Wrapper` has a property `items`.
* No redundant null check for a source parameter that is already covered by the null guard of the method.

#### Bug fixes

* `@Condition` was applied to the wrong source parameter in mapping methods with multiple source parameters.
* `@Condition` for a shared supertype was applied to the source parameter instead of the property.
* `NullValuePropertyMappingStrategy` was not applied to collection and map properties in some update methods.
* Generated code did not compile for `EnumSet` and `EnumMap` properties in update methods with `NullValuePropertyMappingStrategy#SET_TO_DEFAULT`.
* Generated code did not compile when a mapping method returned a supertype of the wrapper of a primitive target, e.g. `Number` for `int`.
* Generic bounds were ignored for wildcard source types with an explicit `@Mapping`.
* Internal error (`ClassCastException`) when a mapped bean declared an `equals` overload with a primitive or array parameter, such as `equals(int)`.
* Processor options and enum transformation configurations were not recognised under a Turkish default locale.
* The `locale` was ignored for `numberFormat` when converting between primitive or wrapper number types and `String`: the root locale was used instead.

#### Behaviour changes

##### `@Condition` methods that only take a source parameter are no longer applied to properties

A `@Condition` method that only takes a source parameter, e.g. `@Condition boolean shouldMap(Source source)`, used to be applied to every property, with the source parameter as argument.
This also applied unrelated conditions: in `Target map(Source source, String slotId)`, `@Condition boolean isNotBlank(String value)` was applied to `Integer` properties as `isNotBlank( slotId )`.
To keep the check for a property, also take the value of the source property: `@Condition boolean shouldMap(Source source, String value)`.
To check the source parameter before mapping it, use `@SourceParameterCondition`.

##### `NullValuePropertyMappingStrategy` is applied to collections and maps in more update methods

In update methods, a `null` source collection or map used to leave the target untouched in some cases:
with `NullValueCheckStrategy#ALWAYS`, for target properties without a getter (e.g. in a builder) and with `CollectionMappingStrategy#TARGET_IMMUTABLE`.
Now the `NullValuePropertyMappingStrategy` is applied, like for any other property: with the default `SET_TO_NULL` the target is set to `null`, with `SET_TO_DEFAULT` it is set to an empty collection or map, and with `CLEAR` it is cleared.
Use `NullValuePropertyMappingStrategy#IGNORE` to keep the existing value.

##### Iterable and stream source parameters are mapped by name even if one of their properties is mapped

In methods with several source parameters, an iterable or stream source parameter was not mapped to the target property with the same name if one of its own properties, e.g. `Collection#isEmpty`, was implicitly mapped to another target property.
Now both are mapped. Use `@Mapping(target = "items", ignore = true)` to keep such a target property unmapped.

##### A `locale` that is not a well-formed language tag is reported as an error

The `locale` of `@Mapping`, `@IterableMapping` and `@MapMapping` is passed to `Locale#forLanguageTag`, which silently uses the root locale for a language tag that is not well-formed, e.g. `de_CH`.
Now such a `locale` is reported as an error, and surrounding whitespace, e.g. in `"de "`, is removed with a warning.
Use the IETF BCP 47 form of the language tag, e.g. `de-CH`.

### Upgrading from 1.6

1.7 contains some behaviour changes, mostly around how `null` values are handled.
Besides the ones above, please have a look at the behaviour changes in the
[Beta1](/news/2026-02-01-mapstruct-1_7_0_Beta1-is-out/#enhancements-with-behavior-changes),
[Beta2](/news/2026-06-27-mapstruct-1_7_0_Beta2-is-out/#enhancements-with-behavior-changes) and
[RC1](/news/2026-12-18-mapstruct-1_7_0_RC1-is-out/#behaviour-changes) announcements.

When JSpecify is on the compile classpath, e.g. transitively through Guava or Spring 7, MapStruct uses its annotations and adds them to the generated code.
Use the `mapstruct.disableJSpecify` processor option to disable this.

### What's next

[KSP support](https://github.com/mapstruct/mapstruct/issues/2522) remains by far the most requested feature.
We are waiting on the Kotlin team at JetBrains, who are working on improving the performance of kapt, so kapt remains the way to use MapStruct with Kotlin for now.
We are following the discussion in the issue, and would like to hear your feedback there.

We also want to add [native support for Protocol Buffers](https://github.com/mapstruct/mapstruct/issues/3073), so that protobuf messages can be mapped without extra configuration or the [community extension](https://github.com/entur/mapstruct-spi-protobuf).
Thanks to Freeman Liu ([@DanielLiu1123](https://github.com/DanielLiu1123)) for already opening a [pull request](https://github.com/mapstruct/mapstruct/pull/3954) for it.

To make sure that compilation stays fast, we will also add [benchmarks for the compile-time performance](https://github.com/mapstruct/mapstruct/issues/4190) of the annotation processor.

### Stats

Like every final release, we like to release some statistics about the project.
We are very proud and thankful to our growing community.
It is really satisfying to see how everyone helps each other in our [GitHub Discussions](https://github.com/mapstruct/mapstruct/discussions).
We currently have 7700+ stars and 166 contributors on GitHub.

### Thanks

We are accepting donations through [Open Collective](https://opencollective.com/mapstruct) or [GitHub](https://github.com/sponsors/mapstruct).
We'd like to thank all the supporters that supported us with donations in this period:

* [adesso SE](https://github.com/adessoSE)
* [Cybozu](https://github.com/cybozu)
* [@foal](https://github.com/foal)
* [Frederik Hahne](https://opencollective.com/atomfrede)
* [Lansana](https://opencollective.com/lansana)
* [Mercedes-Benz Group](https://github.com/mercedes-benz)
* [Miikka Ylätalo](https://github.com/TotallyMehis)
* [Neale U](https://opencollective.com/neale-u)
* [@pmkyl](https://github.com/pmkyl)
* [Solum Financial](https://opencollective.com/solum-financial)
* [VEMA eG](https://github.com/vemaeg)
* [znight1020](https://github.com/znight1020)

Last but not least we would like to congratulate all the enthusiastic MapStruct contributors making this release possible.
In alphabetic order these are all the contributors that contributed to the 1.7 release of MapStruct:

* [@alsswl](https://github.com/alsswl)
* [@amalsaidov](https://github.com/amalsaidov)
* [@bydrim](https://github.com/bydrim)
* [@Chessray](https://github.com/Chessray)
* [@codeswithritesh](https://github.com/codeswithritesh)
* [@cussle](https://github.com/cussle)
* [@cuzfrog](https://github.com/cuzfrog)
* [@dlehammer](https://github.com/dlehammer)
* [@dudxor4587](https://github.com/dudxor4587)
* [@fml2](https://github.com/fml2)
* [@hduelme](https://github.com/hduelme)
* [@Hexay](https://github.com/Hexay)
* [@hsjni0110](https://github.com/hsjni0110)
* [@jamezrin](https://github.com/jamezrin)
* [@jinhyogyeom](https://github.com/jinhyogyeom)
* [@jmwbRyDWLeNsvtzrihGoY](https://github.com/jmwbRyDWLeNsvtzrihGoY)
* [@Maver4ck](https://github.com/Maver4ck)
* [@MelleD](https://github.com/MelleD)
* [@mk868](https://github.com/mk868)
* [@MoXuToS](https://github.com/MoXuToS)
* [@nealeu](https://github.com/nealeu)
* [@ngocnhan-tran1996](https://github.com/ngocnhan-tran1996)
* [@obabichevjb](https://github.com/obabichevjb)
* [@Obolrom](https://github.com/Obolrom)
* [@PDGGK](https://github.com/PDGGK)
* [@RaniAgus](https://github.com/RaniAgus)
* [@rmschots](https://github.com/rmschots)
* [@ro-otgo](https://github.com/ro-otgo)
* [@ro0sterjam](https://github.com/ro0sterjam)
* [@sakshichitnis27](https://github.com/sakshichitnis27)
* [@SamilCan](https://github.com/SamilCan)
* [@seonwooj0810](https://github.com/seonwooj0810)
* [@Takch02](https://github.com/Takch02)
* [@tangyang9464](https://github.com/tangyang9464)
* [@therajchhetri](https://github.com/therajchhetri)
* [@xumk](https://github.com/xumk)
* [@yvasyliev](https://github.com/yvasyliev)
* [@znight1020](https://github.com/znight1020)
* [@zyberzebra](https://github.com/zyberzebra)
  and of course seasoned MapStruct hackers [Oliver Erhart](https://github.com/thunderhook), [Ben Zegveld](https://github.com/Zegveld), [Sjaak Derksen](https://github.com/sjaakd) and [Filip Hrisafov](https://github.com/filiphr).

A very special thank you to Henrik Dülme ([@hduelme](https://github.com/hduelme)), who joined us as a regular contributor in this release cycle.
Henrik is behind a large portion of the improvements in 1.7, from the nullability model and multi-catch in the generated code to many fixes for generics and a lot of cleanups.
Thank you for the dedication and the steady stream of high-quality contributions!

Happy coding with MapStruct 1.7!!

### Download

You can fetch the new release from Maven Central using the following GAV coordinates:

* Annotation JAR: [org.mapstruct:mapstruct:1.7.0](http://search.maven.org/#artifactdetails|org.mapstruct|mapstruct|1.7.0|jar)
* Annotation processor JAR: [org.mapstruct:mapstruct-processor:1.7.0](http://search.maven.org/#artifactdetails|org.mapstruct|mapstruct-processor|1.7.0|jar)

Alternatively, you can get ZIP and TAR.GZ distribution bundles - containing all the JARs, documentation etc. - [from GitHub](https://github.com/mapstruct/mapstruct/releases/tag/1.7.0).

If you run into any trouble or would like to report a bug, feature request or similar, use the following channels to get in touch:

* Get help in our [GitHub Discussions](https://github.com/mapstruct/mapstruct/discussions) or [StackOverflow](https://stackoverflow.com/questions/tagged/mapstruct)
* Report bugs and feature requests via the [issue tracker](https://github.com/mapstruct/mapstruct/issues)
* Follow [@GetMapStruct](https://twitter.com/GetMapStruct) on Twitter
