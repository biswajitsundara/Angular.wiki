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
<p *ngIf="shopstatus; else noShopStatus">{{shopName}}</p>
<ng-template #noShopStatus>
<p>shop name not defined</p>
 <ng-template>

//Observation: The shopstatus is by default false and set to true once a button is clicked. so initially the else block will be called and display the text shop name is not defined. Once the button is clicked, it will display the shop name.
</pre>


## ngStyle
We can conditionally apply the styles using ngStyle directive. Let's say when the shop is closed then display the text in red color and when the shop is open display it in green color.

