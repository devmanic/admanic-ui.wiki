Component for selecting date range.
Implements <a href="https://angular.io/api/forms/ControlValueAccessor" target="_blank">ControlValueAccessor</a>.

## Import

```
import { NgModule } from '@angular/core';
import * as admUI from 'admanic-ui';

@NgModule({
  declarations: [],
  imports: [
    admUI.DateRangePickerModule,
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule {
}
```


***

### Basic usage
```
<adm-date-range-picker></adm-date-range-picker>
```
![](https://photos-5.dropbox.com/t/2/AAAu9ghbrtjmDSkJt1OSqqc_iOUSl-2NgejEKqKvPYWLxg/12/416584311/png/32x32/1/_/1/2/%D0%A1%D0%BA%D1%80%D0%B8%D0%BD%D1%88%D0%BE%D1%82%202017-08-27%2013.29.51.png/ELDDsqsDGKY4IAIoAg/CzlKQWQO-vmWKJbjj3iNA1iIYHvI-RoX8REqgoLeukI?size=2048x1536&size_mode=3)

## Inputs

* `placeholder?:string = 'Select Date'` - Text, that will be shown until date range not selected by user or programmatically.
* `format?:string = 'DD/MM/YYYY'` - The format in which the selected date will be displayed. Support formats that availible in [moment.js](https://momentjs.com/docs/#/displaying/format/) 
* `enableResetBtn:?boolean` - add button, which will clear selected daterange.
* `datePeriods?: {label:string, start:Date, end:Date}[]` - a list of prepared ranges that will be displayed above the calendar.

## Outputs

* `change:EventEmitter<{start:Date, end:Date}>` - will be emitted when range selected by user or programmatically.