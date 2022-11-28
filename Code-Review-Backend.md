# Naming conventions
## For code:
* self descriptive variable names
```
// incorrect
let em = 'asd@test.com'

// correct
let email = 'asd@test.com'
```
* camelCase for variables, functions, methods
```
// incorrect
let User = 'asd@test.com'
function OnChange() {...}
const on_change() {...}

// correct
let user = 'asd@test.com'
function onChange() {...}
const onChange() {...}
```
* UPPER_CASE for constants
```
const CONST_VARIABLE_NAME = 0
```

## For files:
* camelCase for js-only files

### For env variables
* use UPPER_CASE
```
PORT = 5000
URL_DB = "stringformat"
```

# Other
* Each new endpoint shall be properly documented on swagger
* No console.log()
* No commented code unless it is marked as pending
```
// TODO: WIP EM-00
/* your comented code here */
``` 
* Only TODO comments are valid
```
function handleValidation() {
  // TODO: Missing definition or out of scope 
}
```

