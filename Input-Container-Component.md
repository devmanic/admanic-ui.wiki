Using as container for form controls, such as `<input type="text">`, `<adm-single-select></adm-single-select>`, `<textarea></textarea>`, etc.

Nested form tags (input, textarea) should have attribute `adm`.

### Import
`import { InputModule } from 'admanic-ui'`

### Basic Usage

```
<adm-input-container
  addonIcon="person"
  label="Some label" description="some description text">
  <input adm type="text">
</adm-input-container>
```

<img src="https://content.screencast.com/users/MaksZhitlov/folders/Jing/media/d48eb062-3045-431f-a905-42d617751fdd/00000032.png" width="400">

## Inputs

* `addonIcon: string` - will be added icon, that will be displayed on the left from form element. should contain valid [material icon](https://material.io/icons/) name

* `label: string` - adds **label** for form element, that will be shown above.

* `description: string` - short description for the user about the purpose of this form element. will be shown at the bottom of the element

* `disabled: boolean` - if sets `true`, prevents the edit form element from the UI (adds `disabled` class)

* `control: FormControl` - the model (FormControl), which has binding with nested form element.  

    If `FormControl` has status `INVALID` - will be shown validation message.
    
    If `FormControl` has **Required** validator - will be added to label asterisk star

    <img src="https://content.screencast.com/users/MaksZhitlov/folders/Jing/media/a5766337-328f-49ca-adfe-ee8e967bd82b/00000033.png" width="350">

    Also, depend from status adds following classes: `is-required` & `is-invalid` 
