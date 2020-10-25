Once the project is setup, we will see various files.

## index.html
This is the file that will open up when we launch our app. It's a html file and looks like below.
<pre>
&lt;body&gt;
  &lt;app-root&gt;&lt;/app-root&gt;
&lt;/body&gt;
</pre>

## app.component.ts
This file contains code like below.
<pre>
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'Coffee House';
}
</pre>
It basically has 
* selector - Means the html node name that's used in index.html
* templateUrl - For this selector which html file should be loaded. 
* styleUrls - The css specification file for to stylize the html file mentioned as templateUrl.
* title is a variable, whatever value it has will be used in the component.html file.

## app.component.html
This file actually loads on the browser whenever approot node gets invoked.

`<h1>{{ title }}</h1>`

## app.module.ts
For now no need to change anything.
<pre>
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
</pre>

## app.component.css
First time it will be blank


## Run the code
`ng serve`

## Observations
* You will see heading 'Coffee House' in the browser
* You see, the title variable is in app.component.ts file
* And the app.component.html file refers to the variable

## How does it work?
<pre>├── app
│&nbsp;&nbsp; ├── app.component.css
│&nbsp;&nbsp; ├── app.component.html
│&nbsp;&nbsp; ├── app.component.ts
│&nbsp;&nbsp; ├── app.module.ts
|                 @NgModule({
|                 bootstrap: [AppComponent]
|                 })
├── index.html
|      &lt;body&gt;
|        &lt;app-root&gt;&lt;/app-root&gt;
|      &lt;/body&gt;
├── main.ts
|     import { AppModule } from './app/app.module';
|     platformBrowserDynamic().bootstrapModule(AppModule)
</pre>
* `index.html` file under src is the html file that gets loaded.
* `main.ts` file is the first file that gets executed.
* in main.ts file we can check which environment it is running 
* we will see `platformBrowserDynamic().bootstrapModule(AppModule)`
* This AppModule is imported from `import { AppModule } from './app/app.module';`
* app.module.ts has this `bootstrap: [AppComponent]`
* This loads the AppComponent files