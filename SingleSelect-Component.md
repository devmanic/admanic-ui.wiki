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
    export interface OptionModel {
      value: string | number;
      label: string;
      hidden?: boolean;
    }
   ```