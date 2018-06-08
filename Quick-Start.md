# Quickstart
## Maven Dependency
````
<dependency>
    <groupId>at.meks</groupId>
    <artifactId>easy-validation</artifactId>
    <version>x.x.x</version>
</dependency>
````

## Simple Examples
Here are just some simple Examples listed. You will also find examples in the maven module easy-validation-examples.

### Validation getting a result
````java
ValidationResult result = notNull().test(userInput);
if (!result.isValid()) {
    System.out.println(result.getErrorMessage());
}
````

### Validation throwing an error
This is usefull to stop further validation and action if an validation error occurs.
````java
isNotBlank().test(file.getName()).throwIfInvalid("fileName");
isGreaterThan(10L).test(file.length()).throwIfInvalid("fileSize");
````
### combine more validations
#### with and
````java
isNotBlank().and(contains("e")).and(isInList(this::getValidCities)).test(cityName);
````
#### with or
````java
isBlank().or(lengthIsMoreThan(12));
````
#### with or and and
````java
isBlank().or(lengthIsMoreThan(12).and(contains("abc")));
````
### String validation for a number
````java
isNumeric().test(ageString).throwIfInvalid("age"); 
````
### Combine Validations for different Types
````java
isNumeric().and(Long::parseLong, isGreaterThan(18L));
````
