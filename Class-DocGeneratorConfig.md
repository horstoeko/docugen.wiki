## Summary

Class representing the configration for DocGenerator

## Methods

### loadFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Load a config from a file containing a JSON_

#### Signature

```php
public static function loadFromFile(string $configFilename): \DocGeneratorConfig
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| configFilename | string | :x: |

#### Returns

Returns a value of type __\DocGeneratorConfig__

### loadFromJson <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Load a config from a string containing a JSON_

#### Signature

```php
public static function loadFromJson(string $jsonContent): \DocGeneratorConfig
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| jsonContent | string | :x: |

#### Returns

Returns a value of type __\DocGeneratorConfig__

### getCodeSnippets

#### Summary

_Get a list of the defined code snippets_

#### Signature

```php
public function getCodeSnippets(): \DocGeneratorCodeSnippetModelCollection
{
}

```

#### Returns

Returns a value of type __\DocGeneratorCodeSnippetModelCollection__

### getTexts

#### Summary

_Get a list of the defined text parts_

#### Signature

```php
public function getTexts(): \DocGeneratorTextModelCollection
{
}

```

#### Returns

Returns a value of type __\DocGeneratorTextModelCollection__

### getBlocks

#### Summary

_Get a list of all blocks_

#### Signature

```php
public function getBlocks(): \DocGeneratorBlockModelCollection
{
}

```

#### Returns

Returns a value of type __\DocGeneratorBlockModelCollection__

### getDocumentations

#### Summary

_Get a list of the defined documentation objects_

#### Signature

```php
public function getDocumentations(): \DocGeneratorDocumentationModelCollection
{
}

```

#### Returns

Returns a value of type __\DocGeneratorDocumentationModelCollection__

### getOutputs

#### Summary

_Get a list of the defined outputs_

#### Signature

```php
public function getOutputs(): \DocGeneratorOutputModelCollection
{
}

```

#### Returns

Returns a value of type __\DocGeneratorOutputModelCollection__

### getRootDirectory

#### Summary

_Returns the root directory (where all the generated files are stored)_

#### Signature

```php
public function getRootDirectory(): string
{
}

```

#### Returns

Returns a value of type __string__

### setRootDirectory

#### Summary

_Set the new root directory (where all the generated files are stored)_

#### Signature

```php
public function setRootDirectory(string $newRootDirectory): \DocGeneratorConfig
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRootDirectory | string | :x: |

#### Returns

Returns a value of type __\DocGeneratorConfig__
