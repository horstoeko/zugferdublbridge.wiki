## Summary

Class representing the converter from CII syntax to UBL syntax

## Methods

### disableAmountFormatDisabled

#### Summary

_Disable amount formatting_

#### Signature

```php
public function disableAmountFormatDisabled(): static
{
}

```

#### Returns

Returns a value of type __static__

### enableAmountFormatDisabled

#### Summary

_Enable amount formatting_

#### Signature

```php
public function enableAmountFormatDisabled(): static
{
}

```

#### Returns

Returns a value of type __static__

### getAmountFormatDisabled

#### Summary

_Returns true if the amount formatting is disabled_

#### Signature

```php
public function getAmountFormatDisabled(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getAmountFormatEnabled

#### Summary

_Returns true if the amount formatting is enabled_

#### Signature

```php
public function getAmountFormatEnabled(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getInvoiceTypeCodes

#### Summary

_Returns a list of docuemnt type codes which mean that the document type<br/>is an invoice_

#### Signature

```php
public function getInvoiceTypeCodes(): array
{
}

```

#### Returns

Returns a value of type __string[]__

### getCreditNoteTypeCodes

#### Summary

_Returns a list of docuemnt type codes which mean that the document type<br/>is a credit memo_

#### Signature

```php
public function getCreditNoteTypeCodes(): array
{
}

```

#### Returns

Returns a value of type __string[]__

### isInvoiceDocumentType

#### Summary

_Returns true if $documentTypeCode means "Invoice"_

#### Signature

```php
public function isInvoiceDocumentType(string $documentTypeCode): bool
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentTypeCode | string | :x: |

#### Returns

Returns a value of type __bool__

### isCreditMemoDocumentType

#### Summary

_Returns true if $documentTypeCode means "Credit Memo"_

#### Signature

```php
public function isCreditMemoDocumentType(string $documentTypeCode): bool
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentTypeCode | string | :x: |

#### Returns

Returns a value of type __bool__

### disableAutomaticMode

#### Summary

_Disable automatic detection of Invoice/CreditNote_

#### Signature

```php
public function disableAutomaticMode(): static
{
}

```

#### Returns

Returns a value of type __static__

### enableAutomaticMode

#### Summary

_Enable automatic detection of Invoice/CreditNote_

#### Signature

```php
public function enableAutomaticMode(): static
{
}

```

#### Returns

Returns a value of type __static__

### getAutomaticDocumentTypeModeDisabled

#### Summary

_Returns true if the automatic document type detection is disabled_

#### Signature

```php
public function getAutomaticDocumentTypeModeDisabled(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getAutomaticDocumentTypeModeEnabled

#### Summary

_Returns true if the automatic document type detection is enabled_

#### Signature

```php
public function getAutomaticDocumentTypeModeEnabled(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### isSupportedProfile

#### Summary

_Returns true if the profiles $profileToCheck is a supported profile_

#### Signature

```php
public function isSupportedProfile(string $profileToCheck): bool
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| profileToCheck | string | :x: |

#### Returns

Returns a value of type __bool__

### getForceDestinationProfile

#### Summary

_Returns the profile code to force_

#### Signature

```php
public function getForceDestinationProfile(): string
{
}

```

#### Returns

Returns a value of type __string__

### getForceDestinationProfileWithDefault

#### Summary

_Returns the profile code to force. If no profile to force is given the<br/>$default value will be returned_

#### Signature

```php
public function getForceDestinationProfileWithDefault(string $defaultProfile): string
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| defaultProfile | string | :x: |

#### Returns

Returns a value of type __string__

### setForceDestinationProfile

#### Summary

_Set the profile to force in the destination (UBL) document_

#### Signature

```php
public function setForceDestinationProfile(string $forceDestinationProfile): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| forceDestinationProfile | string | :x: |

#### Returns

Returns a value of type __static__

### clearForceDestinationProfile

#### Summary

_Unsert the profile to force in the destination (UBL) document_

#### Signature

```php
public function clearForceDestinationProfile(): static
{
}

```

#### Returns

Returns a value of type __static__

### setForceDestinationProfileMinimum

#### Summary

_Force the MINIMUM profile_

#### Signature

```php
public function setForceDestinationProfileMinimum(): static
{
}

```

#### Returns

Returns a value of type __static__

### setForceDestinationProfileBasicWL

#### Summary

_Force the BASICWL profile_

#### Signature

```php
public function setForceDestinationProfileBasicWL(): static
{
}

```

#### Returns

Returns a value of type __static__

### setForceDestinationProfileBasic

#### Summary

_Force the BASIC profile_

#### Signature

```php
public function setForceDestinationProfileBasic(): static
{
}

```

#### Returns

Returns a value of type __static__

### setForceDestinationProfileEn16931

#### Summary

_Force the COMFORT (EN16931) profile_

#### Signature

```php
public function setForceDestinationProfileEn16931(): static
{
}

```

#### Returns

Returns a value of type __static__

### setForceDestinationProfileExtended

#### Summary

_Force the EXTENDED profile_

#### Signature

```php
public function setForceDestinationProfileExtended(): static
{
}

```

#### Returns

Returns a value of type __static__

### setForceDestinationProfileXRechnung30

#### Summary

_Force the XRECHNUNG 3.0 profile_

#### Signature

```php
public function setForceDestinationProfileXRechnung30(): static
{
}

```

#### Returns

Returns a value of type __static__

### fromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Factory: Load from XML file_

#### Signature

```php
public static function fromFile(string $filename): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| filename | string | :x: |

#### Returns

Returns a value of type __static__

### fromString <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Factory: Load from XML stream_

#### Signature

```php
public static function fromString(string $xmlData): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlData | string | :x: |

#### Returns

Returns a value of type __static__

### loadFromXmlString

#### Summary

_Load source from XML string_

#### Signature

```php
public function loadFromXmlString(string $source): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| source | string | :x: |

#### Returns

Returns a value of type __static__

### loadFromXmlFile

#### Summary

_Load from XML file_

#### Signature

```php
public function loadFromXmlFile(string $filename): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| filename | string | :x: |

#### Returns

Returns a value of type __static__

### saveXmlString

#### Summary

_Save converted XML to a string containing XML data_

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

_Save converted XML to a file_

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

### convert

#### Summary

_Convert_

#### Signature

```php
public function convert(): static
{
}

```

#### Returns

Returns a value of type __static__
