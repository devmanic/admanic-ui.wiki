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
![](https://photos-6.dropbox.com/t/2/AADg9OQrm3ny1T_9FKcKkrmt_JCcJANB8-8iN2XtNTI_ig/12/416584311/png/32x32/3/1503687600/0/2/Screenshot%202017-08-25%2017.46.04.png/ELDDsqsDGKE4IAIoAg/MGra22H4WA_is4e4jmJaj1ogPxG6KneK3EBSU8lQ-QI?size=2048x1536&size_mode=3)

## Inputs

* `placeholder?:string` - not required, by default: 'Select Date'. Text, that will be shown until date range not selected by user or programmatically.
* `format?:string` - not required, by default: 'DD/MM/YYYY'. The format in which the selected date will be displayed. Support formats that availible in [moment.js](https://momentjs.com/docs/#/displaying/format/) 
* `enableResetBtn:?boolean` - add button, which clear selected daterange.
* `datePeriods?: {label:string, start:Date, end:Date}[]` - a list of prepared ranges that will be displayed above the calendar.

## Outputs

* `change:EventEmitter<{start:Date, end:Date}>` - will be emitted when range selected by user or programmatically.