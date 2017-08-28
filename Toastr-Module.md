### Import

```
...
import {ToastModule} from 'admanic-ui';

@NgModule({
    declarations,
    imports:[ToastModule.forRoot()],
    exports:[],
    bootstrap: [AppComponent],
})
export class AppModule{}
```

### Getting started

In root application component need set Container Reference. Near this component will be rendered container for toastr messages.

```
import { Component, ViewContainerRef } from '@angular/core';
import { ToastService } from 'admanic-ui';

...
export class AppComponent {
  constructor(toastrService: ToastService, vcr: ViewContainerRef) {
    toastrService.setRootViewContainerRef(vcr);
  }
}

```
***


For working with toasts used service ToastService. It should be injected in your component.

## Methods of `ToastService`

* `error(message: string, title?: string, options?: ToastOptions): Promise<Toast>` - show toast message with error styling

* `info(message: string, title?: string, options?: ToastOptions): Promise<Toast>` - show toast message with info styling

* `success(message: string, title?: string, options?: ToastOptions): Promise<Toast>` - show toast message with success styling

* `warning(message: string, title?: string, options?: ToastOptions): Promise<Toast>` - show toast message with warning styling

* `custom(message: string, title?: string, options?: ToastOptions): Promise<Toast>` - show toast message without additional styling

* `clearAllToasts()` - clear all toasts

* `clearToast(toast: Toast)` - remove selected toast

***

### Toast options

```
export const TOAST_POSITIONS: string[] = [
    'is__top-right',
    'is__top-left',
    'is__top-center',
    'is__bottom-center',
    'is__top-full-width',
    'is__bottom-full-width',
    'is__bottom-right',
    'is__bottom-left'
];

@Injectable()
export class ToastOptions {
    positionClass: string = TOAST_POSITIONS[0];
    maxShown: number = 5;
    newestOnTop: boolean = true;
    animate: string = 'fade';
    toastLife: number = 3000;
    enableHTML: boolean = false;
    dismiss: string = 'auto';
    messageClass: string = 'adm-toast__message';
    titleClass: string = 'adm-toast__title';
    showCloseButton: boolean = false;
}
```

You can provide custom options for your app:
```
import { ToastOptions } from 'admanic-ui';
...
export class CustomToastOptions extends ToastOptions {
    showCloseButton = true;
    toastLife = 3000;
    maxShown: 3;
}

@NgModule({
    declarations,
    imports:[ToastModule.forRoot()],
    exports:[],
    bootstrap: [AppComponent],
    providers: [{provide: ToastOptions, useClass: CustomToastOptions}]
})
export class AppModule{}
```

or overwrite options for single toast message:

```
showToast() {
  const toastOptions = {toastLife: 10000};
  this.toastrService.error('message', 'Title', toastOptions);
}
```
