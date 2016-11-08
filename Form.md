## Description
> This class is responsable to generate html form

> **Current Version:** _1.0.0_

> | Suports             | Description                      | Version implemented  | Documentation Link |
> |---------------------|----------------------------------|----------------------|--------------------|
> | Multiple Fields     |                                  | 1.0.0                | Somelink           |
> | Custom Style Fields |                                  | 1.0.0                | Somelink           |
> | Ajax Method         |                                  | not-implemented      | Somelink           |

## Usage
```php

use Backfront\Form\Form;

$form = new Form($form_id, $form_fields);

```

## Parameters
**$form_id** _(string) required_ 

>Unique id name of the html form.

_Example:_

```php
$form = new Form('my_form');
```

_Output:_

```html
<form id="my_form" name="my_form">
...
</form>
```
______

**$form_fields**