## Checkbox

### Basic Usage

```
<adm-checkbox [(ngModel)]="model">Label</adm-checkbox>
```

***

## Radio
### Basic Usage
```
<adm-radio [(ngModel)]="model">Label</adm-radio>
```

### Inputs

* `disabled: boolean` - disable changing

* `value: string` - value for checkbox. model will get this as value instead `true`

***

## Multi Checkbox component

add ability select multiple values. Implements <a href="https://angular.io/api/forms/ControlValueAccessor" target="_blank">ControlValueAccessor</a>.

### Basic Usage

```
<adm-multi-checkbox 
  [(ngModel)]="model"
  [options]="[{value:'value_1', label:'Label 1'}, {value:'value_2', label:'Label 2'}]">
</adm-multi-checkbox>
```
<img width="120" src="https://content.screencast.com/users/MaksZhitlov/folders/Jing/media/085163ed-279d-4d96-96ba-d2d383be35c0/00000036.png" />

### Inputs 

* `options:<{value:string, label:string}|string>[]` - array of available options. if array contain strings - it will be sets as label & as value of checkbox.

* `inline:boolean` - if set true, checkboxes will placed in line

*** 

## Multi Radio Component

similar to `adm-multi-checkbox` but allow select only single value.

### Basic usage

```
<adm-multi-radio 
   [(ngModel)]="model" 
   [options]="[{value:'value_1', label:'Label 1'}, {value:'value_2', label:'Label 2'}]">
</adm-multi-radio>
```

<img width="150" src="https://content.screencast.com/users/MaksZhitlov/folders/Jing/media/e5f0a97e-9c36-40a3-a11f-3d3b243d825b/00000038.png" />