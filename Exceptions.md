From ``var/lib/xarigami/exceptions/types.php`` exceptions and their default message text. (If there are two, they are usually selected based on whether a parameter was passed to the exception constructor or not.)

* ``EmptyParameterException``
  * The parameter '#(1)' was expected in a call to a function, but was not provided.
  * Some parameter was expected in a call to function, but was not provided.
* ``BadParameterException``
  * The parameter '#(1)' provided during this operation could not be validated, or was not accepted for other reasons.
  * Some parameter provided during this operation could not be validated, or was not accepted for other reasons.
* ``FunctionNotFoundException``
  * The function "#(1)" could not be found or not be loaded.
  * Some function could not be found or not be loaded.
* ``IDNotFoundException``
  * An item was requested based on a unique identifier (ID), however, the ID: "#(1)" could not be found.
  * An item was requested based on a unique identifier (ID), however, its ID could not be found.
* ``FileNotFoundException``
  * The file "#(1) could not be found.
  * Some file could not be found.
* ``DirectoryNotFoundException``
  * The directory "#(1)" could not be found.
  * Some directory could not be found.
* ``DataNotFoundException``
  * The data requested could not be found.
* ``VariableNotFoundException``
  * The variable "#(1)" could not be found.
  * Some variable could not be found
* ``ClassNotFoundException``
  * The class "#(1)" could not be found."
  * Some class could not be found.
* ``DuplicateException``
  * The #(1) "#(2)" already exists, no duplicates are allowed.
  * An item already exists, no duplicates are allowed.
* ``ForbiddenOperationException``
  * The operation you are attempting is not allowed in the current circumstances.
* ``ServiceUnavailableException``
  * We are unable to service your request at this time due to unexpected load or database connection problems. Please try again later.
* ``XMLParseException``
  * The XML file "#(1)" could not be parsed. At line #(2): #(3)
  * Some XML file could not be parsed
* ``VariableValidationException``
  * The variable '#(1)' [Value: '#(2)'] did not comply with the required validation: '#(3)
  * The variable did not comply with the required validation.
* ``DebugException``
  * Default "$message" for "DebugException" with "$variables" member with value: 
  * Default "$message" for "DebugException". You might want to pass a variable value to display.

There may be more exceptions, derived from these abstract classes

* ``xarExceptions`` (derived from Exception)
  * ``RegistrationExceptions``
  * ``ValidationExceptions``
  * ``NotFoundExceptions``
  * ``DuplicationExceptions``
  * ``ConfigurationExceptions``
  * ``DeprecationExceptions``

Other:

* ``PHPException`` (derived from Exception, no more code)

Interface 

However actual ``xarExceptions`` implementation is ``__construct($vars = null, $msg = null, $hint = null)``.

```
interface IxarExceptions {
    public function __construct($vars = null, $msg = null);
    public function getHint();
}
```