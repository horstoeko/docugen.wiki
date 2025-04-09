## Summary

Class representing the documentation generator

## Methods

### factory <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Instanciate the documentation generator_

#### Signature

```php
public static function factory(horstoeko\docugen\DocGeneratorConfig $docGeneratorConfig): \DocGenerator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| docGeneratorConfig | horstoeko\docugen\DocGeneratorConfig | :x: |

#### Returns

Returns a value of type __\DocGenerator__

### getDocGeneratorConfig

#### Summary

_Returns the global configuration_

#### Signature

```php
public function getDocGeneratorConfig(): \DocGeneratorConfig
{
}

```

#### Returns

Returns a value of type __\DocGeneratorConfig__

### build

#### Summary

_Build documentations_

#### Signature

```php
public function build(): \DocGenerator
{
}

```

#### Returns

Returns a value of type __\DocGenerator__

### generateAllDocumentations

#### Summary

_Build all documentations_

#### Signature

```php
public function generateAllDocumentations(): \DocGenerator
{
}

```

#### Returns

Returns a value of type __\DocGenerator__
