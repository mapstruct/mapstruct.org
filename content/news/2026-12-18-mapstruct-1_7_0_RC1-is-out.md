---
title: "Consistent nullability across the generated code: MapStruct 1.7.0.RC1 is out"
author: Filip Hrisafov
date: "2026-12-18"
tags: [release, news]
---

It's my pleasure to announce the first Release Candidate of MapStruct 1.7.

This release builds upon the JSpecify support from 1.7.0.Beta2 and makes nullability a first-class part of how MapStruct generates code:

* Nullability is used consistently across the generated code: method calls, conversions, collections, maps, arrays and value mappings
* JSpecify nullness annotations in the generated code
* Built-in conversion between `OffsetDateTime` / `OffsetTime` and `String`
* Support for the Kotlin `no-arg` compiler plugin (e.g. `kotlin("plugin.jpa")`) with Kotlin 2.3

<!--more-->

Please note that this release contains some [behaviour changes](#behaviour-changes) around how `null` values are handled.
Since this is a Release Candidate, now is the perfect time to try it out and let us know if something does not work as expected.

Altogether, not less than [17 issues](https://github.com/mapstruct/mapstruct/issues?q=milestone%3A1.7.0.RC1) were fixed for this release.

This would not have been possible without our fantastic community of contributors:

* [@hduelme](https://github.com/hduelme)
* [@MoXuToS](https://github.com/MoXuToS)
* [@obabichevjb](https://github.com/obabichevjb)
* [@RaniAgus](https://github.com/RaniAgus)
* [@sakshichitnis27](https://github.com/sakshichitnis27)

Thank you everyone for all your hard work!

We are also accepting donations through [Open Collective](https://opencollective.com/mapstruct) or [GitHub](https://github.com/sponsors/mapstruct).
We'd like to thank all the supporters that supported us with donations in this period:

* [Cybozu](https://github.com/cybozu)
* [@foal](https://github.com/foal)
* [VEMA eG](https://github.com/vemaeg)


Enough of the pep talk, let's take a closer look at some of the new features and enhancements!

### Consistent nullability across the generated code

In 1.7.0.Beta2 we added support for JSpecify nullness annotations for property mappings and mapping methods.
In this release, nullability became part of the MapStruct model, which means that MapStruct now uses it everywhere in the generated code.

#### Method calls

When MapStruct calls a method, such as a mapping method of the mapper, a method of a used mapper or a built-in conversion method, it only passes `null` to it when the parameter accepts `null`.
If the parameter is `@NonNull` and the value can be `null`, a null check is added before the call.

When the result of a method is passed on to a second method or to a conversion, the result of the first method can be `null` while the second step does not accept `null`.
In that case MapStruct generates a private helper method that only applies the second step to a non-null result, e.g.

{{< prettify java >}}
@Mapper
public interface CarMapper {

    @Named("seats")
    default @Nullable Integer parseSeats(@Nullable String seats) {
        return seats == null || seats.isEmpty() ? null : Integer.valueOf( seats );
    }

    @Mapping(target = "seatCount", source = "seats", qualifiedByName = "seats") // long seatCount
    void updateCarDto(Car car, @MappingTarget CarDto carDto);
}
{{< /prettify >}}

Will generate something like:

{{< prettify java >}}
// GENERATED CODE
public class CarMapperImpl implements CarMapper {

    @Override
    public void updateCarDto(Car car, CarDto carDto) {
        if ( car == null ) {
            return;
        }

        Long seatCount = parseSeatsTolong( car.getSeats() );
        if ( seatCount != null ) {
            carDto.setSeatCount( seatCount );
        }
    }

    private Long parseSeatsTolong(String seats) {
        Integer integer = parseSeats( seats );
        if ( integer == null ) {
            return null;
        }
        return integer.longValue();
    }
}
{{< /prettify >}}

Previously, this would have resulted in a `NullPointerException` when `parseSeats` returned `null`.

#### Collections, maps, arrays and streams

When mapping the elements of an iterable, array, stream or map requires a conversion or a method that does not accept `null`, a `null` element is now mapped to `null`, instead of being passed to the conversion or the method.
This way the target has the same size as the source, e.g. mapping `[1, null, 3]` from `List<Integer>` to `List<String>` results in `["1", null, "3"]`.

{{< prettify java >}}
// GENERATED CODE
for ( Integer integer : integers ) {
    if ( integer != null ) {
        set.add( String.valueOf( integer ) );
    }
    else {
        set.add( null );
    }
}
{{< /prettify >}}

For maps, this applies to both keys and values.

#### Arrays

The nullability of array component types is now taken into account, following the [JSpecify rules](https://jspecify.dev/docs/user-guide/):

* `@Nullable String[]`: the elements can be `null`, the array itself is `@NonNull` (in a `@NullMarked` scope)
* `String @Nullable []`: the array itself can be `null`, the elements are `@NonNull` (in a `@NullMarked` scope)

#### Value mappings

* If the source parameter of a value mapping method is `@NonNull`, no null check is generated for the source. A `@ValueMapping(source = MappingConstants.NULL, ...)` can never be applied in that case, so a warning is reported.
* If the return type is `@NonNull`, a compilation error is reported when the method could return `null`.

#### Auxiliary parameters

The nullability of auxiliary parameters, such as `@Context` parameters, is now taken into account as well.

### JSpecify annotations in the generated code

When JSpecify is on the compile classpath, MapStruct now adds JSpecify nullness annotations to the generated code:

* `@NonNull` on parameters and return types that are known to be non-null, e.g. the parameters of generated helper and built-in conversion methods
* `@Nullable` on parameters and return types that are known to be nullable, when the generated code lies within a `@NullMarked` scope
* `@NullMarked` or `@NullUnmarked` on the generated class or method, where the corresponding scope annotation is used in the source code

This way, tools like [NullAway](https://github.com/uber/NullAway) can check the generated code as well.

Note that this only depends on JSpecify being on the compile classpath, so it also applies to mappers that do not use JSpecify themselves, e.g. when JSpecify is on the classpath transitively through Guava or Spring 7.
You can use the `mapstruct.disableJSpecify` processor option to disable all JSpecify-driven behavior.

For more details have a look at the [JSpecify nullness annotations](https://mapstruct.org/documentation/dev/reference/html/#jspecify-nullness-annotations) section of the reference guide.

### Enhancements

* Add built-in conversions between `OffsetDateTime` / `OffsetTime` and `String`, which support `dateFormat`.

### Bug fixes

* With Kotlin 2.3.0, kapt exposes the parameterless constructor generated by the Kotlin `no-arg` compiler plugin (e.g. through `kotlin("plugin.jpa")`). MapStruct used that constructor, which resulted in no properties being mapped for entities with only `val` properties. MapStruct now ignores deprecated secondary constructors of Kotlin types (requires `kotlin-metadata-jvm` on the annotation processor path).
* JSpecify: `@NullMarked` scope was not detected for constructor and setter parameters.
* Fix uncompilable code due to a stale local variable for a nested source property in update methods.

### Behaviour changes

#### No NPE when a method returns `null` for a primitive target

When a method returns a wrapper type (e.g. `Integer`) and the result is used for a primitive target (e.g. `long`), the result is now null-checked.
Previously, a `null` result resulted in a `NullPointerException`.
Now the target is treated like for any other `null` source: the setter is not called (an update method keeps the existing value) unless the `NullValuePropertyMappingStrategy` says otherwise.

#### Conversions are not applied to a `null` result of a method

When a method is combined with a conversion (e.g. a method returning `Integer` and the `Integer` to `String` conversion), the conversion is only applied when the method returns a non-null value.
Previously, the conversion was applied to `null` as well, e.g. `String.valueOf( null )` resulted in `"null"`, and conversions like `new BigDecimal( null )` resulted in a `NullPointerException`.

#### `null` elements in iterables, arrays, streams and maps

As described above, a `null` element is now mapped to `null`, instead of being passed to a conversion or a method that does not accept `null`.
Previously, this resulted in `"null"` for `String.valueOf`, or in an exception, e.g. a `NumberFormatException` for `Integer.parseInt( null )`.
Only when a stream is mapped to an array whose component type is known to be `@NonNull`, `null` elements are filtered out.

#### JSpecify annotations in the generated code

As described above, the generated code contains JSpecify annotations when JSpecify is on the compile classpath.
Use the `mapstruct.disableJSpecify` processor option to disable this.

### Download

This concludes our tour through MapStruct 1.7 RC1.
If you'd like to try out the features described above, you can fetch the new release from Maven Central using the following GAV coordinates:

* Annotation JAR: [org.mapstruct:mapstruct:1.7.0.RC1](http://search.maven.org/#artifactdetails|org.mapstruct|mapstruct|1.7.0.RC1|jar)
* Annotation processor JAR: [org.mapstruct:mapstruct-processor:1.7.0.RC1](http://search.maven.org/#artifactdetails|org.mapstruct|mapstruct-processor|1.7.0.RC1|jar)

Alternatively, you can get ZIP and TAR.GZ distribution bundles - containing all the JARs, documentation etc. - [from GitHub](https://github.com/mapstruct/mapstruct/releases/tag/1.7.0.RC1).

If you run into any trouble or would like to report a bug, feature request or similar, use the following channels to get in touch:

* Get help in our [GitHub Discussions](https://github.com/mapstruct/mapstruct/discussions) or [StackOverflow](https://stackoverflow.com/questions/tagged/mapstruct)
* Report bugs and feature requests via the [issue tracker](https://github.com/mapstruct/mapstruct/issues)
* Follow [@GetMapStruct](https://twitter.com/GetMapStruct) on Twitter
