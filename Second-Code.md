## Scenario : Textbox value reflection
Lets say we have a text box, when we type something in the text box then it should automatically reflect in the `<p>` tag


## app.component.ts
Declare the variable in app component file
<pre>export class AppComponent {
  uname='';
}
</pre>

## app.component.html
` <input type="text" [(ngModel)]="uname">`
<br>`<p>{{ uname }}</p>`


## app.module.ts
Import the forms module else it will not work because input box is a form element.
`import {FormsModule} from '@angular/forms';`
Then add forms module under the import node also.
<pre>
@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    <b>FormsModule</b>
  ],
  providers: [],
  bootstrap: [AppComponent]
})
</pre>

## Observations
Run the app and you will see a text box appears on the page. If you write something in the input box then immediately it will reflect on the page.
