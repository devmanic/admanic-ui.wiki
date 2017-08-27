Module, that adding ability show modal windows. Can show plain popups & with additional styling, that will depend from type: `'success'|'error'|'info'|'warning'`.
### Import

```
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppComponent } from './app.component';
import { RouterModule } from '@angular/router';

import * as admUI from 'admanic-ui';


@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    RouterModule.forRoot([]), // require RouterModule
    admUI.ModalModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule {
}

```

## Getting started

In root application component need set Container Reference. Near this component will be rendered container for popups.

```
import { Component, ViewContainerRef } from '@angular/core';
import { ModalManagerService } from 'admanic-ui';

...
export class AppComponent {
  constructor(private modalService: ModalManagerService, vcr: ViewContainerRef) {
    modalService.setRootViewContainerRef(vcr);
  }
}

```
***

For working with popups used service `ModalManagerService`. It should be injected in your component.

### Methods of `ModalManagerService`

* `show(params: modalInterface, onOk?: Function, onClose?: Function)`: <br /> <br />`params` - object with params for popup. Can contains following params: <br />
    * `title?:string` - title of popup;
    * `content?:any` - content of popup. can contain: string (with html markup), template reference ;
    * `btns?:{positive?:string|boolean, negative?:string|boolean}|false` - buttons params. can contain: string - text that will be shown in button, or `false` - in this case button will not shown;
    * `type?:'success'|'error'|'info'|'warning'` - type of popup, depend on this param popup will recive additional styling (similar to [sweet alert](https://limonte.github.io/sweetalert2/))
   
    `onOk?: Function` - callback function that will be called when user click on 'positive' button

    `onClose?: Function` - callback function, that will be called when popup will be dismissed (by clicking on 'x' button, by clicking on 'negative' button,  or programmatically)

* `dispose()` - remove popup and destroy container.

* `setRootViewContainerRef(vRef: ViewContainerRef)` - sets root ViewContainerRef, that used for rendering container for popups

***

### Exmaple

```
import { ModalManagerService } from 'admanic-ui';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {

  constructor(private modalService: ModalManagerService) {
  }

  showModal() {
    this.modalService.show({
      title: 'Modal title',
      type: 'success',
      content: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.'
    })
  }
}
```
<img src="https://content.screencast.com/users/MaksZhitlov/folders/Jing/media/c0c32ad0-0407-4092-bb34-3f4efa6850a5/00000235.png" width="500">

or without `type` param:

<img src="https://content.screencast.com/users/MaksZhitlov/folders/Jing/media/fb9dd514-3361-4b43-aa4c-2f597a62c4b6/00000236.png" width="500">
