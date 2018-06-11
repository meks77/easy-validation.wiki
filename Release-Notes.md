
# 1.0.0 - 8th June 2018
First stable release. 
Features:
- Validations:
  - validations for strings
  - validations for lists, 
  - validations for java 8 dates(LocalDate, LocalDateTime, ZonedDateTime)
  - validations for common things like equals, greaterThan, lessThan and so on.
  - validations for number (just a few), because most can be used from commons
- Use your own validations
- Use your own error messages
- i18n for the error messages for english and german
- Combine validations with and
- Combine validations with or
- Combine validations with and in combination with type-transformation(e.g. String to Integer)
- Either throw on validation error if you want or use the validation result in you code
- use error codes if you want