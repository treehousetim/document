![Unit Tests](https://github.com/treehousetim/document/workflows/Unit%20Tests/badge.svg)

# treehousetim/document
A generic document class used to create structured data objects.  One use for this is to create objects that conform to an API request or response.

## Requirements

PHP 8.5 or later. Version 1.0.8 is the last release for older PHP versions; Composer installs it automatically on PHP 7 and 8.0 to 8.4.

## Installing

`composer require treehousetim/document`

## Using
After installing, create your own class that extends `treehousetim\document\document`.
Add all your properties as protected and implement the abstract methods.

### Remapping GET or POST arrays into a document class
Many times you want to be able to remap internal field names to hide implementation details. the document class provides a way to set values from an array that has different field names from your document.

```php
public function setFromMappedArray( array $map, array $data )
```

Pass in a map array in the format `['incomingDataArrayKey' => 'documentClassFieldName']`

*see example at the bottom of this README*

### Abstract Methods

```php
#[\ReturnTypeWillChange]
abstract public function jsonSerialize();
```
Return a structure that makes sense for your document.  This method is called automatically if you json_encode an instance of your class.

Declare it in your class with a `mixed` return type (or a narrower one such as `array`):

```php
public function jsonSerialize() : mixed
```

The abstract method declares no return type on purpose: adding `: mixed` to it would be a fatal error for existing subclasses that declare none. `#[\ReturnTypeWillChange]` keeps PHP from reporting a deprecation for it.

```php
abstract protected function validate()
```

This is semantic - you should call ->validate() where it makes sense in your code.
It is suggested to always call `$this->validate();` at the top of your `jsonSerialize()` function.
You can see one approach in the examples at the bottom.

This method will be called on sub documents that are members of a document.

### Setting values
After extending and creating a document class with properties, you can set values using chained function calls.

```php
// See class definitions at the bottom of this README

// create a sub document and pass it to a function
$name = (new personName())
	->first( 'Easter' )
	->last( 'Bunny' )
	->full( 'The Easter Bunny' );

$customer = (new customer())
	->name( $name );

// or create sub documents inline

$customer = (new customer())
	->name( (new personName())
		->first( 'Easter' )
		->last( 'Bunny' )
		->full( 'The Easter Bunny' )
	)
	->address_line_1( '123 Main Street' )
	->address_line_2( '' )
	->city( 'Dubuque' )
	->state_province( 'IA' )
	->postal_code( '12345' );
```

### Setting sub documents
You should always write a setter method to enforce the type of the sub document. You can also type the property itself; make it nullable with a default, because an uninitialized typed property can't be read:

```php
protected ?personName $name = null;
```

*see example at the bottom of this README*

### Setting and validating a value is in a list
You can validate values coming into your document to conform to a list of allowed values by using `$this->validateValueInList`.

```php
class aDocument extends \treehousetim\document\document
{
	const adtHTML = 'html';
	const adtTEXT = 'text';
	const adtJSON = 'json';

	protected $allowedTypes = [
		self::adtHTML,
		self::adtTEXT,
		self::adtJSON
	];

	protected $type;

	public function type( string $type ) : self
	{
		$this->validateValueInList( 'type', $type, $this->allowedTypes );
		return parent::type( $type );
	}
	//------------------------------------------------------------------------
	public function jsonSerialize() : mixed
	{
		$this->validate();
		return $this->getFieldArray( 'type' );
	}
	//------------------------------------------------------------------------
	protected function validate()
	{
		$this->validateRequired( 'type' );
	}
}
```
## Arrays of sub documents
In order to support documents containing array lists of other documents, you can have properties/fields that are arrays.

```php
class arrayDocument extends \treehousetim\document\document
{
	protected $name = array();

	public function jsonSerialize() : mixed
	{
		$this->validate();
		return $this->getFieldArray( 'name' );
	}
	//------------------------------------------------------------------------
	public function name( nameDocument $nameDoc ) : self
	{
		$this->name[] = $nameDoc;
		$this->markValueSet( 'name' );
		return $this;
	}
	//------------------------------------------------------------------------
	protected function validate()
	{
		$this->validateSubDocument( 'name' );
	}
}
```

## When to call markValueSet
If you write a custom property setter as described above, you might need to call `->markValueSet( $name )` to ensure validation works.
If you don't call the parent class and set the property directly, you will need to call `markValueSet( $name )`.
If you call the parent class like this you will not need to.

```php
// choose one way to do this
public function name( personName $name ) : self
{
	$this->name = $name;
	$this->markValueSet( 'name' );
	return $this;
}

// or 
public function name( personName $name ) : self
{
	return parent::name( $name );
}
```

See the examples at the bottom.

---

## Getting Data Out
You can json_encode a document sub class and it will return what you return from `jsonSerialize()` serialized into a JSON string.

### ->dataArray()
This will return the result of `->jsonSerialize()` cast as an array.

### ->dataObject()
This will return the result of `->jsonSerialize()` cast as an object.  This will be a stdClass.

### ->asClassWithProps( string $className, array $optionalMap = array() )
 This will return a new object instance for the given `$className`.  This object will be created using property calls to set values.

 Pass the optional map in the format of `['document_field'=>'object_field', ...]`

### ->asClassWithFuncs( string $className, array $optionalMap = array() )
 This will return a new object instance for the given `$className`.  This object will be created using function calls using the form: `->prop_name( $value )`
 
 Pass the optional map in the format of `['document_field'=>'object_field', ...]`

### Note
*`dataArray` and `dataObject` will both be shallow arrays/objects - it only affects the return type of the immediate document, these do not descend into sub documents.*

---

## Validating
You can use built in methods in the document class to validate.  Validation is done via exceptions - you should validate your data before creating documents if you want to return end-user validation messages.

### ->doValidate()
A public interface to the protected validate method.  Public/Protected are separated for possible future features.

### Exception Codes
Exceptions are thrown using codes according to the following list

```php
class Exception extends \LogicException
{
	const undefined = -1;
	const missingData = 1;
	const wrongType = 2;
	const callOneVar = 3;
	const noSuchProperty = 4;
	const disallowedValue = 5;
	const noValue = 6;
}
```

### ->validateRequired( $name )
For properties that are set using the `treehousetim\document\document` class, this validation rule will work.  No matter the value set on the property, if it has been set using a function call this validation rule will succeed.  No exception will be thrown.

### Note
If you are using custom property setting class functions, you will need to call `->markValueSet( 'property_name' );` in your function.
The code thrown is `Exception::missingData`

If the property does not exist, you will receive an exception with a code `Exception::noSuchProperty`.  If the property has not been set, you will receive an exception code `Exception::missingData`.

### ->validateSubDocument( $name )
You can validate a sub document using this method.  Internally, `->validateRequired` is called first. Then if the class property is not a document subclass, you will receive an exception code `Exception::wrongType`. If the property is an array, each item must be a document subclass, and each one is validated.

If both previous conditions pass, ->validate is called on the property, which is another document class and may throw other exceptions from its validation function.

*Note: the call to ->validate works even though it is a protected method because that's how PHP works.*

### ->validateValueInList( string $name, string $value, array $list )
You can validate a value to be in a list using this method.

The code thrown is `Exception::disallowedValue`

The suggestion is made to implement a setter function for any values you want to set using this validation function.  Before you set the value on the document class you would call this validation function.  This will protect your document object from ever having wrong values set on it.

**Set Example Above**

### ->validateHasValue( string ...$names )
Validates that each property has been set, is not null and is not empty (`== ''`).

The code thrown is `Exception::missingData` if the property has not been set or is null, and `Exception::noValue` if it is empty.

### ->validateInteger( ...$names )
Validates that each property is an integer, or a string holding a whole number. Empty strings and booleans fail.

### ->validateAlpha( ...$names )
Validates that each property contains only letters and whitespace. An empty or null value passes.

### ->validateAlphaNumeric( ...$names )
Validates that each property contains only letters, digits and whitespace. An empty or null value passes.

The code thrown by these three is `Exception::disallowedValue`. They return the document, so calls can be chained.

### ->validateNotNull( string ...$names )
Validates that a property exists and is not equal to null. `!== null`

The code thrown is `Exception::noSuchProperty` if property does not exist on class.

The code thrown is `Exception::missingData` if the property === null.

### Other validations
You can and should perform any other validations that are necessary to protect the integrity of your document's data.
The suggestion is to throw exceptions - it should be a validation of last resort, not end user validation with error messages.

You can and should throw `\treehousetim\document\Exception` exceptions along with an appropriate exception code from this project's Exception class.

```php
class Exception extends \LogicException
{
	const undefined = -1;
	const missingData = 1;
	const wrongType = 2;
	const callOneVar = 3;
	const noSuchProperty = 4;
	const disallowedValue = 5;
	const noValue = 6;
}
```

## Testing the code base
If you have cloned this repository, you can run the tests. They need PHP 8.5 and use PHPUnit 13.

1. Install test dependencies: `composer install`
2. Run tests: `composer test`

The test configuration fails the run on any PHP deprecation, notice or warning, so a new PHP version's deprecations show up as failures.

---

## Examples

```php
<?PHP namespace application\libraries\documents;

class customer extends \treehousetim\document\document
{
	protected $name;
	protected $address_line_1;
	protected $address_line_2;
	protected $city;
	protected $state_province;
	protected $postal_code;
	protected $email;

	public function jsonSerialize() : mixed
	{
		$this->validate();
		return $this->getFieldArray(
			'name',
			'address_line_1',
			'address_line_2',
			'city',
			'state_province',
			'postal_code',
			'email'
		);
	}
	//------------------------------------------------------------------------
	protected function validate()
	{
		// email is optional, so not included

		$this->validateHasValue(
			'address_line_1',
			'city',
			'state_province',
			'postal_code'
		);

		$this->validateRequired( 'address_line_2' );
		$this->validateSubDocument( 'name' );
	}
	//------------------------------------------------------------------------
	public function name( personName $name ) : self
	{
		return parent::name( $name );
	}
}

class personName extends \treehousetim\document\document
{
	protected $first;
	protected $last;
	protected $full;

	public function jsonSerialize() : mixed
	{
		return $this->getFieldArray(
			'first',
			'last',
			'full'
		);
	}
	//------------------------------------------------------------------------
	protected function validate()
	{
		// all are required to be set with some data
		$this->validateHasValue(
			'first',
			'last',
			'full'
		);
	}
}

```

### Example of remapping

```php
<?PHP

$map = ['fullName' => 'full_name', 'firstName' => 'first_name', 'lastName' => 'last_name'];

// could be from POST or API incoming parsed JSON
$data = ['fullName' => 'Robot Droid', 'firstName' => 'Robot', 'lastName' => 'Droid'];

// nameDocument from this project's unit tests
$doc = new \treehousetim\document\test\nameDocument();
$doc->setFromMappedArray( $map, $data );
// $doc now has the proper values set from the data array

```
---

### Example of ->asClassWithProps
#### `App/Models/Names.php`

```php
<?php namespace App\Models;

class Names
{
	public $full_name;
	public $first_name;
	public $last_name;
	public $suffix;
}
```

#### `App/Documents/Names.php`

```php
<?PHP
use App\Models\Names as NameModel;
use App\Documents\Name as NameDocument;

$nameDoc = (new NameDocument())
	->first_name( 'Robby' )
	->last_name( 'Robot' )
	->full_name( 'Robby the Robot' );

$model = $nameDoc->asClassWithProps( NameModel::class );

echo $model->first_name; // outputs Robby
```
---

### Example of ->asClassWithFuncs

#### `App/Models/Names.php`

```php
<?php namespace App\Models;

class Names
{
	protected $full_name;
	protected $first_name;
	protected $last_name;
	protected $suffix;

	public function __call( $name, $args )
	{
		$this->{$name} = $args[0];
		return $this;
	}
	//------------------------------------------------------------------------
	public function get_first_name() : string
	{
		return $this->first_name;
	}
}
```

#### `App/Documents/Names.php`

```php
<?PHP
use App\Models\Names as NameModel;
use App\Documents\Name as NameDocument;

$nameDoc = (new NameDocument())
	->first_name( 'Robby' )
	->last_name( 'Robot' )
	->full_name( 'Robby the Robot' );

$model = $nameDoc->asClassWithFuncs( NameModel::class );

 $model->get_first_name(); // outputs Robby
```

## Important API
```php
protected function optionalFieldOut( $fieldName, array &$out )
protected function fieldOutIfSet( $name, array &$out )
protected function getFieldArray( string ...$fields ) : array
protected function markValueSet( $name ) : self
protected function validateRequired( string ...$names )
protected function validateHasValue( string ...$names )
protected function validateNotNull( string ...$names )
protected function validateSubDocument( string ...$names )
protected function validateArrayOfSubDocuments( string $name, array $arr )
protected function validateInteger( ...$names ) : self
protected function validateAlpha( ...$names ) : self
protected function validateAlphaNumeric( ...$names ) : self
protected function validateValueInList( string $name, string $value, array $list )
public function setFromMappedArray( array $map, array $data )
public function doValidate()
public function dataArray() : array
public function dataObject() : \stdClass
public function fieldExists( $name ) : bool
public function fieldSet( $name ) : bool
public function fieldExistsAndIsSet( $name ) : bool
public function asClassWithProps( string $className, $map = array() ) : object
public function asClassWithFuncs( string $className, $map = array() ) : object
```