input type can be text, email, password, number, radio, checkbox etc.
name is required to give information to backend.
value will give the name work as a lable

<select name="xyz">
<option value="" > 
There are 2 methods get and post
By default its GET, while using get all the information submitted will be visible on address bar. Its limit is 3000 words. We can't use it for sending security information.
In Post, submitted info is not visible on address bar.
Datalist
<input list="" name="">
<datalist id="">
<option value="">
<option value="">
<option value="">
</datalist>
It works as both textbox and dropdown

Input type
reset: use to clear the form(goes to default value which is empty)
date: specifies the date(we can also restrict:max,min="1999-10-19")
file:open the file browser(name="image,doc")
Input attribute
placeholder:Give info about what is need to be written inside the textbox, it replaces lable,  
  placeholder="full name"
autofocus: Blue outline will be highlighted with blinking cursor inside it. <input type="" autofocus>
Multiple: to select multiple options <input type="" multiple>