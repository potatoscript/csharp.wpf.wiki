### DataGrid

* [MouseOver on DataGridRow](#MouseOver-on-DataGridRow)
* Alternating Row Background : `<DataGrid AlternatingRowBackground="Green">`

[home](#DataGrid)
### MouseOver-on-DataGridRow
```xml
<window.Resources>
   <Style TargetType = "DataGridRow">
      <Style.Triggers>
         <Trigger Property = "IsMouseOver"  Value = "True" >
            <Setter Property = "Background" Value = "Pink" />
            <Setter Property = "Cursor" Value = "Hand" />
         </Trigger>
      </Style.Triggers>
  </Style>
</window.Resources>
```




