Components are like small reusable blocks using which we can build our applications. It helps in two ways majorly 
* These are reusable, so we can plug in any where in our app.
* It has a business logic, so we can split the big task into smaller, logical units.

## Best Practices
* The app component is the root component. It will just hold other components.
* Create separate components for each business logic.
* For every component, create a separate folder
* Follow the folder structure, similar to how its nested in the UI.

## 1. Create a component
Create a new folder for the component and then create the files under it.
<pre>
//File name: shop.component.ts
//Here app-shop is the custom html tag to refer our component 
import { Component } from '@angular/core';

@Component({
  selector: 'app-shop',
  templateUrl: './shop.component.html',
})
export class ShopComponent {
  
}
</pre>
<pre>
//Filename:shop.component.html
&lt;p&gt;The shop is opened &lt;/p&gt;
</pre>

## 2. Update App.module.ts
we will have to register our component in app.module else it will throw error because Angular won't recognize the component.While importing don't add .ts, just say shop.component.
<pre>
import { ShopComponent} from './shop/shop.component'; 

@NgModule({
  declarations: [
    AppComponent,
    <b>ShopComponent</b>
  ],
</pre>

## Create Component using CLI
Use the command to create a component called menu using command line.
`ng generate component menu`
<br>We can trim the command also like `ng g c menu`
<br>This will create a folder called 'menu' under app folder, and all the necessary files under 'menu' folder.
<br>This will update the app.module file automatically, however always cross check if the component is added or not.

## Inline Template
Instead of using external files, we can use inline templates also. As the name goes if we have one or two lines of code then go for this else we should always use external html file.
* Use keyword 'template' instead of 'templateUrl'
* For single line use the single quote ('')
* For multi line use back ticks (``)
<pre>
import { Component } from '@angular/core';

@Component({
  selector: 'app-shop',
  //template: '&lt;app-menu&gt; &lt;/app-menu&gt;'
  template:`
  &lt;app-menu&gt; &lt;/app-menu&gt;
  &lt;app-menu&gt; &lt;/app-menu&gt;
`
})
export class ShopComponent {
  
}
</pre>

## Inline Styles
* In templates we can have only one html file however `styleUrls` we can have multiple css file urls. Similar to templates we can also have inline templates. Everything is similar like inline templates
* Use `styles` command instead of `styleUrls`
* For single line use single quote & multi line use back ticks
* Note one thing that it looks for an array.
<pre>
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  //styleUrls: ['./app.component.css']
  styles:[`
      h3{
        color: dodgerblue;
      }
  `]
})
export class AppComponent {
  title = 'my-app';
}
</pre>    

## Component Selector
The selector can be an element like how we have in the above examples `<app-menu>` or `<app-shop>` 
<br>however we can also create the component selector as an attribute, or class name etc.
<br>some say id selector is not supported by angular, however I have tried and it works

<pre>
//In the shop.component.ts file
selector: '[app-menu]'

//If we want to use it in the html file, we can use along with any html tag.
&lt;div app-menu&gt; &lt;/div&gt;
</pre>

<pre>
//In the shop.component.ts file
selector: '.app-menu'

//If we want to use it in the html file, we can use along with any html tag.
&lt;div class="app-menu"&gt; &lt;/div&gt;
</pre>

<pre>
//In the shop.component.ts file
selector: '#app-menu'

//If we want to use it in the html file, we can use along with any html tag.
&lt;div id="app-menu"&gt; &lt;/div&gt;
</pre>