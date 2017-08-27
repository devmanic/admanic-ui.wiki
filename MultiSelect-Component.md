Component, that used for selecting multiple values from list. Implements ControlValueAccessor.

Based on the [select2](https://select2.github.io/) plugin.

### Import
```import { MultiSelectModule } from 'admanic-ui'```

## Basic Usage 
```
<adm-multi-select
 [options]="[{ value:'option_1', label:'Option 1'}, {value:'option_2', label:'Option 2'}]"
 [params]="{placeholder:'Some placeholder'}"
></adm-multi-select>
```
<img width="400" src="https://dr5mo5s7lqrtc.cloudfront.net/items/1F1n3T0L1y2h0u1s1x25/Screen%20Recording%202017-08-27%20at%2005.06%20%D0%9F%D0%9F.gif?X-CloudApp-Visitor-Id=962c1dc94c19a53487335961f75937de&v=67c5240e">


### Inputs 
* `options: {value: string, label: string}[]` - list of available options.
* `params: select2options` - [options](https://select2.github.io/options.html) that available for select2 jquery plugin.

### Outputs
Every [public event](https://select2.github.io/options.html#events) that select2 triggered can be handling using output bindings