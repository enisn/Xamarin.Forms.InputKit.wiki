
## IsChecked

```xml
            <input:CheckBox Text="Consetetur eum kasd eos" IsChecked="False" />
```
<img  alt="Xamarin Forms CheckBox IsChecked" src="http://enisnecipoglu.com/images/InputKit/CheckBox_IsChecked_1.PNG" height="50" />

```xml
            <input:CheckBox Text="Hello World I'm Option 2" IsChecked="True" />
```
<img  alt="Xamarin Forms CheckBox IsChecked" src="http://enisnecipoglu.com/images/InputKit/CheckBox_IsChecked_0.PNG" height="50" />

### Binding
This have Two-Way Binding also.

```xml
            <input:CheckBox Text="Hello World I'm Option 2" IsChecked="{Binding YourProperty}" />
```
You can set it from your ViewModel or it'll change your ViewModel's property when user checked.

***

## Key

```xml
  <input:CheckBox Text="Hello I'm Option 1" Key="1" />
  <input:CheckBox Text="Hello I'm Option 2" Key="2" />
```
Key just a **Int32 **value to keep inside of CheckBox, You can keep Id or something else inside it.

###  Binding
This have Two-Way Binding also.

```xml
  <input:CheckBox Text="Hello I'm Option 1" Key="{Binding YourFirstProperty}" />
  <input:CheckBox Text="Hello I'm Option 2" Key="{Binding YourSecondProperty}" />
```
This property is One-Way Binding property.It can't be changed at runtime by user. This is only have Source to View Binding.


***


## BoxBackgroundColor

```xml
   <input:CheckBox BoxBackgroundColor="Aqua" IsChecked="True" Text="Option 1"/>
```
<img  alt="Xamarin Forms CheckBox Background Color" src="http://enisnecipoglu.com/images/InputKit/CheckBox_BoxBackground.PNG" height="50" />

Allows to change box's background of CheckBox

### Binding
This have One-Way Binding also.

```xml
   <input:CheckBox BoxBackgroundColor="{Binding YourColor}" IsChecked="True" Text="Option 1"/>
         <!-- OR -->
            <!--YOU CAN USE DYNAMICRESOURCE FROM APP.XAML-->
```
This property is One-Way Binding property.It can't be changed at runtime by user. This is only have Source to View Binding.