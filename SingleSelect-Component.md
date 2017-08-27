Component for selecting single value from list of available items. Implements <a href="https://angular.io/api/forms/ControlValueAccessor" target="_blank">ControlValueAccessor</a>.

Need declare global variable: **SERVER**, that will be used for ajax requests:
```
"plugins": [
  new DefinePlugin({
    'SERVER': JSON.stringify('my.server.loc')
  }),
  ...
]
```

### Import
```import { SingleSelectModule } from 'admanic-ui'```


### Basic Usage
```
<adm-single-select [(ngModel)]="model" [options]="[{label:'Some title', value:'1'}]"></adm-single-select>
```
![](https://dr5mo5s7lqrtc.cloudfront.net/items/2U303Y2Q2j3Q2X0r1O2L/Screen%20Recording%202017-08-27%20at%2003.22%20%D0%9F%D0%9F.gif?X-CloudApp-Visitor-Id=962c1dc94c19a53487335961f75937de&v=7d8e86bf)

## Inputs

* `ajax:{path: string; options?: RequestOptions}` - ajax settings. list of options will be loaded from specified path when open dropdown will opened. Response should contain `data` array of objects with following keys: `{title:string, id:string|number}` or `{text:string, id:string|number}` or `{value:string, label:string|number}`

* `allowClear?:boolean` - if set true, will be added button than can clear selected value

* `allowCreateEntity?:boolean` - if set true will add ability create new entity in list of options

    ![](https://dr5mo5s7lqrtc.cloudfront.net/items/0O1O1S1u1b263g3l1Q3n/Screen%20Recording%202017-08-27%20at%2003.43%20%D0%9F%D0%9F.gif?X-CloudApp-Visitor-Id=962c1dc94c19a53487335961f75937de&v=8b6d542a)

* `entityName?:string = 'item'` - the name of the entity. will be shown in the brackets: **(New {entityName} will be created)**

* `options: Array<OptionModel | OptionWithGroupModel>` - list of options. can be in two formats:
   
   Flat array. Every array element should have following format:
   ```
   interface OptionModel {
      value: string | number;
      label: string;
      hidden?: boolean;
    }
   ```
   Nested array (used for grouping items):
   ```
   interface OptionWithGroupModel {
      name: string; // group name
      values: OptionModel[];
   }
   ```

* `placeholder: string = 'Select option'` - text, that will be shown in component until value not selected

* `showAddNewBtn: boolean = false` - if set true will be added '+ add new' button
   <img src="https://content.screencast.com/users/MaksZhitlov/folders/Jing/media/1d7b3378-28ff-4555-aa22-34b19e437cce/00000237.png" width="300" align="middle">

* `viewPath?:string` - the path will be available for viewing the selected resource. Should be used with `adm-input-container` 
   by clicking on icon in new tab will be opened link with specified path <img width="350" align="middle" src="https://dr5mo5s7lqrtc.cloudfront.net/items/2S1g3Q330P1J25090x3q/Screen%20Recording%202017-08-27%20at%2004.31%20%D0%9F%D0%9F.gif?X-CloudApp-Visitor-Id=962c1dc94c19a53487335961f75937de&v=fb0afea6">

### Outputs

* `hide:EventEmitter<null>` - will be emitted on hide dropdown list

* `show: EventEmitter<null>` - will be emitted on shown dropdown list

* `selected:EventEmitter<OptionModel>` - will be emitted when value selected from UI or programmatically

* `onAddClick:EventEmitter<null>` - will be emitted when user click on button that was added using input `showAddNewBtn`

* `newEntityAdd:EventEmitter<sting>` - will be emitted when user add new entity to list *(trough `allowCreateEntity ` param)*