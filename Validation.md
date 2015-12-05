**Under development**

Validation development is currently on the [validation_improvements branch](https://github.com/ELTE-Soft/txtUML/tree/validation-improvements)

Currently validated:
 - General: only private and public modifiers are allowed
 - Model content: 
   - In the model any type must be one of: ModelClass, Signal or Association
 - ModelClass:
   - The model class can contain types, methods and fields.
   - An inner class must be a vertex (state or pseudostate) or a transition
   - The methods return type and parameters must be basic types or model classes.