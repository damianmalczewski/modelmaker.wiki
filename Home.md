# ModelMaker

ModelMaker turns small schema files into **immutable Java DTOs** - a `final` class with no setters, a builder,
`equals` / `hashCode` / `toString` - plus optional Kotlin `mutate { }` extensions.

It exists because:

- Hand-written DTOs drift from the contract, and keeping them immutable and correct is tedious.
- Full code generators produce heavy, mutable or framework-coupled types. ModelMaker emits the plain POJOs you would
  have written by hand.
- One schema feeds several concerns - JSON binding (Jackson), runtime validation (`jakarta.validation`), API docs
  (OpenAPI `@Schema`) - toggled per project or per schema instead of re-specified by hand.

The [Gradle plugin](Gradle-Plugin) is the intended entry point: drop schemas under `src/main/model`, build, and the
generated types are on the `main` source set.

## Wiki map

### Start here

- **[Getting Started](Getting-Started)** - apply the plugin, write a first schema, build, see the output.
- **[Examples](Examples)** - the runnable sample builds shipped in the repository.

### Schemas

- **[Schema Format](Schema-Format)** - every top-level and per-property key.
- **[Property Types](Property-Types)** - what each `type` renders as, `$ref`, arrays, nested objects.
- **[Property Naming](Property-Naming)** - accepted key forms and how they map to Java field names.

### Output

- **[Generated Java Code](Generated-Java-Code)** - anatomy of a generated class, member by member.
- **[Kotlin Extensions](Kotlin-Extensions)** - the generated `mutate { }` DSL and how to turn it on.

### Features

- **[Feature Configuration](Feature-Configuration)** - the three-level precedence model and annotation placement.
- **[Jackson](Jackson)** - annotations emitted, constructor visibility, Jackson 2 / 3.
- **[Validation](Validation)** - schema keyword to `jakarta.validation` annotation mapping.
- **[OpenAPI](OpenAPI)** - what ends up in `@Schema`, and what deliberately does not.

### Integration

- **[Gradle Plugin](Gradle-Plugin)** - full DSL, tasks, output locations, caching behavior.
- **[Library Usage](Library-Usage)** - driving the core generator without Gradle.

### Reference

- **[Troubleshooting](Troubleshooting)** - error messages and what causes them.
- **[FAQ](FAQ)** - short answers to recurring questions.
- **[Development](Development)** - building the project itself, module layout, conventions.

## At a glance

```kotlin
plugins {
    id("io.github.malczuuu.modelmaker") version "..."
}

modelmaker {
    features {
        jackson { enabled = true }
        validation { enabled = true }
    }
}
```

```
src/main/model/
└── com.example.dto.Person.json                  ← you write this

build/generated/sources/modelmaker/java/main/
└── com/example/dto/Person.java                  ← ModelMaker writes this
```

## Scope and limits

Generated models support **simple types only** - the ones most likely to serialize and deserialize cleanly between a
Java object and JSON. An `enum`, for example, becomes a plain `String` field with a generated `@Pattern` over the
allowed values. See [Property Types](Property-Types) for the full list, and [FAQ](FAQ) for the reasoning.
