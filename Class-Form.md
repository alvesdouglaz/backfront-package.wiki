# Form
>This class is responsible to generate a html form

It's support:
* Multiples Fields
* Implementation fields
* Send by ajax
* Bootstrap or Semantic-UI styles | default: bootstrap

## Usage
```php
use Backfront\Form\Form;
use Backfront\Form\FormFieldsSemanticUI as FormFields;

$form = new Form($form_id, new FormFields);

```