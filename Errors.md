# Possible Errors
Here there are the errors that might be thrown from our API.  
Soon there will be an `ErrorHandler` class that will handle this errors from the app.
```
private static $ERROR_ID = array(
	'connection' => -1,
	'function' => -2,
	'idUser' => 1,
	'idObject' => 2,
	'idLoan' => 3,
	'fieldName' => 4,
	'fieldValue' => 5,
	'idMember' => 6,
	'idGroup' => 7,
	'permission' => 11,
	'token' => 12,
	'invalidToken' => 13,
	'invalidUser' => 14,
	'existingUser' => 15,
	'verifyEmail' => 16,
	'auth' => 17,
	'invalidData' => 20,
	'array' => 21,                <------------ ArrayFormat
	'arrayLength' => 22
  );
```

```
  private static $ERROR_MSG = array(
	'connection' => 'could not connect to the database',
	'function' => 'the requested function could not be found',
	'idUser' => 'idUser must be provided',
	'idObject' => 'idObject must be provided',
	'idLoan' => 'idLoan must be provided',
	'fieldName' => 'fieldName must be provided',
	'fieldValue' => 'fieldValue must be provided',
	'idMember' => 'idAdmin must be provided',
	'idGroup' => 'idGroup must be provided',
	'permission' => 'permission error',
	'token' => 'token not provided',
	'invalidToken' => 'provided token is not valid',
	'invalidUser' => 'provided user is not valid',
	'existingUser' => 'the user already exists',
	'verifyEmail' => 'email me be verificated',
	'auth' => 'the auth have failed',
	'invalidData' => 'the provided data is not valid',
	'array' => 'wrong array format provided',
	'arrayLength' => 'unconsistent array length'
  ); 
```