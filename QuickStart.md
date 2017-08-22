## Installation
````$ npm install admanic-ui --save````

***

### Dependences

* Moment.js ````$ npm install moment --save````

* Material icons ````<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">````


### Import
````import * as admUI from 'admanic-ui'````

````
@NgModule({
  ...
  imports: [
    admUI.SingleSelectModule,
    admUI.InputModule,
    ....
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule {
}

````