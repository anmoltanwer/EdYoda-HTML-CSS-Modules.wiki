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
1.reset: use to clear the form(goes to default value which is empty)
2.date: specifies the date(we can also restrict:max,min="1999-10-19")
3.file:open the file browser(name="image,doc")
Input attribute
4.placeholder:Give info about what is need to be written inside the textbox, it replaces lable,  
  placeholder="full name"
5.autofocus: Blue outline will be highlighted with blinking cursor inside it. <input type="" autofocus>
6.Multiple: to select multiple options <input type="" multiple>
Validation attribute
1.required: mandatory to fill<input type="" required>
2.Maxlength: max length for the attribute, maxlength="8"
3.Min and Max:Range of min and max characters, eg age <input type="number" min="18" max="50">
4.
