Directives are instructions for the DOM. We can say there are two types of directives 
* Built in (like ngIf, ngFor etc)
* Custom directive (we can build our own directives)

# ngIf
* This is a structural directive because it can change the structure of the DOM
* It either adds or deletes from the DOM
* As the name indicates, it checks for a condition.

<br><br>Lets say we have a paragraph and if the button is clicked then we want to show the text. Then we can use ngIf with a varible which will set true when the button is clicked so that until the button is clicked it won't display the text.
<pre>
//html file
<p *ngIf="shopstatus">{{shopName}}</p>

//component file
shopstatus=false;

showmenu()
{
   this.menuHeader="shop is open: "+this.shopName;
   this.shopstatus=true;
}

Observation: When the button is clicked, call the showmenu() method.
</pre>
 
## ngIf Else
We can also apply the else block along with ngIf. basically we will create a local reference for the else block and then along with ngIf condition we will say if --> this and then that.

<pre>
&lt;p *ngIf="shopstatus; else noShopStatus"&gt;{{shopName}}&lt;/p&gt;
&lt;ng-template #noShopStatus&gt;
&lt;p&gt;shop name not defined&lt;/p&gt;
 &lt;/ng-template&gt;

//Observation: The shopstatus is by default false and set to true once a button is clicked. 
so initially the else block will be called and display the text shop name is not defined. 
Once the button is clicked, it will display the shop name.
</pre>


## ngStyle
We can conditionally apply the styles using ngStyle directive. Let's say when the shop is closed then display the text in red color and when the shop is open display it in green color. This is attribute type directive.

<pre>

//HTML file
&lt;p [ngStyle]="{backgroundColor: getColor()}"&gt;{{shopOpenStatus}}&lt;/p&gt;

//Type script component file
getColor()
{
     return this.shopOpenStatus === 'Shop is open' ? 'green' : 'red';
}

//If the shopStatus is shop open then the background color will be green else it will be red.
//we can use the css property this way
&lt;p [ngStyle]="{'background-color': getColor()}"&gt;{{shopOpenStatus}}&lt;/p&gt;
&lt;p [ngStyle]="{'color': getColor()}"&gt;{{shopOpenStatus}}&lt;/p&gt;
</pre>


## ngClass
ngClass is also an attribute type directive like ngIf. Using this we can add/remove classes.

<pre>

//html file
&lt;p [ngStyle]="{'background-color': getColor()}"
       [ngClass] ="{open: shopOpenStatus === 'Shop is open'}"&gt;
       {{shopOpenStatus}}
&lt;/p&gt;

//Type script component file.
@Component({
  selector: '#app-shop',
  //template: '<app-menu> </app-menu>'
  templateUrl: './shop.component.html',
  styles: ['.open{ color:white;}']
})

//Observation - This will change the text color to white if the shop status = 'Shop is open'
</pre>

## ngFor
NgFor is a structural directive. Just imagine it as a for loop that adds components to the DOM iteratively.
Lets say if we have a list of shops and when the button is added, we need to keep adding the shop name
<pre>
//Shops Html file
&lt;app-shop *ngFor="let shop of shops"&gt;&lt;/app-shop&gt;

//Shops component file
shops =['Shop 1','Shop 2'];
shopName;
onCreateShop()
{
  this.shops.push(this.shopName);
}

//Observation - Now the app-shop component will be called repeatedly every time a new value is added to shops list.