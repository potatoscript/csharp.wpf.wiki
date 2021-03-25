### TextBox

* [Binding](#Binding)


[home](#TextBox)
### Binding
- Default value of TextBox at design time XAML
```xml
<TextBox x:Nme = "myTextBox"
          Text = "{ Binding UpdateScourceTrigger = PropertyChanged,
                            ElementName = myDataGrid,
                            Path = SelectedItem.myObj,
                            Mode = OneWay,
                            TargetNullValue = 'myTargetValueText',
                            FallbackValue  =  'myTargetValueText'
          }"
```









