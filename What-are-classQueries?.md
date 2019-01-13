classQueries are basically class-attributes that trigger DOM changes on the page.

## Structure

classQueries always consist of 4 parts.  
Each part is separated with an underscore (_).

These are the different parts:
### "cq"
An indicator that the class is a classQuery. Always "cq"!

### **EVENT**
The event that triggers the classQuery.  
Example: 'click'  
Look [here](Events) for more info!

### **ACTION**
The action that the classQuery fulfills.  
Example: 'hide'  
Look [here](Actions) for more info!
### **SELECTOR**
The element where the action happens.  
Example: 'id-someID'    
Look [here](Selectors) for more info!

The **ACTION**-part is special: It's the most important part of the classQuery, and therefore it needs arguments!  
Each argument is separated with a minus-sign (-).  
Example: 'addClass-hidden' <- Adds the class ".hidden"  
For more info about arguments please look [here](Actions)!

## Examples

- Hide an element on button click:
```html
<button class="cq_click_hide_id-example">Hide #example</button>

<p id="example">This elements vanishes when you press the button above!</p>
```

- Add a class to an element when the finished loading:
```html
<p class="cq_init_hide_self">This element is never visible!</p>
```

- More examples coming soon!