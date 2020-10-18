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


