# Bug Reproduction: Missing Jakarta Annotations in `Pet.java`

## Goal
Verify an OpenAPI Generator bug: the generated `Pet` class does not include Jakarta-related Java annotations, even though they are configured in the generator settings.

## Reproduction Steps
1. Run:

```bash
mvn clean install
```

2. Open the generated file:

`target/generated-openapi/src/main/java/com/example/generated/model/Pet.java`

## Expected Result
The generated `Pet` model contains nullability annotations from both Jakarta and JSpecify, according to the OpenAPI Generator configuration.

## Actual Result
In the generated code, Jakarta annotations are not generated.

## Suspected Cause
Likely cause: using `jspecify` annotations at the same time in the generation process causes Jakarta annotations to be skipped.
