## Summary

Class representing the XML writer helper

## Methods

### __construct

#### Summary

_Constructor_

#### Signature

```php
public function __construct(string $tag, string $version = '1.0', string $encoding = 'UTF-8'): \XmlDocumentWriter
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| tag | string | :x: | <br/>Specify the root tag of the document
| version | string | :x: |
| encoding | string | :x: |

#### Returns

Returns a value of type __\XmlDocumentWriter__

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

### startElement

#### Summary

_Start an element_

#### Signature

```php
public function startElement(string $tag, string $value = ''): horstoeko\zugferdublbridge\XmlDocumentWriter
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| tag | string | :x: |
| value | string | :x: |

#### Returns

Returns a value of type __\XmlDocumentWriter__

### endElement

#### Summary

_End an element_

#### Signature

```php
public function endElement(): horstoeko\zugferdublbridge\XmlDocumentWriter
{
}

```

#### Returns

Returns a value of type __\XmlDocumentWriter__

### element

#### Summary

_Write a single element_

#### Signature

```php
public function element(string $tag, ?string $value = ''): horstoeko\zugferdublbridge\XmlDocumentWriter
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| tag | string | :x: |
| value | string | :heavy_check_mark: |

#### Returns

Returns a value of type __\XmlDocumentWriter__

### elementIf

#### Summary

_Write a single element if $condition is true_

#### Signature

```php
public function elementIf(
  bool $condition,
  string $tag,
  ?string $value = '',
): horstoeko\zugferdublbridge\XmlDocumentWriter
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| condition | bool | :x: |
| tag | string | :x: |
| value | string | :heavy_check_mark: |

#### Returns

Returns a value of type __\XmlDocumentWriter__

### elementWithAttribute

#### Summary

_Write a single element with a single attribute_

#### Signature

```php
public function elementWithAttribute(
  string $tag,
  ?string $value = '',
  ?string $attributeName = '',
  ?string $attributeValue = '',
): horstoeko\zugferdublbridge\XmlDocumentWriter
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| tag | string | :x: |
| value | string | :heavy_check_mark: |
| attributeName | string | :heavy_check_mark: |
| attributeValue | string | :heavy_check_mark: |

#### Returns

Returns a value of type __\XmlDocumentWriter__

### elementWithMultipleAttributes

#### Summary

_Write a single element with multiple attributes_

#### Signature

```php
public function elementWithMultipleAttributes(
  string $tag,
  ?string $value = '',
  array $attributes = [],
): horstoeko\zugferdublbridge\XmlDocumentWriter
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| tag | string | :x: |
| value | string | :heavy_check_mark: |
| attributes | array | :x: |

#### Returns

Returns a value of type __\XmlDocumentWriter__

### attribute

#### Summary

_Add an attribute to latest element when value is given_

#### Signature

```php
public function attribute(string $name, ?string $value = null): horstoeko\zugferdublbridge\XmlDocumentWriter
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: |
| value | string | :heavy_check_mark: |

#### Returns

Returns a value of type __\XmlDocumentWriter__

### changeRoot

#### Summary

_Change the root of the document_

#### Signature

```php
public function changeRoot(string $newRoot): horstoeko\zugferdublbridge\XmlDocumentWriter
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoot | string | :x: |

#### Returns

Returns a value of type __\XmlDocumentWriter__

### group

#### Summary

_Start a group_

#### Signature

```php
public function group(string $tagName, mixed $callback): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| tagName | string | :x: |
| callback | mixed | :x: |

### saveXmlString

#### Summary

_Get XML as a string_

#### Signature

```php
public function saveXmlString(): string
{
}

```

#### Returns

Returns a value of type __string__

### saveXmlFile

#### Summary

_Save XML to file_

#### Signature

```php
public function saveXmlFile(string $filename): false|int
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| filename | string | :x: |

#### Returns

Returns a value of type __false|int__
