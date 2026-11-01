## Summary

Class representing the XML reader helper

## Methods

### __construct

#### Summary

_Constructor_

#### Signature

```php
public function __construct(): \XmlDocumentReader
{
}

```

#### Returns

Returns a value of type __\XmlDocumentReader__

### addNamespace

#### Summary

_Add a namespace declaration to the root_

#### Signature

```php
public function addNamespace(string $namespace, string $value): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| namespace | string | :x: |
| value | string | :x: |

#### Returns

Returns a value of type __static__

### loadFromXmlString

#### Summary

_Load from XML string_

#### Signature

```php
public function loadFromXmlString(string $source): horstoeko\zugferdublbridge\XmlDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| source | string | :x: |

#### Returns

Returns a value of type __\XmlDocumentReader__

### loadFromXmlFile

#### Summary

_Load from XML file_

#### Signature

```php
public function loadFromXmlFile(string $filename): horstoeko\zugferdublbridge\XmlDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| filename | string | :x: |

#### Returns

Returns a value of type __\XmlDocumentReader__

### exists

#### Summary

_Returns true if the expression found anything_

#### Signature

```php
public function exists(string $expression, ?DOMNode $contextNode = null): bool
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| expression | string | :x: |
| contextNode | DOMNode | :heavy_check_mark: |

#### Returns

Returns a value of type __bool__

### query

#### Summary

_Executes the given XPath expression._

#### Signature

```php
public function query(string $expression, ?DOMNode $contextNode = null)
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| expression | string | :x: |
| contextNode | DOMNode | :heavy_check_mark: |

#### Returns

Returns a value of type __\DOMNodeList<\DOMNode>|false__

### queryValue

#### Summary

_Returns the value of a query_

#### Signature

```php
public function queryValue(string $expression, ?DOMNode $contextNode = null): ?string
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| expression | string | :x: |
| contextNode | DOMNode | :heavy_check_mark: |

#### Returns

Returns a value of type __null|string__

### queryAll

#### Summary

_Returns the value of a query_

#### Signature

```php
public function queryAll(
  string $expression,
  ?DOMNode $contextNode = null,
): horstoeko\zugferdublbridge\xml\XmlNodeList
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| expression | string | :x: |
| contextNode | DOMNode | :heavy_check_mark: |

#### Returns

Returns a value of type __\XmlNodeList__

### whenExists

#### Summary

_When an element can be queried the $callback is called otherwise $callbackElse_

#### Signature

```php
public function whenExists(
  string $expression,
  ?DOMNode $contextNode,
  mixed $callback,
  mixed $callbackElse = null,
): horstoeko\zugferdublbridge\XmlDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| expression | string | :x: |
| contextNode | DOMNode | :heavy_check_mark: |
| callback | mixed | :x: |
| callbackElse | mixed | :x: |

#### Returns

Returns a value of type __\XmlDocumentReader__

### whenNotExists

#### Summary

_When an element cannot be queried the $callback is called otherwise $callbackElse_

#### Signature

```php
public function whenNotExists(
  string $expression,
  ?DOMNode $contextNode,
  mixed $callback,
  mixed $callbackElse = null,
): horstoeko\zugferdublbridge\XmlDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| expression | string | :x: |
| contextNode | DOMNode | :heavy_check_mark: |
| callback | mixed | :x: |
| callbackElse | mixed | :x: |

#### Returns

Returns a value of type __\XmlDocumentReader__

### whenEquals

#### Summary

_When an element equals value(s) the $callback is called_

#### Signature

```php
public function whenEquals(
  string $expression,
  ?DOMNode $contextNode,
  mixed $values,
  mixed $callback,
  mixed $callbackElse = null,
): horstoeko\zugferdublbridge\XmlDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| expression | string | :x: |
| contextNode | DOMNode | :heavy_check_mark: |
| values | mixed | :x: |
| callback | mixed | :x: |
| callbackElse | mixed | :x: |

#### Returns

Returns a value of type __\XmlDocumentReader__

### whenNotEquals

#### Summary

_When an element not equals value(s) the $callback is called_

#### Signature

```php
public function whenNotEquals(
  string $expression,
  ?DOMNode $contextNode,
  mixed $values,
  mixed $callback,
  mixed $callbackElse = null,
): horstoeko\zugferdublbridge\XmlDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| expression | string | :x: |
| contextNode | DOMNode | :heavy_check_mark: |
| values | mixed | :x: |
| callback | mixed | :x: |
| callbackElse | mixed | :x: |

#### Returns

Returns a value of type __\XmlDocumentReader__

### whenOneExists

#### Summary

_When one exists_

#### Signature

```php
public function whenOneExists(
  array $expressions,
  array $contextNodes,
  mixed $callback,
  mixed $callbackElse = null,
): horstoeko\zugferdublbridge\XmlDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| expressions | array | :x: |
| contextNodes | array | :x: |
| callback | mixed | :x: |
| callbackElse | mixed | :x: |

#### Returns

Returns a value of type __\XmlDocumentReader__
