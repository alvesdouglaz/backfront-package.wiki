## Description
> This class is responsable to generate html form


## Usage
```php

use Backfront\Form\Form;

$form = new Form($form_id, $form_fields);

```

### Parameters
**$form_id** _(string) required_ 

>Unique id name of the html form.

***Example:***

```php
$form = new Form('my_form');
```

***Output:***

```html
<form id="{form_id}" name="{form_id}">
...
</form>
```