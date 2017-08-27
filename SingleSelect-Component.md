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

## Import
```import { SingleSelectModule } from 'admanic-ui'```

### Basic Usage
```
<adm-single-select [(ngModel)]="model" [options]="[{label:'Some title', value:'1'}]"></adm-single-select>
```
![](https://dr5mo5s7lqrtc.cloudfront.net/items/2U303Y2Q2j3Q2X0r1O2L/Screen%20Recording%202017-08-27%20at%2003.22%20%D0%9F%D0%9F.gif?X-CloudApp-Visitor-Id=962c1dc94c19a53487335961f75937de&v=7d8e86bf)

### Inputs
