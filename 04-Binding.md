User sees only the html template, but we need to send data from/to the html file. If we fetch some record from db then we need to send those data to the html file and if the user clicks or enters some data on the html file then we need to send those to our component for processing. This whole thing is called `Data Binding` 

## String Interpollation

<pre>
//menu.component.ts

export class MenuComponent implements OnInit {

  menu = ['pizza','coffee','chowmin'];
  constructor() { }

  ngOnInit(): void {
  }
}
</pre>


<pre>
//menu.component.html
&lt;p&gt;{{menu}}&lt;/p&gt;
</pre>

Anything that resolves to a string can be used in string interpolation like static strings, any method that returns a string, number, string array etc.
<pre>
{{'my name is xxx'}}
{{getmenu()}}  //The getmenu method must return a string
{{age}}  //age is a number but it will be converted to string and will be shown
</pre>

## Property Binding
We can change the property of html element based on some data.
Lets say we have show menu button, but we can add a condition that if the shop is open then enable the button

<pre>
//shop.component.html

&lt;button
     class="btn btn-primary"
     [disabled]="!shopStatus"&gt;
     Show Menu
 &lt;/button&gt;   
&lt;app-menu&gt;&lt;/app-menu&gt;
&lt;app-menu&gt;&lt;/app-menu&gt;
</pre> 

<pre>
//shop.component.ts
export class ShopComponent {
  
  public shopStatus=false;

  constructor(){
    setTimeout(()=>{
      this.shopStatus = true;
    }, 2000 );
    
  }
</pre>
Here we have handled the [disabled] property, similarly we have lot of properties those we can change like 
<p [innerText]="menuList"></p>

## Event Binding
Lets say we have a button and on click, something should happen.
<pre>
//html file --->
&lt;button
     class="btn btn-primary"
     [disabled]="!shopStatus"
     (click)="showmenu()"&gt;
     Show Menu
 &lt;/button&gt; 
 &lt;p&gt;{{menuHeader}}&lt;/p&gt;  



//component file --------->
public menuHeader="shop is closed";
 showmenu(){
      this.menuHeader="shop is open";
    }



//Result
Once the button is clicked then the paragraph text would change.
</pre>

## Passing data with event binding
Lets say when we type something on a textbox, it should reflect immediately on a paragraph. For this we will have to pass data from the text box using event and add to the "p" tage.

<pre>
export class ShopComponent {
   public shopName="";
   onupdateShopName(event:Event)
   {
      this.shopName = (<HTMLInputElement>event.target).value; 
   } 
</pre>
<pre>
//shop.component.html
&lt;label&gt; Shop Name &lt;/label&gt;
&lt;input type="text" 
 class="form-control"
 (input)="onupdateShopName($event)"&gt;
 &lt;p&gt;{{shopName}}&lt;/p&gt;
</pre>

## Two way binding
Two way binding means both elements are bound together so if the value changes from one element, it should reflect in another. Lets say we have a textbox and one "p" element. using [(ngModel)] we can achieve this.

<pre>
//html file
&lt;input type="text" class="form-control" [(ngModel)] = "shopName"&gt;

&lt;p&gt;{{shopName}}&lt;/p&gt;
</pre>

<pre>
//type script file
export class ShopComponent {
  shopName="sgfd";
}
</pre>
On loading of the page, we will see the text box is pre populated with the text, now if we write something in the text box, it will reflect in the paragraph element.
 